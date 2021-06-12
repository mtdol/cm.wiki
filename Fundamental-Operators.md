# Fundamental Operators

## Basic

### `\` _guard_ _label_ `->` _e_ -> fun  
`guard : guard_expr, label : variable, e : expr`  
Returns an anonymous function.  
```
> (\x -> x + 1):5
6
> def add1 := \x -> x + 1
> add1
lambda
> add1:3
4
```  

Multiple lambdas can be chained together with `,`
```
> (\x,y,z -> x - y - z):3:4:5
-6
> -- equivalent
> (\x -> \y -> \z -> x - y - z):3:4:5
-6
```

### `def` _pattern_ `:=` _v_ -> any
`pattern : match_expr, v : any`  
Creates a global binding from the labels in pattern to the elements of _v_.   
If a label is already bound, then `def` creates a fresh binding.  

Returns the value of _v_.  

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

`def` may also match patterns:
```
> def x,y,z := 2,3,4
2
> x,y,z
(2, 3, 4)
```

The binding produced by `def` will be unique for each module that imports it;  
this means that multiple files can import a def binding from a file and modify it without  
interfering with each other.  

```
-- `a.cm`
> def a := 5
```
```
-- `b.cm`
#:import "a.cm"
> a
5
> set a := 7
> a
7
```
```
-- `c.cm`
#:import "a.cm"
> a
5
> set a := 2
> a
2
```

### `set` _pattern_ `:=` _v_ -> any  
`pattern : match_expr, v : any`  
Assigns a new value to the labels in the _pattern_ without creating a new reference.  

This is useful if you want to change the value of a variable in another file  
without destroying the reference in the current module-space.  

Returns the value of _v_.  

`set` may match patterns.  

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

### `static` _pattern_ `:=` _v_ -> any  
`pattern : match_expr, v : any`  
Creates shared mutable references.  

`static` may match patterns.  

`static` will only define a _label_ once; a label will not be remapped when a file is rerun.  

`static` always returns `void` when run.  

Files that import a static variable will get a reference to it and can  
modify the reference using the `set` variable, causing changes that will persist  
when other modules access the variable.  

```
-- a.cm
> static x := 5
```
```
-- b.cm
#:import "a.cm"
> x
5
> set x := 7
> x
7
```
```
#:import "a.cm"
-- c.cm
> x
7
```


### `let` _pattern_ `:=` _v_ in _e_ -> any  
`pattern : match_expr, v : any, e : expr`  
Matches patterns in _v_ and binds them to labels that are used as local variables  
when computing _e_.    
```
> let x := 3 in x + 1
4
```

`let` may also match patterns:
```
> let {list x|y} := 1,2; in x - y
-1
```

### `param` _pattern_ `:=` _v_ in _e_ -> any  
`pattern : match_expr, v : any, e : expr`  
Creates a parameter.  

The difference between `param` and `let` is that the parameter will continue to apply,  
even when inside of the application of a function.  
```
> defun f () := y + 1
> :>f
UNDEFINED: Var y has not yet been defined.
> let y := 3 in :>f
UNDEFINED: Var y has not yet been defined.
> param y := 3 in :>f
4
```

Additionally, unlike `def` and similar to `let`, `param` bindings are only valid within their own scope.  
The parameter will only have its value within the scope defined by the `in`.  

The order of evaluation when determining the value of a variable is:
1. Check local context
2. Check global context
3. Check parameters

So the following examples yield:
```
> let x := 3 in param x := 2 in x
3
> def x := 4
> param x := 2 in x
4
```

also `param` may match patterns:
```
> param {list x|y} := 1,2; in x - y
-1
```

### `get_param` _label_ -> any  
`label : variable`  
Explicitly references the given parameter.  
Raises an `UNDEFINED` exception if the parameter cannot be found.  
```
> def x := 3
> param x := 2 in x
3
> param x := 2 in get_param x
2
> let x := 4 in param x := 2 in x
4
> let x := 4 in param x := 2 in get_param x
2
```  


### `defun` _func_label_ (_guard_ _arg_label_, ...) `:=` _e_ -> fun  
`guard : guard_expr, func_label : variable, arg_label : variable, e : expr`  
Creates a named function and binds it globaly.  
_func_label_ is the name and the _arg_labels_ are the arguments.  
The name of the function is used when debugging, and effects the to_string.  
```
> defun sub3 (int x, int y, int z) := x - y - z
> sub3
function sub3
> sub3:3:4:5
-6
```

### `letrec` _func_label_ (_guard_ _arg_label_, ...) `:=` _body_e_ `in` _in_e_ -> _any_  
`guard : guard_expr, func_label : variable, arg_label : variable, body_e : expr, in_e : expr`  
Creates a named function as a parameter.  
Unlike with `let`, the function can refer to itself, allowing recursion and mutual recursion.  
Since the function created is a parameter, it can be referenced with `get_param`.  

The parameterized function is auto `let` bound in the `in` expr for convenience.  

```
letrec `func_label` `args` :=
  `body_e`
in 
  `in_e`//
```
is equivalent to:  
```
param `func_label` := 
  \ `args` ->
   `body_e` 
in 
  let `func_label` := get_param `func_label` 
  in
    `in_e`//
```
except that `letrec` names its function for debug purposes similar to `defun`.  


