Types
=======

* [Ordinal types](#user-content-ordinal-types)
* [Pre-defined integer types](#user-content-pre-defined-integer-types)
* [Subrange types](#user-content-subrange-types)
* [Pre-defined floating point types](#user-content-pre-defined-floating-point-types)
* [Boolean type](#user-content-boolean-type)
* [Character type](#user-content-character-type)
* [Enumeration types](#user-content-enumeration-types)
* [String type](#user-content-string-type)
* [Cstring type](#user-content-cstring-type)
* [Structured types](#user-content-structured-types)
* [Array and sequence](#user-content-array-and-sequence)
* [Open arrays and varargs](#user-content-open-arrays-and-varargs)
* [Reference and pointer types](#user-content-reference-and-pointer-types)
* [Not nil annotation](#user-content-not-nil-annotation)
* [Memory regions](#user-content-memory-regions)
* [Procedural type](#user-content-procedural-type)
* [Distinct type](#user-content-distinct-type)
* [Void type](#user-content-void-type)

Nim 中，在编译期，任何拥有类型的表达式，这些类型都必须是已知的。Nim　是静态类型语言。可以声明新的类型，本质上是通过定义一个标识符表示自定义类型。

下面是主要的类型分类（type classes）：

* ordinal types (包括 integer，bool，character，enumeration (and subranges thereof) types)
* floating point types
* string type
* structured types
* reference (pointer) type
* procedural type
* generic type

Ordinal types
-----------------

ordinal types （有序类型）有下列特征:

* 可数数，可排序。这个特征允许　inc，ord，dec　操作
* 有一个最小可能值。尝试计算超出最小值，会触发运行时或者静态错误
* 有一个最大可能值。尝试计算超出最大值，会触发运行时或者静态错误

Integers，bool，characters，enumeration types　(and subranges of these types)　属于有序类型。uint，uint64　不是有序类型。


Pre-defined integer types
-----------------------------------------

下面的整数类型是预定义的：

* int

  通用有符号整数类型，尺寸大小有平台依赖性（不同平台可能尺寸不同），和指针有同样大小。这个类型推荐广泛使用。使用 int 不需要后缀，比如 100。

* intXX 

  附加有符号整数类型，更精准的内存分配。当前实现，支持 int8, int16, int32, int64。数字的字面值用后缀 'iXX 表示，比如 100'i16。

* uint

  通用无符号整数，尺寸大小有平台依赖性（不同平台可能尺寸不同）。使用后缀 'u 表示，比如 100'u。 

* unitXX

  附加无符号整数，更精准的内存分配。当前实现，支持 uint8, uint16, uint32, uint64。数字的字面值用后缀 'uXX 表示，比如 100'u16。

通常，算术操作符会正确对待有符号和无符号数字（+ - 等等），但是有时候对有符号数字会当做无符号数字计算：这种情况多是为了提供向后兼容性，过去的一些程序缺少无符号类型。把有符号类型作为无符号类型的操作符，用 % 作为后缀：

    a +% b      unsigned integer addition
    a -% b      unsigned integer subtraction
    a *% b      unsigned integer multiplication(乘法)
    a /% b      unsigned integer division
    a %% b      unsigned integer modulo(以…为模) operation
    a <% b      treat a and b as unsigned and compare
    a <=% b     treat a and b as unsigned and compare
    ze(a)       extends the bits of a with zeros until it has the width of the int type
    toU8(a)     treats a as unsigned and converts it to an unsigned integer of 8 bits (but still the int8 type)
    toU16(a)    treats a as unsigned and converts it to an unsigned integer of 16 bits (but still the int16 type)
    toU32(a)    treats a as unsigned and converts it to an unsigned integer of 32 bits (but still the int32 type)

当不同类型的整数参与计算时，自动类型转换会被启用：比较小的类型转换为较大的类型。

把较大的类型转换为较小的类型，比如 int32 -> int16，会使数字值不可测。

    var myInt16 = 5i16
    var myInt: int
    myInt16 + 36          # int16
    myInt16 + myInt       # int
    myInt16 + 2i32        # int32

例外：当目标的值能够放下时，int 类型可以转换为较小的类型，比如 myInt16 + 36 转换为 int16 而不是 int 类型。

Subrange types
---------------------------

subrange 类型是有序类型（基础类型）的范围值。定义一个 subrange 类型，必须指定范围: 类型的最小值和最大值。

    type A = range[0..5]

这是一个 0 到 5 的整数的范围。赋值超过这个范围，会引发运行时错误（如果编译期可以获得值，也可以引发静态错误）。从基础类型赋值给 subrange 类型是允许的。

subrange 类型和其定义时的基础类型有相同的内存大小，比如上面的 A 是 int 大小。

对整数的算术操作符可以用在 subrange 类型: -, +, *, min, max, succ, pred, mod, div, %%, and。

Pre-defined floating point types
-----------------------------------

下面的浮点数类型是预定义的：

* float

  通用浮点数类型，尺寸大小有平台依赖性（不同平台可能尺寸不同），这个类型推荐广泛使用。使用 float 不需要后缀，比如 100.00。

* floatXX
  
  附加浮点数类型，更精准的内存分配。当前实现，支持 float32，float64。数字的字面值用后缀 'fXX 表示，比如 100.0'f32。

当不同类型的整数参与计算时，自动类型转换会启用: 比较小的类型转换为较大的类型。浮点数算术运算遵循 IEEE 标准。整数类型不能自动转换为 float 类型，反之亦然。

IEEE 标准定义浮点数计算规则：

* Invalid  无效的算术运算，比如 0.0/0.0，sqrt(-1.0)，log(-37.8)
* Division by zero 除数是 0，被除数非 0，比如 1.0/0.0
* Overflow 结果值过大，超出范围，比如 MAXDOUBLE+0.0000000000001e308
* Underflow 结果值过小，超出范围，比如 MINDOUBLE * MINDOUBLE
* Inexact 结果值不够精确，不能被有效表示，比如 2.0 / 3.0, log(1.1)

IEEE 标准异常，在 Nim 中已经实现，可以通过运行时使用：FloatInvalidOpError, FloatDivByZeroError, FloatOverflowError, FloatUnderflowError, FloatInexactError。这些异常继承自 FloatingPointError。

Nim 提供 {.NaNChecks.} 和 {.InfChecks.} 用来控制编译器忽略或者追踪 IEEE 标准异常：

    {.NanChecks: on, InfChecks: on.}   # 告诉翻译器，使用 IEEE 异常检测
    var a = 1.0
    var b = 0.0
    echo b / b                         # 抛出 FloatInvalidOpError
    echo a / b                         # 抛出 FloatOverflowError

当前版本，FloatDivByZeroError 和 FloatInexactError 不会抛出错误。FloatOverflowError 代替 FloatDivByZeroError 抛出错误。{.floatChecks.} 也可以用来作为 {.NaNChecks.} 和 {.InfChecks.} 的简写，{.floatChecks.} 默认是关闭的。

{.floatChecks.} 只对 +, -, *, / 计算浮点数有效果。

编译时对浮点数计算的检测，总是使用最大精度，这意味着：

    0.09'f32 + 0.01'f32 == 0.09'f64 + 0.01'f64

会被编译器认为是 true。

Boolean type
-------------

boolean 类型被 Nim 命名为 bool 。定义了 true 和 false 用来做判断操作。while, if, elif, when 语句会需要 bool 类型。

    ord(false) == 0 and ord(true) == 1

运算符 not，and，or，xor，<，<=，>，>=，!=，== 已被定义用于 bool 类型计算。and 和 or 用于连接操作（同 C 语言的 && ||）:

    while p != nil and p.name != "xyz":
        p = p.next

bool 类型占用 1 个字节内存。

Character type
----------------

character 类型被 Nim 命名为 char 。不能够用来表示 UTF8 字符。这样是为了性能，并且可以高效的提供 array[char, int] 或者 set[char] 这样的类型计算。Rune 类型用来操作 Unicode 字符，位于 [unicode module](http://nim-lang.org/docs/unicode.html)。

char 类型占用 1 个字节内存。

Enumeration types
----------------------

enumeration 类型定义了一个新的类型，由一组有序的值组成:

    type
        Direction = enum
            north, east, south, west

可以获取枚举项的实际数值：

    ord(north) == 0
    ord(east)  == 1
    ord(south) == 2
    ord(west)  == 3

显然上面的 north < east < south < west 。比较操作符可以被 enumeration 类型使用。

默认，每个枚举项从 0 开始，递增 1，也可以显式赋值：

    type
        Direction = enum
            north = 2, east = 6, south = 7, west = 9

Nim 支持使用 $ 将枚举格式化成字符串，也支持字符串字面值：

    type
        MyEnum = enum
            A = (0, "my value A"),
            B = "value B",
            C = 2,
            D = (3, "abc")

如上面看到的，可以通过一个 tuple 指定一个字段是有序值，一个字段是字符串值。也可以只指定其中一个。

可以使用 {.pure.} 标识一个 enum，使字段不能被加入到当前作用域，必须使用名称前缀，比如：

    type
        MyEnum {.pure.} = enum
            A, B, C, D

    echo A                    # ERROR: 当不加 {.pure.} 编译规则时，这是可以的        
    echo MyEnum.A             # GOOD

String type
-------------

所有的字符串字面值是 string 类型。Nim 中，一个 string 非常类似一个 sequence 或者 characters。然而，Nim 中的 strings 以 '\0' 作为终止符（同 C 语言）。可以使用 len() 计算长度，长度不会包含 '\0'。使用赋值操作符（比如 =）总是拷贝整个字符串的值，而不是拷贝指针地址。 & 可以用来拼接字符串。

    var x = "abc"

其实有４个字符，a b c \0。

    var x = "a" & "b"         # "ab"
    var y = x & "c"           # "abc"

    len(x)                    # 2

strings 可以比较大小，规则参照字母在字典中的顺序。所有的比较操作符都是有效的。strings 可以像数组一样，通过索引取值。可以用在 case of 中操作:

    var x = "abc"
    echo x[0]                 # "a"
    echo x[1..2]              # "bc"

    var x = "a"
    case x
    of "a" : echo "--a--"
    of "b" : echo "--b--"
    else   : echo "-----" 

按照约定，所有的 strings 是 UTF8 编码的（这跟 C 语言是不同的），但是这不是强制的。当读取一个二进制的文件，仅仅只是一个字节序列。索引操作符 s[i] 表示一个 char（1 个字节），而不是一个 unichar（大于 1 个字节）。

迭代器 runes （位于[unicode module](http://nim-lang.org/docs/unicode.html)） 可以用来迭代所有的 Unicode 字符。（这意味着你可以使用 runes 来扫描 UTF8 编码的字符串）

Cstring type
----------------

cstring 类型表示一个以 '\0' 作为终止符的指针，兼容 C 语言的字符数组（char *）。主要目的是方便与 C 的互操作。s[i] 在这里表示一个 char（1 个字节）。不过，cstring 类型没有边界检查，使用的时候需要小心。

Nim 中的 string 可以方便转换到 cstring。如果 Nim string 传递给 C 的函数时，也会隐式转换到 cstring：

    proc printf(formatstr: cstring) {.importc: "printf", varargs, header: "<stdio.h>".}

    printf("This works %s", "as expected") 

尽管转换是隐式的，但是并不安全: 垃圾收集器不会认为一个 cstring 是一个 root，可能会收回其内存。不过这在 GC 中出现的情况很少。在特殊情况下可以使用 GC_ref() 和 GC_unref()，保持字符串数据一直存在（不被垃圾收集器自动回收）。 

使用 $ 可以从 cstring 返回一个 string，也可以从 string 返回一个 cstring:

    var a: string  = "Hello!"     # 初始化一个字符串字面值    
    var b: cstring = a            # 获取这个字符串的地址
    var c: string  = $b           # 通过一个字符串地址，获取字符串的值

Structured types
------------------

structured 类型能够同时拥有多个值。structured 类型可以无限嵌套。arrays，sequences，tuples，objects，sets 属于 tuples 类型。

Array and sequence types
---------------------------

array 类型是均匀分布的，这表示其中每一个元素都是相同的类型。array 类型总是有一个固定的长度，这个长度在编译期能够识别（除了 open arrays）。可以通过索引取到每个项的值。一个数组表达式可以通过 array 构造器 [] 构造。

sequence 类型与 array 很相似，但是长度是动态的，可以在运行时改变（像 string）。sequences 通过索引 0 到 len(S) - 1 取值。sequence 可以通过构造器 @[] 构造。另一种方式是通过 newSeq() 分配内存空间。

sequence 可以用于传递 open array 类型的参数。

    var x : array[0..5, int] =  [1, 2, 3, 4, 5, 6] 
    var y : seq[int]         = @[1, 2, 3, 4, 5, 6] 

array 最小的索引号是声明时赋予的值。比如下面这个数组最小索引号是 1 而不是 0（这跟其他语言不同）。

    var x : array[1..6, int] =  [1, 2, 3, 4, 5, 6]

sequence 最小索引号总是 0。

array 总是可以获得编译器的边界检查，以提供安全性，不过这种检查可以通过编译器规则或者运行编译器时使用 --boundChecks:off 忽略。
    
    len(x)               # 获取当前数量
    len(y)               # 获取当前数量

    low(x)               # 获取最小索引的值
    low(y)               # 获取最小索引的值

    high(x)              # 获取最大索引的值
    high(y)              # 获取最大索引的值

    add(y, 7)            # 尾部添加一项 
    pop(y)               # 尾部移除一项

Open arrays and varargs
-------------------------

open arrays 主要用来提供函数的可变数量的参数。同 array type 不同，open arrays 只能是一维的。

    len(x)               # 获取当前数量      
    low(x)               # 获取最小索引的值              
    high(x)              # 获取最大索引的值

varargs 属于 open arrays :

    proc p(x : int, y : varargs[string]) =
        echo x
        for s in items(y) :
            echo s 

    p(1, "abc", "def", "xyz")

    # 会被转换为
    p(1, ["abc", "def", "xyz"])

varargs 必须是函数的最后一个参数，否则将无法成功转换。另外，可变参数也可以提供类型转换 :

    proc p(x : int, y : varargs[string, `$`]) =
        echo x
        for s in items(y) :
            echo s 

    p(1, "abc", "def", 100)

    # 会被转换为
    p(1, [$"abc", $"def", $100])  # $ 可以把整数转换为字符串

注意，当使用 varargs 传入 array 的时候，实际类型是 array 内部的类型：

    proc p[T](a : varargs[T]) = discard

    p([123, 2, 1])       # T 类型是 int ，而不是 array

Tuples and object types
-------------------------

tuple，object 类型是多类型存储容器，可以定义多种多样的字段类型。tuple 也可以定义字段的顺序。tuples 应该是多类型值存储，尽可能少的抽象。构造器 () 可以构造一个 tuple。字段顺序必须匹配定义时的顺序。不同的 tuple，如果指定相同类型的字段并且顺序相同，而且字段名相同，就是 equivalent 。

tuples 使用赋值操作符（比如 =）会拷贝每一个元素。objects 的默认操作符会拷贝每一个元素。不能够重写 objects 的赋值操作符，但是未来编译器会改变。

    type 
        Person = tuple[name: string, age: int] 

    var 
        person: Person
    person = (name: "Peter", age: 30)
    # the same, but less readable:
    person = ("Peter", 30)

明确字段实例化可以获得更好的性能，并且与 C 编译器兼容。

也可以像 object 声明一样，tuple 可以使用去掉 []:

    type
        Person = tuple   
            name: string   
            age: natural 

objects 提供许多 tuples 没有的特点，拥有继承和信息封装。objects 需要在运行时访问类型，可以使用 of 来确定类型:

    type
        Person {.inheritable.} = object
            name* : string   # the * means that `name` is accessible from other modules
            age : int        # no * means that the field is hidden
      
      Student = ref object of Person # a student is a person
            id : int                  # with an id field

    var
        student : Student
        person  : Person
    assert(student of Student) # is true

object 中使用 * 标记的字段，可以被外部访问。与 tuple 相反，不同的 object 类型是不 equivalent 。使用 {.final.} 注释的 object 没有祖先对象，也不能隐藏字段。可以使用 {.inheritable.} 注释一个 object 继承自 system.RootObj 。

Object construction
----------------------

objects 能够使用构造器语法 T(fieldA: valueA, fieldB: valueB, ...) 构造，T 是一个 object 类型或者 ref object 类型。

    var student = Student(name: "Anton", age: 5, id: 3)

如果是 ref object 类型，会隐式调用 system.new()。

Object variants
-----------------

特定场景下，变体类型是需要的:

    # This is an example how an abstract syntax tree could be modelled in Nim
    type
      NodeKind = enum  # the different node types
        nkInt,          # a leaf with an integer value
        nkFloat,        # a leaf with a float value
        nkString,       # a leaf with a string value
        nkAdd,          # an addition
        nkSub,          # a subtraction
        nkIf            # an if statement
      Node = ref NodeObj
      NodeObj = object
        case kind: NodeKind  # the ``kind`` field is the discriminator
        of nkInt: intVal: int
        of nkFloat: floatVal: float
        of nkString: strVal: string
        of nkAdd, nkSub:
          leftOp, rightOp: Node
        of nkIf:
          condition, thenPart, elsePart: Node

    # create a new case object:
    var n = Node(kind: nkIf, condition: nil)
    # accessing n.thenPart is valid because the ``nkIf`` branch is active:
    n.thenPart = Node(kind: nkFloat, floatVal: 2.0)

    # the following statement raises an `FieldError` exception, because
    # n.kind's value does not fit and the ``nkString`` branch is not active:
    n.strVal = ""

    # invalid: would change the active object branch:
    n.kind = nkInt

    var x = Node(kind: nkAdd, leftOp: Node(kind: nkInt, intVal: 4),
                              rightOp: Node(kind: nkInt, intVal: 2))
    # valid: does not change the active object branch:
    x.kind = nkSub 

object 声明中的 case 语句，可以制作不同的分支。

在这个例子中，kind 字段被作为鉴别器: 出于安全目的，kind 的地址不能获取，并且赋值受限，新的值不能够改变 object 的分支。

Set type
----------

set 类型表述数学上的集合概念。sets 中的基础类型必须是有序类型。set 类型被实现作为高性能的  bit vectors 。

可以通过构造器 {} 构造一个 set。空的 set 没有任何值。

    type
        CharSet = set[char]
    var
        x: CharSet
    x = {'a'..'z', '0'..'9'}

支持下列操作符:

    * A + B                          // 连接
    * A * B                          // 交集
    * A - B                          // 差集
    * A == B                         // 相等？
    * A <= B                         // A是B的子集？
    * A < B                          // A是B的子集？
    * e in A                         // A 包含元素 e？ 
    * e notin A                      // A 不包含元素e
    * contains(A, e)                 // A 包含元素e？
    * card(A)                        // A 元素个数
    * incl(A, elem)                  // A 添加一个元素
    * excl(A, elem)                  // A 删除一个元素

sets 通常用来定义一个类型，用于一个 procedure 的 flags 。比起只是定义整型常量，这种方式更加简洁（并且类型安全）。

Reference and pointer types
----------------------------

引用，（类似其他编程语言的指针），是表述 many-to-one 关系的一种方式。这意味着不同的引用，可以定位和修改同一个内存位置存储的值。

Nim 中提供追踪引用和非追踪引用（普通指针 pointers）。追踪引用定位的目标，位于垃圾收集器管理的堆（堆内存　new()）。非追踪引用定位的目标，是手动分配内存的（堆内存 alloc()），或者是在内存的其他位置（堆、栈内存，addr()）。因此，非追踪引用是“不安全的”。不过对某些低阶（访问硬件）场景的编程，非追踪引用是不可避免的。

使用 ref 声明追踪引用，使用 ptr 声明非追踪引用。

[] 用来解引用（获取内存地址存储的值）。addr() 获取目标的内存地址。这个地址总是非追踪引用的。因此，addr() 的使用具有“不安全”性。

. （tuple/object 字段访问操作符） 和 [] （array/string/sequence 索引操作符） 对引用类型提供隐式的解引用操作（获取内存地址存储的值）:

    type
        Node = object
          le   : ref Node
          ri   : ref Node
          data : int

    var
        n : ref Node
    new(n)
    n.data = 9
    # n[].data = 9 可以写作 n.data = 9
    # no need to write n[].data; in fact n[].data is highly discouraged!

自动解引用，也可以用于程序调用的第一个参数。但是，目前必须使用 {.experimental.} 加以注释:

    {.experimental.}

    proc depth(x: Node): int = ...

    var
        n: ref Node
    new(n)
    echo n.depth()
    # n[].depth() 可以写作 n.depth()
    # no need to write n[].depth() either

为了简化结构类型检查，自引用 tuple 是不允许的:

    type MyTuple = tuple[a: ref MyTuple]  # ERROR

同样的，T = ref T 也是不允许的。

object 类型的语法被加以扩展，当使用 ref object 或者 ptr object 声明类型时，可以是匿名的。当只需要对象的引用表述时，这是很有用的:

    type
        Node = ref object
          le   : Node
          ri   : Node
          data : int

为一个新的追踪引用对象分配内存，使用 new() 。为一个新的非追踪引用对象分配内存，使用 alloc() dealloc() realloc() 。system module 文档包含更多细节信息。

如果一个引用定位 nothing ，他的值是 nil 。

*`当一个非追踪引用目标，内含追踪引用目标时，比如 traced references、strings、sequences : 为了正确的释放每一块内存，手动释放非追踪引用目标前，必须调用 GCunref() !!!`*

    type Data = tuple[x, y: int, s: string]

    # 在堆上为 Data 分配内存
    # allocate memory for Data on the heap:
    var d = cast[ptr Data](alloc0(sizeof(Data)))
    
    # 在垃圾收集器管理的堆上创建一个新的 string
    # create a new string on the garbage collected heap:
    d.s = "abc"

    # 调用 GCunref() ，告诉 GC : string 不再需要 （减去包含计数）
    # tell the GC that the string is not needed anymore:
    GCunref(d.s)

    # 释放堆内存 Data
    # free the memory:
    dealloc(d) 

*`如果没有调用 GCunref() ，那么 d.s 分配的内存将会无法释放。`*

这个例子也展示了两个重要的低阶编程特质: sizeof() 获取一个 type 或者 value 的内存字节值，cast 操作符包围类型系统，使编译器强制把 alloc0() 的结果（一个 untyped pointer）转换成 ptr Data 。建议只有特别需要的情况下使用: 这种操作破坏了类型安全并且容易滋生 bug。

注意: 这个例子中 alloc0() 把内存初始化为 0 (alloc() 分配一个没有初始化的内存) , d.s 初始化为 nil (string 初始化)。  

    pointer // 内置 pointer 类型，使用 addr() 可以获取一个变量的 pointer （地址）
    ptr[T]  // 内置泛型非追踪引用
    ref[T]  // 内置泛型追踪引用

<span>
    
    # 使用至少 size 字节分配一块内存
    # 这个内存块必须被 realloc(block, 0) 或者 dealloc(block) 释放
    # 内存块不会被初始化
    # 内存块属于分配线程
    # 使用 allocShared() 分配一块共享堆的内存
    proc alloc(size: Natural): pointer {.noconv, gcsafe, tags: [], gcsafe, locks: 0, raises: [Exception].}

    # 使用至少 size 字节分配一块内存
    # 这个内存块必须被 realloc(block, 0) 或者 dealloc(block) 释放
    # 内存块初始化为 0
    # 内存块属于分配线程
    # 使用 allocShared() 分配一块共享堆的内存 
    proc alloc0(size: Natural): pointer {.noconv, gcsafe, tags: [], gcsafe, locks: 0, raises: [Exception].}

    # 增大或者减小一块给定的内存块
    # 如果 p 是 nil ，返回一块新的内存块
    # 如果 newSize == 0 ，p 不是 nil ，realloc() 会调用 dealloc(p)
    # 内存块属于分配线程 
    # 使用 reallocShared() 重新分配一块共享堆的内存 
    proc realloc(p: pointer; newSize: Natural): pointer {.noconv, gcsafe, tags: [], gcsafe, locks: 0, raises: [Exception].}

    # 释放 alloc() alloc0() realloc() 分配的内存
    # 如果忘记释放一块内存，会造成内存泄漏！！！
    # 如果有尝试访问一块释放后的内存（或者只是释放两次内存），可能会发生核心转储，或者损坏其他内存
    # 释放的内存，必须属于分配时的线程
    # 使用 deallocShared() 释放从共享堆分配的内存
    proc dealloc(p: pointer) {.noconv, gcsafe, tags: [], gcsafe, locks: 0, raises: [Exception].}

    # 使用至少 size 字节在共享堆分配一块内存
    # 这个内存块必须被 reallocShared(block, 0) 或者 deallocShared(block) 释放
    # 内存块不会被初始化
    proc allocShared(size: Natural): pointer {.noconv, gcsafe, gcsafe, locks: 0, raises: [Exception], tags: [].}

    # 使用至少 size 字节在共享堆分配一块内存
    # 这个内存块必须被 reallocShared(block, 0) 或者 deallocShared(block) 释放
    # 内存块初始化为 0
    proc allocShared0(size: Natural): pointer {.noconv, gcsafe, gcsafe, locks: 0, raises: [Exception], tags: [].}

    # 增大或者减小一块共享堆给定的内存块
    # 如果 p 是 nil ，返回一块新的内存块
    # 如果 newSize == 0 ，p 不是 nil ，reallocShared() 会调用 deallocShared(p)
    proc reallocShared(p: pointer; newSize: Natural): pointer {.noconv, gcsafe, gcsafe, locks: 0, raises: [Exception], tags: [].}

    # 释放 allocShared() allocShared0() reallocShared() 分配的内存
    # 如果忘记释放一块内存，会造成内存泄漏！！！
    # 如果有尝试访问一块释放后的内存（或者只是释放两次内存），可能会发生核心转储，或者损坏其他内存
    proc deallocShared(p: pointer) {.noconv, gcsafe, gcsafe, locks: 0, raises: [Exception], tags: [].}
    
<span>

    # 内置操作符，获取内存地址
    proc `addr`[T](x: var T): ptr T {.magic: "Addr", noSideEffect.}

Not nil annotation
--------------------

所以可以赋值为 nil 的类型，可以使用 not nil 强制 该类型不能的值为 nil :

    type
        PObject = ref TObj not nil
        TProc = (proc (x, y : int)) not nil

    proc p(x : PObject) =
      echo "not nil"

    # compiler catches this:
    p(nil)

    # and also this:
    var x : PObject
    p(x)

Memory regions
----------------

ref 类型和 ptr 类型，可以使用一个可选的标注 region 。region 必须用在 object 类型。

在 OS kernels 开发时，隔离用户空间和内核空间，可以使用 regions :

    type
        Kernel = object
        Userspace = object

    var a : Kernel ptr Stat
    var b : Userspace ptr Stat

    # the following does not compile as the pointer types are incompatible:
    a = b

像例子中所示，ptr 可以用做二进制操作符，region ptr T 是 ptr[region, T] 的缩写。

为了使泛型编码更方便，对任意 R 的 ptr[R, T] ，衍生写法 ptr T 。


Procedural type
----------------

过程类型的实例之间的相互兼容性，依赖调用约定。默认约定是 nimcall，除非过程是在另一个过程内部。对于内部过程，编译器分析是否访问运行环境，如果是，会使用 closure 约定，否则使用 nimcall。 

* {.nimcall.}

  过程的默认使用约定，同 fastcall

* {.fastcall.}

  不同的 C 编译器实现不同

* {.closure.}

  闭包，没有编译注释时作为过程的默认调用约定。这个注释可以标明这个过程有一个隐式的环境。编译器可以提前知道：需要两个指针，一个用作过程指针，一个用作隐式环境指针。

* {.stdcall.}
  
  微软

* {.cdecl.}

  标明该过程应该使用同 C 编译器相同的调用约定。

* {.safecall.}

  微软

* {.inline.}

  告诉编译器，使用内联嵌入代码而不是调用。这会交由 C 编译器内联。

* {.syscall.}

  同 C 中的 __syscall。

* {.noconv.}

Distinct type
-----------------

distinct 类型，从基础类型产生一个新类型，并且与基础类型不相容。distinct 类型不是其基础类型的子类型，他们没有继承关系。在 distinct 类型和其基础类型，可以进行显示类型转换。

### Modelling currencies

distinct 类型可以使用数值类型，衍生不同的物理单位。例如，下面的货币。

不同的货币不应该使用相同的计算。distinct 类型用于这种情况下非常完美:

    type
        Dollar = distinct int
        Euro = distinct int

    var
        d: Dollar
        e: Euro

    echo d + 12 # ERROR: cannot add a number with no unit and a ``Dollar``

然而，d + 12.Dollar 也是不允许的，因为 + 是被定义为 int 操作的，而不是 Dollar。所以需要定义 Dollar 的 + 操作:

    proc `+` (x : Dollar, y : Dollar) : Dollar =
        result = Dollar(int(x) + int(y))

同样的， * 和 div:

    proc `*` (x : Dollar, y : int): Dollar =
        result = Dollar(int(x) * y)

    proc `*` (x : int, y : Dollar): Dollar =
        result = Dollar(x * int(y))

    proc `div` ...

很快的，这种编写会变得很无聊。这些实现对编译器来讲，并不是那么需要: 编译器不应该只是为了一些优化，却生成这么多代码。编译器应该可以帮助我们，使这种操作可以自动的转换到对应的 int。使用 {.borrow.} 可以实现这种功能，他的原理上生成上面简单的实现: 

    proc `*` (x : Dollar, y : int): Dollar {.borrow.}
    proc `*` (x : int, y : Dollar): Dollar {.borrow.}
    proc `div` (x: Dollar, y: int): Dollar {.borrow.}

{.borrow.} 告诉编译器，对 distinct 类型使用其基础类型（base type）相同的操作，不会有新代码。

对 Euro 货币，似乎也要重复编写一通，不过可以用 template 简化问题（让其参数化）:

    template additive(typ: typedesc): stmt =
        proc `+` *(x, y: typ): typ {.borrow.}
        proc `-` *(x, y: typ): typ {.borrow.}

        # unary operators:
        proc `+` *(x: typ): typ {.borrow.}
        proc `-` *(x: typ): typ {.borrow.}

    template multiplicative(typ, base: typedesc): stmt =
        proc `*` *(x: typ, y: base): typ {.borrow.}
        proc `*` *(x: base, y: typ): typ {.borrow.}
        proc `div` *(x: typ, y: base): typ {.borrow.}
        proc `mod` *(x: typ, y: base): typ {.borrow.}

    template comparable(typ: typedesc): stmt =
        proc `<` * (x, y: typ): bool {.borrow.}
        proc `<=` * (x, y: typ): bool {.borrow.}
        proc `==` * (x, y: typ): bool {.borrow.}

    template defineCurrency(typ, base: expr): stmt =
        type
            typ* = distinct base
        additive(typ)
        multiplicative(typ, base)
        comparable(typ)

    defineCurrency(Dollar, int)
    defineCurrency(Euro, int)

{.borrow.} 也能用于注释 distinct 类型允许特定的内置操作符:

    type
        Foo = object
            a, b: int
            s: string
        Bar {.borrow : `.`.} = distinct Foo

    var bb: ref Bar
    new bb
    bb.a = 90
    bb.s = "abc"

当前版本，只对 . 有效。

### Avoiding SQL injection attacks

Nim 中向一个 SQL 数据库传递 SQL 语句可能会是一个字符串。使用字符串模板并且替换值这种方式，容易受到 SQL 注入攻击:

    import strutils

    proc query(db: DbHandle, statement: string) = ...

    var
        username: string

    db.query("SELECT FROM users WHERE name = '$1'" % username)
    # Horrible security hole, but the compiler does not mind!

distinct 类型提供一种方法，引进一个新的 string 类型 SQL，跟 string 是不相容的。

    type
        SQL = distinct string

    proc query(db: DbHandle, statement: SQL) = ...

    var
        username: string

    db.query("SELECT FROM users WHERE name = '$1'" % username)
    # Error at compile time: `query` expects an SQL string! 

distinct 类型并不会与其基础类型产生抽象概念上的继承关系。允许在 string 和 SQL 之间使用显示类型转换:

    import strutils, sequtils

    proc properQuote(s: string): SQL =
          # quotes a string properly for an SQL statement
          return SQL(s)

    proc `%` (frmt: SQL, values: openarray[string]): SQL =
          # quote each argument:
          let v = values.mapIt(SQL, properQuote(it))
          # we need a temporary type for the type conversion :-(
          type StrSeq = seq[string]
          # call strutils.`%`:
          result = SQL(string(frmt) % StrSeq(v))

    db.query("SELECT FROM users WHERE name = '$1'".SQL % [username])

现在我们编译期的检测，可以防止 SQL 注入攻击。"".SQL 被转换为 SQL("")，不需要新的语法就可以应用格式化良好的字符串字面值。事实上 SQL 类型在 [ db_sqlite module](http://nim-lang.org/docs/db_sqlite.html)就有。

Void type
----------

void 类型表示没有任何类型。参数中的 void 类型被认为 non-existent，void 也可以作为 procedure 的返回值表示不返回值:

    proc nothing(x, y: void): void =
        echo "ha"

    nothing() # writes "ha" to stdout

void 类型对泛型特别有用:

    proc p[T](f : proc (x: T), x : T) =
        when T is void:
            f()
        else:
            f(x)

    proc f1(x : int) = discard
    proc f2() = discard

    p[int](f1, 12)
    p[void](f2)

然而，void 类型不能在泛型代码中推导:

    p(f1)
    # Error: type mismatch: got (proc ())
    # but expected one of:
    # p(f : proc (T), x : T)

void 类型用于参数，并且表述返回类型，其他 symbols 不能有 void 类型。