* [Guards and the locks section](#user-content-guards-and-the-locks-section)
* [Lock levels](#user-content-lock-levels)

除了 spawn 和 parallel ，Nim 提供低阶并行机制，像locks，atomic intristics，condition variables。

1. {.guard.} 用来防止数据竞争
2. 访问内存位置应该位于一个锁保护的语句内
3. 锁和程序可以注释锁级别，防止编译期死锁

## Guards and the locks section

* Protecting global variables

  object 字段和全局变量可以使用 {.guard.} 注释:

      var glock : TLock
      var gdata {.guard : glock.} : int

  编译器确保对 gdata 的访问在 locks 域内:

      proc invalid =
          # invalid: unguarded access:
          echo gdata

      proc valid =
          # valid access:
          {.locks : [glock].}:
              echo gdata

  对 gdata 的顶级访问总是被允许的，这样可以方便的初始化。一般假定（不是强制的）每个顶级语句在任何并发语句前运行。

  {.locks.} 故意制作的看起来很难用，因为他没有运行时语法，不应该直接使用。需要实现运行时锁时，应该在模板中使用:

      template lock(a : TLock; body : stmt) =
          pthread_mutex_lock(a)
          {.locks: [a].}:
              try:
                  body
              finally:
                  pthread_mutex_unlock(a)

  The guard does not need to be of any particular type. It is flexible enough to model low level lockfree mechanisms:

      var dummyLock {.compileTime.} : int
      var atomicCounter {.guard : dummyLock.} : int

      template atomicRead(x) : expr =
          {.locks : [dummyLock].}:
              memoryReadBarrier()
              x

      echo atomicRead(atomicCounter) 

  The locks pragma takes a list of lock expressions locks: [a, b, ...] in order to support multi lock statements. Why these are essential is explained in the [lock levels](http://nim-lang.org/docs/manual.html#lock-levels) section.

* Protecting general locations

  {.guard.} 也能用来保护一个 object 的字段。{.guard.} 需要是同一个 object 的字段或者一个全局变量。

      type
          ProtectedCounter = object
              v {.guard: L.}: int
              L: TLock

      proc incCounters(counters: var openArray[ProtectedCounter]) =
          for i in 0..counters.high:
              lock counters[i].L:
                  inc counters[i].v

  由于 x.L 的 guard 是激活的，访问 x.v 是允许的。模板替换后，相当于:

      proc incCounters(counters: var openArray[ProtectedCounter]) =
          for i in 0..counters.high:
              pthread_mutex_lock(counters[i].L)
              {.locks: [counters[i].L].}:
                  try:
                      inc counters[i].v
                  finally:
                      pthread_mutex_unlock(counters[i].L)    

  There is an analysis that checks that counters[i].L is the lock that corresponds to the protected location counters[i].v. This analysis is called path analysis because it deals with paths to locations like obj.field[i].fieldB[j].

  The path analysis is currently unsound, but that doesn't make it useless. Two paths are considered equivalent if they are syntactically the same.

  This means the following compiles (for now) even though it really should not:   

      {.locks: [a[i].L].}:
          inc i
          access a[i].v

## Lock levels

锁级别，用来强制实施全局锁顺序，以防止编译期死锁。锁级别是 0..1_000 的常量。0 级意味着没有锁。

如果一段代码持有 M 级锁，他能获得任何 N < M 级别的锁。不能获得另一个 M 级别的锁。相同级别的锁只能在 {.locks.} 域同一时间获得:

    var a, b: TLock[2]
    var x: TLock[1]
    # invalid locking order: TLock[1] cannot be acquired before TLock[2]:
    {.locks: [x].}:
        {.locks: [a].}:
            ...
    # valid locking order: TLock[2] acquired before TLock[1]:
    {.locks: [a].}:
        {.locks: [x].}:
            ...

    # invalid locking order: TLock[2] acquired before TLock[2]:
    {.locks: [a].}:
        {.locks: [b].}:
            ...

    # valid locking order, locks of the same level acquired at the same time:
    {.locks: [a, b].}:
        ...

Here is how a typical multilock statement can be implemented in Nim. Note how the runtime check is required to ensure a global ordering for two locks a and b of the same lock level:

    template multilock(a, b: ptr TLock; body: stmt) =
        if cast[ByteAddress](a) < cast[ByteAddress](b):
            pthread_mutex_lock(a)
            pthread_mutex_lock(b)
        else:
            pthread_mutex_lock(b)
            pthread_mutex_lock(a)
        {.locks: [a, b].}:
            try:
                body
            finally:
                pthread_mutex_unlock(a)
                pthread_mutex_unlock(b)

整段程序也可以使用 {.locks.} 注释，以使用锁级别。这对于 procs 能够在 {.locks.} 中调用是必要的:

    proc p() {.locks: 3.} = discard

    var a: TLock[4]
    {.locks: [a].}:
        # p's locklevel (3) is strictly less than a's (4) so the call is allowed:
        p()

跟普通 {.locks.} 推算一致，存在一个子类型关系: proc () {.locks: N.} 是 proc () {.locks: M.} 的子类型，其中 M <= N。