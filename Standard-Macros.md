## std.cm -> Macros
### `empty{}` `{}`  
Empty macro, yields nothing.

### `list{}` `{v|REST} | {v} | {}`  
Returns a list constructed of the given elements.

### `%{}` `{v|REST} | {v} | {}`  
Code block.  
Executes each given expression and then yields `void`.
```
foreach x in {: range | 2 | 5} do {%
      @ x
    | @ x + 1
    | set y := x
}
```