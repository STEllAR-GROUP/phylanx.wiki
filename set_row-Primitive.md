#synopsis: set_row(array,start,stop,step,value)

Sets the values of array `array`, beginning at `start` and ending at `stop` striding with step size `step` with value `value`.

If value `value` is a scalar, then all values defined by the start/stop/step range will be set to this value. If it is a vector, then each value of the vector will be used in sequence.

#examples:

```
block(
define(a,hstack(1,2,3)),
set_row(a,0,2,1,hstack(5,6)),
cout(a)
)
```
Produces `[5,6,3]`
```
block(
define(a,hstack(1,2,3)),
set_row(a,0,2,1,5),
cout(a)
)
```
Produces `[5,5,3]`