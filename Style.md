# Language style and restrictions

## Variables
Variables must match the regex: `^[a-zA-Z_][a-zA-Z0-9_\\.]*[?!]?$`  

In other words, every variable must start with a letter or underscore,  
may be alphanumeric, may feature `.` and `_`, and may end in either `?` or `!`. 

`_` at the beginning of a variable (such as `_a`) indicates a private variable.  
This means that this variable will only be available in the current module  
(this is not just stylistic, this is enforced by the language!)  

`?` is used for variables that return `bool`;  
for example `odd?` or `item_removed?`.  

`!` is used for variables indicating functions that have side effects and return `void`;  
for example `defun add1! (string id) := (set var id := var id + 1) comma void`.  

Additionally, no variable can be a reserved keyword or an operator.  
The reserved keywords are located in `core/reserved-keywords.rkt`.  

## Indentation, formating
`std.cm` provides a fairly reasonable idea of what the language should look like.  

The language should ideally be typed at an indentation level of 2 spaces per tab.  
Tabbing should be used for operands that have been pushed onto the next line.  
```
defun appxf (int x, fun f) :=
  let v := x + 1 in
    f:v//
```

The cases beneath a `match` operator should be written in alignment with the operator above:  
```
match 3
| ? _ is_int? -> "int"
| ? _ is_bool? -> "bool"
| _ -> "other"
end
```

For macros, ideally the `|` used to separate arguments should go at the beginning of the line.  
The `|` can either touch arguments, or it can be spaced out evenly.  
```
{: map
  | add1
  | {list 1|2|3}}
```

For the `%` macro (or any macro if convenient) the arguments  
can be the same indentation level as the macro label.  
```
{%
  @ 1
| @ 2
| @ "that's all"
}
```