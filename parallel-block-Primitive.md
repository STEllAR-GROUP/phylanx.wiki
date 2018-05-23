## `block`
Evaluate the provided statement(s) in parallel.

### Syntax
`block(<statement>[, <statement>[...]]])`


### Arguments
* Body: one or more statements, separated with a comma.

### Example(s)
#### Case: Demonstrate printing three statements
```scheme
parallel_block(
   cout("1"),
   cout("2")
   cout("3")
)
```
```
12

3
```
