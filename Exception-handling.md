* [Try statement](#user-content-try-statement)
* [Try expression](#user-content-try-expression)
* [Except clauses](#user-content-except-clauses)
* [Defer statement](#user-content-defer-statement)
* [Raise statement](#user-content-raise-statement)
* [Exception hierarchy](#user-content-exception-hierarchy)

## Try statement

例子：

    # read the first two lines of a text file that should contain numbers
    # and tries to add them
    var
        f: File
    if open(f, "numbers.txt"):
        try:
            var a = readLine(f)
            var b = readLine(f)
            echo("sum: " & $(parseInt(a) + parseInt(b)))
        except OverflowError:
            echo("overflow!")
        except ValueError:
            echo("could not convert string to integer")
        except IOError:
            echo("IO error!")
        except:
            echo("Unknown exception!")
        finally:
            close(f)

try 后面的语句运行其内部代码，当遇到错误时，会检查 except 匹配的异常类型，运行响应的代码。

当找不到合适的 except 时，空的 except 会被运行。类似 if 中的 else 。

如果存在 finally ，那么这块代码最后总是会运行。

异常发生在异常处理程序中。然而，一个异常处理程序可能会触发另一个异常。如果异常没有触发，他会向上传播到调用栈。

## Try expression

try 可以用做表达式，try 的类型需要 except 分支决定，finally 总是设为 void：

    let x = try: parseInt("133a")
            except: -1
            finally: echo "hi"

以下方式可以避免混乱的代码：

    let x = (try: parseInt("133a") except: -1)

## Except clauses

在 except 分支中，使用 getCurrentException() 可以检查异常是否出现：

    try:
        # ...
    except IOError:
        let e = getCurrentException()
        # Now use "e"

注意 getCurrentException() 总是返回一个 ref Exception 类型。如果需要一个明确的异常类型的话，最好显式转换：

    try:
        # ...
    except IOError:
        let e = (ref IOError)(getCurrentException())
        # "e" is now of the proper type

不过，很少需要这样。大部分情况下，是为了提取错误消息：

    try:
        # ...
    except IOError:
        echo "I/O error: " & getCurrentExceptionMsg()

## Defer statement

可以使用 defer 语句代替 try finally 语句。

    var f = open("numbers.txt")
    defer: close(f)
    f.write "abc"
    f.write "def" 

会被内部改写为：

    var f = open("numbers.txt")
    try:
        f.write "abc"
        f.write "def"
    finally:
        close(f)

## Raise statement

例子：

    raise newEOS("operating system failed")

除了内置操作像数组寻址，内存分配，等等，raise 是唯一可以触发异常的方式。

如果没有给出异常名字，当前的异常是 re-raised 。如果 re-raise 没有设置异常，ReraiseError 异常触发。这确保 raise 语句总是会触发一个异常（除非已经提供了一个 raise hook）。

## Exception hierarchy