Nim 编译器和标准库的大多数内容，支持 taint 模式。TaintedString 在 system module 中声明，用于声明输入字符串。

如果 taint 模式开启（通过 --taintMode:on 命令行选项），TaintedString 会是一个 distinct string 类型，可以帮助发现输入验证错误:

    echo "your name: "
	var name: TaintedString = stdin.readline
	# it is safe here to output the name without any input validation, so
	# we simply convert `name` to string to make the compiler happy:
	echo "hi, ", name.string

如果 taint 模式关闭，TaintedString 只是简单的作为 string 的一个别名。