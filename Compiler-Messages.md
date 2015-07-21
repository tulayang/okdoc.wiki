Compiler Messages
==================

* [Global Procedure](global-procedure)
* [{.magic.}](#user-content-magic)
* [{.compilerproc.}](#user-content-compilerproc)
* [{.deprecated.}](#user-content-deprecated)
* [{.raises.}](#user-content-raises)
* [{.tags.}](#user-content-tags)
* [{.borrow.}](#user-content-borrow)
* [{.deadCodeElim.}](#user-content-deadCodeElim)
* [{.{.push.} {.pop.}.}](#user-content-push-pop)
* [{.error.}](#user-content-error)

### Global Procedure

* declared(s:string)

  可用于测试当前的库中，p 是否可用

* define(s:string)

  可用于测试当前的系统平台

### {.magic.}

注释 proc，需要编译器语法检查（RTL）。

### {.compilerproc.}

注释 proc，代码生成器需要指定（RTL）。

### {.deprecated.}

弃用符号：

    proc p() {.deprecated.}
    var  x   {.deprecated.} : char 

弃用符号，使用新名称：

    type
        File   = object
        Stream = ref object
    {.deprecated:[TFile:File, PStream:Stream].} 

### {.raises.}

明确标示内部有异常追踪（proc/iterator/method/converter）：

    proc p(what:bool) {.raises:[IOError, OSError].} =
        if what: 
            raise newException(IOError, "IO")
        else: 
            raise newException(OSError, "OS")

### {.tags.}

effect system : nim 的检测机制

标示调用时应该进行异常检测（标签，必须是类型名字）：

    type IO = object ## input/output effect
    proc readLine():string {.tags:[IO].}

    proc no_IO_please() {.tags:[].} =
        # the compiler prevents this:
        let x = readLine()

### {.borrow.}

the symbol binding rules in generics : open closed

distinct type 是 new type，由 base type 衍生（生成一个独立的新类型）:

* 不相容的
* 不存在子类关系（继承）
* 可以互相显示转换

例子：

    type Dollar = distinct int
    var  d : Dollar
    echo repr d + 12  # Error: cannot add a number with no unit and a ``Dollar``

d + 12 不允许，因为 Dollar 和 int 是不相容的。需要：

    proc `+` (x:Dollar, y:Dollar):Dollar =
        result = Dollar(int(x) + int(y))

    proc `+` (x:Dollar, y:int):Dollar =
        result = Dollar(int(x) + y)

可以使用 {.borrow.} 指示编译器，使用相同的实现作为 proc 处理 the distinct type's base type，不生成新代码：

    proc `+` (x:Dollar, y:Dollar):Dollar {.borrow.}
    proc `+` (x:Dollar, y:int):Dollar    {.borrow.}   

### {.deadCodeElim.}

* on
* off

指示编译器：为当前模块启用关闭坏代码消除功能。<br />
命令行选项 --deadCodeElim:on 有相同的功能。

### {.push.} {.pop.}

用来重设编译器的一些配置。

    {.push checks: off.}
    # compile this section without runtime checks as it is
    # speed critical
    # ... some code ...
    {.pop.} # restore old settings

### {.error.}

注释 symbol / proc ，使编译器输出错误信息。

    when defined(windows):
        import winlean
    elif defined(posix):
        import posix
    else:
        {.error: "OS module not ported to your operating system!".}