* [Type equality](#user-content-type-equality)
* [Type equality modulo type distinction](#user-content-type-equality-modulo-type-distinction)
* [Subtype relation](#user-content-subtype-relation)
* [Convertible relation](#user-content-convertible-relation)
* [Assignment compatibility](#user-content-assignment-compatibility)

下面的内容定义了一些类型关系，其中的类型检查是由编译器完成的。

## Type equality

Nim 中大多数类型使用等价的结构化类型。只有 objects，enumerations，distinct types 使用字段名等价。下面的算法确定类型等价:

    proc typeEqualsAux(a, b: PType,
                       s: var set[PType * PType]): bool =
      if (a,b) in s: return true
      incl(s, (a,b))
      if a.kind == b.kind:
        case a.kind
        of int, intXX, float, floatXX, char, string, cstring, pointer,
            bool, nil, void:
          # leaf type: kinds identical; nothing more to check
          result = true
        of ref, ptr, var, set, seq, openarray:
          result = typeEqualsAux(a.baseType, b.baseType, s)
        of range:
          result = typeEqualsAux(a.baseType, b.baseType, s) and
            (a.rangeA == b.rangeA) and (a.rangeB == b.rangeB)
        of array:
          result = typeEqualsAux(a.baseType, b.baseType, s) and
                   typeEqualsAux(a.indexType, b.indexType, s)
        of tuple:
          if a.tupleLen == b.tupleLen:
            for i in 0..a.tupleLen-1:
              if not typeEqualsAux(a[i], b[i], s): return false
            result = true
        of object, enum, distinct:
          result = a == b
        of proc:
          result = typeEqualsAux(a.parameterTuple, b.parameterTuple, s) and
                   typeEqualsAux(a.resultType, b.resultType, s) and
                   a.callingConvention == b.callingConvention

    proc typeEquals(a, b: PType): bool =
      var s: set[PType * PType] = {}
      result = typeEqualsAux(a, b, s)

因为类型可以循环引用，上面的代码中使用 s 集合检测不同的情况。

## Type equality modulo type distinction 

下面的算法描述了两个类型（没有 distinct）是相等的:

    proc typeEqualsOrDistinct(a, b: PType): bool =
      if a.kind == b.kind:
        case a.kind
        of int, intXX, float, floatXX, char, string, cstring, pointer,
            bool, nil, void:
          # leaf type: kinds identical; nothing more to check
          result = true
        of ref, ptr, var, set, seq, openarray:
          result = typeEqualsOrDistinct(a.baseType, b.baseType)
        of range:
          result = typeEqualsOrDistinct(a.baseType, b.baseType) and
            (a.rangeA == b.rangeA) and (a.rangeB == b.rangeB)
        of array:
          result = typeEqualsOrDistinct(a.baseType, b.baseType) and
                   typeEqualsOrDistinct(a.indexType, b.indexType)
        of tuple:
          if a.tupleLen == b.tupleLen:
            for i in 0..a.tupleLen-1:
              if not typeEqualsOrDistinct(a[i], b[i]): return false
            result = true
        of distinct:
          result = typeEqualsOrDistinct(a.baseType, b.baseType)
        of object, enum:
          result = a == b
        of proc:
          result = typeEqualsOrDistinct(a.parameterTuple, b.parameterTuple) and
                   typeEqualsOrDistinct(a.resultType, b.resultType) and
                   a.callingConvention == b.callingConvention
      elif a.kind == distinct:
        result = typeEqualsOrDistinct(a.baseType, b)
      elif b.kind == distinct:
        result = typeEqualsOrDistinct(a, b.baseType)

## Subtype relation

如果 object a 继承自 b，那么 a 就是 b 的 subtype。子类关系是通过 var, ref, ptr 类型来表述:

    proc isSubtype(a, b: PType): bool =
        if a.kind == b.kind:
            case a.kind
            of object:
                var aa = a.baseType
                while aa != nil and aa != b: 
                    aa = aa.baseType
                result = aa == b
            of var, ref, ptr:
                result = isSubtype(a.baseType, b.baseType)

## Convertible relation

下面的算法中，描述了: 如果类型 a 可以隐式转换到类型 b，返回 true

    proc isImplicitlyConvertible(a, b: PType): bool =
        case a.kind
        of int:     result = b in {int8, int16, int32, int64, uint, uint8, uint16,
                                  uint32, uint64, float, float32, float64}
        of int8:    result = b in {int16, int32, int64, int}
        of int16:   result = b in {int32, int64, int}
        of int32:   result = b in {int64, int}
        of uint:    result = b in {uint32, uint64}
        of uint8:   result = b in {uint16, uint32, uint64}
        of uint16:  result = b in {uint32, uint64}
        of uint32:  result = b in {uint64}
        of float:   result = b in {float32, float64}
        of float32: result = b in {float64, float}
        of float64: result = b in {float32, float}
        of seq:
            result = b == openArray and typeEquals(a.baseType, b.baseType)
        of array:
            result = b == openArray and typeEquals(a.baseType, b.baseType)
        if a.baseType == char and a.indexType.rangeA == 0:
            result = b = cstring
        of cstring, ptr:
            result = b == pointer
        of string:
            result = b == cstring

下面的算法中，描述了: 如果类型 a 可以显式转换到类型 b，返回 true

    proc isIntegralType(t: PType): bool =
        result = isOrdinal(t) or t.kind in {float, float32, float64}

    proc isExplicitlyConvertible(a, b: PType): bool =
          result = false
          if isImplicitlyConvertible(a, b): return true
          if typeEqualsOrDistinct(a, b): return true
          if isIntegralType(a) and isIntegralType(b): return true
          if isSubtype(a, b) or isSubtype(b, a): return true

转换器可以使用可以用户自定义（修改默认的）的转换规则:

    converter toInt(x: char): int = 
        result = ord(x)

    var
        x: int
        chr: char = 'a'

    # implicit conversion magic happens here
    x = chr
    echo x # => 97
    # you can use the explicit form too
    x = chr.toInt
    echo x # => 97

## Assignment compatibility

如果表达式 b 可以 赋值给表达式 a，那么 a 是一个 l-value，并且满足 isImplicitlyConvertible(b.typ, a.typ)。