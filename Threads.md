* [Thread pragma](#user-content-thread-pragma)
* [GC safety](#user-content-gc-safety)
* [Threadvar pragma](#user-content-threadvar-pragma)
* [Threads and exceptions](#user-content-threads-and-exceptions)

使用线程，需要在命令行开启 --threads:on 选项。system 模块包含了几个线程原语。低阶线程 API 可以参看 [threads](http://nim-lang.org/docs/threads.html) 和 [channels](http://nim-lang.org/docs/channels.html)。也有高阶的对应结构。参看 [spawn](http://nim-lang.org/docs/manual.html#spawn) 。

Nim 线程的内存模型与其他的通用编程语言很不同（Ｃ，Pascal，Java）: 每一个线程有自己的（垃圾自动回收）堆内存和对全局变量有限制的共享内存。这帮助防止竞争。GC 的效能改善了很多，因为 GC 从不会停止其他线程，也看不到其他线程的引用。内存分配完全不需要锁（lock）！这种设计很容易扩展到大规模的多核处理器环境。

## Thread pragma

使用 {.thread.} 注释 proc 作为一个新线程运行者运行体，可以增强可读性，并且为编译器提供*`无堆共享`*约束的检查: 从来自不同（线程局部）堆分配的内存，构造一个数据结构是无效的。

一个线程 proc 传递给 createThead() | spawn()，间接调用。{.thread.} 意味着 procvar 。

## GC safety

调用过程 p 是 GC safe 的，当：

* p 没有访问任何使用 GC 内存（string，seq，ref，closure）的全局变量
* p 没有直接或者间接调用 GC 不安全的 prco

{.gcsafe.} 可以用来注释一个 proc 是 gcsafe 的，否则编译器会对此进行推算。{.noSideEfect.} 隐含 {.gcsafe.} 。创建线程的唯一途径是： createThead() | spawn()。spawn() 通常会是更好的选择！无论哪种方式，调用的 proc 不能使用 var 参数，参数内也不能含有 ref，closure 类型。这能保证没有堆共享。

从 C 导入的程序总是假定是 gcsafe。使用命令行 **--threadAnalysis:off** 可以开启关闭 GC-safety 检测。这是一个临时解决方案，用来缓解旧代码移植到新的线程模型。

未来实现:

* 可能提供一个 GC 共享堆

## Threadvar pragma

{.threadvar.} 可以注释一个全局变量，然后会成为一个 thread-local 变量:

    var checkpoints* {.threadvar.} : seq[string]

实现线程局部变量，不能使用 var 初始化（每个线程局部变量，需要在线程创建时复制）。

## Threads and exceptions

线程和异常之间的作用很简单: 在一个线程中的 handled 异常不能影响其他线程。然而，一个 unhandled 异常会终止整个进程！ 

