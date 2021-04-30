# Imports

## Macros

### `#:import` `space` _files_
Imports a list of files where files is of the form:  
```
"file1", "file2", ...
```
_Example:_  
```
#:import "std_lib::std.cm", "examples::basic/example.cm"
```

### `#:import:` _prefix_ `space` _files_
Imports a list of files and prefixes variables with _prefix_:  
```
#:import:std_ "std_lib::std.cm"
-- function from std.cm
std_add1:2//
```

### `#:lazy_import` _args_
Lazy imports variables, types, and macros from _args_.  

`lazy_import` can be done to avoid import cycles as it does not actually load the given file  
and rather maps references from an already imported file.  

_args_ is of the form:
```
"filename" -> (var|type|macro) label, (var|type|macro) label2, ...
```
where `var` corresponds to a variable, `type` to a `typedef` type, and `macro` to a macro.  

_Example:_  
```
#:lazy_import "std.cm" -> var add1, type S, macro list
```

The `label` should be surrounded in quotes if it contains a `,` or `->` to escape it:  
```
-- wrong
#:lazy_import "file.cm" -> macro ,->,, , var f
-- correct
#:lazy_import "file.cm" -> macro ",->,,", var f
```

### `#:lazy_import:` _prefix_ `space` _args_
Lazy imports variables, types, and macros from _args_, prefixing them with `prefix`.  

_Example:_  
```
#:lazy_import:std_ "std.cm" -> var add1, type S, macro list
-- stuff from `std.cm`
std_add1:3//
struct std_S ()//
{std_list 1|2}//
```

## Functions

### `load` _args_  -> void  
_opdata:_ `7, prefix`  
`args : string list`  
Dynamic load.  

match _args_  
| `{list string prefix | string module_string}` ->  
converts `module_string` into a filename, and imports it with the given `prefix`  

_Example:_
```
> load {list "std."|"std_lib::std.cm"}
> std.add1:3
4
```