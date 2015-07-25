* [Is operator](#user-content-is-operator)
* [Type operator](#user-content-type-operator)
* [Type Classes](#user-content-type-classes)
* [Concepts](#user-content-concepts)
* [Symbol lookup in generics](#user-content-symbol-lookup-in-generics)
* [Bind statement](#user-content-bind-statement)

泛型，是 Nim 用类型参数（type parameters）参数化 procs，iterators，types 的一种手法。根据上下文，这种手法可以用来引入类型参数，或者实例化一个泛型的 proc，iterator，type。

下面的例子展示了一个泛型二进制树:

    type
        BinaryTreeObj[T] = object    # BinaryTreeObj is a generic type with
                               # with generic param ``T``
            le, ri: BinaryTree[T]      # left and right subtrees; may be nil
            data: T                    # the data stored in a node
        BinaryTree[T] = ref BinaryTreeObj[T] # a shorthand for notational convenience

    proc newNode[T](data: T): BinaryTree[T] = # constructor for a node
        new(result)
        result.data = data

    proc add[T](root: var BinaryTree[T], n: BinaryTree[T]) =
        if root == nil:
            root = n
        else:
            var it = root
            while it != nil:
                var c = cmp(it.data, n.data) # compare the data items; uses
                                             # the generic ``cmp`` proc that works for
                                             # any type that has a ``==`` and ``<``
                                             # operator
            if c < 0:
                if it.le == nil:
                    it.le = n
                    return
                it = it.le
            else:
                if it.ri == nil:
                    it.ri = n
                    return
                it = it.ri

    iterator inorder[T](root: BinaryTree[T]): T =
          # inorder traversal of a binary tree
          # recursive iterators are not yet implemented, so this does not work in
          # the current compiler!
          if root.le != nil: yield inorder(root.le)
          yield root.data
          if root.ri != nil: yield inorder(root.ri)

    var
        root: BinaryTree[string]  # instantiate a BinaryTree with the type string
    add(root, newNode("hallo")) # instantiates generic procs ``newNode`` and
    add(root, newNode("world")) # ``add``
    for str in inorder(root):
        writeln(stdout, str)

## Is operator

is 操作符在编译期检查类型是否相同。在泛型编码中非常有用。

    type
        Table[Key, Value] = object
            keys: seq[Key]
            values: seq[Value]
            when not (Key is string): # nil value for strings used for optimization
                deletedKeys: seq[bool]

## Type operator

type 操作符用来获取一个表达式的类型（同 C 语言的 typeof）：

    var x = 0
    var y: type(x) # y has type int

type 也可以用来确定一个 proc/iterator/converter 调用 c(X) 的结果类型:

    import strutils

    # strutils contains both a ``split`` proc and iterator, but since an
    # an iterator is the preferred interpretation, `y` has the type ``string``:
    var y : type("a b c".split)  

## Type Classes

一个 type class （类型分类）是一个特殊的 pseudo-type（伪类），可以用来匹配重载或者 is 操作符。Nim 支持下面的内置 type class：

    type class      matches

    object          any object type
    tuple           any tuple type
    enum            any enumeration
    proc            any proc type
    ref             any ref type
    ptr             any ptr type
    var             any var type
    distinct        any distinct type
    array           any array type
    set             any set type
    seq             any seq type
    auto            any type

*`type classes 可以使用标准的 boolean 操作符联合，生成复合的 type class`*：

    # create a type class that will match all tuple and object types
    type R = tuple or object

    proc p(r : R) =
        for key, value in fieldPairs(r):
            echo key, " = ", value

*`在这种方式下，procedure 利用 type classes ，这是一种隐式泛型。`*

Nim 也允许 type classes 和 regular types（常规类型），指定泛型参数的类型约束：

    proc onlyIntOrString[T : int|string](x : T, y : T) = discard

    onlyIntOrString(450, 616) # valid
    onlyIntOrString(5.0, 0.0) # type mismatch
    onlyIntOrString("xy", 50) # invalid as 'T' cannot be both at the same time

默认情况下，重载会明确的绑定每一个命名 type class。例子:

    proc `==`*(x, y : tuple): bool =
        ## requires `x` and `y` to be of the same tuple type
        ## generic ``==`` operator for tuples that is lifted from the components
        ## of `x` and `y`.
        result = true
        for a, b in fields(x, y):
            if a != b: 
                result = false

distinct 类型修饰符可以用于 type class，匹配不同的类型绑定。 

如果一个 proc 的参数没有指定类型，Nim 会使用 distinct auto type class （也被称为 any）：

    # allow any combination of param types
    # a b 参数允许任何类型的组合
    proc concat(a, b) : string = $a & $b 

procs 在隐式泛型的 written 时，通常需要涉及到所匹配的泛型的类型参数。这时可以通过 . 访问：

    type Matrix[T, Rows, Columns] = object
        ...

    proc `[]`(m: Matrix, row, col: int): Matrix.T =
        m.data[col * high(Matrix.Columns) + row]

当一个泛型使用一个 type class 实例化，而不是一个具体的类型,这导致了另一个特殊的 type class：

    seq[ref object]  # Any sequence storing references to any object type

    type T1 = auto
    proc foo(s : seq[T1], e : T1)
        # seq[T1] is the same as just `seq`, but T1 will be allowed to bind
        # to a single type, while the signature is being matched

    Matrix[Ordinal] # Any Matrix instantiation using integer values

## Concepts

注意: Concepts 仍在开发中

## Symbol lookup in generics

泛型中的符号绑定规则是很微妙的：有 "open" 和 "closed" 符号。一个 "closed" 符号不能被实例对象重绑定，一个 "open" 符号可以。每一个默认的重载符号是 "open" ，并且每一个其他的符号是 "closed"。

"open" 符号使用两种不同的上下文查找：定义时的上下文和实例化时的上下文：

    type
        Index = distinct int

    proc `==` (a, b　: Index) : bool {.borrow.}

    var a = (0, 0.Index)
    var b = (0, 0.Index)

    echo a == b # works!

In the example the generic == for tuples (as defined in the system module) uses the == operators of the tuple's components. However, the == for the Index type is defined after the == for tuples; yet the example compiles as the instantiation takes the currently defined symbols into account too.

A symbol can be forced to be open by a mixin declaration:

    proc create*[T](): ref T =
        # there is no overloaded 'init' here, so we need to state that it's an
        # open symbol explicitly:
        mixin init
        new result
        init result

## Bind statement

bind 语句与 mixin 语句是对应的。可以用来明确的声明: 标识符会在早期绑定（标识符应该在 template/generic 定义的作用域查找）。

    # Module A
    var
        lastId = 0

    template genId*: expr =
      bind lastId
      inc(lastId)
      lastId

    # Module B
    import A

    echo genId()

但 bind 很少用，因为定义作用域的符号绑定是默认的。（But a bind is rarely useful because symbol binding from the definition scope is the default.） 

