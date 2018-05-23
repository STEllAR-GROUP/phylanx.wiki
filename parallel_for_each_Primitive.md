## `parallel_for_each` Primitive

### Syntax
`parallel_for_each(<function>, <range>)`

### Arguments
* Function: Code to be executed
* Range: The range supporting item to be iterated over

### Example(s)
#### Case: Iterate over a list
```scheme
block(
    define(x, 0),
    parallel_for_each(
        lambda(y, synchronize(store(x, x + y))),
        make_list(1, 2, 3)),
    x
)
```
