
* [Export marker](#user-content-export-marker)
* [Method call syntax](#user-content-method-call-syntax)
* [Properties](#user-content-properties)
* [Command invocation syntax](#user-content-command-invocation-syntax)
* [Closures](#user-content-closures)
* [Anonymous Procs](#user-content-anonymous-procs)
* [Do notation](#user-content-do-notation)
* [Nonoverloadable builtins](#user-content-nonoverloadable-builtins)
* [Var parameters](#user-content-var-parameters)
* [Var return type](#user-content-var-return-type)
* [Overloading of the subscript operator](#user-content-overloading-of-the-subscript-operator)

在大多数编程语言中，称为 methods 或者 functions 的在 Nim 中叫做 procedures 。procedures 声明定义一个 identifier 并且使用块代码工作。procedure 可以递归调用自己。如果调用者没有给予参数值，可以定义使用默认的参数值。

如果 proc 声明没有 body，则是一个关键字声明。如果 proc 返回一个值，procedure body 会拥有一个隐式的内部声明过的变量 result 作为返回值。procs 可以重载。重载解析算法会尝试寻找最匹配参数的 proc 。例子:

    proc toLower(c : char) : char =     # toLower for characters
        if c in {'A'..'Z'}:
            result = chr(ord(c) + (ord('a') - ord('A')))
        else:
            result = c

    proc toLower(s : string) : string = # toLower for strings
        result = newString(len(s))
        for i in 0..len(s) - 1:
            result[i] = toLower(s[i])   # calls toLower for characters; no recursion! 

调用 procedure 有很多方式:

    proc callme(x, y : int, s : string = "", c : char, b : bool = false) = ...

    # call with positional arguments # parameter bindings:
    callme(0, 1, "abc", '\t', true)  # (x=0, y=1, s="abc", c='\t', b=true)
    
    # call with named and positional arguments:
    callme(y=1, x=0, "abd", '\t')    # (x=0, y=1, s="abd", c='\t', b=false)
    
    # call with named arguments (order is not relevant):
    callme(c='\t', y=1, x=0)         # (x=0, y=1, s="", c='\t', b=false)
    
    # call as a command statement: no () needed:
    callme 0, 1, "abc", '\t'

一个 procedure 不能修改他的参数（除非参数是 var 类型）。

特殊的操作符符号可以作为 procedures:

    proc `$` (x : int): string =
        result = intToStr(x)

使用一个参数时是前缀操作符，两个参数时是中缀操作符（不过，解释器是通过操作符的表达式位置来判断的）。不能声明后缀操作符。

任何操作符可以使用``作为普通 proc 调用(因此，操作符可以使用多个参数):

    proc `*+` (a, b, c : int): int =
        result = a * b + c

    assert `*+`(3, 4, 6) == `*`(a, `+`(b, c))

Export marker
--------------

如果使用 * 声明一个 symbol ，那么这个 symbol 作为当前模块的导出(export):
  
    proc myEcho*(s : string) = echo s

    var x* : int = 1

    type MyType* = object

Method call syntax
-------------------

面向编程中，method(obj, args) 这样的语法编写方式可以使用 obj.method(args) 语法替代。如果没有剩余参数时，可以省略括号: obj.len 等价于 len(obj) 。

这种语法方式并不限于对象使用，也可以被任何 procedures 使用:

    echo("abc".len)
    echo("abc".toUpper())
    echo({'a', 'b', 'c'}.card)
    stdout.writeln("Hallo")

Properties
-------------

Nim 不需要 get-properties: 普通的 get-procedures 实现了相同的方式:

    type
        Socket* = ref object of RootObj
        FHost : int # cannot be accessed from the outside of the module
                    # the `F` prefix is a convention to avoid clashes since
                    # the accessors are named `host`

    proc `host=`*(s : var Socket, value : int) {.inline.} =
        s.FHost = value  # setter of hostAddr

    proc host*(s : Socket): int {.inline.} =
      s.FHost            # getter of hostAddr

    var s: Socket
    new s
    s.host = 34  # same as `host=`(s, 34)

Command invocation syntax
--------------------------

程序调用可以去掉括号，如同命令式的调用语法。echo f 1, f 2 会被解析为 echo(f(1), f(2)) 而不是 echo(f(1, f(2))):

    proc optarg(x : int, y : int = 0): int = x + y
    proc singlearg(x : int) : int = 20*x

    echo optarg 1, " ", singlearg 2 

    let fail = optarg 1, optarg 8   # Wrong. Too many arguments for a command call
    let x = optarg(1, optarg 8)  # traditional procedure call with 2 arguments
    let y = 1.optarg optarg 8    # same thing as above, w/o the parenthesis
    assert x == y

Closures
----------

procedures 能够出现在顶层模块以及其他作用域内，这被称为嵌套 procs 。嵌套 proc 可以通过所在的作用域中，访问局部变量，由此变为一个 closure （闭包）。所捕获到的变量被存储在一个隐式的附加参数中，以用于 closure（内部环境），并且 closure 和他的作用域互相通过引用进行访问（两边任何的修改都是双方可见的）。closure 环境可以在堆上分配，也可以在栈上（编译器决定采用安全方式）。

Anonymous Procs
-----------------

procs 也能用来作为表达式，这是可以省略 proc 的名字:

    var cities = @["Frankfurt", "Tokyo", "New York"]

    cities.sort(proc (x : string, y : string) : int =
        cmp(x.len, y.len))

procs 作为表达式时，可以出现在嵌套 procs 中，并且也能出现在顶层执行代码内。


Do notation
-------------

注意: do notation 版本是不稳定的。

在 procedure 内调用 proc 表达式可以使用 do :

    sort(cities) do (x,y: string) -> int:
        cmp(x.len, y.len)

    cities = cities.map do (x:string) -> string:
        "City of " & x

do 是一个括号闭合的语法糖。

do 块代码也可以这样使用:

    proc p(task: proc(), undo: proc()) = ...

    p do:
        # multiple-line block of code to perform the task
    do:
        # code to undo it

Nonoverloadable builtins
--------------------------

下面的内置 procs 不能够被重载（这些 procs 需要特殊的语法检测）:

    declared, defined, definedInScope, compiles, low, high, sizeOf,
    is, of, shallowCopy, getAst, astToStr, spawn, procCall 

下面的不能够使用 . 语法比如 x.f，因为 x 在 f 被实际传递前,无法被类型检测到:

    declared, defined, definedInScope, compiles, getAst, astToStr

Var parameters
----------------

参数的类型可以使用 var 作为前缀:

    proc p(x : int, y : var int) =
        y = x + 1

    var y : int = 1

    p(1, y)           # 修改 y 的值
    assert y == 2

procedure 可以修改 var 参数，并且这种修改对调用者是可见的（直接影响到调用者，因为 var 被实现为隐式指针）。上面的例子等价于:

    proc p(x : int, y : ptr int) =
        y[] = x + 1

    var y : int = 1

    p(1, addr(y))     # 修改 y 的值
    assert y == 2

这种方式，也可以通过 tuple 的方式实现:

    proc p(x : int) : tuple[y : int] =
        result = (y: x + 1)

    var y = p(1, y)
    assert y == 2

*`注意: 在传递参数时如果只是为了考虑性能，使用 var 传递参数这种方式，永远不应该作为一种考虑。因为编译器是智能的: non-var 参数是不可变的（不可修改），编译器在传递参数时会进行判断，如果编译器认为把参数作为引用传递可以带来性能上的优化，那么编译器会把参数作为引用传递，而不是值 （这是由编译器在内部运编译时定的）！！！`*

Var return type
----------------

proc，converter，iterator 可以返回 var 类型，这表示返回值是 l-value，并且可以被调用者修改:

    var x = 0

    proc p(): var int =
      result = x

    p() = 6
    assert x == 6

如果隐式指针在生命周期内，不能正确定位到内存地址，会触发一个编译期错误:

    proc p(): var int =
        var x = 0
        result = x      # ERROR!

对于 iterators，component of a tuple 也可以是 var 类型:

    iterator f(a : var seq[string]): tuple[key : int, val : var string] =
        for i in 0..high(a):
            yield (i, a[i])

标准库中，返回值是 var 类型的程序，名字使用 m 前缀作为约定。

Overloading of the subscript operator
----------------------------------------------

arrays/openarrays/sequences 使用的 [] 操作符可以被重载。