Examples:  
```
-- prints 4 3 2 1
letrec f (int x) :=
  | x = 0 -> void
  else f:(@ sub1:x)
in f:4//

-- prints 1, -2, 3, -4
letrec print_pos (list vs) :=
  match vs
  | () -> void
  | v, vs -> (@v) comma print_neg:vs
  end
in letrec print_neg (list vs) :=
  match vs
  | () -> void
  | v, vs -> (@ -v) comma print_pos:vs
  end
in
  print_pos:{: range | 1 | 5}//
```

### `letaux` _func_label_ (`|` _guard_ _arg_label_ `:=` _arg_e_) ... `in` _in_e_ -> _any_  
`guard : guard_expr, func_label : variable, arg_label : variable, arg_e : expr, in_e : expr`  
Creates a named function with every parameter's initial value set to the corresponding _arg_e_.  

```
letaux f
| list vs := {list 1|2|3}
| list acc := {list}
in
  match vs
  | () -> reverse:acc
  | v, vs -> f:vs:(v+1, acc)
  end//
```
is short-hand for:
```
letrec f (list vs, list acc) :=
  let f := get_param f in
  match vs
  | () -> reverse:acc
  | v, vs -> f:vs:(v+1, acc)
  end
in
  f:{list 1|2|3}:{list}//
``` 

## Conditional

### `then` _a1_ -> any  
`a1 : any`  
Yields _a1_.  

Only usable in `if` expressions.  

### `else` _a1_ -> any  
`a1 : any`  
Yields _a1_.

Only usable in `case` or `if` expressions.   

### `if` _a1_ _a2_ _a3_ -> any  
`a1 : any, a2 : then, a3 : else`  
if _a1_ then _a2_ else _a3_.  
```
> if true then 1 else 2
1
> if false then 1 else 2
2
```

### `|` _a1_ `->` _a2_ _a3_ -> any  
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

## Match operators

### `match` _v_ _a1_ ... `end`  
`v : any, a1 : case`  
Match expression.  
Matches a number of `case`s where the left hand side of the case  
is an expression to match against _v_.  

```
-- yields "its an int: 3"
match 3
| float a -> a + 1.0
| string a -> a $ ", cool"
| int a -> "its an int: " $ a
end

-- yields "1b3.0"
match {list 1|"b"|3.0}
| a, int b, c; -> b * 2
| a, string b, c; -> a $ b $ c
end
```

### `when` _expr1_ _expr2_ -> _any_  
_opdata:_ `0, infix`  
`expr1 : match_expr, expr2 : bool`  
Match operator.  
Only matches when _expr2_ evaluates to `true`.  
Can only be used in match exprs.  
```
> match 3 | a when even?:a -> a - 1 | a when odd?:a -> a + 1 end
4
```

### `?` _label_ _func_ -> _any_  
_opdata:_ `7, prefix`  
`label : variable, func : (any -> bool)`  
Match operator.  
Guard operator.    
Only matches when a value applied onto _func_ evaluates to `true`.  
Can only be used in match exprs and guard exprs.  
```
> match 3 | ? a even? -> a - 1 | ? a odd? -> a + 1 end
4
> def ? x odd? := 3
3
> def ? x odd? := 4
CONTRACT: Received type "int" for var x but expected a value matching function odd?.
```

### `...`  
_opdata:_ `0, no_args`  
List match operator. Used only in match-exprs.  
Matches a series of items consed together and returns them as a list.  
```
> match 1,2,3 | a, ... -> a end
(1, 2, 3;)
> match 1,2,3 | a, b, ... -> b, a; end
((2, 3;), 1;)
> match 1,2,3; | a, ...; -> a end
(1, 2, 3;)
> match 1,2,3; | a, ..., b; -> a, b; end
((1, 2;), 3;)
> match 1, (struct S (2,3;)), 4, 5; | a, (struct S (b, ...;)), c, ...; -> a, b, c; end
(1, (2, 3;), (4, 5;);)
```


## Error handling

### `try` _e1_ `catch` _err_ `with` _e2_ -> any  
`e1 : expr, err : variable, e2 : expr`  
Runs _e1_. If an exception is raised, calls _e2_ with the variable _err_ set to  
an error struct of this form:
```
struct Error {list id|msg}
``` 
where `id` is the id of the error and `msg` is the error message.  

_Example:_  
```
-- yields 2
try 
    5.0 / 0.0 
catch err with
    match err
    | struct Error ("GENERIC",msg;) -> 1
    | struct Error ("CONTRACT",msg;) -> 2
    | struct Error (_,msg;) -> 3
    end//
```

## Looping

### `while` _e1_ `do` _e2_ -> void  
`e1 : (expr -> bool), e2 : expr`  
Runs _e2_ as long as _e1_ evaluates to `true`.  

```
def x := 0//
-- prints 1 2 3 4
while x < 5 do
  @ def x := x + 1//
-- prints 5
@ x
```

### `foreach` _e1_ in _e2_ `do` _e3_ -> void  
`e1 : match_expr, e2 : (expr -> list), e3 : expr`  
Matches _e1_ against list expression _e2_ and then runs _e3_, each time consuming more elements from _e2_.  
```
> foreach x in {list 1|2|3} do @x+1
2
3
4
> foreach x,y in {list 1,2|2,3|3,4} do @ x + y
3
5
7
```