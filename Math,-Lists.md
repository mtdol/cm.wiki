# std.cm -> Math, Lists

## Macros

### `number{}` `{}`  
Yields `{list "int" | "float"}`.  
Intended for use with `types`.  
```
lambda types {number} x := pos?:x.
```

## Basics

### `number?` _a1_ -> _bool_  
`a1 : any`  
Returns `true` if _a1_ is an int or float else `false`.   

### `add` _a1_ _a2_ -> _int_ | _float_  
`type a1 = a2 : int | float`  
_a1_ + _a2_.  

### `sub` _a1_ _a2_ -> _int_ | _float_  
`type a1 = a2 : int | float`  
_a1_ - _a2_.  

### `mult` _a1_ _a2_ -> _int_ | _float_  
`type a1 = a2 : int | float`  
_a1_ * _a2_.  

### `div` _a1_ _a2_ -> _float_  
`a1 : float, a2 : float`  
_a1_ / _a2_.  

### `exp` _a1_ _a2_ -> _int_ | _float_  
`type a1 = a2 : int | float`  
_a1_ ^ _a2_.  

### `add1` _a1_ -> _int_ | _float_  
`a1 : int | float`  
_a1_ + 1.  

### `sub1` _a1_ -> _int_ | _float_  
`a1 : int | float`  
_a1_ - 1.  

### `zero?` _a1_ -> _bool_  
`a1 : int | float`  
_a1_ = 0.  

### `one?` _a1_ -> _bool_  
`a1 : int | float`  
_a1_ = 1.  

### `pos?` _a1_ -> _bool_  
`a1 : int | float`  
_a1_ > 0.  

### `neg?` _a1_ -> _bool_  
`a1 : int | float`  
_a1_ < 0.  

### `even?` _a1_ -> _bool_  
`a1 : int`  
_a1_ % 2 = 0.  

### `odd?` _a1_ -> _bool_  
`a1 : int`  
_a1_ % 2 = 1.  

### `value` _a1_ -> _any_  
`a1 : any`  
Simply returns _a1_.  

### `abs` _a1_ -> _int_ | _float_  
`a1 : int | float`  
Absolute value of _a1_.  

### `to_int` _a1_ -> _int_  
`a1 : any`  
Converts _a1_ to int.  

### `to_float` _a1_ -> _float_  
`a1 : any`  
Converts _a1_ to float.  

### `to_bool` _a1_ -> _bool_  
`a1 : any`  
Converts _a1_ to bool.  

### `to_string` _a1_ -> _string_  
`a1 : any`  
Converts _a1_ to string.  

### `car` _a1_ -> _any_  
`a1 : pair`  
Gets the `head` of _a1_.  

### `cdr` _a1_ -> _any_  
`a1 : pair`  
Gets the `tail` of _a1_.  