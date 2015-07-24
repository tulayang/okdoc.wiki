* [Statement list expression](#user-content-statement-list-expression)
* [Discard statement](#user-content-discard-statement)
* [Var statement](#user-content-var-statement)
* [Let statement](#user-content-let-statement)
* [Tuple unpacking](#user-content-tuple-unpacking)
* [Const section](#user-content-const-section)
* [Static statement/expression](#user-content-static-statement-expression)
* [If statement](#user-content-if-statement)
* [Case statement](#user-content-case-statement)
* [When statement](#user-content-when-statement)
* [Return statement](#user-content-return-statement)
* [Yield statement](#user-content-yield-statement)
* [Block statement](#user-content-block-statement)
* [Break statement](#user-content-break-statement#)
* [While statement](#user-content-while-statement)
* [Continue statement](#user-content-continue-statement)
* [Assembler statement](#user-content-sssembler-statement)
* [Using statement](#user-content-using-statement)
* [If expression](#user-content-if-expression)
* [When expression](#user-content-when-expression)
* [Case expression](#user-content-case-expression)
* [Table constructor](#user-content-table-constructor)
* [Type conversions](#user-content-type-conversions)
* [Type casts](#user-content-type-casts)
* [The addr operator](#user-content-the-addr-operator)

Nim 遵循通用语句和表达式规则: 语句不生成值，表达式生成值。不过，有些表达式是语句形式。

语句分为简单语句和复杂语句。简单语句不能内嵌其他的语句，比如赋值语句 assignments，调用语句 calls，返回值语句 return。复杂语句可以内嵌其他的语句。

## Statement list expression 

表达式中也可以放入语句，比如 (stmt1; stmt2; ...; ex)。这会通过 ; 调用一系列语句，并且在最后返回 ex 的值。

    const x = (var y = 1; for i in 1..6: y *= i; y)

## Discard statement

例子：

    proc p(x, y: int): int =
        result = x + y

    discard p(3, 4) # discard the return value of `p`

discard 语句会评估表达式的副作用，并丢弃表达式的结果值。

不使用 discard 而忽略返回值，Nim 编译器会抛出错误。

如果调用 proc / iterator 已经被声明为 discardable，那么也可以忽略返回值

    proc p(x, y: int): int {.discardable.} =
        result = x + y

    p(3, 4) # now valid

空 discard 语句也可以用于空语句：

    proc classify(s: string) =
        case s[0]
        of SymChars, '_' : echo "an identifier"
        of '0'..'9'      : echo "a number"
        else             : discard

## Var statement

var 语句声明一个新的局部变量，全局变量，并且初始化他们。使用 , 可以进行多个声明。

    var
        a: int = 0
        x, y, z: int

如果使用初始化，类型可以省略: 变量会使用初始化表达式相同的类型。如果没有初始化表达式，那么变量总会被初始化为一个默认的值。这个默认的值在不同的类型中是不一样的，并且总是一个二进制的 0 。

    Type                            default value
    any integer type                0
    any float                       0.0
    char                            '\0'
    bool                            false
    ref or pointer                  type nil
    procedural                      type nil
    sequence                        nil (not @[])
    string                          nil (not "")
    tuple(元组)[x: A, y: B, ...]     (default(A), default(B), ...) (analogous(类似的) for objects)
    array[0..., T]                  [default(T), ...]
    range[T]                        default(T); this may be out of the valid range
    T = enum                        cast[T](0); this may be an invalid value

出于优化的原因，隐式初始化可以通过 {.noInit.} 取消:

    var a {.noInit.}: array [0..100, char]  # 不初始化

如果 proc 注有 {.noInit.}，隐式返回值变量 result 不会进行初始化：

    proc p: int {.noInit.} = discard

也可以通过 {.requiresInit.} 防止隐式初始化。编译器此时会需要找到一个明确的初始化。这样做可以控制程序何时进行初始化，而不是依靠语法特性。

    type
        MyObject = object {.requiresInit.}

    proc p() =
        # the following is valid:
        var x: MyObject
        if someCondition():
            x = a()
        else:
            x = b()
        use x

## Let statement
   
let 语句声明新的局部变量，全局变量，并且为他们绑定值。let 语句绑定的值是不可修改的，不能再为这些变量赋予新的值。

## Tuple unpacking

使用 var let 可以配合 tuple 拆箱，其中下划线 _ 表示忽略的参数：

    proc f(): (int, int, int) = (4, 2, 3)

    let (x, _, z) = f()

也可以

    var (x, y, z) = (1, 2, 3)

## Const section

常量是符号，表示值绑定。这些常量值不能够修改。编译器必须能在编译期评估常量表达式的值。

Nim 拥有复杂的编译期评估算法，在常量声明中不应该存在副作用：    

    import strutils
    const
        constEval = contains("abc", 'b') # computed at compile time!

下列内容定义了编译期的可计算规则：

1. 字面值是编译期可计算的
2. 类型转换是编译期可计算的
3. proc 调用 p(x)，p 调用没有副作用，并且 x 是编译期可以确定的参量，是编译期可计算的

常量不能是 ptr，ref，var，object 类型，也不能包含这些类型。

## Static statement/expression

static 语句/表达式可以标记代码，强制进行编译期显式评估。Enforced compile time evaluation 甚至可以评估代码没有副作用:

    static:
        echo "echo at compile time"    

如果编译器不能完成评估会触发静态错误。

当前版本对编译期评估有一些限制: 包含 cast 或者 使用 foreign function interface 的代码不能在编译期评估。后续版本会在编译期支持 FFI 。

## If statement

例子：

    var name = readLine(stdin)

    if name == "Andreas":
        echo("What a nice name!")
    elif name == "":
        echo("Don't you have a name?")
    else:
        echo("Boring name...")

if 语句是创建分支控制流的简单方式。if 后面的关键字表达式会被评估，如果是 true 对应的语句就会运行。否则，评估下面的 elif 表达式，... 直到 else 。

if 的作用域比较微妙，开始于 if/elif，结束于其后面的块语句：

    if (var x = 1; x == 2):
        echo 1
    else:
        echo x          # ERROR: undeclared identifier 'x'

## Case statement

例子：

    case readline(stdin)
    of "delete-everything", "restart-computer":
        echo("permission denied")
    of "go-for-a-walk":     
        echo("please yourself")
    else:                   
        echo("unknown command")

    # indentation of the branches is also allowed; and so is an optional colon
    # after the selecting expression:
    case readline(stdin):
        of "delete-everything", "restart-computer":
            echo("permission denied")
        of "go-for-a-walk":     
            echo("please yourself")
        else:                   
            echo("unknown command")

case 语句代表一个多选项分支（同 C 语言的 switch case）。在 of 评估选项中，如果没有正确的匹配，就会运行 else 的语句。应该为 case 语句提供所有可能的情况，或者是使用 else 来表示其他任何可能的情况。

另外，case 语句的 of 分支有一个语法扩展，可以使用集合 set 或者数组 array 表示内容：

    const
        SymChars: set[char] = {'a'..'z', 'A'..'Z', '\x80'..'\xFF'}

    proc classify(s: string) =
          case s[0]
          of SymChars, '_' : echo "an identifier"
          of '0'..'9'      : echo "a number"
          else             : echo "other"

    # 上面的代码等价于
    proc classify(s: string) =
          case s[0]
          of 'a'..'z', 'A'..'Z', '\x80'..'\xFF', '_' : echo "an identifier"
          of '0'..'9'                                : echo "a number"
          else                                       : echo "other"

## When statement

例子：

    when sizeof(int) == 2:
        echo("running on a 16 bit system!")
    elif sizeof(int) == 4:
        echo("running on a 32 bit system!")
    elif sizeof(int) == 8:
        echo("running on a 64 bit system!")
    else:
        echo("cannot happen!")
        
when 语句和 if 语句不同的地方：

* 每一个条件表达式结果必须是常量(bool 类型)
* 每个块语句不会开启新的作用域
* 语句在编译期进行评估，而不是运行时

when 语句可以提供条件编译（同 C 语言的 #if #ifdef）。另外，作为语法扩展，when 可以用在 object 定义时进行一些条件筛选。

翻译：when 是编译时的条件语法，if 是运行时的条件语法，这是他们最大的不同。因此，某些层面来说，当条件可以在编译期确定的时候，when 的一些技巧可以带来更优的性能，。

## Return statement

例子：

    return 40 + 2

return 语句结束当前程序块的运行，并返回值。这种操作只允许在 proc 函数中。如果返回值是一个表达式 expr，：

    result = expr
    return result

如果 proc 在声明时指定返回值类型，那么不需要明确指定 return result，result 变量总是会返回值。result 是由编译器自动声明的（不需要程序员声明 result），并且初始化为 （二进制）0：

    proc f(): int =
        # implicitly returns 0

## Yield statement

例子：

    yield (1, 2, 3)

yield 语句只被使用在 iterator 中，而 return 只能使用在 proc 中。迭代器 iterator 只能被循环 for 调用。yield 不会终止迭代器，而是赋予迭代器下一次循环。

## Block statement

例子：

    var found = false
    block myblock:
        for i in 0..3:
            for j in 0..3:
                if a[j][i] == 7:
                    found = true
                    break myblock # leave the block, in this case both for-loops
    echo(found)

块语句可以制造作用域，并且内部可以使用 break 跳出（跟 for while 一样）。

## Break statement

例子：

    break

break 语句用于终止块语句，或者循环语句。

## While statement

例子：

    echo("Please tell me your password: \n")
    var pw = readLine(stdin)
    while pw != "12345":
        echo("Wrong password! Next try: \n")
        pw = readLine(stdin)

while 语句会一直运行，直到后面的条件表达式是 false。while 实际上开启一个隐式的块语句。所以也可以用 break 提前结束。

## Continue statement

continue 使循环立刻进入下一次的迭代。总是被循环调用。

    while expr1:
        stmt1
        continue
        stmt2

等价于：

    while expr1:
        block myBlockName:
            stmt1
            break myBlockName
            stmt2　

## Assembler statement 汇编语句

Nim 支持嵌入汇编代码，通常这些语句被标明是不安全的 unsafe。嵌入的汇编代码中的标志符，必须使用一个特殊的符号标记，以使得编译器可以识别这些代码。默认的特殊标记符是 '`'：

    {.push stackTrace:off.}
    proc addInt(a, b: int): int =
        # a in eax, and b in edx
        asm """
                mov eax, `a`
                add eax, `b`
                jno theEnd
                call `raiseOverflow`
            theEnd:
        """
    {.pop.}

如果使用的是 GNU 汇编，引号和换行符会被自动插入，比如下面代码：

    proc addInt(a, b: int): int =
        asm """
            addl %%ecx, %%eax
            jno 1
            call `raiseOverflow`
            1:
            :"=a"(`result`)
            :"a"(`a`), "c"(`b`)
        """

会被替换为：

    proc addInt(a, b: int): int =
        asm """
            "addl %%ecx, %%eax\n"
            "jno 1\n"
            "call `raiseOverflow`\n"
            "1: \n"
            :"=a"(`result`)
            :"a"(`a`), "c"(`b`)
        """

## Using statement

警告：using 语句是实验性质的，需要显式启用或者显式指定命令行参数。
using 语句提供了一种语法，方便的使用上下文环境。

## If expression 

if 表达式很像 if 语句，但是他是个表达式（意味着用于求值，类似三目运算符 ? :）。例子：

    var y = if x > 8 : 9 else : 10   

## when expression

跟 if 表达式一样，但是属于编译期求值。

## Case expression

case 表达式也是跟 case 语句非常相似的：

    var favoriteFood = case animal
        of "dog": "bones"
        of "cat": "mice"
        elif animal.endsWith"whale": "plankton"
        else:
        echo "I'm not sure what to serve, but everybody loves ice cream"
        "ice cream"

如同例子表示的，case 表达式也带来副作用。

## Table constructor

table constructor 是 array 构造器的语法糖（同 JavaScript 中的 object）:

    {"key1": "value1", "key2": "value2", "key3": "value3"}

    # is the same as:
    [("key1", "value1"), ("key2", "value2"), ("key3", "value3")]  　

空表格写作 {:} ，还有种方式是写作空数组 []。使用 table constructor 有以下优势:

* 键值对　(key,value)-pairs 容易提供有序的程序，比如 {key : val}.newOrderedTable。
* table 字面值可以是常量 const，编译器可以像对待数组一样轻易的将其放入可运行数据区，并且这种方式生成数据需要的内存也很小。
* 每一个 table 实现语法构成上是等价的
* 对于语言层面上，只需要一个很小的语法糖

## Type conversions

从语法上一个类型转换器很像 procedure 调用，但是是使用类型名而不是 procedure 名字。类型替换总是安全的，因为失败的类型转换总会引发一个异常。

比起类型转换器，在 Nim 中普通 procs 通常是首选: 比如，$ 是 toString 操作符，toFloat 和 toInt 能够用来在浮点数和整数转换。 
 
## Type casts

例子：

    cast[int](x)

type casts 是一种机制，用于解释一个表达式的位模式，好像其是另一种类型。type casts 应该只用在底层系统编程（low-level programming）中，因为这种方式很高效，但是同时是不安全的 unsafe。 

## The addr operator

addr 操作符返回一个 l-value 的地址。如果当前 location 的类型是 T，addr 操作符返回值就是一个 ptr T 类型（同 C 语言）。返回的地址总是一个非追踪引用。把对象的地址驻留在栈上（相比堆）可能是不安全的 unsafe，因为指针在退出当前栈上就销毁了，当需要比在栈上的存留更长久的指针引用时，会造成引用了一个不存在的对象。比如 C 语言：

    void f(struct person *y) {
        int x = 1;
        y->p = &x;
        // 退出栈，x销毁
        // y 上的 p 就会成为一个悬垂指针，引用了一个不存在的对象
    }

    void f(struct person *y) {
        int *x = malloc(sizeof(int));
        y->p = x;
        // 退出栈，x不会销毁，因为是在堆上分配的内存
        // 但同时要保持堆上内存回收
    }

var 语句声明的变量可以获取地址，但是 let 语句声明的变量无法获取地址：

    let t1 = "Hello"
    var
        t2 = t1
        t3 : pointer = addr(t2)
    echo repr(addr(t2))
    # --> ref 0x7fff6b71b670 --> 0x10bb81050"Hello"
    echo cast[ptr string](t3)[]
    # --> Hello
    # The following line doesn't compile:
    echo repr(addr(t1))
    # Error: expression has no address