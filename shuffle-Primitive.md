## `shuffle` Primitive
Randomly shuffles the elements of a PhySL list or the rows of a PhySL matrix in place. Unlike [NumPy shuffle](https://docs.scipy.org/doc/numpy-1.14.0/reference/generated/numpy.random.shuffle.html) it returns the shuffled matrix or list

### Syntax
`shuffle(<operand>)`

### Arguments
* Operand: Numeric operand or range operand to be shuffled

### Example(s)
#### Case: 
```scheme
shuffle([2, 3, 4, 5])
```
```
[2, 5, 4, 3]
```