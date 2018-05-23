## `for`
Performs an initialization operation and iterates until the specified condition is not met.

### Syntax
`for(<init>, <condition>, <reinit>, <body>)`

### Arguments
* Initialization
* Termination condition
* Update
* Body

### Example(s)
#### Case: Iterate `i` from 0 to 3 and print `i`'s value during each iteration
```
for(define(i, 0), i < 3, store(i, i + 1), block(
    cout(i)
))
```
```
0
1
2

```