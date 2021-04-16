# Built-in Macros

### `ifdef{}` `{a|b|c}`
If macro `a` is defined, then applies `b` else `c`.  
`a` must be presented in string format.  
```
#:def:x{} {empty}
> {ifdef "x"|1|2}
1
> {ifdef "y"|1|2}
2
```