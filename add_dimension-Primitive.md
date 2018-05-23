## `add_dim` Primitive
Turn a scalar value into a vector or a vector into a matrix.

### Syntax
`add_dim(<operand>)`

### Arguments
* Operand: Numeric operand or range operand

### Example(s)
#### Case: 
```scheme
cout(add_dim(0))
cout(add_dim([1, 2]))
```
```
[0]

[[1], [2]]
```