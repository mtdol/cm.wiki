# Imports

## Macros

### `#:import` `space` _files_
Imports a list of files where files is of the form:  
```
"file1", "file2", ...
```
Examples:  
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

"Lazy Import" means that the given files are not actually loaded, and that rather references to the desired  
variables are mapped instead.  

_args_ is of the form:
```
"filename" -> (var|type|macro) label, (var|type|macro) label2, ...
```
where `var` corresponds to a variable, `type` to a `typedef` type, and `macro` to a macro.  

Example:  
```
#:lazy_import "std.cm" -> var add1, type S, macro list
```

The `label` should be surrounded in quotes if it contains a `,` to escape it:  
```
-- wrong
#:lazy_import "file.cm" -> macro ,,, , var f
-- correct
#:lazy_import "file.cm" -> macro ",,,", var f
```