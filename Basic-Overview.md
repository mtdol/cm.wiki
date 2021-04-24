# Basics
`cm` is a functional language with procedural characteristics.

## Language form
Substitute expr for any expression.

All statements must end in the "dot" operator:
Additionally `//` can be used as a more visible version of dot.
```
-- Invalid
let x := lam n := n + 1 in x:1
-- Valid
let x := lam n := n + 1 in x:1.
-- Valid
let x := lam n := n + 1 in x:1//
```

Comments occupy a single line and are written as `--`.
Inline comments can be written with the `{--}` macro.
```
-- line comment
1 + {-- inline comment} 2
```

`{` and `}` within the inline comment must be escaped with `\`.
```
{-- these \{ characters \} are escaped}
```

## Value Types
The fundamental values are `int`, `float`, `bool`, `string`, `pair` (cons), `list`, `null`, `fun` (lambda), `struct`, `void`, and `eof`.

### Int

`int` are merely positive and negative integers such as `1` `30` and `-458`.  

### Float

`float` are like `int` but have a `.` followed by another `int`, ie. `3.0` `4.5` and `-76.386`.
Floats must feature a `.`.  

### Bool

`bool` are the values `true` and `false`.  
The logical operators such as `and` and `not` operate on `bool`.   

### String

`string` are written with two double-quotes like `"str"`.  

`string` can contain `"` as long as they are prefixed with `\`.  
For example: `"string \"within\" a string"`.  

`\n` is used within `string` to represent a newline.  

### Pair

`pair` are created with the `,` operator.  
They have a head and a tail that can be referenced with the \` and ~ operator respectively.  

### List

`list` are `pair` that eventually end in the value null `()`.  
```
-- a non-list pair
1,2,3
-- a list pair
1,2,()
```

### Void

`void` indicates the lack of meaningful computation.  
Many operations like `write_string` and `while` produce `void` as a result.  

### EOF

`eof` indicates the end of a stream.  

### Fun

Lambdas are anonymous functions and are created with the `lambda` keyword and are discussed later.  

### Struct

Structs are created with the `struct` keyword and are used to create new data-types.  
Structs are discussed later.  


## Basics and Assignment
`def` is used to create global variables.
```
> def x := 3.
> x.
3
```

Private variables are declared with a leading underscore:
```
def _x := 3.
```
Private variables are only accessible in the module that they were declared.  

Accessing variables before they have been defined yields an error:
```
> x.
UNDEFINED: Var x has not yet been defined.
```

Local bindings can be created with the `let` keyword.
```
> let x := 5 in x + 3.
8
```

Local bindings replace global bindings in local scope:
```
> def z := 7.
7
> let z := 4 in z.
4
> z.
7
```




Bindings can be guarded, but will only be guarded for their first assignment
```
> def int x := 3.0.
CONTRACT: Received type float for var x but expected int.
> def int x := 3.
> x.
3
> def x := "hello".
> x.
hello
```

The guards are `int` `bool` `string` `float` `fun` `pair` `list`  
Additionally there are type questions available:  
`int?` `bool?` `string?` `float?` `fun?` `pair?` `list?` `null?` `void?` `eof?`
```
> int? 4.8.
false
> list? null.
true
```

### Local Recursive Vars
To create a local recursive function, use a global binding of the following form:
```
defun _id_ args := ...
-- or alternatively
def _id_ := lambda args := ...
```

For example:
```
let get_last :=
    defun _get_last_ n := match n | () -> () | h, () -> h | h,t -> _get_last_:t end  
in 
    -- prints 3
    @ get_last:(1,2,3;).
```

Variables of this form can be thought of as "local private" and should only be used in this manner.


## cond
`cond` and `match` both make use of the `case` keyword (also written `|`.)

`cond` is used to provide a generalized `if` expression with an arbitrary number of conditions:
```
> cond case false -> "wrong" case 3 = 4 -> "also wrong" else "I guess I will have to do.".
I guess I will have to do.
```
Every cond expr must end in an else clause that will be run if all other cases turn out to be false.

The `cond` keyword is technically optional
```
def odd? := lam int n :=
| n % 2 = 0 -> false
else true.

