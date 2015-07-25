* [Parameter constraints](#user-content-parameter-constraints)
* [Pattern operators](#user-content-pattern-operators)
* [Parameters](#user-content-parameters)
* [Example: Partial evaluation](#user-content-example-partial-evaluation)
* [Example: Hoisting](#user-content-example-hoisting)

term rewriting macros 是宏或者模板，表示一个编译器语法检查之后的名字或者模式: 增强用户自定义优化的编译管道:
    
    template optMul{`*`(a, 2)}(a : int) : int = a + a

    let x = 3
    echo x * 2

编译器现在把 x * 2 重写为 x + x 。{} 中的代码表示一个模式匹配。在模式中，操作符 *，**，|，~ 有一个特殊的意义。The operators *, **, |, ~ have a special meaning in patterns if they are written in infix notation, so to match verbatim against * the ordinary function call syntax needs to be used.

不过正确优化是困难的，甚至这个小例子都是错误的:

    template optMul{`*`(a, 2)}(a : int): int = a + a

    proc f() : int =
        echo "side effect!"
        result = 55

    echo f() * 2

如果 a 表示一个有副作用的表达式，就不能复制！好在 Nim 支持副作用分析:

    template optMul{`*`(a, 2)}(a : int{noSideEffect}) : int = a + a

    proc f() : int =
        echo "side effect!"
        result = 55

    echo f() * 2  # not optimized ;-)

那么 2 * a 会怎么样？我们应该告诉编译器，* 是 commutative 。实际上我们不能那么做，下面的代码只会交换参数:

    template mulIsCommutative{`*`(a, b)}(a, b : int) : int = b * a

优化真正需要的是规范化:

    template canonMul{`*`(a, b)}(a : int{lit}, b : int) : int = b * a

int{lit} 参数匹配一个 int 类型，但是必须是字面值。

## Parameter constraints

参数约束表达式可以使用 | (or)，& (and)，~ (not) 和下列的谓词:

    Predicate       Meaning

    atom            The matching node has no children.
    lit             The matching node is a literal like "abc", 12.
    sym             The matching node must be a symbol (a bound identifier).
    ident           The matching node must be an identifier (an unbound identifier).
    call            The matching AST must be a call/apply expression.
    lvalue          The matching AST must be an lvalue(左值).
    sideeffect      The matching AST must have a side effect.
    nosideeffect    The matching AST must have no side effect.
    param           A symbol which is a parameter.
    genericparam    A symbol which is a generic parameter.
    module          A symbol which is a module.
    type            A symbol which is a type.
    var             A symbol which is a variable.
    let             A symbol which is a let variable.
    const           A symbol which is a constant.
    result          The special result variable.
    proc            A symbol which is a proc.
    method          A symbol which is a method.
    iterator        A symbol which is an iterator(迭代器).
    converter       A symbol which is a converter.
    macro           A symbol which is a macro.
    template        A symbol which is a template.
    field           A symbol which is a field in a tuple(元组) or an object.
    enumfield       A symbol which is a field in an enumeration(列举).
    forvar          A for loop variable.
    label           A label (used in block statements).
    nk*             The matching AST must have the specified kind. (Example: nkIfStmt denotes an if statement.)
    alias           States that the marked parameter needs to alias with some other parameter.
    noalias         States that every other parameter must not alias with the marked parameter.


alias 和 noalias 谓词不止匹配 AST ，也匹配绑定参数，需要出现在普通 AST 谓词后面:

    template ex{a = b + c}(a : int{noalias}, b, c : int) =
    # this transformation is only valid if 'b' and 'c' do not alias 'a':
    a = b
    inc a, c

## Pattern operators

在模式中，*, **, |, ~ 作为中缀时有特殊的作用。

* The | operator

  创建一个序列选项:

      template t{0|1}() : expr = 3
      let a = 1
      # outputs 3:
      echo a

  匹配，在编译器运行完一些优化后，像常量合并，才会运行。所以，下面的不能工作:

      template t{0|1}(): expr = 3
      # outputs 1:
      echo 1

  这是因为，编译器已经为 echo 语句把 1 转换为 "1" 。无论何时，一个 term rewriting macro 不应该以任何方式改变语法。实际上，可以通过 --patterns:off 命令行选项或者 {.patterns.} 关闭这个功能。

* The {} operator

  模式表达式能够通过 expr{param} 绑定一个模式参数:

      template t{(0|1|2){x}}(x : expr) : expr = x + 1
      let a = 1
      # outputs 2:
      echo a

* The ~ operator

  在模式中表示 not:

      template t{x = (~x){y} and (~x){z}}(x, y, z : bool) : stmt =
          x = y
          if x : x = z

      var
          a = false
          b = true
          c = false
      a = b and c
      echo a

* The * operator

  用于转换嵌套的二进制表达式，比如 a & b & c 转为 &(a, b, c):

      var
          calls = 0

      proc `&&`(s: varargs[string]): string =
          result = s[0]
          for i in 1..len(s)-1: result.add s[i]
          inc calls

      template optConc{ `&&` * a }(a: string): expr = &&a

      let space = " "
      echo "my" && (space & "awe" && "some " ) && "concat"

      # check that it's been optimized properly:
      doAssert calls == 1      

  转换为

      `&&`("my", space & "awe", "some ", "concat")

* The ** operator

  The ** is much like the * operator, except that it gathers not only all the arguments, but also the matched operators in reverse polish notation:

       import macros

       type
           Matrix = object
               dummy: int

       proc `*`(a, b: Matrix): Matrix = discard
       proc `+`(a, b: Matrix): Matrix = discard
       proc `-`(a, b: Matrix): Matrix = discard
       proc `$`(a: Matrix): string = result = $a.dummy
       proc mat21(): Matrix =
           result.dummy = 21

       macro optM{ (`+`|`-`|`*`) ** a }(a: Matrix): expr =
           echo treeRepr(a)
           result = newCall(bindSym"mat21")

       var x, y, z: Matrix

       echo x + y * z - x

   This passes the expression x + y * z - x to the optM macro as an nnkArgList node containing:

       Arglist
          Sym "x"
          Sym "y"
          Sym "z"
          Sym "*"
          Sym "+"
          Sym "x"
          Sym "-"

  (Which is the reverse polish notation of x + y * z - x.)

## Parameters

模式中的参数，在匹配过程中会进行类型检查。如果一个参数是 varargs ，可以匹配多个 AST 参数。

    template optWrite{
        write(f, x)
        ((write|writeln){w})(f, y)
    }(x, y : varargs[expr], f : File, w : expr) =
        w(f, x, y)

## Example: Partial evaluation

proc p(x, y : int; cond : bool) : int =
    result = if cond: x + y else: x - y

template optP1{p(x, y, true)} (x, y : expr) : expr = x + y
template optP2{p(x, y, false)}(x, y : expr) : expr = x - y

## Example: Hoisting

import pegs

template optPeg{peg(pattern)}(pattern : string{lit}) : Peg =
    var gl {.global, gensym.} = peg(pattern)
    gl

for i in 0 .. 3 :
    echo match("(a b c)", peg"'(' @ ')'")
    echo match("W_HI_Le", peg"\y 'while'")

The optPeg template optimizes the case of a peg constructor with a string literal, so that the pattern will only be parsed once at program startup and stored in a global gl which is then re-used. This optimization is called hoisting because it is comparable to classical loop hoisting.