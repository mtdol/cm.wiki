# Language style and restrictions

## Variables
Variables must match the regex: `^[a-zA-Z_][a-zA-Z0-9_\\.]*[?!]?$`  

In other words, every variable must start with a letter or underscore,  
may be alphanumeric, may feature `.` and `_`, and may end in either `?` or `!`.  

`?` is used for variables that return `bool`;  
for example `odd?` or `item_removed?`.  

`!` is used for variables indicating functions that have side effects and return `void`;  
for example `defun add1! (string id) := (set var id := var id + 1) comma void`.  