-- prints "true"
@ odd?:3.
```
## match

`match` is designed to pattern match results of computations, namely structs, values, and pairs.
`match` uses cases in its body and is terminated with the `end` keyword:
```
def get_str := lam int i :=
    match i
    | 0 -> "zero"
    | 1 -> "one"
    | 2 -> "two"
    | _ -> "other number"
    end.
```

The `_` symbol is used as a wildcard.
Variables can also be used with or without guards:
```
> match 3,4; | float a, float b; -> a + b | int a, int b; -> a - b end.
-1
```

The `when` keyword can be used to add extra conditions to a match case
```
> match 5 | int a when pos?:a -> -a | int a when not (pos?:a) -> 2*a end.
-5
> match -5 | int a when pos?:a -> -a | int a when not (pos?:a) -> 2*a end.
-10
```

The `?` keyword can be used to add a custom guard to a given match variable.  
```
> match 5 | ? a pos? -> -a | ? a (lambda x := not (pos?:x)) -> 2*a end.
-5
> match -5 | ? a pos? -> -a | ? a (lambda x := not (pos?:x)) -> 2*a end.
-10
```

The `...` keyword is used to match a series of elements.  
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

## structs
The type of a struct must first be created using the `typedef` keyword.
```
typedef label := list
```

Struct instances can then be created using the `struct` keyword.
```
typedef S := a,b;.
struct S (4,5;).
```

Struct contents can be accessed using the match keyword:
```
> match struct S (4,5;) | struct S (a,b;) -> a + b end.
9
```

Structs can also contain other structs:
```
> match struct S ((struct S (3,2;)),5;) | struct S ((struct S (a,b;)),c;) -> a + b + c end.
10
```

Also you can ask if something is a struct using the `struct?` keyword:
```
> typedef S2 := a;.
> struct? S 5.
false
> struct? S (struct S (5,6;)).
true
> struct? S (struct S2 (5;)).
false
```

Structs can be compared with the "strong equality" operators `==` and `!==`, also known as `eqq` and `neqq`.
```
> struct S (5,6;) == struct S (5,6;).
true
> struct S2 (5;) !== struct S (5,6;).
true
```

## lambdas
Functions can be created with the `lambda` keyword, often shortened to `lam`.
```
-- creates a function that adds one to its argument
lam x := x + 1.
```

Functions are applied to using the `apply` keyword, often shortened to `:`
```
> (lam x := x + 1) apply 2.
3
```

Lambdas can be assigned to variables to be used throughout a program:
```
> def add2 := lam x := x + 2.
> add2:5.
7
```

Lambdas can be constructed without any arguments and then called with any value.
```
def print5 := lam () := (@ 5) comma void.
-- prints 5
print5:().
-- same
print5:2.
```

The keyword `:>` can be used to call a lambda with `()`
```
> :>print5.
5
> :> lam x := null? x.
true
```

Lambdas can be guarded with type notations:
```
def add2 := lam int x := x + 2.
-- contract exception
add2:5.0.
```

Lambdas remember the local context of when they were created:
```
def add_to_3 := 
    let v := 3 in lam x := x + v.
    
-- yields 8
add_to_3:5.
```

Lambdas can be chained together:
```
def add_both := lam x := lam y := x + y.

-- yields a function
add_both:4.
-- yields 6
add_both:4:2.
```

This chaining of lambdas can be simplified with `,`
```
def add_both := lam x, y := x + y.
```

The `defun` keyword can be used to create a named function.  
```
defun var vars := expr
```
The vars operand must be wrapped up in parens if it is any more than a single variable.  


Functions created with `defun` will have a name stored with them unlike `lambda`  
which are anonymous.  
```
> defun addf (int x, int y) := x + y
> def add := lambda int x, int y := x + y
> string addf
function addf
> string add
lambda
```

Examples:
```
defun a1 x := x + 1.
defun a2 (x, y) := x + y.

