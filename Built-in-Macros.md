# Built-in Macros

### `ifdef{}` `{a|b|c}`
If macro `a` is defined, then applies `b` else `c`.  
`a` must be presented in string format.  
```
#:def:x{} {empty}
> {ifdef "x"|1|2}
1
> {ifdef "y"|1|2}
2
```

### `string{}` `{a}`
Turns every token in `a` into a single space separated string.  
```
> {string x}
"x"
> {string -x}
"minus x"
```

### `current_module{}` `{}`
Returns a string representing the current module id.  

### `->module_id{}` `{a}`
Converts the given string into a module id using the package system.  
```
> {->module_id "std_lib::std.cm"}
/home/myuser/cm/std_lib/std.cm
```  