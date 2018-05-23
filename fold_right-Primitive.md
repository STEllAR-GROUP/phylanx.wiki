## `fold_right` Primitive
Combine elements of a range using the binary operation function.

### Syntax
`fold_right(<function>, <initial>, <range>[, <range>[...]])`

### Arguments
* Function
* Initial
* Range

### Example(s)
#### Case: 
```scheme
fold_right(lambda(x, y, x + y), 0, '(1, 2, 3, 4))
```
```
10.0
```
