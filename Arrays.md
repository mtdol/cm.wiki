# std.cm -> Arrays

All arrays are mutable and can be referenced in constant time.  

### `make_array` _n_ -> _array_  
`n : int`  
Creates an array (all arrays are mutable!) of length _n_ and returns a reference.  

### `array?` _v_ -> _bool_  
`v : any`  
Asks if _v_ is an array.  

### `array_length` _a_ -> _int_  
`a : array`  
Returns the length of _a_.  
Equivalent to `length a`.  

### `array_ref` _a_ _i_ -> _any_  
`a : array, i : int`  
Returns the element of _a_ at index _i_.  
Raises a `CONTRACT` exception if _i_ is out of bounds.  
Equivalent to `a::i` or  `index a i`.  

### `array_slice` _a_ _i1_ _i2_ -> _array_  
`a : array, i1 : int, i2 : int`  
Returns a sub-array of _a_ from `[i1 i2)`.  
Raises a `CONTRACT` exception if `[i1 i2)` is out of bounds.  
Equivalent to `a::{list i1|i2}` or  `index a {list i1|i2}`.  

### `array_set` _a_ _i_ _v_ -> _void_  
`a : array, i : int, v : any`  
Sets the _a_ at index _i_ to value _v_.  
Raises a `CONTRACT` exception if _i_ is out of bounds.  

### `array_to_list` _a_ -> _list_  
`a : array`  
Returns an in order list of elements from _a_.  

### `list_to_array` _vs_ -> _array_  
`vs : list`  
Creates and returns a reference to an in order array made with elements from _vs_.  

### `reverse_array` _a_ -> _void_  
`a : array`  
Reverses the elements in _a_ such that `a := [1,2,3] -> [3,2,1]`.  

### `array_map` _f_ _a_ -> _void_  
`f : fun, a : array`  
Applies _f_ onto _a_ in place.  
```
> def a := list_to_array : {list 1|2|3}
> array_map : add1 : a
> array_to_list : a
(2, 3, 4;)
```