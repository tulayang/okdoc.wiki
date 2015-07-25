* [Expression Macros](#user-content-expression-macros)
* [BindSym](#user-content-bindSym)
* [Statement Macros](#user-content-statement-macros)
* [Macros as pragmas](#user-content-macros-as-pragmas)

宏是特殊的底层模板。宏能用于实现领域特定语言。跟模板一样，宏有两种：ordinary 和 immediate。

宏启用高级编译期代码替换时，不能改变 Nim 的语法。然而，真的，Nim 语法已经够灵活了。

编写宏，需要知道 Nim 如何把具体的语法转换成抽象语法树。

有两种方式调用 宏：

1. 像 procedure 一样调用（表达式宏）
2. 使用 macrostmt 语法调用宏（语句宏）

## Expression Macros

下面的例子展示了一个强力的 debug 命令：

    # to work with Nim syntax trees, we need an API that is defined in the
    # ``macros`` module:
    import macros

    macro debug(n : varargs[expr]) : stmt =
          # `n` is a Nim AST that contains the whole macro invocation
          # this macro returns a list of statements:
          result = newNimNode(nnkStmtList, n)
          # iterate over any argument that is passed to this macro:
          for i in 0..n.len-1:
                # add a call to the statement list that writes the expression;
                # `toStrLit` converts an AST to its string representation:
                add(result, newCall("write", newIdentNode("stdout"), toStrLit(n[i])))
                # add a call to the statement list that writes ": "
                add(result, newCall("write", newIdentNode("stdout"), newStrLitNode(": ")))
                # add a call to the statement list that writes the expressions value:
                add(result, newCall("writeln", newIdentNode("stdout"), n[i]))

    var
        a : array [0..10, int]
        x = "some string"
    a[0] = 42
    a[1] = 45

    debug(a[0], a[1], x)

这个宏会展开为（预编译替换后）：

    write(stdout, "a[0]")
    write(stdout, ": ")
    writeln(stdout, a[0])

    write(stdout, "a[1]")
    write(stdout, ": ")
    writeln(stdout, a[1])

    write(stdout, "x")
    write(stdout, ": ")
    writeln(stdout, x)

参数被传递给 varargs 参数，所以 n 可以被迭代。

## BindSym

上面的 debug 宏需要 write，writeln，stdout 已经在 system 模块中声明了。有一种方法，可以使用绑定的标识符代替未绑定的标识符。内置的 bindSym 可以：

    import macros

    macro debug(n : varargs[expr]) : stmt =
        result = newNimNode(nnkStmtList, n)
        for i in 0..n.len-1:
            # we can bind symbols in scope via 'bindSym':
            add(result, newCall(bindSym"write",   bindSym"stdout", toStrLit(n[i])))
            add(result, newCall(bindSym"write",   bindSym"stdout", newStrLitNode(": ")))
            add(result, newCall(bindSym"writeln", bindSym"stdout", n[i]))

    var
        a : array [0..10, int]
        x = "some string"
    a[0] = 42
    a[1] = 45

    debug(a[0], a[1], x)

这段宏展开为：

    write(stdout, "a[0]")
    write(stdout, ": ")
    writeln(stdout, a[0])

    write(stdout, "a[1]")
    write(stdout, ": ")
    writeln(stdout, a[1])

    write(stdout, "x")
    write(stdout, ": ")
    writeln(stdout, x)

write, writeln 和 stdout 已经被绑定，并且不需要再次查找。如同例子所示，bindSym 不能作为隐式重载操作符工作。

## Statement Macros

语句宏跟表达式宏采用相同的定义。然而，语句宏是由表达式使用冒号调用的。

例子：

    import macros

    macro case_token(n : stmt) : stmt =
        # creates a lexical analyzer from regular expressions
        # ... (implementation is an exercise for the reader :-)
        discard

    case_token: # this colon tells the parser it is a macro statement
    of r"[A-Za-z_]+[A-Za-z_0-9]*":
        return tkIdentifier
    of r"0-9+":
        return tkInteger
    of r"[\+\-\*\?]+":
        return tkOperator
    else:
        return tkUnknown    

为了可读性，最好尽可能少的使用这种强大的构造语法。So the "check list" is：

1. 如果可能的话使用 ordinary proc/iterator
2. 否则：如果可能的话使用泛型 proc/iterator
3. 否则：如果可能的话使用模板 template
4. 否则：使用宏

## Macros as pragmas

使用编译注释，整个程序段（procs，iterators，等等）也可以传递给模板或者宏：

    template m(s : stmt) = discard

    proc p() {.m.} = discard

这是一个简单的语法转换：

    template m(s : stmt) = discard

    m:
        proc p() = discard