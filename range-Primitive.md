## `range`
Generates a value that can be used for iterating over a range.

### Syntax
`range(<end>)`

`range(<start>, <stop>)`

`range(<start>, <stop>, <step>)`


### Arguments
* Start: The starting number of the sequence. `0` if not specified
* Stop: The number at which the sequence should stop (not including the number itself).
* Step: Difference consecutive numbers of the sequence

### Example(s)
#### Case: Print numbers between 0 and 10
```scheme
map(lambda(x, cout(x)), range(11))
```
```
0
1
2
3
4
5
6
7
8
9
10
```