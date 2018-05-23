## CAR/CDR Primitive

### Syntax
`car(<operand>)`

`cdr(<operand>)`

`caar(<operand>)`

`cadr(<operand>)`

`cdar(<operand>)`

`cddr(<operand>)`

`caaar(<operand>)`

`caadr(<operand>)`

`cadar(<operand>)`

`caddr(<operand>)`

`cdaar(<operand>)`

`cdadr(<operand>)`

`cddar(<operand>)`

`cdddr(<operand>)`

`caaaar(<operand>)`

`caaadr(<operand>)`

`caadar(<operand>)`

`caaddr(<operand>)`

`cadaar(<operand>)`

`cadadr(<operand>)`

`caddar(<operand>)`

`cadddr(<operand>)`

`cdaaar(<operand>)`

`cdaadr(<operand>)`

`cdadar(<operand>)`

`cdaddr(<operand>)`

`cddaar(<operand>)`

`cddadr(<operand>)`

`cdddar(<operand>)`

`cddddr(<operand>)`

### Arguments
* Operand

### Example(s)
#### Case: 
```scheme
car( make_list(1, 2, 3) )
```
```
1
```
```scheme
cdr( make_list(1, 2, 3) )
```
```
'(2, 3)
```
```scheme
caar( make_list(make_list(1, 2), make_list(3, 4)) )
```
```
1
```
```scheme
cadr( make_list(make_list(1, 2), make_list(3, 4)) )
```
```
'(3, 4)
```
```scheme
cdar( make_list(make_list(1, 2), make_list(3, 4)) )
```
```
'(2)
```
```scheme
cddr( make_list(make_list(1, 2), make_list(3, 4)) )
```
```
'()
```
```scheme
caaar( make_list( make_list(make_list(1), 2), make_list( make_list(make_list(3), 4), make_list(5), 6), 7 ) )
```
```
1
```
```scheme
caadr( make_list( make_list(make_list(1), 2), make_list( make_list(make_list(3), 4), make_list(5), 6), 7 ) )
```
```
'('(3), 4)
```
```scheme
cadar( make_list( make_list(make_list(1), 2), make_list( make_list(make_list(3), 4), make_list(5), 6), 7 ) )
```
```
2
```
```scheme
caddr( make_list( make_list(make_list(1), 2), make_list( make_list(make_list(3), 4), make_list(5), 6), 7 ) )
```
```
7
```
```scheme
cdaar( make_list( make_list(make_list(1), 2), make_list( make_list(make_list(3), 4), make_list(5), 6), 7 ) )
```
```
'()
```
```scheme
cdadr( make_list( make_list(make_list(1), 2), make_list( make_list(make_list(3), 4), make_list(5), 6), 7 ) )
```
```
'('(5), 6)
```
```scheme
cddar( make_list( make_list(make_list(1), 2), make_list( make_list(make_list(3), 4), make_list(5), 6), 7 ) )
```
```
'()
```
```scheme
cdddr( make_list( make_list(make_list(1), 2), make_list( make_list(make_list(3), 4), make_list(5), 6), 7 ) )
```
```
'()
```