# Regex
The language's regex engine directly calls the racket regex engine.  
As a result, the regex forms are the same as the `#px` regexp forms in racket:  

[_racket regexp_](https://docs.racket-lang.org/reference/regexp.html)

## std.cm -> regex

### `regex_match` _pattern_ _input_ -> _list_ | _bool_  
`pattern : string, input : string`  
Matches _input_ once with the given _pattern_.  

Equivalent to [`regexp-match`](https://docs.racket-lang.org/reference/regexp.html#%28def._%28%28quote._~23~25kernel%29._regexp-match%29%29)
in racket regexp.  

### `regex_match_all` _pattern_ _input_ -> _list_  
`pattern : string, input : string`  
Matches _input_ as many times as possible with the given _pattern_.  

Equivalent to [`regexp-match*`](https://docs.racket-lang.org/reference/regexp.html#%28def._%28%28lib._racket%2Fprivate%2Fbase..rkt%29._regexp-match%2A%29%29)
in racket regexp when using the `#:match-select values` option.  

### `regex_match?` _pattern_ _input_ -> _bool_  
`pattern : string, input : string`  
`true` if _pattern_ matches _input_ else `false`.  

Equivalent to [`regexp-match?`](https://docs.racket-lang.org/reference/regexp.html#%28def._%28%28quote._~23~25kernel%29._regexp-match~3f%29%29)
in racket regexp.  

### `regex_split` _pattern_ _input_ -> _list_  
`pattern : string, input : string`  
Splits _input_ by _pattern_.  

Equivalent to [`regexp-split`](https://docs.racket-lang.org/reference/regexp.html#%28def._%28%28lib._racket%2Fprivate%2Fbase..rkt%29._regexp-split%29%29)
in racket regexp.  

### `regex_replace` _pattern_ _input_ _insert_ -> _string_  
`pattern : string, input : string, insert : string`  
Replaces the first instance of _pattern_ in _input_ with _insert_.  

Equivalent to [`regexp-replace`](https://docs.racket-lang.org/reference/regexp.html#%28def._%28%28quote._~23~25kernel%29._regexp-replace%29%29)
in racket regexp.  

### `regex_replace_all` _pattern_ _input_ _insert_ -> _string_  
`pattern : string, input : string, insert : string`  
Replaces all instances of _pattern_ in _input_ with _insert_.  

Equivalent to [`regexp-replace*`](https://docs.racket-lang.org/reference/regexp.html#%28def._%28%28lib._racket%2Fprivate%2Fbase..rkt%29._regexp-replace%2A%29%29)
in racket regexp.  


## Racket regexp interface

### `regex` _args_ -> _bool_ | _string_ _list_ 
_opdata:_ `7, prefix`  
`args : list`  
Calls racket regex functions.  

_args_ :  
`{list "regexp-match" | pattern | str}` ->  
Returns `false` if the pattern could not be matched  
else a list of match results.  

`{list "regexp-match*" | pattern | str}` ->  
Returns a list similar to the `regexp-match*` with the `#:match-select values` switch  
in racket, else returns `false`.  

`{list "regexp-match?" | pattern | str}` ->  
Returns `true` if the pattern is matched, else `false`.  

`{list "regexp-split" | pattern | str}` ->  
Splits the _str_ by the _pattern_ and returns a list of matches.  

`{list "regexp-replace" | pattern | str | insert}` ->  
Replaces the first instance of _pattern_ in _str_ with _insert_.  

`{list "regexp-replace*" | pattern | str | insert}` ->  
Replaces all instances of _pattern_ in _str_ with _insert_.  