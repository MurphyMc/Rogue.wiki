### Sections
The properties and methods of class definitions are separated into **sections** of code that begin with a section keyword ("PROPERTIES", "METHODS", etc.) and end with another section keyword or the end of the class definition.

Sections may be written in any order and you can switch back and forth between section types as desired.

    class SomeClass
      ENUMERATE
        # enumerated values

      DEFINITIONS
        # constant definitions

      SETTINGS
        # global class values AKA "static variables", "class properties"

      ROUTINES
        # class methods AKA "static methods" that don't operate within an object context

      PROPERTIES
        # per-object variables AKA "instance variables"

      METHODS
        # per-object methods

    endClass
    
Each section is described in more detail on the following pages:

- [[ENUMERATE]]
- [[DEFINITIONS]]
- [[SETTINGS]]
- [[ROUTINES]]
- [[PROPERTIES]]
- [[METHODS]]

