Nim's Garbage Collector
========================

* [Introduction](#introduction)
* [Cycle collector](#cycle-collector)
* [Realtime support](#realtime-support)
* [Time measurement](#time-measurement)
* [Tweaking the GC](#tweaking-the-gc)
* [Keeping track of memory](#keeping-track-of-memory)

Nim's Garbage Collector 基于引用计数进行循环检测，并使用收集器标记和循环清扫完成工作。
    
    # 强制进行一次垃圾收集
    proc GC_fullCollect() {.gcsafe, gcsafe, locks : 0, raises : [Exception], tags : [RootEffect].}   
    
    # 激活标记和清扫        
    proc GC_enableMarkAndSweep() {.gcsafe, gcsafe, locks: 0, raises : [], tag s: [].}  
    
    # 关闭标记和清扫
    proc GC_disableMarkAndSweep() {.gcsafe, gcsafe, locks: 0, raises : [], tags : [].} 
    
    # 添加 p 到周期收集器的 cycle candidate set
    # 使用 {.acyclic.} 优化时必需
    proc GC_addCycleRoot[T](p : ref T) {.inline.} 

    # 标记 x 作为引用（隐式指针），x 会一直不被释放，直到使用 GC_unref() 解除标记
    # 如果为同一个 x 调用了 n 次，需要使用 n 次 GC_unref() 解除标记
    proc GC_ref[T](x : ref T)  {.magic : "GCref", gcsafe, locks : 0.}
    proc GC_ref[T](x : seq[T]) {.magic : "GCref", gcsafe, locks : 0.}
    proc GC_ref   (x : string) {.magic : "GCref", gcsafe, locks : 0.}

    proc GC_unref[T](x: ref T)  {.magic : "GCunref", gcsafe, locks : 0.}
    proc GC_unref[T](x: seq[T]) {.magic : "GCunref", gcsafe, locks : 0.}
    proc GC_unref   (x: string) {.magic : "GCunref", gcsafe, locks : 0.}
                                                           

Introduction
-------------

这个文档描述了 GC 的工作原理和如何在运行时优化 GC。

GC 的基础算法是基于引用计数进行循环检测。为了更好的性能，当在栈 stack 上建立时引用，不会使用 GC 计算。GC 永远不会扫描整个堆，而只是扫描上次运行后堆上 delta-subgraph 改变的部分。

GC 只在内存 allocation 操作时才会触发。GC 不会被同一个定时器 timer 触发，并且不会在后台线程中运行。

调用 GC_fullCollect() 可以强制一次完整的垃圾收集。最好让 GC 自己管理内存回收，而不是强制完整垃圾收集。

Cycle collector
------------------

周期收集器 cycle collector 可以独立的开启/关闭，这是通过 GC 的 GC_enableMarkAndSweep() 和 GC_disableMarkAndSweep() 实现的。编译器通过分析 the types for their possibility 来建立周期，但是通常使用 {.acyclic.} 帮助编译器分析是有必要的。

你可以为需要周期收集的数据使用 {.acyclic.}，然后使用 GC_addCycleRoot() 结束周期收集。这对于优化是非常有价值的，Nim 编译器信任这种优化技巧以帮助改善性能。注意，GC_addCycleRoot 操作很快，root 只是用来注册周期收集器下一次运行。

* {.acyclic.}

  标记一个 object 类型，使其成为非周期收集的 acyclic（object 类型默认应该是周期收集的 cyclic）。<br />
  *`这是一个优化: 通过这个类型建立的对象，不会被垃圾收集器加入到周期检测中。（垃圾收集器的周期回收检测不会检测该对象）`*

      type
          Node = ref NodeObj
          NodeObj {.acyclic, final.} = object
              left  : Node
              right : Node
              data  : string
  
  在这个例子中，使用 Node 类型声明了一个树形结构。注意: 这里的类型定义是递归的 recursive （自引用），并且 GC 不得不假定这个类型的实例对象可能会形成一个循环图 cyclic graph。{.acyclic.} 告诉编译器: 这个类型创建的实例对象，不需要加入 GC 机制。如果程序员对原本需要周期检测 reality cyclic 的数据类型 data types 使用 {.acyclic.}，GC 可能会引起内存泄露 leak memory，但是不会产生更坏的结果 nothing worse happens。
  
  注释: 当我们只需要在函数栈内使用一个对象指针（同 C 语言的 struct）时，使用 {.acyclic.} 可以获得极大的优化。因为我们不需要堆上的内存管理。另外，当需要高性能时，可以自己管理内存回收，而不是采用 GC 循环检测。

Realtime support
-----------------

通过命令行 --define:useRealtimeGC 来定义 symbol useRealtimeGC，可以开启实时机制。GC 可以获得下面的功能:

    proc GC_setMaxPause*(MaxPauseInUs: int)        # MaxPauseInUs: 微妙
    proc GC_step*(us: int, strongAdvice = false)   # us: 微妙

Time measurement
------------------

GC 内部测算时间的方式（lib/system/timers.nim）:

* QueryPerformanceCounter and QueryPerformanceFrequency on Windows.
* mach_absolute_time on Mac OS X.
* gettimeofday on Posix systems.

内部支持纳秒精度，而在外部使用微妙精度（为了方便）。

Tweaking the GC
----------------

每当 workPackage() 迭代完成，收集器检查是否还有时间工作。当前设置是 100，意味着收集器再次检测前需要 100 个对象被遍历和释放 freed 。workPackage() 影响检测的间隔时间，在高度专业化的环境或者老式环境可能需要调整。

Keeping track of memory
-------------------------

如果需要在 Nim 中使用 C 的方式分配内存，*`使用 GC_ref() 和 GC_unref() 使对象作为引用避免被 GC 释放`*。另一些有用的过程是（来自 [system module](http://nim-lang.org/docs/system.html)）:

* getTotalMem() 获取 GC 管理的内存总量
* getOccupiedMem() 获取 GC 保留的和对象使用的内存字节数
* getFreeMem() 获取 GC 保留的和未使用的内存字节数

*`除了 GC_ref() 和 GC_unref()，你可以使用 alloc() allocShared() allocCStringArray() 手动分配内存以避免 GC。同时你需要调用对应的回收内存过程 dealloc() deallocShared() deallocCStringArray()，否则会引起内存泄露。`*






