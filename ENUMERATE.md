### Description
An "ENUMERATE" section of a type definition assigns sequential integers to each listed identifier starting at zero.  The sequence of assigned integers may be explicitly reset by assigning a literal value.

### Syntax
    ENUMERATE
      name [[=] value]

### Example
    class HexNumber
      ENUMERATE
        ZERO
        ONE
        A = 10
        B
    endClass
    ...
    println HexNumber.ZERO  # 0
    println HexNumber.ONE   # 1
    println HexNumber.A     # 10
    println HexNumber.B     # 11

### Notes
The ENUMERATE section uses the [[DEFINITIONS]] system internally.
