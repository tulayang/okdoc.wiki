A* [Move optimization](#user-content-move-optimization)

参数约束，也可以用于普通程序的参数，以限制普通重载解析:

    proc optLit(a : string{lit|`const`}) =
        echo "string literal"
    proc optLit(a : string) =
        echo "no string literal"

    const
        constant = "abc"

    var
        variable = "xyz"

    optLit("literal")
    optLit(constant)
    optLit(variable)

然而，alias 和 noalias 在这里无效。

## Move optimization

The call constraint is particularly useful to implement a move optimization for types that have copying semantics：

    proc `[]=`*(t : var Table, key : string, val : string) =
        ## puts a (key, value)-pair into `t`. The semantics of string require
        ## a copy here:
        let idx = findInsertionPosition(key)
        t[idx] = key
        t[idx] = val

    proc `[]=`*(t : var Table, key : string{call}, val : string{call}) =
        ## puts a (key, value)-pair into `t`. Optimized version that knows that
        ## the strings are unique and thus don't need to be copied:
        let idx = findInsertionPosition(key)
        shallowCopy t[idx], key
        shallowCopy t[idx], val

    var t: Table
    # overloading resolution ensures that the optimized []= is called here:
    t[f()] = g()