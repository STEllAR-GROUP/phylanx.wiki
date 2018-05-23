## `filter`
Only return elements that meet a boolean condition

### Syntax
`filter(<boolean operand>, <range>)`


### Arguments
* Boolean Operand: Condition the elements need to have
* Range.

### Example(s)
#### Case: List items larger than 42
```scheme
block(
    define(f, a, block(
        define(fmap, x, x > a),
        filter(fmap, '(1, 2, 3))
    )),
    f
)
f(42.0)
```
```
[]
```