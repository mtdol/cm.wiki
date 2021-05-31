# std.cm -> Sets

### `make_set` () -> (_struct Set_)  
Constructs a immutable set.  

### `make_mutable_set` () -> (_struct Set_)  
Constructs a mutable set.  

### `mutable_set?` _s_ -> _bool_  
`s : struct Set`  
`true` if _s_ is a mutable set else `false`.  

### `set_equal?` _s1_ _s2_ -> _bool_  
`s1 : struct Set, s2 : struct Set`  
`true` if both sets are same mutability and have the same elements else `false`.  

### `set_to_list` _s_ -> _list_  
`s : struct Set`  
Returns a list of the elements of _s_ in any order.  