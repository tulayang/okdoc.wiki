* [Overloading based on 'var T'](#user-content-overloading-based-on-var-t-)
* [Automatic dereferencing](#user-content-automatic-dereferencing)
* [Lazy type resolution for expr](#user-content-lazy-type-resolution-for-expr)
* [Varargs matching](#user-content-vararg-matching)

当调用 p(args) 时，如果 p 只有一个符合该调用规则则不会出什么问题，但是如果有多个 p 都能匹配，编译器会发出错误提示。 

每一个参数都需要匹配。可能会存在相同函数名，但是有多个不同的参数类型。假设 f 是实际传入的参数类型，a 是声明的参数类型，那么：

1. 准确匹配：ａ f 是相同的类型
2. 字面匹配：a 是一个值 v 的整数字面值，ｆ 是有符号或者无符号整数，并且 v 的大小在 f 范围内。或者 a 是一个值 v 的浮点数字面值，f 是副点数类型，并且 v 的大小在 f 范围内。
3. 泛型匹配：f 是一个泛型类型并且 a 匹配，比如 a 是 int 类型，f 是泛型参数，像 in[T]，[T: int|char]。   
4. 范围匹配或子类匹配：a 是一个 range[T] 并且 T 准确匹配 f。或者 a 是 f 的子类。
5. 积分转换匹配：ａ 可以转换到 f，并且转换后是相同的整数、浮点数。
6. 转换匹配：a 可以转换到 f，甚至是用户自定义转换规则。

这些匹配规则有一个优先级: 准确匹配 > 字面匹配更好 > 泛型匹配 > ... 。使用 count(p, m) 可以计算函数 p 符合哪一个匹配规则：

    for each matching category m in ["exact match", "literal match",
                                     "generic match", "subtype match",
                                     "integral match", "conversion match"]:
    if count(p, m) > count(q, m): return true
    elif count(p, m) == count(q, m):
        discard "continue with next category m"
    else:
        return false
    return "ambiguous"

一些例子：

    proc takesInt(x: int) = echo "int"
    proc takesInt[T](x: T) = echo "T"
    proc takesInt(x: int16) = echo "int16"

    takesInt(4) # "int"
    var x: int32
    takesInt(x) # "T"
    var y: int16
    takesInt(y) # "int16"
    var z: range[0..4] = 0
    takesInt(z) # "T"

如果匹配容易歧义，需要有更进一步的匹配：

    type
        A = object of RootObj
        B = object of A
        C = object of B

    proc p(obj: A) =
        echo "A"

    proc p(obj: B) =
        echo "B"

    var c = C()
    # not ambiguous, calls 'B', not 'A' since B is a subtype of A
    # but not vice versa:
    p(c)

    proc pp(obj: A, obj2: B) = echo "A B"
    proc pp(obj: B, obj2: A) = echo "B A"

    # but this is ambiguous:
    pp(c, c)

同样，泛型中也需要详细的匹配规则：

    proc gen[T](x: ref ref T) = echo "ref ref T"
    proc gen[T](x: ref T) = echo "ref T"
    proc gen[T](x: T) = echo "T"

    var ri: ref int
    gen(ri) # "ref T"

## Overloading based on 'var T' 

## Automatic dereferencing 

## Lazy type resolution for expr

注：一个 unresolved expression 是不进行符号查找，不进行类型系统检查的特殊表达式。 

templates 和 macros 不会被声明参与重载分析，需要有一种方式可以传递 unresolved expression 给 template 或者 macro。这是通过使用 meta-type expr 来完成的：

    template rem(x : expr) = discard

    rem unresolvedExpression(undeclaredIdentifier)

参数中的类型 expr 总是匹配任何参数。

有一点要注意，其他的重载规则可能会不小心匹配到这些调用，并产生混乱：

    template rem(x : expr) = discard
    proc rem[T](x : T) = discard

    # undeclared identifier: 'unresolvedExpression'
    # expr 和 T 无法区分，匹配发生混乱
    # 1. expr 是很强大的，可以匹配任何文本，
    #    "unresolvedExpression(undeclaredIdentifier)"　作为文本传给 expr
    # 2. T 匹配任何可以使用的类型
    #    unresolvedExpression(undeclaredIdentifier) 的返回值传给 T
    rem unresolvedExpression(undeclaredIdentifier) 

expr 是　the only metatype that is lazy in this sense（模糊匹配），其他的 metatypes 是 stmt 和 typedesc，就不是 lazy 的。

## Varargs matching

参见 [Varargs](http://nim-lang.org/docs/manual.html#varargs)
