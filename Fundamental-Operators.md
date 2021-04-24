# Fundamental Operators

### `def` _guard_ _label_ `:=` _v_ -> any
`guard : guard_expr, _label_ : variable, _v_ : any`  
Creates a global binding from _label_ to _v_, as long as _v_ satisfies the _guard_.  
If _label_ is already bound, then `def` creates a fresh binding.  

Returns the value of _v_.  

The _guard_ is optional.   

_Example:_  
```
> def x := 3
3
> x
3
> def int y := 3
3
> def float z := 3
CONTRACT: Received type "int" for var z but expected float.
```

### `set` _guard_ _label_ `:=` _v_ -> any  
`guard : guard_expr, label : variable, v : any`  
Assigns a new value to _v_ without creating a new reference.  

This is useful if you want to change the value of a variable in another file  
without destroying the reference in the current module-space.  

Returns the value of _v_.  

The _guard_ is optional.  

_Example:_  
```
#:import "a.cm"
-- variable in `a.cm`
v//

-- bad, destroys the reference to `v`, meaning that we no longer have access to `a.cm` -> `v`;
-- when other files try to access `v` from `a.cm`, they will get the original value of `v`,
-- not our updated `v` := 3.
def v := 3//

-- changes the value of `v` within the imported `a.cm` module-space, 
-- meaning that all files that access the shared `v`
-- will get the updated value `4`
set v := 4//
```

### `then` _a1_ -> any  
`_a1_ : any`  
Yields _a1_.  

Only usable in `if` expressions.  

### `else` _a1_ -> any  
`_a1_ : any`  
Yields _a1_.

Only usable in `case` or `if` expressions.   

### `if` _a1_ _a2_ _a3_ -> any  
`_a1_ : any, _a2_ : then, _a3_ : else`  
if _a1_ then _a2_ else _a3_.  
```
> if true then 1 else 2
1
> if false then 1 else 2
2
```

### `|` _a1_ `->` _a2_ _a3_ -> any
_aliases:_ `case`  
`a1 : bool, a2 : any, a3 : case | else`  
Case expression.  

If _a1_ then _a2_ else _a3_,  
where _a3_ is either another `case` expression, or an `else` expression.  
```
defun f (int n) :=
  | n > 0 -> "pos"
  | n < 0 -> "neg"
  else "zero"//
```

### `cond` _a1_ -> any  
`a1 : case`  
Wrapper around the `case` expression.  
Not necessary, only stylistic.  
```
defun f (int n) :=
  cond
  | n > 0 -> "pos"
  | n < 0 -> "neg"
  else "zero"//
```