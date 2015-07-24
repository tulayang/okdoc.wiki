* [static[T]](#user-content-static-t-)
* [typedesc](#user-content-typedesc)

static[T]
----------

注意: static[T] 仍在开发中。

typedesc
---------

typedesc 是一个特殊的类型，允许把类型作为一个编译期的值。（在编译期，所有值都必须有一个类型，当想要一个类型作为参量时，可以使用 typedesc 表示）。

当用于通用 proc 程序时，typedesc 表现为一个 type class 。proc 对每一个参数创建实例，并使用参数名来实例化具体的类型:

    proc new(T : typedesc): ref T =
        echo "allocating ", T.name
        new(result)

    var n = Node.new
    var tree = new(BinaryTree[int])

当出现多个 typedesc 参数时，他们表现为 distinct type class （代表不同的类型）。可以使用名称绑定，用于泛型编程:

    proc p[T : typedesc, U : typedesc](A, B : T; C, D : U)  

一旦绑定，typedesc 参数能够正确的匹配:

    template declareVariableWithType(T : typedesc, value : T) =
        var x : T = value

    declareVariableWithType(int, 42)

另外，当用于 macros 和 .compileTime. procs 时，编译器不需要多次实例化代码，因为能够使用统一的内部符号操作类型。在这样的场景下，typedesc 表现为 any other type 。这可以创建变量，在容器中存储 typedesc 值，等等。例如，这是一个为 C 的 unsafe printf 函数创建 type-safe wrapper:

    macro safePrintF(formatString: string{lit}, args: varargs[expr]): expr =
        var i = 0
        for c in formatChars(formatString):
            var expectedType = case c
                of 'c': char
                of 'd', 'i', 'x', 'X': int
                of 'f', 'e', 'E', 'g', 'G': float
                of 's': string
                of 'p': pointer
                else: EOutOfRange
            
          var actualType = args[i].getType
          inc i
          
          if expectedType == EOutOfRange:
              error c & " is not a valid format character"
          elif expectedType != actualType:
             error "type mismatch for argument ", i, ". expected type: ",
                   expectedType.name, ", actual type: ", actualType.name
    
    # keep the original callsite, but use cprintf instead
    result = callsite()
    result[0] = newIdentNode(!"cprintf")

通过使用类型集合限制来匹配 typedesc 参数，可以影响重载约定:

    template maxval(T : typedesc[int])   : int   = high(int)
    template maxval(T : typedesc[float]) : float = Inf

    var i = int.maxval
    var f = float.maxval
    var s = string.maxval  # error, maxval is not implemented for string

