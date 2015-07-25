* [Spawn statement](#user-content-spawn-statement)
* [Parallel statement](#user-content-parallel-statement)

Nim 有两种风格的并行:

1. 通过 parallel 语句，结构化的
2. 通过 spawn 语句，非结构化的

Nim 有一个内置的线程池，能够用于 CPU 密集任务。对于 IO 密集任务，应该使用 async 和 await 代替。parallel 语句和 spawn 语句需要线程池模块 [threadpool module](http://nim-lang.org/docs/threadpool.html) 工作。 

spawn 总是使用表达式调用 f(a, ...) 。假设 T 是 f 的返回类型，如果 T 是 void ，那么 spawn 返回类型也是 void 否则是 FlowVar[T] 。

Within a parallel section sometimes the FlowVar[T] is eliminated to T. 当 T 没有含有 GC 内存时发生。编译器可以通过 location = spawn f(...) ，来确定在 parallel 语句 location 不会过早的被读，并且通过 FlowVar[T] 确保正确性不需要间接的开销。

注意: 当前异常不会在 spawn'ed 任务间传播。

## Spawn statement

spawn 可以给一个线程池传递任务:

    import threadpool

    proc processLine(line : string) =
        discard "do some heavy lifting here"

    for x in lines("myinput.txt"):
        spawn processLine(x)
    sync()

出于类型安全和方便的原因，spawn 有一些限制:

* 必须是一个调用表达式 f(a, ...)
* f 必须是 gcsafe
* f 必须不是 closure
* f 的参数必须不是 var 类型，这意味着使用 ptr 来传送数据可以提醒程序员无比小心
* ref 参数会有微妙的语法改变，会被 deeply copied ，这会引起性能问题，但是能够确保内存安全。深拷贝是通过 system.deepCopy() （可以重写）来完成的。
* 为了数据安全，需要在 f 和调用者之间使用一个全局 TChannel 。然而没，因为 spawn 可以返回值，通常不需要更多的通信。

spawn 在线程池中运行传递的表达式，返回数据流变量 FlowVar[T] ，这个变量是可以读取的。使用 ^ 操作符读取是 blocking （阻塞读取）。然而，可以使用 awaitAny 在同一时间等待多个流变量：

    import threadpool, ...

    # wait until 2 out of 3 servers received the update:
    proc main =
        var responses = newSeq[RawFlowVar](3)
        for i in 0..2:
            responses[i] = spawn tellServer(Update, "key", "value")
        var index = awaitAny(responses)
        assert(index >= 0)
        del(responses, index)
        discard awaitAny(responses)

数据流变量确保没有数据竞争。由于技术上的限制，不是每个类型 T 都可以用在数据流变量: T 必须是 ref，string，seq 类型或者不含有垃圾收集器的类型。

## Parallel statement

    # Compute PI in an inefficient way
    import strutils, math, threadpool

    proc term(k : float) : float = 
        4 * math.pow(-1, k) / (2*k + 1)

    proc pi(n : int) : float =
        var ch = newSeq[float](n+1)
        parallel:
            for k in 0..ch.high:
                ch[k] = spawn term(float(k))
        for k in 0..ch.high:
            result += ch[k]

    echo formatFloat(pi(5000))

Nim 程序中，parallel 语句是引入并行的首选机制。使用 parallel 的子集是有效的。这个子集会在编译期检测数据竞争的自由。一个复杂的检测程序，确保没有数据竞争甚至共享堆内存。

这个子集有一些限制:

* spawn within a parallel section has special semantics.
* Every location of the form a[i] and a[i..j] and dest where dest is part of the pattern dest = spawn f(...) has to be provably disjoint. This is called the disjoint check.
* Every other complex location loc that is used in a spawned proc (spawn f(loc)) has to be immutable for the duration of the parallel section. This is called the immutability check. Currently it is not specified what exactly "complex location" means. We need to make this an optimization!
* Every array access has to be provably within bounds. This is called the bounds check.
* Slices are optimized so that no copy is performed. This optimization is not yet performed for ordinary slices outside of a parallel section.

