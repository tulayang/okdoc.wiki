转换器类似普通 proc，比起“隐式转换”增强了类型关系的描述：

    # bad style ahead: Nim is not C.
    converter toBool(x: int): bool = x != 0

    if 4:
        echo "compiles"

一个显式的转换器调用可以提供可读性。注意隐式转换不支持链调用: 如果 A 可以转换到 B，Ｂ 可以转换到 C，A 并不能够直接转换到 C。