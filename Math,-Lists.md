# std.cm -> Math, Lists

## Macros

### `number{}` `{}`  
Yields `{list "int" | "float"}`.  
Intended for use with `types`.  
```
\types {number} x -> pos?:x.
```

## Basics

### `number?` _v_ -> _bool_  
`v : any`  
Returns `true` if _v_ is an int or float else `false`.   

### `func.add` _n1_ _n2_ -> _int_ | _float_  
`type n1 = n2 : int | float`  
_n1_ + _n2_.  

### `func.sub` _n1_ _n2_ -> _int_ | _float_  
`type n1 = n2 : int | float`  
_n1_ - _n2_.  

### `func.mult` _n1_ _n2_ -> _int_ | _float_  
`type n1 = n2 : int | float`  
_n1_ * _n2_.  

### `func.div` _n1_ _n2_ -> _float_  
`n1 : float, n2 : float`  
_n1_ / _n2_.  

### `func.exp` _n1_ _n2_ -> _int_ | _float_  
`type n1 = n2 : int | float`  
_n1_ ^ _n2_.  

### `func.and` _b1_ _b2_ -> _bool_  
`b1 : bool, b2 : bool`  
_b1_ and _b2_.  

### `func.or` _b1_ _b2_ -> _bool_  
`b1 : bool, b2 : bool`  
_b1_ or _b2_.  

### `func.xor` _b1_ _b2_ -> _bool_  
`b1 : bool, b2 : bool`  
_b1_ xor _b2_.  

### `func.not` _b_ -> _bool_  
`b : bool`  
not _b_.  

### `func.append` _xs_ _ys_ -> _list_  
`xs : list, ys : list`  
_xs_ `++` _ys_.  

### `add1` _n_ -> _int_ | _float_  
`n : int | float`  
_n_ + 1.  

### `sub1` _n_ -> _int_ | _float_  
`n : int | float`  
_n_ - 1.  

### `neg` _n_ -> _int_ | _float_  
`n : int | float`  
\- _n_.  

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

### `func.int?` _v_ -> _bool_  
`v : any`  
Asks `int? v`.  

### `func.float?` _v_ -> _bool_  
`v : any`  
Asks `float? v`.  

### `func.bool?` _v_ -> _bool_  
`v : any`  
Asks `bool? v`.  

### `func.string?` _v_ -> _bool_  
`v : any`  
Asks `string? v`.  

### `func.list?` _v_ -> _bool_  
`v : any`  
Asks `list? v`.  

### `func.pair?` _v_ -> _bool_  
`v : any`  
Asks `pair? v`.  

### `func.eof?` _v_ -> _bool_  
`v : any`  
Asks `eof? v`.  

### `func.void?` _v_ -> _bool_  
`v : any`  
Asks `void? v`.  

### `func.fun?` _v_ -> _bool_  
`v : any`  
Asks `fun? v`.  

### `func.struct?` _label_ _v_ -> _bool_  
`label : string, v : any`  
Asks `struct? (var label) v`.  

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

### `func.head` _v_ -> _any_  
`v : pair`  
Gets the `head` of _v_.  

### `func.tail` _v_ -> _any_  
`v : pair`  
Gets the `tail` of _v_.  

### `car` _v_ -> _any_  
`v : pair`  
Gets the `head` of _v_.  

### `cdr` _v_ -> _any_  
`v : pair`  
Gets the `tail` of _v_.  

## list questions

### `homogeneous_list?` _vs_ -> _bool_  
`vs : any`  
Returns `true` if _vs_ is a list where all elements are of the same type, else `false`.  

### `list_of_type?` _vs_ _typ_ -> _bool_  
`vs : any, typ : string`  
Returns `true` if every element of _vs_ is of type _typ_, else `false`.  

### `int_list?` _vs_ -> _bool_  
`vs : any`  
Returns `true` if every element of _vs_ is of type `int`, else `false`.  

### `float_list?` _vs_ -> _bool_  
`vs : any`  
Returns `true` if every element of _vs_ is of type `float`, else `false`.  

