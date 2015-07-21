Foreign function interface 
===========================

Nim 提供了工具可以生成 C C++(LLVM) Object-C JavaScript 代码，并且也可以在 Nim 程序中导入 C C++(LLVM) Object-C JavaScript 的库文件进行调用。

import backends of C | LLVM C++ | Object C | JavaScript 

* [{.noDecl.}](#user-content-nodecl)
* [{.header.}](#user-content-header)
* [{.importc.} {.importcpp.} {.importobjc.}](#user-content-importc-importcpp-importobjc)
* [{.exportc.}](#user-content-exportc)
* [{.varargs.}](#user-content-varargs)
* [{.extern.}](#user-content-extern)
* [{.compile.}](#user-content-compile)
* [{.link.}](#user-content-link)
* [{.incompleteStruct.}](#user-content-incompletestruct)
* [{.bycopy.}](#user-content-bycopy)
* [{.byref.}](#user-content-byref)
* [{.union.}](#user-content-union)
* [{.packed.}](#user-content-packed)
* [{.unchecked.}](#user-content-unchecked)
* [{.dynlib.}](#user-content-dynlib)
* [{.passC.}](#user-content-passc)
* [{.passL.}](#user-content-passl)
* [{.stackTrace.}](#user-content-stacktrace)
* [{.lineTrace.}](#user-content-linetrace)
* [{.debugger.}](#user-content-debugger)
* [{.breakpoint.}](#user-content-breakpoint)


### {.noDecl.}

  告诉编译器为了 symbol 跟 C 的互操作性: 不在生成的 C 代码中，生成该 symbol 的声明:

      var EACCES {.importc, noDecl.}: cint # EACCES 伪装成一个变量，Nim 并不知道 EACCES 的值

  然而，使用 {.header.} 是更好的选择。

  注意: LLVM 下不工作。 

### {.header.}

  跟 {.noDecl.} 类似，指定 symbol 不会被声明，生成的代码使用 #include 代替。

      type PFile {.importc : "FILE*", header : "<stdio.h>".} = distinct pointer

  注意: LLVM 下不工作。   

### {.importc.} {.importcpp.} {.importobjc.}

  从 C 中导入一个 proc 或者 variable。 
      
      # 导入一个
      proc printf(formatstr : cstring) {.header : "<stdio.h>", importc: "printf", varargs.} 

      # 导入全部
      proc printf(formatstr : cstring) {.header : "<stdio.h>", importc, varargs.} 

### {.exportc.}

  export a 类型type, a 变量variable, or a 过程procedure to C C++ ObjC JavaScript。枚举Enums and 常量constants can't be exported。

      proc callme(formatstr : cstring) {.exportc : "callMe", varargs.}

### {.varargs.}

  只允许 procedures 和 procedure types 使用。最后一个参数可以作为变动参数。Nim 字符串值会被自动的转换到 C 字符串: 

      proc printf(formatstr : cstring) {.nodecl, varargs.}

      printf("hallo %s", "world") # "world" will be passed as C string

### {.extern.}

  格式化字符串字面值:

      proc p(s : string) {.extern : "prefix$1".} = ...

  导出到外部的名字变为 prefixp。

### {.compile.}

  编译和链接 C/C++ 源文件:

      {.compile : "myfile.cpp".}

### {.link.}

  链接一个附加文件:

      {.link : "myfile.o".}  

### {.incompleteStruct.}

  告诉编译器不使用 C 的 struct 和 sizeof :

      type DIR### {.importc : "DIR", header : "<dirent.h>", final, pure, incompleteStruct.} = object

### {.bycopy.}

  允许一个 object or tuple type，把类型作为值传递给 procs: 

      type Vector {.bycopy, pure.} = object

### {.byref.}

  允许一个 object or tuple type，把类型作为引用（隐式指针）传递给 procs。

### {.union.}

  允许一个 object type，字段共享内存，映射到 C/C++ 的 union 而不是 struct。不能使用继承和 GC 内存管理。

### {.packed.}

  允许一个 object type，保证了 object 的字段们在内存中是连续的。在网络或者硬件驱动中存储数据包或者消息时，这是非常有用的。并且和 C 代码是互通的（C 的 struct 是字段连续的）。不能使用继承和 GC 内存管理（ref）。

### {.unchecked.}

  标记一个 named array 是 unchecked，对边界不做检查。当实现灵活数组时，是有用的。

      type
          ArrayPart{.unchecked.} = array[0..0, int]
          MySeq = object
              len  : int 
              cap  : int
              data : ArrayPart

  与 C 是相同的:

      typedef struct {
          NI len;
          NI cap;
          NI data[];
      } MySeq;

### {.dynlib.}

  一个 procedure or variable 可以从 dynamic library（Windows 的 .dll 文件，UNIX 的 lib*.so 文件） import 到 Nim 程序:

      proc gtk_image_new(): PGtkWidget {.cdecl, dynlib: "libgtk-x11-2.0.so", importc.}

  通常，importing 一个 dynamic library 不需要任何该库的 linker options or linking。

  这个注释也支持版本控制:

      proc Tcl_Eval(interp: pTcl_Interp, script: cstring): int {.cdecl,
  importc, dynlib: "libtcl(|8.5|8.4|8.3).so.(1|0)".}

  在运行时这个 dynamic library 查找:

      libtcl.so.1
      libtcl.so.0
      libtcl8.5.so.1
      libtcl8.5.so.0
      libtcl8.4.so.1
      libtcl8.4.so.0
      libtcl8.3.so.1
      libtcl8.3.so.0

  这个注释支持字符串表达式:

      import os

      proc getDllName: string =
          result = "mylib.dll"
          if existsFile(result): return
          result = "mylib2.dll"
          if existsFile(result): return
          quit("could not load dynamic library")

      proc myImport(s: cstring) {.cdecl, importc, dynlib: getDllName().}

  这个注释也可以把一个 procedure 通过 export 给一个 dynamic library:

      proc exportme(): int {.cdecl, exportc, dynlib.}

  当通过命令行 --app:lib 将文件编译成一个 dynamic library 时是非常有用的。

### {.passC.}

  给 C 编译器传递附加参数，也可以在编译时使用命令行 --passC:

      {.passC: "-Wall -Werror".}

  可以使用 gorge，在编译时从外部命令嵌入参数:

      {.passC: gorge("pkg-config --cflags sdl").}

### {.passL.}

  给 linker 传递附加参数，也可以在编译时使用命令行 --passL:

      {.passL: "-lSDLmain -lSDL".}

  可以使用 gorge，在编译时从外部命令嵌入参数:

      {.passL: gorge("pkg-config --libs sdl").}

### {.stackTrace.}

  错误堆栈跟踪。

### {.lineTrace.}

  错误堆栈跟踪。

### {.debugger.}

  开启关闭 Embedded Nim Debugger。

### {.breakpoint.}

  用来在 ENDB 添加断点。


