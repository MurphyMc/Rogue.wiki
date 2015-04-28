### Description
**DEFINITIONS** is a section of code that maps identifiers to arbitrary expressions.  When identifiers are accessed using the containing type name as context they are replaced with their definitions.

### Syntax
    DEFINITIONS
      name [=] expression

### Example
    class DefinitionTest
      DEFINITIONS
        GRAVITY = 9.8
        currentTimeMillis = Time.current * 1000
    endClass
    ...
    println DefinitionTest.GRAVITY            # 9.8
    println DefinitionTest.currentTimeMillis  # (a number of milliseconds)
