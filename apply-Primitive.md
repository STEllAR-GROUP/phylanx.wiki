## `apply`
Unpack the values in a list and pass them to a function.

### Syntax
`apply(<function>, <range>)`


### Arguments
* Function: Name of a previously defined function or a lambda
* Range: The range that contains the elements on which the function is to be called

### Example(s)
#### Case: Add three elements in a list
```scheme
define(v, make_list(1, 2, 3))
apply(lambda(x, y, z, x + y + z), v)
```
```
6
```
