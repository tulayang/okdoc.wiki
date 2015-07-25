* [operator =](#user-content-operator-=)
* [destructors](#user-content-destructors)
* [deepCopy](#user-content-deepcopy)

绑定类型，有三种方式:

1. 赋值
2. 析构
3. 线程通信的深拷贝

这些操作可以重写。这意味着自动解除结构化类型。比如类型 T 有重载赋值操作符 = ，这个操作符同时也用于 sql[T] 类型的赋值操作。因为这些操作必须绑定到一个类型: 这意味着重写对 ref T 的 deepCopy，实际会绑定到 T 而不是 ref T。这也意味着不能同时重写 ptr T 和 ref T 的 deepCopy。

## operator =

对于类型 T ，有一个重载赋值操作符: var v = T() 重写为 var v : T; v = T(); 。

The assignment operator needs to be attached to an object or distinct type T. Its signature has to be (var T, T). Example:

    type
        Concrete = object
            a, b: string

    proc `=`(d: var Concrete; src: Concrete) =
        shallowCopy(d.a, src.a)
        shallowCopy(d.b, src.b)
        echo "Concrete '=' called"

    var x, y: array[0..2, Concrete]
    var cA, cB: Concrete

    var cATup, cBTup: tuple[x: int, ha: Concrete]

    x = y
    cA = cB
    cATup = cBTup

## destructors

destructor （析构）必须有一个单一的参数，这个参数要有一个具体的类型（泛型名也是允许的）。析构的名字必须是 =destroy 。

=destroy(v) : 对于每一个局部栈变量 v，如果其离开作用域范围，=destroy(v) 会被自动调用。

如果一个结构化的类型，拥有需要析构的字段，但是用户没有提供一个显式的析构实现，这个结构化类型会自动生成一个析构。对任何 base class 的析构调用，都会插入用户自定义的和生成的析构。

一个附加到类型上的析构，负责自动销毁实例。这个类型的表达式，只能 used in destructible contexts and as parameters:

    type
        MyObj = object
            x, y : int
            p    : pointer

    proc `=destroy`(o : var MyObj) =
        if o.p != nil : dealloc o.p

    proc open: MyObj =
        result = MyObj(x : 1, y : 2, p : alloc(3))

    proc work(o : MyObj) =
        echo o.x
        # No destructor invoked here for 'o' as 'o' is a parameter.

    proc main() =
          # 在这个函数栈的作用域尾部，析构会被（编译器插入）自动调用
          # destructor automatically invoked at the end of the scope:
          var x = open()
          # valid: pass 'x' to some other proc:
          work(x)
          
          # 错误: 使用析构机制的类型，必须有一个 destructible context
          # Error: usage of a type with a destructor in a non destructible context
          echo open()

一个 destructible context 是目前只有以下:

1. var x = expr 中的 expr
2. let x = expr 中的 expr
3. return expr 中的 expr
4. result = expr 中的 expr

这些规则保证构造器绑定到一个变量，可以容易的自动销毁。以后版本会改进析构的支持度。

要意识到 objects 使用 new() 分配内存时，并不会调用析构。这在未来版本可能会改变，但是现在 new() 必须使用 finalizer 参数。

注意: 析构仍然是实验性质的，并且规则也有可能会改变。

## deepCopy

每当使用内存安全的 spawn'ed proc 传递数据时，内置的 =deepCopy 就会被调用。程序员可以重写，用于特殊的 ref T，ptr T 。

    proc `=deepCopy`(x : T) : T

这个机制，被许多支持共享内存的数据结构使用，比如实现了线程安全自动内存管理的 channels 。

内置的 =deepCopy 甚至可以拷贝 closures 和他们的 environments。