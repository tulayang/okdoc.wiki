例子：

    type # example demonstrating mutually recursive types
        Node = ref NodeObj   # a traced pointer to a NodeObj
        NodeObj = object
            le, ri: Node     # left and right subtrees
            sym: ref Sym     # leaves contain a reference to a Sym
        Sym = object         # a symbol
            name: string     # the symbol's name
            line: int        # the line the symbol was declared in
            code: Node       # the symbol's abstract syntax tree

一个 type section 使用 type 关键字开始，包含多个类型定义。一个类型定义绑定一个类型名。类型定义能够递归（自引用），甚至多次递归。

nominal types 比如 object，enum 只能被 type 定义。 　
