## `define`
Define a variable or a function.

### Syntax
`define(<name>, <arguments>, <body>)`

* If no arguments are provided a variable is variable is created, otherwise a function.
* Body itself is a single statement but can contain primitives like block and parallel_block that can have multiple statements

### Arguments
* Name: The first argument
* Arguments
* Body: The last argument

### Example(s)
#### Case: Define a variable
```scheme
define(a, 0)
```
#### Case: Define a function that always returns 0
```scheme
define(fx, x, 0)
fx(nil)
```
```
0
```
#### Case: Define a function that returns the sum of two values
```scheme
define(fx, x, y, x + y)
fx(1, 2)
```
```
3
```
#### Case: Define a function that has multiple statements
```scheme
define(fx, value, block(
    cout("The value is:"),
    if(value > 0,
        cout(value),
        cout("<invalid>")
    )
))
fx(1)
```
```
1
```