defun float_a2 
    (types ("int", "float";) x, types ("int", "float";) y) :=
        float x + float y.
        
defun print5 () := (@ 5) comma void.
```

You can check whether something is a function using the `fun?` question and `fun` guard.
```
> fun? lam x := x.
true
> def fun_app := lam fun f, v := f:v.
> fun_app : 3.
CONTRACT: Received type int for var f but expected fun.
> fun_app : (lam x := x - 1) : 3.
2
```

The `appl` (apply list) keyword can be used to use each element of a list as an argument to a function.
```
appl func list
```
for example:
```
> def cat3 := lam x,y,z := x$y$z.

-- equivalent to "C":"B":"A":cat3
> appl cat3 ("A", "B", "C";).
ABC
```

## Types guard
The keyword `types` can be used to allow more complicated and flexible variable guards.
```
types string_list var
```

Examples:
```
> def int x := 5.5.
CONTRACT: Received type float for var x but expected one of (int;).
> def types ("int", "float";) x := 5.5.
5
> def types ("int", "float";) x := "5.5".
CONTRACT: Received type string for var x but expected one of (int, float;).

> typedef S := types ("int","bool";) a, float b;.

> struct S (true,4.5;).
(struct S (true, 4.5;))
> struct S (5.5, 4.5;).
GENERIC: Could not validate struct against type schema: ...
```

## `?` guard
The `?` operator can be used in guard expressions to allow a function to be used to guard a variable.  
The syntax is as follows:
```
? var function
```
The function must take one argument and return a `bool` value.  
An exception will be thrown if the argument supplied to the variable yields false  
when applied onto the guard function.  

examples:
```
> defun add1_if_odd (? x odd?) := x + 1  
> add1_if_odd:1
2
> add1_if_odd:2
CONTRACT: Received type "int" for var x but expected a value matching function odd?.
> typedef S := ? a odd?, ? b (lambda x := not (odd?:x));
> struct S {list 1|2}
(struct S (1, 2;))
> struct S {list 2|3}
CONTRACT: Could not validate struct against type schema:
...
```

## Error Handling
Errors messages have the following form:
```
id:(space)main message
```

for example:
```
> 5.0 / 0.
CONTRACT: Divide by zero.

> 6
PARSE: No termination of statement.

> error "my error"
GENERIC: my error
```
The id represents the type of error and the message body is to be used in debugging.

### Try Catch
Exceptions can be caught with the try catch syntax:
```
> try 5.0 / 0.0 catch err with 5.0 / 1.0.
5.0
```

The term after `catch` is a variable and can be changed to whatever you wish.
This var represents an error struct of the following format:
```
struct Error {list id | message}
```
For example to match an error:

```
-- yields 2
try 
    5.0 / 0.0 
catch err with
    match err
    | struct Error ("GENERIC",msg;) -> 1
    | struct Error ("CONTRACT",msg;) -> 2
    | struct Error (_,msg;) -> 3
    end.
```

### Error keyword
The keyword `error` can be used to throw an exception.
The keyword either takes a single argument (string) or a list of two elements
where the first is the error id and the second is the base message.

Examples:
```
> error "my message".
GENERIC: my message

> error {list "MY_TYPE" | "my message"}.
MY_TYPE: my message
```

Error IDs are written in all caps with underscore separators.

## Eval
The `eval` keyword allows you to run cm code within cm as a string.
```
eval str
```

To evaluate an expression, use the `evalxp` keyword.
```
evalxp str
```

With `eval`, the result will be a list, where each list element corresponds to a statement.
With `evalxp`, only a value is returned.
```
> evalxp "4 + 1"
5
> eval "4 + 1."
(5;)
> eval "5. 7."
(5, 7;)
```

## Looping
The `while` keyword is used to form a loop.
```
while e1 do e2
```

The while loop will run the body expression e2 as long as the guard expr e1 evaluates to true.
After running e2 for the final time, the while loop will yield `void`.
```
> (def x := 3) comma while x < 7 do @ def x := x + 1.
3
4
5
6
7

