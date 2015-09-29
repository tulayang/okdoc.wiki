* [Encoding](#user-content-encoding)
* [Indentation](#user-content-indentation)
* [Comments](#user-content-comments)
* [Identifiers & Keywords](#user-content-identifiers-keywords)
* [Identifier equality](#user-content-identifier-equality)
* [String literals](#user-content-string-literals)
* [Raw string literals](#user-content-raw-string-literals)
* [Character literals](#user-content-character-literals)
* [Numerical constants](#user-content-numerical-constants)
* [Other tokens](#user-content-other-tokens)

## Encoding

所有的　Nim 源文件采用 UTF-8 编码(或者是子集 ASCII) ，其他编码不支持。任何标准平台的行终结符都支持，比如 Unix 的 ASCII LF 字符 \n，Windows 的 ASCII CRLF 字符 \r\n，以及旧版的 Macintosh 机的 ASCII CR 字符 \r。所有这些行终结符在 Nim 中被平等对待，使用上没有平台区分。

## Indentation

Nim 是一个缩进敏感的语言，缩进只能由空格组成。1个字符的空格也能够提供缩进表达。Nim 只识别空格符，不识别制表符。

## Comments

Nim 使用 # 作为行注释，（似乎 Nim 并不提供块注释），使用 ## 作为文档注释。

    i = 0 # 注释
    # 注释
    # 注释

## Identifiers & Keywords

标识符由字母(UTF8)、数字、下划线组成，首字母必须是字母。双下划线 __ 是不允许的。下面的是保留字：

    addr and as asm atomic
    bind block break
    case cast concept const continue converter
    defer discard distinct div do
    elif else end enum except export
    finally for from func
    generic
    if import in include interface is isnot iterator
    let
    macro method mixin mod
    nil not notin
    object of or out
    proc ptr
    raise ref return
    shl shr static
    template try tuple type
    using
    var
    when while with without
    xor
    yield

其中一部分当前并未使用，留待将来扩展。

## Identifier equality

Nim 不区分标识符的大小写，除了首字母，Nim 的标识符核心检测规则是这样的源码：

    proc sameIdentifier(a, b: string): bool =
        a[0] == b[0] and a.replace("_", "").toLower == b.replace("_", "").toLower

这意味着 foo，f_Oo，f_o_O，fOO 都是同一个标识符，但是跟 Foo 是不同的标识符。一般类型可以定义为首字母大写，这有助于编写这样的声明：

    var foo : Foo

## String literals

字符串字面值使用双引号 "abc" 来表示，并且可以包含下列的转义序列：

    \n              newline
    \r, \c          carriage return
    \l              line feed
    \f              form feed
    \t              tabulator
    \v              vertical tabulator
    \\              backslash
    \"              quotation mark
    \'              apostrophe
    \ '0'..'9'+     character with decimal value d; all decimal digits directly following are used for the character
    \a              alert
    \b              backspace
    \e              escape [ESC]
    \x HH           character with hex value HH; exactly two hex digits are allowed

Nim 中的字符串也可以包含 8 位值，甚至全 0 （使用 0 填充空洞的二进制文件）。操作非二进制文件情况下，Nim 的字符串是 UTF8，这意味着此时一个字符并不是 8 位。

## Triple quoted string literals 多行字符串文本 TRIPLESTR_LIT

Nim 使用3个双引号 """abc""" 来表示可以换行的文本，以提供可读的大段文本表示。

    """ ab
    c
    """

## Raw string literals

使用 r R 可以表示原始的字符串，内部的转义符将被忽略：

    var s = r"C:\texts\text.txt"

如果不使用 r R，那么必须使用转义符：

    var s = "C:\\texts\\text.txt"

也可以在内部包含双引号：

    echo r"a""b"                    # a"b

但是 r"""" 是不被允许的。

## Character literals

字符字面值使用单引号 'c' 来表示，并且可以包含字符串相同的转义字符（除了换行符 '\n'）：

    \r, \c          carriage return
    \l              line feed
    \f              form feed
    \t              tabulator
    \v              vertical tabulator
    \\              backslash
    \"              quotation mark
    \'              apostrophe
    \ '0'..'9'+     character with decimal value d; all decimal digits directly following are used for the character
    \a              alert
    \b              backspace
    \e              escape [ESC]
    \x HH           character with hex value HH; exactly two hex digits are allowed

不像字符串，字符并不是 UTF8 的字符，占用 1 字节内存（同 C 语言）。这样是为了性能，并且可以高效的提供 array[char, int] 或者 set[char] 这样的类型计算。Rune 类型用来操作 Unicode 字符，位于 [unicode module](http://nim-lang.org/docs/unicode.html)。 

## Numerical constants

数字表示：

    hexdigit = digit | 'A'..'F' | 'a'..'f'
    octdigit = '0'..'7'
    bindigit = '0'..'1'
    HEX_LIT = '0' ('x' | 'X' ) hexdigit ( ['_'] hexdigit )*
    DEC_LIT = digit ( ['_'] digit )*
    OCT_LIT = '0o' octdigit ( ['_'] octdigit )*
    BIN_LIT = '0' ('b' | 'B' ) bindigit ( ['_'] bindigit )*

    INT_LIT = HEX_LIT
            | DEC_LIT
            | OCT_LIT
            | BIN_LIT

    INT8_LIT  = INT_LIT ['\''] ('i' | 'I') '8'
    INT16_LIT = INT_LIT ['\''] ('i' | 'I') '16'
    INT32_LIT = INT_LIT ['\''] ('i' | 'I') '32'
    INT64_LIT = INT_LIT ['\''] ('i' | 'I') '64'

    UINT_LIT   = INT_LIT ['\''] ('u' | 'U')
    UINT8_LIT  = INT_LIT ['\''] ('u' | 'U') '8'
    UINT16_LIT = INT_LIT ['\''] ('u' | 'U') '16'
    UINT32_LIT = INT_LIT ['\''] ('u' | 'U') '32'
    UINT64_LIT = INT_LIT ['\''] ('u' | 'U') '64'

    exponent = ('e' | 'E' ) ['+' | '-'] digit ( ['_'] digit )*
    FLOAT_LIT = digit (['_'] digit)* (('.' (['_'] digit)* [exponent]) |exponent)
    FLOAT32_LIT = HEX_LIT '\'' ('f'|'F') '32'
                | (FLOAT_LIT | DEC_LIT | OCT_LIT | BIN_LIT) ['\''] ('f'|'F') '32'
    FLOAT64_LIT = HEX_LIT '\'' ('f'|'F') '64'
                | (FLOAT_LIT | DEC_LIT | OCT_LIT | BIN_LIT) ['\''] ('f'|'F') '64'

如同上面看到的，数字可以包含下面线以提高可读性，比如：

    1_000_000                     # 1000000

数字包括：整数、带有小数的浮点数、二进制数(0b)、八进制数(0o)、十六进制数(0x)。

数字表示一般带有后缀声明，比如：

    100'int32

如果没有后缀声明，默认使用 int 类型：

    100                            # 100'int 

如果数字包含可 E | e，则默认使用 float 类型：

    100e2                          # 100e2'float

为了计数的方便，（当可以清晰的推断类型时），省略后缀声明是不错的选择。

类型后缀是：

    Type Suffix     Resulting type of literal
    'i8             int8
    'i16            int16
    'i32            int32
    'i64            int64
    'u              uint
    'u8             uint8
    'u16            uint16
    'u32            uint32
    'u64            uint64
    'f32            float32
    'f64            float64

浮点数也可以是二进制、八进制、十六进制的：

    0b0_10001110100_0000101001000111101011101111111011000101001101001001'f64

相当于 1.72826e35 （根据 IEEE 浮点数标准计算）。

## Operators

Nim 中可以定义自己的操作符。操作符可以是下面的任意组合：

    =     +     -     *     /     <     >
    @     $     ~     &     %     |
    !     ?     ^     .     :     \

下面的这些关键字也是操作符：

    and or not xor shl shr div mod in notin is isnot of

=, :, :: 不同于其他操作符，他们大多用来作为句法：

    proc f(x : bool) =
        if x == true :
            echo "hello"

`*` 用做两个用途：

  * 乘法 

        2 * 6

  * 暴露模块接口（同 export） 

        var x* = 1

    类似于

        var x = 1

        export x

## Other tokens

其他符号包括：

    `   (     )     {     }     [     ]     ,  ;   [.    .]  {.   .}  (.  .)

.. 符号的优先级相对于其他符号要高。