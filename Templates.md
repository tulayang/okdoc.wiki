* [Ordinary vs immediate templates](#user-content-ordinary-vs-immediate-templates)
* [Passing a code block to a template](#user-content-passing-a-code-block-to-a-template)
* [Symbol binding in templates](#user-content-symbol-binding-in-templates)
* [Identifier construction](#user-content-identifier-construction)
* [Lookup rules for template parameters](#user-content-lookup-rules-for-template-parameters)
* [Hygiene in templates](#user-content-hygiene-in-templates)
* [Limitations of the method call syntax](#user-content-limitations-of-the-method-call-syntax)

模板是简单的宏：是操作 Nim 抽象语法树的一个简单的替代机制。工作在编译器的语法解析过程。

调用模板和调用一个 procedure 一样：
    
    template `!=` (a, b: expr): expr =
        # this definition exists in the System module
        not (a == b)

    assert(5 != 6) # the compiler rewrites that to: assert(not (5 == 6))

!=，>，>=，in，notin，isnot 操作符事实上都是模板实现的：

* a > b 会被转换为 b < a
* a in b 会被转换为 contains(b, a)
* notin 和 isnot 也很明显

模板中的 "types" 可以是符号 expr （表示表达式），stmt （表示语句），typedesc （表示类型描述）。还有 "meta types"，只能用于某些场景中。实际类型也可以使用，这时候表达式是预期的。

## Ordinary vs immediate templates

有两种不同的模板：ordinary 和 immediate。ordinary 模板参与重载解析，在模板运行前，参数需要类型检查。所以 ordinary 模板不能接受未声明的标识符：
    
    proc declareInt(x : int) =
        echo x

    template declareInt(x : expr) =
        var x: int

    declareInt(x) # ERROR: unknown identifier: 'x'

immediate 模板不参与重载解析，所以参数不需要语法上的检查，可以接受未声明的标识符：
    
    proc declareInt(x : int) =
        echo x

    template declareInt(x : expr) {.immediate.} =
        var x : int

    declareInt(x) # valid

翻译: ordinary 模板在没有相同的定义符号名时，不会出现标识符未定义的错误。当出现符号名重载检查时，会有标识符未定义的错误。

## Passing a code block to a template

如果有一个 stmt 参数，那么应该是模板声明的最后一个参数。因为语句传递给模板时，采用特殊的冒号语法：

    template withFile(f, fn, mode : expr, actions : stmt) : stmt {.immediate.} =
        var f : File
        if open(f, fn, mode) :
            try :
                actions
            finally :
                close(f)
        else :
            quit("cannot open: " & fn)

    withFile(txt, "ttempl3.txt", fmWrite) :
        txt.writeln("line 1")
        txt.writeln("line 2")

在这个例子中，两个 writeln 绑定到 actions 参数。

## Symbol binding in templates

模板是卫生宏，所以可以启用一个新的作用域。大多数符号会被绑定到模板定义的作用域：

    # Module A
    var
        lastId = 0

    template genId*: expr =
        inc(lastId)
        lastId

    # Module B
    import A

    echo genId() # Works as 'lastId' has been bound in 'genId's defining scope

这跟泛型符号绑定会被 mixin 和 bind 语句影响是一个道理。

## Identifier construction

模板中的标识符可以使用 `` 符号表示：

    template typedef(name : expr, t : typedesc) {.immediate.} =
        type
            `T name`* {.inject.} = t
            `P name`* {.inject.} = ref `T name`

    typedef(myint, int)
    var x : PmyInt

在这个例子中，name 被实例化为 myint，所以 `T name` 变成了 Tmyint。

## Lookup rules for template parameters

A parameter p in a template is even substituted in the expression x.p. Thus template arguments can be used as field names and a global symbol can be shadowed by the same argument name even when fully qualified:

    # module 'm'

    type
        Lev = enum
            levA, levB

    var abclev = levB

    template tstLev(abclev : Lev) =
        echo abclev, " ", m.abclev

    tstLev(levA)
    # produces: 'levA levA'

But the global symbol can properly be captured by a bind statement:

    # module 'm'

    type
        Lev = enum
            levA, levB

    var abclev = levB

    template tstLev(abclev: Lev) =
        bind m.abclev
        echo abclev, " ", m.abclev

    tstLev(levA)
    # produces: 'levA levB'

## Hygiene in templates

每一个模板默认都是卫生 hygienic 的：模板声明的局部标识符，不能被实例环境访问:

    template newException*(exceptn: typedesc, message: string): expr =
        var
            e: ref exceptn  # e is implicitly gensym'ed here
        new(e)
        e.msg = message
        e

    # so this works:
    let e = "message"
    raise newException(EIO, e)   

在模板中声明的符号，通过 {.inject.} {.gensym.} 控制与实例作用域的访问: gensym 符号不会 exposed，但是 inject 会。

默认情况下，type，var，let，const 符号是 gensym 而 proc，iterator，converter，template，macro 是 inject。然而，如果符号名字通过模板参数传递，是一个 inject 符号:  

    template withFile(f, fn, mode : expr, actions : stmt) : stmt {.immediate.} =
        block:
            var f : File  # since 'f' is a template param, it's injected implicitly
            ...

    withFile(txt, "ttempl3.txt", fmWrite):
        txt.writeln("line 1")
        txt.writeln("line 2")

## Limitations of the method call syntax

表达式 x.f 中需要语法检测（意味着符号查找和类型检测）才能确定可以改写为 f(x)。因此在模板和宏中 . 操作符使用有一些限制：

    template declareVar(name : expr) : stmt =
        const name {.inject.} = 45

    # Doesn't compile:
    unknownIdentifier.declareVar

另一个通用的例子如下：

    from sequtils import toSeq

    iterator something: string =
        yield "Hello"
        yield "World"

    var info = toSeq(something())

