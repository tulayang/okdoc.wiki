* [Iterators and the for statement](#user-content-uterators-and-the-for-statement)
* [Implict items/pairs invocations](#user-content-implict-items-pairs-invocations)
* [First class iterators](#user-content-first-class-iterators)

procedures 总是使用静态调度，Multi-methods 使用动态调度：

    type
        Expression = ref object of RootObj ## abstract base class for an expression
        Literal = ref object of Expression
            x: int
        PlusExpr = ref object of Expression
            a, b: Expression

    method eval(e: Expression): int =
        # override this base method
        quit "to override!"

    method eval(e: Literal): int = 
        return e.x

    method eval(e: PlusExpr): int =
        # watch out: relies on dynamic binding 
        # 动态绑定，可以使用静态过程
        result = eval(e.a) + eval(e.b)

    proc newLit(x: int): Literal =
        new(result)
        result.x = x

    proc newPlus(a, b: Expression): PlusExpr =
        new(result)
        result.a = a
        result.b = b

    echo eval(newPlus(newPlus(newLit(1), newLit(2)), newLit(4)))

在这个例子中，构造器 newLit 和 newPlus 都是 proc，他们使用静态绑定。但是 eval 是 method，他使用动态绑定。

在 multi-method 所有的参数中必须有一个是 object 类型，以用于调度：

    type
        Thing = ref object of RootObj
        Unit = ref object of Thing
            x: int

    method collide(a, b: Thing) {.inline.} =
        quit "to override!"

    method collide(a: Thing, b: Unit) {.inline.} =
        echo "1"

    method collide(a: Unit, b: Thing) {.inline.} =
        echo "2"

    var a, b: Unit
    new a
    new b
    collide(a, b) # output: 2

multi-method 调用不会引起歧义: collide 2 会成为首先，因为按照参数顺序，collide 2 的第一个是 Unit 类型，会获得优先匹配。

性能提示: Nim 不需要产生虚方法表，而是生成调度树。这使 method 调用避免了昂贵的间接分支，并且可以使代码内联。不过，一些 Nim 的其他优化机制，比如编译期评估或者坏代码消除无法对 method 应用。

## Iterators and the for statement

for 语句是对迭代器内部元素的一个容器抽象。for 信任迭代器。跟 while 语句一样，for 语句会提供一个隐式的块语句，所以可以通过 break 退出。

for 循环声明迭代器的变量 - 这些变量的作用域在 for 语句体内。一个 yield 语句用于将迭代器的数据绑定到 for 的循环变量并且控制 for 循环体的运行。例子：

    # 这个迭代器已经在 system 模块中定义
    iterator items*(a: string): char {.inline.} =
        var i = 0
        while i < len(a):
            yield a[i]
            inc(i)

    # ch 是一个迭代变量
    for ch in items("hello world"): 
        echo(ch)

编译器在内部生成代码，就好象程序员自己写出来的一样（生成 C 代码）。

    var i = 0
    while i < len(a):
        var ch = a[i]
        echo(ch)
        inc(i)

如果迭代器 yield 一个 tuple，可以生成许多迭代变量。

## Implict items/pairs invocations

如果 for 循环中的表达式 e 不是一个迭代器，并且有一个有效变量，for 循环表达式会在内部被改写成 items(e)，这时会采用一个隐式的迭代器：

    for x in [1,2,3]: 
        echo x

    # 会被转换为
    for x in items([1,2,3]): 
        echo x

如果 for 循环的表达式有两个有效变量，一个 pairs 迭代器会被隐式嵌入。

    for x in [(0, 1),(1, 2),(2, 3)]: 
        echo x

    # 会被转换为
    for x in pairs([(0, 1),(1, 2),(2, 3)]): 
        echo x

## First class iterators

在 Nim 中有两个类型的迭代器：inline 和 closure 迭代器。inline 迭代器总是通过编译器内嵌到生成的代码中，这使得该迭代器抽象在实际运行中是零开销，会有很高的运行速度，但是同时会增大生成文件的体积。

inline 迭代器是二等公民: 他们只能作为参数，传递给其他可以编写内联代码的基础设施，比如 templates，macros，和其他的内联迭代器。

相比之下，closure 迭代器能够更自由的传递：

    iterator count0(): int {.closure.} =
        yield 0

    iterator count2(): int {.closure.} =
        var x = 1
        yield x
        inc x
        yield x

    proc invoke(iter: iterator(): int {.closure.}) =
        for x in iter(): 
            echo x

    invoke(count0)
    invoke(count2)

closure 迭代器相比 inline 迭代器有一些其他的限制：

1. yield 不能出现在 try 语句中 
2. 目前，不能够在编译期评估
3. return 是允许的（但很少用）
4. 两个都不能够递归

一个迭代器既不标识 {.closure.} 也不标识 {.inline.} 的话，那么默认是 inline 迭代器，不过未来版本也许会改变。

下面这个例子展示了如何使用迭代器实现一个协同任务系统：

    # simple tasking:
    type
        Task = iterator (ticker: int)

    iterator a1(ticker: int) {.closure.} =
          echo "a1: A"
          yield
          echo "a1: B"
          yield
          echo "a1: C"
          yield
          echo "a1: D"

    iterator a2(ticker: int) {.closure.} =
          echo "a2: A"
          yield
          echo "a2: B"
          yield
          echo "a2: C"

    proc runTasks(t: varargs[Task]) =
        var ticker = 0
        while true:
            let x = t[ticker mod t.len]
            if finished(x): break
            x(ticker)
            inc ticker

    runTasks(a1, a2)

内置的 system.finished() 可以用于检测迭代器是否已经完成操作。企图调用已经完成的迭代器，并不会触发异常。

注意 system.finished() 的使用，当迭代器完成操作时只返回 true：

    iterator mycount(a, b: int): int {.closure.} =
        var x = a
        while x <= b:
            yield x
            inc x

    var c = mycount # instantiate the iterator
    while not finished(c):
        echo c(1, 3)

    # Produces
    1
    2
    3
    0

下列代码可以替换上面的：

    var c = mycount # instantiate the iterator
    while true:
        let value = c(1, 3)
        if finished(c): break # and discard 'value'!
        echo value

实际上迭代器返回一个 (value, done) 的键值对会很有帮助，但是 finished 只能够获取隐含的 done。

closure iterators 可以作为返回值，来构造一个工厂模式:

    proc mycount(a, b: int): iterator (): int =
        result = iterator (): int =
            var x = a
            while x <= b:
                yield x
                inc x

    let foo = mycount(1, 4)

    for f in foo():
        echo f

