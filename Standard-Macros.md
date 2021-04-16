## std.cm -> Macros
### `empty{}` `{}`  
Empty macro, yields nothing.
```
> 1 + {empty} 2
3
```

### `--{}` `{REST} | {}`  
Inline comment. Discards the given arguments.
```
> 1 + {-- I will be discarded} 2
3
```

### `flatten{}` `{v|REST} | {v} | {}`  
Takes the arguments given and spits them back out.
```
> {flatten 1 + | 2}
3
```

### `vari{}` `{op|v|REST} | {op|v}`  
Applies the infix operator `op` to every given argument.
```
-- (1) - (2 - 4) - (3 * 2)
> {vari - | 1 | 2 - 4 | 3 * 2}
-3
```

### `list{}` `{v|REST} | {v} | {}`  
Returns a list constructed of the given elements.
```
> {list}
()
> {list 1}
(1;)
> {list 1 + 2 | "c"$"d"}
(3, "cd";)
```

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

### `@{}` `{v|REST} | {v} | {}`    
Prints all of the arguments and then yields `void`.

### `:{}` `{f|REST} | {f}`    
Applies all of the given arguments onto _f_ in order.
```
> {: range | 0 | 4}
(0, 1, 2, 3;)
```

### `defcheck{}` `{guard|var}`    
Only defines if the given var is defined else returns void.
```
> {defcheck int | x} := 4
> x
4
> {defcheck dynamic | x} := 3
> x
4
```

### `when{}` `{guard|result}`    
Only runs the _result_ if the guard evaluates to `true` else yields `void`.
```
> {when true | 5}
5
-- yields void
> {when false | 5}

```

### `unless{}` `{guard|result}`    
Only runs the _result_ if the guard evaluates to `false` else yields `void`.
```
-- yields void
> {unless true | 5}

> {unless false | 5}
5
```

### `let{}` `{var|val|REST} | {var|val}`    
Multi-argument let.
```
> {let x | 5 | y | 3} in x + y
8
```