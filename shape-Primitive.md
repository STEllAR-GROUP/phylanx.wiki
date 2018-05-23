## `shape` Primitive
Returns the size of an expression

### Syntax
`shape(<operand>)`

`shape(<operand, dimension>)`

### Arguments
* Operand: Numeric operand or range operand
* Dimension

### Example(s)
#### Case: shape of a vector of size three
```scheme
define(v, [1, 2, 3])
shape(v))
```
```
3
```
#### Case: shape of a 2 × 2 matrix
```scheme
define(v, [[1, 2], [3, 4], [5, 6]])
cout(shape(v))
cout(shape(v, 0))
cout(shape(v, 1))
```
```
'(3, 2)
3
2
```