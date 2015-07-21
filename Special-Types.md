* [typedesc](#user-content-typedesc)

typedesc
---------

想要类型是一个编译期的值，必须声明为 typedesc。

* proc 参数是常规参数时，typedesc 表现为 type class

      proc new(T : typedesc): ref T =
          echo "allocating ", T.name
          new(result)

      var n = Node.new
      var tree = new(BinaryTree[int])

* proc 参数是多个参数时，typedesc 表现为 distinct type class

      proc acceptOnlyTypePairs[T : typedesc, U : typedesc](A, B : T; C, D : U)

  <span>

      template declareVariableWithType(T : typedesc, value : T) =
          var x : T = value

      declareVariableWithType(int, 42)

* macros、.compileTime. procs

* 重载 

      template maxval(T : typedesc[int])   : int   = high(int)
      template maxval(T : typedesc[float]) : float = Inf

      var i = int.maxval
      var f = float.maxval
      var s = string.maxval