### `string_list?` _vs_ -> _bool_  
`vs : any`  
Returns `true` if every element of _vs_ is of type `string`, else `false`.  

### `bool_list?` _vs_ -> _bool_  
`vs : any`  
Returns `true` if every element of _vs_ is of type `bool`, else `false`.  

### `fun_list?` _vs_ -> _bool_  
`vs : any`  
Returns `true` if every element of _vs_ is of type `fun`, else `false`.  

## List Utils

### `compose` _fs_ -> _fun_  
`fs : fun list`  
Turns `compose : {list f1|f2|...|fn}` into `\x -> f1 : (f2 : (... : (fn : x)))`.  
```
> (compose : {list add1|add1}) : 3
5
> (compose : {list add1|neg|sub1}) : 3
-1
```


### `map` _f_ _vs_ -> _list_  
`f : fun, vs : list`  
Applies _f_ onto every element of _vs_.  
```
map : add1 : {list 1|2|3|4|5}
(2, 3, 4, 5, 6;)
```

### `filter` _f_ _vs_ -> _list_  
`f : fun, vs : list`  
Returns a list where only the elements when applied onto _f_ return `true`.  
```
filter : odd? : {list 1|2|3|4|5}
(1, 3, 5;)
```

### `zip` _xs_ _ys_ -> _list_  
`xs : list, ys : list`  
`(x1, x2, x3, ...;), (y1, y2, y3, ...;) -> ((x1, y1), (x2, y2), (x3, y3), ...;)`  
```
zip : {list 1|3} : {list 2|4}
((1, 2), (3, 4);)
```

### `partition` _f_ _vs_ -> _list_  
`f : fun, vs : list`  
Returns a list of 2 lists where the first one is where `f : v` is `true` and the other  
where `f : v` is `false`.  
```
partition : odd? : {list 1|2|3|4|5}
((1, 3, 5;), (2, 4;);)
```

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

### `reverse` _xs_ -> _list_  
`xs : list`  
Reverses the elements of _xs_.   

### `append` _lsts_ -> _list_  
`lsts : list list`  
Takes a list of lists and compresses them into a single list.  
```
> {: append | {list {list 1}|{list 2|3}}}
(1, 2, 3;)
> {: append | {list {list}|{list 2|{list 3|4}}}}
(2, (3, 4;);)
```    

### `flatten` _lsts_ -> _list_  
`lsts : list`  
Takes a list and flattens all sublists into a single list.  
```
> {: flatten | {list {list 1}|{list 2|3}}}
(1, 2, 3;)
> {: flatten | {list {list}|{list 2|{list 3|4}}}}
(2, 3, 4;)
```    

### `range` _n1_ _n2_ -> _list_  
`n1 : int, n2 : int`  
Returns a list of integers `[n1 n2)`  
```
> {: range | 0 | 3}
(0, 1, 2;)
> {: range | 1 | -2}
(1, 0, -1;)
```    

### `foldl` _f_ _acc_ _vs_ -> _list_  
`f : (any, any -> any), acc : any, vs : list`  
Applies each _v_ in _vs_ to _f_ in order left to right, taking the result of `{: f | v | acc}`  
as the next value of _acc_.    
```
> {: foldl | \elem, acc -> acc - elem | 0 | {list 1|2|3}}
-6
> {: foldl | \elem, acc -> elem + 1, acc | () | {list 1|2|3}}
(4, 3, 2;)
```    

### `foldr` _f_ _acc_ _vs_ -> _list_  
`f : (any, any -> any), acc : any, vs : list`  
Similar to `foldl` except the elements in _vs_ are taken from right to left.   
```
> {: foldr | \elem, acc -> acc - elem | 0 | {list 1|2|3}}
-6
> {: foldr | \elem, acc -> elem + 1, acc | () | {list 1|2|3}}
(2, 3, 4;)
```    

### `ormap` _f_ _vs_ -> _bool_  
`f : (any -> bool), vs : list`  
Returns `f:v1 or f:v2 or ...`     
```
> {: ormap | odd? | {list 2|3}}
true
```    

