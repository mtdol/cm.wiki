# std.cm -> Math, Lists

## Macros

### `number{}` `{}`  
Yields `{list "int" | "float"}`.  
Intended for use with `types`.  
```
lambda types {number} x := pos?:x.
```

## Basics

### `number?` _v_ -> _bool_  
`v : any`  
Returns `true` if _v_ is an int or float else `false`.   

### `add` _n1_ _n2_ -> _int_ | _float_  
`type n1 = n2 : int | float`  
_n1_ + _n2_.  

### `sub` _n1_ _n2_ -> _int_ | _float_  
`type n1 = n2 : int | float`  
_n1_ - _n2_.  

### `mult` _n1_ _n2_ -> _int_ | _float_  
`type n1 = n2 : int | float`  
_n1_ * _n2_.  

### `div` _n1_ _n2_ -> _float_  
`n1 : float, n2 : float`  
_n1_ / _n2_.  

### `exp` _n1_ _n2_ -> _int_ | _float_  
`type n1 = n2 : int | float`  
_n1_ ^ _n2_.  

### `add1` _n_ -> _int_ | _float_  
`n : int | float`  
_n_ + 1.  

### `sub1` _n_ -> _int_ | _float_  
`n : int | float`  
_n_ - 1.  

### `zero?` _n_ -> _bool_  
`n : int | float`  
_n_ = 0.  

### `one?` _n_ -> _bool_  
`n : int | float`  
_n_ = 1.  

### `pos?` _n_ -> _bool_  
`n : int | float`  
_n_ > 0.  

### `neg?` _n_ -> _bool_  
`n : int | float`  
_n_ < 0.  

### `even?` _n_ -> _bool_  
`n : int`  
_n_ % 2 = 0.  

### `odd?` _n_ -> _bool_  
`n : int`  
_n_ % 2 = 1.  

### `value` _v_ -> _any_  
`v : any`  
Simply returns _v_.  

### `abs` _n_ -> _int_ | _float_  
`n : int | float`  
Absolute value of _n_.  

### `to_int` _v_ -> _int_  
`v : any`  
Converts _v_ to int.  

### `to_float` _v_ -> _float_  
`v : any`  
Converts _v_ to float.  

### `to_bool` _v_ -> _bool_  
`v : any`  
Converts _v_ to bool.  

### `to_string` _v_ -> _string_  
`v : any`  
Converts _v_ to string.  

### `car` _v_ -> _any_  
`v : pair`  
Gets the `head` of _v_.  

### `cdr` _v_ -> _any_  
`v : pair`  
Gets the `tail` of _v_.  

## List Utils

### `map` _f_ _vs_ -> _list_  
`f : fun, vs : list`  
Applies _f_ onto every element of _vs_.  

### `filter` _f_ _vs_ -> _list_  
`f : fun, vs : list`  
Returns a list where only the elements when applied onto _f_ return `true`.    

### `max` _n1_ _n2_ -> _int_ | _float_  
`type n1 = n2 : int | float`  
Returns the maximum element.    

### `min` _n1_ _n2_ -> _int_ | _float_  
`type n1 = n2 : int | float`  
Returns the minimum element.    

### `maxf` _f_ _v1_ _v2_ -> _any_  
`f : fun -> int | float, v1 : any, v2 : any`  
Returns the maximum element when applied onto _f_.    

### `minf` _f_ _v1_ _v2_ -> _any_  
`f : fun -> int | float, v1 : any, v2 : any`  
Returns the minimum element when applied onto _f_.    