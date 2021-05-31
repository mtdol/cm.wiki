# std.cm -> Sets

### `typedef` _Set_ `:=` `{list h}`  
`h : ? hash?`  
Set type.  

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

### `list_to_set` _vs_ -> _(struct Set)_  
`vs : list`  
Returns a immutable `Set` constructed with the given elements.  

### `list_to_mutable_set` _vs_ -> _(struct Set)_  
`vs : list`  
Returns a mutable `Set` constructed with the given elements.  

### `set_member?` _s_ _v_ -> _bool_  
`s : struct Set, v : any`  
`true` if _v_ is a member of _s_ else `false`.  

### `set_add` _s_ _v_ -> _(struct Set)_ | _void_  
`s : struct Set, v : any`  
Adds _v_ to _s_ and returns a new `Set` if _s_ is immutable else returns `void`.  

### `set_remove` _s_ _v_ -> _(struct Set)_ | _void_  
`s : struct Set, v : any`  
Removes _v_ from _s_ and returns a new `Set` if _s_ is immutable else returns `void`.  

### `set_size` _s_ -> _int_  
`s : struct Set`  
Returns the number of elements in _s_.  