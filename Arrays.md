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