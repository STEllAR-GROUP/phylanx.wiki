## `block`
Evaluate the provided statement(s).

### Syntax
`block(<statement>[, <statement>[...]]])`


### Arguments
* Body: one or more statements, separated with a comma.

### Example(s)
#### Case: A single statement
```scheme
block(
   cout(1)
)
```
```
1
```
#### Case: More than one statement
```scheme
block(
   cout("The answer to the question of life, universe, and everything is:"),
   cout("42")
)
```
```
The answer to the question of life, universe, and everything is:
42
```
