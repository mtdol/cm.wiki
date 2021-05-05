# std.cm -> Iterators, Generators

## Generators

### `gensym` _prefix_ -> _string_  
`prefix : string`  
Generates a string with the given _prefix_ that has not been generated before.  
```
> gensym:"a"
a0
> gensym:"a"
a1
> gensym:"abc"
abc2
```

### `gen_undefined` _prefix_ _module_ -> _string_  
`prefix : string, module : string`  
Generates a string with the given _prefix_ that is undefined in _module_ if used as a variable.  
```
> def a0 := 1
> def a1 := 1
> def label := gen_undefined:"a":{current_module}
> label
a2
> def var label := 4.
> var label
4
```

## Iterators

### `iter{}` `{a}`  
Asks `not eof? (a)`.  
Signals the end of iteration.  

### `iter` _delta_ -> _any_  
`delta : (any -> any)`  
If the iterator is active then iterates with _delta_ else returns `eof`.  
```
> iter_init:3
3
> iter:add1
4
> iter:add1
5
> :>iter_get
5
> :>iter_term
eof
> iter:add1
eof
> :>iter_get
5
```

### `iter_init` _val_ -> _any_  
`val : any`  
Opens the iterator and sets its initial value to _val_.  

### `iter_open?` () -> _bool_   
Asks if the iterator is open.  

### `iter_get` () -> _any_    
Gets the current value of the iterator.  

### `iter_set` _val_ -> _any_   
`val : any`  
Sets the iterator to _val_.  

### `iter_term` () -> _eof_   
Closes the iterator and returns `eof`.  

## Implemented Iterators

### `iter_range` _n1_ _n2_ -> _int_
`n1 : int, n2 : int`
Iterates over the given range, returning the next value in the sequence  
every time it is called.  
```
> {: iter_range | 2 | 5}
2
> {: iter_range | 2 | 5}
3
> {: iter_range | 2 | 5}
4
> {: iter_range | 2 | 5}
eof
> {: iter_range | 2 | 5}
2
----------------
> while {iter {: iter_range | 2 | 5}} do @ :>iter_get
2
3
4
```