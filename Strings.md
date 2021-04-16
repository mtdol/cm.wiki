# std.cm -> Strings

## Basic

### `substring` _s_ _i1_ _i2_ -> _string_  
`s : string, i1 : int, i2 : int`  
Returns the substring of _s_ from _i1_ to _i2_.  
The same as `s::(i1, i2;)`.  

### `string_ref` _s_ _i_ -> _string_  
`s : string, i : int`  
Returns the char of _s_ at index _i_.  
The same as `s::i`.  

### `concatenate` _s1_ _s2_ -> _string_  
`s1 : string, s2 : string`  
The same as `s1 $ s2`.  

### `string_length` _s_ -> _int_  
`s : string`  
The same as `length s`.  