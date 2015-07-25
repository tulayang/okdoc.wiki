* [dot operators](#user-content-dot-operators)

## dot operators

Nim 提供一个特殊的 . 操作符家族，可以用来重写 proc 调用和字段访问，指向未声明符号名。也可以用来提供一个接口，用于访问动态脚本语言或者动态文件格式比如 XML，JSON。

当 Nim 遇到一个表达式，由标准的重载解析规则无法确定时，会去寻找一个可以匹配该表达式的 . 操作符规则。

    a.b 　　　  # becomes `.`(a, "b")
    a.b(c, d)  # becomes `.`(a, "b", c, d)

. 操作符可以是任意形式的调用方式（procs，templates 和 macros）:

    proc `.` (js: PJsonNode, field: string): JSON = js[field]

    var js = parseJson("{ x: 1, y: 2}")
    echo js.x # outputs 1
    echo js.y # outputs 2

下面的操作符形式都是有效的：

* operator . 匹配字段访问和方法调用
* operator .() 匹配方法调用
* operator .=  匹配字段访问　　　　　
      a.b = c # becomes `.=`(a, "b", c)　