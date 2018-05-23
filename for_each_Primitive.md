## `for_each` Primitive

### Syntax
`for_each(<function>, <range>)`

### Arguments
* Function: Code to be executed
* Range: The range supporting item to be iterated over

### Example(s)
#### Case: Iterate over a list
```scheme
block(
    define(x, 0),
    for_each(lambda(y, store(x, y + x)), make_list(1, 2, 3)),
    x
)
```