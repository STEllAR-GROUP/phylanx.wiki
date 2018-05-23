## `if`
Evaluate the provided value if the condition is met.


> Note: Condition must be true, false, or a numeric value. Non-zero numeric values are considered true and otherwise false.

### Syntax
`if(<boolean operand>, <statement>)`

`if(<boolean operand>, <statement>, <statement>)`


### Arguments
* Boolean operand: Condition that needs to be true
* Statement: If body

### Example(s)
#### Case: Calculate factorial for 5
```scheme
if (true, 
    cout("yes")
)
if (false,
    cout("nice try")
)
```
```
Yes
```

### Syntax
`if(<condition>, <body if true>, <body if false>)`


### Arguments
* Execution condition
* Body

### Example(s)
#### Case: Calculate factorial for 5
```scheme
if (1 > 0,
    cout("yes", "no")
)
```
```
yes
```