## `fold_left` Primitive
Combine elements of a range using the binary operation function.

### Syntax
`fold_left(<function>, <initial>, <range>[, <range>[...]])`

### Arguments
* Function
* Initial
* Range

### Example(s)
#### Case: 
```scheme
block(
    define(f, x, y, make_list(x, y)),
    fold_left(f, '(), '(1, 2, 3, 4))
)
```
```

'('('('('(), 1), 2), 3), 4)

```