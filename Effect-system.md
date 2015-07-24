* [Exception tracking](#user-content-exception-tracking)
* [Tag tracking](#user-content-tag-tracking)
* [Read/Write tracking](#user-content-read-write-tracking)
* [Effects pragma](#user-content-effects-pragma)

## Exception tracking

Nim 支持异常追踪。定义  使用 {.raises.}，可以明确的定义 proc/iterator/method/converter 允许抛出异常。编译器使用如下方式检测:

    proc p(what : bool) {.raises : [IOError, OSError].} =
        if what : raise newException(IOError, "IO")
        else    : raise newException(OSError, "OS")

一个空的异常列表，表示没有异常会被抛出:

    proc p() : bool {.raises : [].} =
        try :
            unsafeCall()
            result = true
        except :
            result = false

异常列表可以附加到 proc 类型上，但是这会影响类型兼容性:

    type
        Callback = proc (x : string) {.raises : [IOError].}
    var
        f: Callback

    proc p(x : string) =
        raise newException(OSError, "OS")

    f = p # type error!

## Tag tracking

异常追踪是 Nim effect system 的一部分。Raising an exception is an effect 。其他的 effects 也能够定义。user defined effect 是使用 {.tags.} 给一个程序打上标签，以提供对这个 tag 的检测。

    type IO = object ## input/output effect
    proc readLine() : string {.tags : [IO].}

    proc no_IO_please() {.tags : [].} =
        # the compiler prevents this:
        let x = readLine()

tag 必须是类型名。tags 列表跟 raises 列表很像，也能附加到 proc 类型，这影响类型兼容。

编译器推算标签追踪类似推算异常追踪。

## Read/Write tracking

## Effects pragma

{.effects.} 用来帮助程序员进行 effects 分析。让编译器输出所有推算出的 effects :

    proc p(what: bool) =
        if what:
            raise newException(IOError, "IO")
            {.effects.}
        else:
            raise newException(OSError, "OS")

编译器打印 Hint 消息，IOError 可以被抛出。OSError 没有被列出，因为没有在 {.effects.} 出现的分支上，他不能抛出。