```

Additionally there is a `foreach` loop for referencing members of a list, processing them, and yielding `void` when the list is empty.
The syntax is as follows:
```
foreach guard in expr1 do expr2
```
where `guard` is a match expression as expected for the `match` keyword.
```
> foreach x in 1,2,3; do @ x+1.
2
3
4

> typedef S := a,b;.
> foreach struct S (a,b;), n in (struct S (1,2;), 3), (struct S ("a","b";), "c"); do @ n, b, a.
(3, 2, 1)
(c, b, a)

```

## Hashes
The hashmap data type is used to allow constant time referencing of values with arbitrary keys.
A hashmap is created using the `make_hash` keyword.
There are two types of hashmaps: mutable and immutable.
Mutability is set using the argument to the `make_hash` constructor:
```
> make_hash ().
immutable hash
> make_hash ("immutable";).
immutable hash
> make_hash ("mutable";).
mutable hash
```

Mappings are formed with the `hash_set` operator.
For immutable hashes `hash_set` yields another hash with the new mapping added or updated.
For mutable hashes `void` is returned and the mapping is made in the original hash:
```
> hash_to_list : (hash_set (make_hash ("immutable";)) 3 4).
(3, 4;)
> def x := make_hash ("mutable";).
> (hash_set x 3 4).
> hash_to_list : x.
(3, 4;)
```

Hash mappings can be referenced with the `hash_ref` keyword.
```
> hash_ref (hash_set (make_hash ("immutable";)) 3 4) 3.
4
> def x := make_hash ("mutable";).
> (hash_set x 3 4).
> hash_ref 3.
4
```

If a mapping cannot be found then a HASHREF error is raised.
```
> hash_ref x 5.
HASHREF: Could not find key 5 in hash.
```

To subvert this error, the `hash_ref_check` keyword can be used.
```
> hash_ref_check x 5 (lambda v := "sorry, I could not find " $ v $ " in the hash").
sorry, I could not find 5 in the hash
```

To make this change of behavior automatic, the lambda can be passed into the hash constructor.
```
def x := make_hash ("mutable", (lambda v := "sorry, I could not find " $ v $ " in the hash");).
> hash_ref x 5
sorry, I could not find 5 in the hash
```

To ask if a value is a hash, use the `hash?` keyword.
To ask if a value is a mutable hash, use the `mutable_hash?` keyword.
```
> hash? 5.
false
> hash? x.
true
> mutable_hash? x.
true
> mutable_hash? (make_hash ()).
false
```

To get all of the keys (in no particular order) in a hashmap as a list use the `hash_keys` keyword.
To get all of the values in a hashmap as a list use the `hash_values` keyword.
To get the entire hashmap in list format where the list is of form ((key1, value1), (key2, value2), ...;) use the `hash_to_list` keyword
```
> def x := make_hash ("mutable";).
> (hash_set x 3 5) comma (hash_set x true false).
> hash_keys x.
(true, 3;)
> hash_values x.
(5, false;)
> hash_to_list x.
((3, 5), (true, false);)
```

To make hash construction easier there are two utility functions in `std.cm` called `list_to_hash` and `list_to_mutable_hash`
```
> list_to_hash : ((3,5), (true, false);).
immutable hash
> list_to_mutable_hash : ((3,5), (true, false);).
mutable hash
> let h := list_to_hash : ((3,5), (true, false);) in hash_to_list h.
((3, 5), (true, false);)
```

## Index
The `index` keyword is used to reference elements of lists, strings, and hashes.
`index` with one arg means a simple reference
```
> index "abcd" 1.
b
> index (1,2,3,4;) 1.
2
> index (hash_set (make_hash ()) 1 3) 1.
3
```

Index with a list of two elements means a slice (list and string only)
```
> index "abcd" (1,3;).
bc
> index (1,2,3,4;) (1,3;).
(2,3;)
> index (hash_set (make_hash ()) 1 3) (1,3;).
HASHREF: Could not find key (1, 3;) in hash.
```

Index can also be called using the `::` infix keyword:
```
> "abcd"::1.
b
> (1,2,3,4;)::1.
2
> (hash_set (make_hash ()) 1 3)::1.
3
```

## Macros
Macros have two forms: pre-lexing macro definitions, and pre-parsing macro applications.  
Macro defs have two forms: line defs and multi line defs.  
Line macro defs are declared using the `#:` prefix at the beginning of the line.  
Multi line macro defs are declared with `#:<` and terminated with `>:#`.  

