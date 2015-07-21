Types
=======

* [Array and sequence](#user-content-array-and-sequence)
* [Open arrays and varargs](#user-content-open-arrays-and-varargs)
* [Procedural type](#user-content-procedural-type)

Array and sequence
--------------------

array type : 每一项都是相同类型，并且是固定长度（从声明时就不可变了）。可以通过索引取到每个项的值。通过 [] 构造。

seq type : 每一项都是相同类型，但是是可变长度（长度可以不停变化）（这意味着 seq type 是堆分配内存，并由 Nim 的垃圾收集器自动回收内存）。通过 @[] 构造。

    var x : array[0..5, int] =  [1, 2, 3, 4, 5, 6] 
    var y : seq[int]         = @[1, 2, 3, 4, 5, 6] 

array type 最小的索引号是声明时赋予的值。比如下面这个数组最小索引号是 1 而不是 0（这跟其他语言不同）。

    var x : array[1..6, int] =  [1, 2, 3, 4, 5, 6]

seq type 最小索引号总是 0。

array type 总是可以获得编译器的边界检查，以提供安全性，不过这种检查可以通过编译器规则或者运行编译器时使用 --boundChecks:off 忽略。
    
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

