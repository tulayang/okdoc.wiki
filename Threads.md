创建线程的唯一途径是： createThead() | spawn()。spawn() 通常会是更好的选择！<br />
*`无论哪种方式，调用过程不能使用 var 参数，参数内也不能含有 ref，closure 类型。这能保证没有堆共享。`*

*`无堆共享：从来自不同（线程局部）堆分配的内存，构造一个数据结构是无效的。`*

从 C 导入的程序总是假定是 gcsafe。使用命令行 **--threadAnalysis:off** 可以开启关闭 GC-safety 检测。这是一个临时解决方案，用来缓解旧代码移植到新的线程模型。

* {.thread.}

  注释 proc 作为一个新线程运行者运行时，可以：

  * 增强可读性
  * 为编译器提供*`无堆共享`*约束的检查

  thread proc 传递给 createThread() | spawn() 间接调用。

GC Safety
-----------

调用过程 p 是 GC safe 的，当：

* p 没有访问任何使用 GC 内存（string，seq，ref，closure）的全局变量
* p 没有直接或者间接调用 GC 不安全的过程

编译注释:

* {.gcsafe.}

  注释 proc 是 GC safe 的（否则编译器会计算推测该过程是否是 GC safe 的）。

* {.noSideEffect.}

  注释 proc/iterator 没有副作用。包含 gcsafe。<br />
  返回值只依赖参数。<br />
  参数中没有 var T，ref T，ptr T，就意味着 no locations are modified。


