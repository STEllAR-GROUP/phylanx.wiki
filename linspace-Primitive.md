## `linspace` Primitive
Creates a linear space of evenly spaced numbers over the given interval.

### Syntax
`linspace(<start>, <stop>, <num_samples>)`

### Arguments
* start: the first value of the sequence.
* stop: the last value of the sequence. It will be ignored if the number of samples is less than 2.
* num_samples: number of samples in the sequence.

### Example(s)
#### Case: 
```scheme
cout(linspace(42, 45, 1))
cout(linspace(42, 45, 4))
cout(linspace(42, 45, 7))
```
```
[42]
[42, 43, 44, 45]
[42, 42.5, 43, 43.5, 44, 44.5, 45]
```