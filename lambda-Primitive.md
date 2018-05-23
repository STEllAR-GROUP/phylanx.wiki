## `lambda`
An unnamed function.

### Syntax
`lambda(<argument>..., <body>)`


### Arguments
* Arguments
* Body: Last statement.

### Example(s)
#### Case: Select elements bigger than 1 from a list
```scheme
filter(lambda(x, x > 1),
    make_list(1, 2, 3)
)
```
```
'(2, 3)
```
