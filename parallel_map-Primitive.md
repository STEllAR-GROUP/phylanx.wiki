## `parallel_map` Primitive
Run a code over one or more ranges in parallel

### Syntax
`parallel_map(<function>, <range>[, <range>[...]])`

### Arguments
* Function: Code to be executed
* Range: The range supporting item to be iterated over

### Example(s)
#### Case: Add 1 to items in a list
```scheme
parallel_map(lambda(x, x + 1), make_list(1, 2, 3))
```
```
[2.0, 3.0, 4.0]
```
#### Case: Add two lists together
```scheme
parallel_map(lambda(x, y, x + y), make_list(1, 2, 3), make_list(1, 2, 3)
```
```
[2.0, 4.0, 6.0]
```