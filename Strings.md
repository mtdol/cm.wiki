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

### `string_to_list` _s_ -> _string_ _list_  
`s : string`  
Turns the string _s_ into a list of chars.  
```
> string_to_list:"abcd"
("a", "b", "c", "d";)
```

### `list_to_string` _ss_ -> _string_  
`ss : string list`  
Turns _ss_ into a single string.
```
> list_to_string:{list "a"|"bc"|"d"}
"abcd"
```  

### `char_to_int` _c_ -> _int_  
`c : string`  
Converts _c_ to its Unicode integer representation.  
_c_ must be a single char  
```
-- good
char_to_int "w"
-- good
char_to_int "今"
-- bad
char_to_int "water"
-- bad
char_to_int 3
```

### `int_to_char` _i_ -> _string_  
`i : int`  
Converts Unicode integer _i_ to its string representation.  
_i_ must be in the same range as prescribed by the [racket docs](https://docs.racket-lang.org/reference/characters.html#%28def._%28%28quote._~23~25kernel%29._integer-~3echar%29%29)  

### `string_replace` _str_ _targ_ _rep_ -> _string_  
`str : string, targ : string, rep : string`  
Replaces every instance of _targ_ with _rep_ in string _str_.  
```
> {: string_replace | "abcd" | "b" | "zz"}
azzcd
> {: string_replace | "abcd" | "" | "^"}
^a^b^c^d^
```  

### `format` _str_ _vs_ -> _string_  
`str : string, vs : list`  
Takes a string of form `"~1 ~2 ~3 ~1"` and turns it into `"v1 v2 v3 v1"`.  
Automatically string coerces the members of _vs_.  
```
> {: format | "a~1b~2c~1 | {list 1.0|2.0}}
a1.0b2.0c1.0
```  

### `string_split` _str_ _sep_ -> _string_ _list_  
`str : string, sep : string`  
Splits _str_ by the substring _sep_.  
```
> string_split:"a1bc1d1":"1"
("a", "bc", "d", "";)
> string_split:"a\\bc\\d":"\\"
("a", "bc", "d";)
```

### `string_trim` _str_ -> _string_  
`str : string`  
Removes whitespace (`\s` in regex) from the beginning and end of _str_.  
```
> string_trim:" ab c\td\t "
"ab c\td"
```