Macro defs have two parts: the name and the body. The name is declared just after the `#:` or `#:<`
and features no spaces.  

The macro body is declared just after the name in a single line macro def, and is placed on the lines after the body
in a multi-line macro def.
```
-- single line macro, imports standard lib
#:lang cm

-- same as above, notice that "lang" is the name and "cm" is the body 
#:<lang
cm
>:#
```

### Inline Macros
To declare the schema and body for an inline macro use the following form:
```
#:def:label{args} body

-- multi-line
#:<def:label{args}
body1
body2
...
>:#
```

The args for the macro def can be zero or more, and separated by `|`.  
The names for the vars in the args must match the regex `[a-zA-Z0-9_]+`.  

Inline macros are applied with the following form:
```
-- no args
{label}
-- one arg
{label arg}
-- two args...
{label arg1|arg2}
```


Additional definitions for the same label can be added with the `#:def+` macro declaration.  
When the macro is applied, the definitions are searched in the order they were added until a matching macro schema is found
for the given arguments.
```
#:def:add{a|b} (a) + (b)
#:def+:add{a} (a)

> {add 3|4}
7
> {add 3}
3

#:<def+:add{a|b|c}
a +
    b +
        c
>:#

> {add 2|3|4}
9
```

Macro applications can also be nested:
```
> {add {add 4 | 5} | {add 1}}
10
```

The `|` operator is required to separate macro args within a macro application.  
To escape `|` simply use `\|` instead.
```
> {vari + | \| false -> 1 else 2 | 3}
5
```

When a macro is applied, the args are evaluated first (eager evaluation)  
and are then passed to the macro to be evaluated.  

If a macro is declared in another module, the macro will be evaluated in the context of that module.  
Thus, private macros can be exposed through a public macro in a file.  


### Recursive Macros
The `REST` macro arg can be used to refer to the remaining arguments to the macro application.  
`REST` must be the final argument to the macro def.  
```
-- variadic infix operator
#:def:vari{op|v|REST} (v) op {vari op|REST}
#:def+:vari{op|v} (v)

> {vari -|1}
1
> {vari -|1|2|3}
-4
> {vari -|1|{vari *|3|4}|3}
-14
```


## Operating System
There are a number of features to use or manipulate the system in cm.

`ls` returns the contents of a directory as a list.
```
> ls ".".
(f.txt, dr, a.c;)
> -- we can use the utility function pprint (pretty print) from std.cm to print the list
> (ls "."):pprint.
f.txt
dr
a.c
> -- we can also use the utility function "lsc" (list current) as a shorthand for this
> :>lsc.
f.txt
dr
a.c
```

`cd` is used with a "" arg to display the working directory, and with a longer arg to change it.
```
> cd "".
/home/usr/dir/
> cd "cm".
> cd "".
/home/usr/dir/cm/
> -- we can use the utility function "cdc" to mean cd ""
> :>cdc.
/home/usr/dir/cm/
```

`rm` is used to delete a file or directory
```
> writestrf "" "f.txt".
> rm "f.txt".
```
`mkdir` is used to create a directory
```
> mkdir "f".
```
`cp` is used to copy a file or directory
```
> cp "f.txt" "f/g.txt".
```
`mv` is used to move a file or directory
```
> mv "f.txt" "f2.txt".
```
`file_exists?` yields true if the file exists, else false
```
> file_exists? "f.txt".
true
```
`dir_exists?` yields true if the directory exists, else false
```
> dir_exists? "f".
true
```

