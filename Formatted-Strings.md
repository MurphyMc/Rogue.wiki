## Description
Formatted strings are a way of easily building strings containing a mix of literal characters and variable values.  The syntax is:

    "literal string format with $ markers" (arg1,...)

Each `$` marker is replaced with the corresponding argument.

## Examples

    local x=3, y=4
    println "($,$)" (x,y+2)  # prints: (3,6)

    println "The cost is $$." ('$',dollars)
    # There is no escape for expressing a literal '$' in a formatted string;
    # you must use a '$' as an argument or string concatenation.

## Notes
1. You cannot use a string variable as the format because the underlying code transformation happens at compile time, not runtime.