### `andmap` _f_ _vs_ -> _bool_  
`f : (any -> bool), vs : list`  
Returns `f:v1 and f:v2 and ...`     
```
> {: andmap | odd? | {list 2|3}}
false
```    

### `member` _elem_ _vs_ -> _list_ | _bool_  
`elem : any, vs : list`  
If _elem_ is a member of _vs_ then returns the rest of the list after  
the first instance of _elem_.  
If _elem_ is not present, then returns `false`.   
```
> {: member | 2 | {list 2|3}}
(3;)
> {: member | 3 | {list 2|3}}
()
> {: member | 4 | {list 2|3}}
false
```    

### `member?` _elem_ _vs_ -> _bool_  
`elem : any, vs : list`  
If _elem_ is a member of _vs_ then returns `true` else `false`.  
```
> {: member? | 2 | {list 2|3}}
true
> {: member? | 3 | {list 2|3}}
true
> {: member? | 4 | {list 2|3}}
false
```    

### `remove` _elem_ _vs_ -> _list_  
`elem : any, vs : list`  
Removes all instances of _elem_ from _vs_.  
```
> {: remove | 2 | {list 2|3}}
(3;)
> {: remove | 2 | {list 2|3|2}}
(3;)
> {: remove | 4 | {list 2|3}}
(2, 3;)
```    

### `build_list_range` _n1_ _n2_ _f_ -> _list_  
`n1 : int, n2 : int, f : (int -> any)`  
Builds a list by applying each element in `[n1 n2)` onto _f_.  
```
> {: build_list_range | 2 | 5 | odd?}
(false, true, false;)
```    

### `build_list` _n_ _f_ -> _list_  
`n1 : int, f : (int -> any)`  
Builds a list by applying each element in `[0 n)` onto _f_.  
```
> {: build_list | 5 | odd?}
(false, true, false, true, false;)
```   

### `index_where` _vs_ _f_ -> _int_ | _bool_  
`vs : list, f : (any -> bool)`  
Returns the first index where `f:v` returns `true`.  
If no such index exists, then returns `false`.  

### `index_of` _vs_ _elem_ -> _int_ | _bool_  
`vs : list, elem : any`  
Returns the first index where `v == elem`.  
If no such index exists, then returns `false`.  

### `last` _vs_ -> _any_ | _error_  
`vs : list`  
Returns the final element of _vs_.  
If _vs_ is an empty list, then a `CONTRACT` exception is raised.  

### `list_update` _vs_ _is_ _updater_ -> _list_  
`vs : list, is : ? int_list?, updater : (any -> any)`  
Returns a list exactly the same as _vs_ except every _v_ corresponding to an index _i_  
from _is_ is updated with _updater_.  

### `list_set` _vs_ _is_ _elem_ -> _list_  
`vs : list, is : ? int_list?, elem : any`  
Returns a list exactly the same as _vs_ except every _v_ corresponding to an index _i_  
from _is_ is set to _elem_.  

### `count` _vs_ _f_ -> _int_  
`vs : list, f : (any -> bool)`  
Returns the number of elements in _vs_ where _f_ yields `true`.  

### `duplicates?` _vs_ -> _bool_  
`vs : list`  
Returns `true` if _vs_ contains duplicate elements, else `false`.  

### `remove_duplicates` _vs_ -> _list_  
`vs : list`  
Returns _vs_ except with all duplicate elements removed.    

### `sort` _f_ _vs_ -> _list_  
`(any -> (int | float)), vs : list`  
Sorts _vs_ by _f_ with the 'quicksort' algorithm.  
_f_ takes in any value and returns either an `int` or a `float`.  
```
> sort : value : {list 2|3|1}
(1, 2, 3;)
> sort : abs : {list -2|3|1}
(1, 2, 3;)
> sort : char_to_int : (string_to_list:"fred")
("d", "e", "f", "r";)  
```

### `shuffle` _vs_ -> _list_  
`vs : list`  
Returns a (pseudo) randomly shuffled version of _vs_.  

### `sample` _n_ _vs_ -> _list_  
`n : int, vs : list`  
Returns _n_ items from _vs_ randomly sampled without replacement.  