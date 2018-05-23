## `while`
Repeats evaluating the provided body until the specified boolean condition is not met.

> Note: Condition must be true, false, or a numeric value. Non-zero numeric values are considered true and otherwise false.

### Syntax
`while(<boolean operand>, <statement>)`

### Arguments
* Boolean Operand: Condition that needs to be true
* Statement: Loop body

### Example(s)
#### Case: Calculate factorial for 5
```scheme
define(counter, 5)
define(factorial, 1)

while(counter > 0, block(
    store(factorial, factorial * counter),
    store(counter, counter - 1)
))

cout(factorial)
```
```
120
```