`getlinesf` yields the lines in a file as a list of strings
```
> getlinesf "f.txt".
("line 1", "this is line 2", "final line";)
> -- the utility func "catf" will pretty print the file for us
> catf:"f.txt".
line1
this is line 2
final line
```
`writestrf` writes the given string to the given file while displaying `\n` as newline.
`writestrf` will replace the file if it already exists.
```
> writestrf "ab\nc" "f.txt".
> getlinesf "f.txt".
("ab", "c";)
```

`appendstrf` is just like `writestrf` except it will append to the file if it already exists
```
> writestrf "ab\nc" "f.txt".
> appendstrf "d\nef" "f.txt"
> getlinesf "f.txt".
("ab", "cd", "ef";)
```

`system` runs a command to `sh` (linux) or `cmd` (windows) and returns true if successful else false.
```
> system "vim *".
true
```
`sysres` will run a system command and yield the output as a string
```
> sysres "date".
Thu Mar 18 01:05:30 EDT 2021
```

`system_type` will return a string corresponding to the current operating system.
There are 3 possible options:
"windows", "unix", or "macosx"
```
match system_type
| a when a = "macosx" or a = "unix" -> system ("rm "$"f.txt")
| "windows" -> system ("del "$"f.txt")
end.
```

## IO
The `@` aka `print` keyword prints its argument to standard out while also printing a newline and
returning the value that it prints. "\n" is interpreted as newline.   

The `write_string` keyword is just like `@` except that it does not add a newline and returns void.  

The `read_string` keyword takes in an int as its argument and returns a string of that length.  

The `read_line` keyword will read from standard input until a newline is reached.  
 

## Code Examples
```
-- Find Factorial n
def fact := lam int n :=
    | n < 2 -> 1
    else n * (fact:(n - 1))//
    
-- prints 24
@ fact:4.

--------------------------------

-- yields larger number
def max := lam int n1, int n2 :=
    if n1 > n2 then n1 else n2//

-- prints 7
@ {: max | 4 | 7}.
-- still prints 7
@ {: max | 7 | 4}.


--------------------------------

-- Finds last element of list, or errors if list is null
def get_last := lam list lst := 
    match lst 
    | () -> error {list "CONTRACT" | "List was empty."} 
    | h; -> h 
    | h, t -> get_last:t
    end//
   
-- prints 7
@ get_last:{list 3|5|7}.

-- prints 3
@ get_last:{list 3}.

-- throws error
@ get_last:{list}.


--------------------------------

defun print_range (int r1, int r2) :=
    | r1 > r2 -> void
    else
        (def _ := r1 - 1) comma 
        while _ != r2 - 1 do @ set _ := _ + 1//

-- prints nothing
{: print_range | 4 | 4}.
-- prints 4 5 6 7
{: print_range | 4 | 8}.


--------------------------------

-- types valid for btree
def b_types := {list "struct Bn" | "struct Leaf"}.

-- creates binary tree node schema
typedef Bn := 
    dynamic val,
    types b_types left,
    types b_types right;//
    
-- creates leaf schema (notice no args to type constructor)
typedef Leaf := ().

-- simple binary node (parens are necessary around sub struct constructors for syntax reasons)
def b1 := struct Bn {list 5 | struct Leaf () | struct Leaf ()}.
-- another with a deeper subtree
def b2 := 
    struct Bn {list
        5 
        | struct Bn 
            {list 3 | struct Leaf () | struct Leaf ()}
        | struct Leaf ()
}//

-- yields the height of a binary tree
defun bn_height (types b_types n) := 
    match n
    | struct Leaf () -> 1 
    | struct Bn (_, left, right;) ->
        1 + appl max ((bn_height:left), (bn_height:right);)
    end.

-- prints 2
@ bn_height:b1.
-- prints 3
@ bn_height:b2.
-- prints 1
@ bn_height:(struct Leaf ()).
```