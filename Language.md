## Reader Syntax

### Atoms

GLISP has six types of Atoms: ints, floats, strings, chars, bools, bytes, and symbols.
The following are different kinds of literal syntax for these atoms.

```clojure
3 ; an int
-21 ; a negative int
0x41 ; int in hexadecimal
0o755 ; int in octal
0b1110 ; int in binary
4.1 ; a float
-2.3 ; a negative float
1.3e20 ; a float in scientific notation
#c ; the character 'c'
#\n ; the newline character
#\' ; the single quote character
"asdfsd" ; a string
asdfsd ; a symbol
true ; the "true" boolean
false ; the "false" boolean
0B676c69737020697320636f6f6c ; byte stream start with 0B
```

Note that semicolons are used for single-line comments. The syntax for symbols
is quite flexible. Any non-whitespace character other than `'` or `#` can be
used in a symbol.

### Lists

Lists are just cons-cell lists like in other LISP dialects and are delimited
by parentheses

```clojure
(a-function arg1 arg2
    (another-function arg1 arg2))
```

You can also just describe plain pairs (cons-cells in which the tail is not
necessarily a list) using the dotted syntax.

```clojure
(a . b)
```

### Arrays

Arrays correspond to Go slices and are delimited by square braces.

```clojure
[1 2 3 4]
```

### Hashes

GLISP has mutable hashmaps which use Go maps internally. The literal syntax uses curly braces

```clojure
{'a 3
 'b 2}
```

The hash above maps `a` to 3 and `b` to 2. Hash keys can only be integers, strings, chars, or symbols.

### Quoting

The quote symbol `'` indicates that the following expression should be
interpreted literally. This is useful for declaring symbols and lists.

```clojure
'(1 2 3 4)
'a-symbol
```

## Functions

An anonymous function can be declared in GLISP like so

```clojure
(fn [a b] (+ a b))
```

A function can be declared with a name using `defn`.

```clojure
(defn add3 [a] (+ a 3))
```

Note that like in Clojure, the argument list is given in an array instead of
a list.

## Bindings

A binding can be added in the current scope using `def`. You can also create
a new scope and declare bindings in it using `let` or `let*`.

```clojure
(def a 3)

(let [a 3
      b 4]
    (* a b))
; returns 12

(let* [a 2
       b (+ a 1)]
    (+ a b))
; returns 5
```

The difference between `let` and `let*` is that `let` creates bindings all at
once, so you will not be able to access earlier bindings in later bindings.
The `let*` form creates bindings one by one, so each binding can access
bindings declared before it.

## Calling functions

Functions can be called in the regular way.

```clojure
(defn add3 [a] (+ a 3))
(add3 2) ; returns 5
```

They can also be called indirectly using apply.

```clojure
(apply + [1 2 3]) ; returns 6
(apply + '(1 2 3)) ; same as above
```

This works exactly the same with anonymous functions

```clojure
((fn [a b] a) 2 3) ; returns 2
(apply (fn [a b] a) [2 3]) ; same as above
```

## Conditionals

GLISP has only a single conditional statement, `cond`.
The syntax is as follows.

```clojure
(cond
    first-condition first-expression
    second-condition second-expression
    ...
    default-expression)
```

The `cond` statement will check the conditions in order. If the condition is
true, it will return the result of the corresponding expression. If not, it
will move on the next condition. If none of the conditions are true, it will
return the result of the default expression. The default expression is the
only required portion of this statement. The way to think of this is that the
first condition/expression pair is an `if` statement, the second is an
`else if` statement, and the default is the `else` statement.

GLISP also provides the short-circuit boolean operators `and` and `or`.
The `and` expression will return the first "falsy" sub-expression or, if all
sub-expressions are "truthy", the last sub-expression is returned. The `or`
expression is the opposite, returning the first "truthy" expression or the
last expression.

The boolean `false`, the null value (empty list), the integer 0, and the null
character are considered "falsy". All other values are considered "truthy".

## Sequencing

The `begin` statement is used to sequence expressions. It will run all
sub-expressions and return the result of the final expression. The top-level,
function bodies, and let-statement bodies have implicit `begin` statements.

## Builtin Functions

The following builtin functions are provided by the language runtime.

### Integer shift operations

 * `sll` (shift-left logical)
 * `sra` (shift-right arithmetic)
 * `srl` (shift-right logical)

### Bitwise operations

 * `bit-and`
 * `bit-or`
 * `bit-xor`
 * `bit-not` (one's complement)

### Boolean operations

 * `not`

### Arithmetic

 * `+`
 * `-`
 * `*`
 * `/`
 * `mod` (modulo)

### Comparisons

 * `<`
 * `>`
 * `<=`
 * `>=`
 * `=`
 * `not=`

### Type Introspection

 * `zero?` (returns true only for 0, 0.0, and null character)
 * `null?` (returns true only for ())
 * `empty?` (returns true only for (), [], and {})
 * `list?`
 * `array?`
 * `number?` (int, char, or float)
 * `int?`
 * `float?`
 * `char?`
 * `string?`
 * `symbol?`
 * `hash?`
 * `typestr` (returns symbol,string,array,bool,char,float,function,hash,int,list,bytes)

### Symbolic 

 * `gensym` (returns new symbol)
 * `str2sym` convert string to symbol
 * `sym2str` convert symbol to string

### Printing

 * `println` like golang's `fmt.Println`
 * `print` like golang's `fmt.Print`
 * `printf` like golang's `fmt.Printf`

### Array Functions

The `array` function can be used to construct an array. It is identical to
the square brace literal syntax.

The `make-array` function creates an array of a given length. By default, the
items in the array are intialized to null.

```clojure
(make-array 3) ; => [() () ()]
(make-array 3 0) ; => [0 0 0]
```

The `aget` function indexes into an array.

```clojure
(aget [0 1 2] 1) ; returns 1
```

The `aset!` function modifies the value in the array at the given index

```clojure
(def arr [0 1 2])
(aset! arr 1 3)
; arr should now be [0 3 2]
```

So yes, arrays are mutable in GLISP.

The `exist?` function tells whether an element exists

```clojure
(exist? ["a" "b"] "a") ; returns true
```

The `slice` function get a sub range of array

```clojure
(slice [1 2 3 4] 1 3)  ; returns [2 3]
```

### List Functions

The `list`, `cons`, `car`, and `cdr` functions operate the same as in
other LISP dialects. Note, however, that `car` and `cdr` can also work on
arrays.

* `cons` make a cons cell

```clojure
(cons 1 2)  ; returns (1 . 2)
(cons 1 '(2 3))  ; returns '(1 2 3)
```

* `car` and `cdr`

```clojure
(car '(1 2 3)) ; returns 1
(cdr '(1 2 3)) ; returns '(2 3)
(cdr '(1 . 2)) ; returns 2
```

* `concat` two list 

```clojure
(concat '(1 2) '(4 5))  ; returns '(1 2 4 5)
```

* `exist?` function tells whether an element exists

```clojure
(exist? ["a" "b"] "a") ; returns true
```


### Hashmap functions

The `hget` function retrieves a value from the hashmap by key.

```
(def h {'a 2 'b 3})
(hget h 'a) ; => 2
```

You can give the `hget` function a third argument, which is the default value that will be returned if the key is not found. If no default is given and the key is not found, a runtime error will occur.

```
(hget {'a 3} 'b 0) ; => 0
```

The `hset!` function works similar to `aset!` but using a key instead of an index.

```
(def h {'a 3})
(hset! h 'a 2) ; h is now {'a 2}
```

The `hdel!` function takes a hash and a key and deletes the given key from the hash.

```
(def h {'a 3 'b 2})
(hdel! h 'a) ; h is now {'b 2}
```

The `exist?` function tells whether a key exist in hash

```clojure
(exist? {"a" "b"} "a") ; returns true
```

### Generic Container Operations

The `append` function can append an expression to the end of an array or
a character onto the end of a list.

```clojure
(append [0 1] 2) ; => [0 1 2]
(append "ab" #c) ; => "abc"
```

The `concat` function can concatenate two arrays, two strings, or two lists

```clojure
(concat [0 1] [2 3]) ; => [0 1 2 3]
(concat "ab" "cd") ; => "abcd"
(concat '(1 2) '(3 4)) ; => (1 2 3 4)
```

The `len` function returns the number of elements in an array or number of
characters in a string.

### Macros

* `defmac` defines a macro. Macros use function syntax, with arguments in [] an array.
* vargs after `&` support, for example the range macro is defined as:

```
(defmac when [predicate & body]
  `(cond ~predicate
      (begin
        ~@body) '()))
```

* `` ` `` is the syntax-quote shortcut (e.g. backtick).
* `~` is unquote. Use (quote ~sym) to capture the actual symbol name used in the argument (as above in the range example).
* `~@` is splicing-unquote. 
* `macexpand` given an expression, returns the quoted expansion without running it. Useful for debugging macros.

### Bytes Functions

* `bytes2str` convert byte stream to string
* `base64/decode` convert a base64 string to byte stream (need base64 extension)
* `base64/encode` convert byte stream to base64 encoded string (need base64 extension)

### String Functions

* `sget`

The `sget` function is similar to the `aget` function, except it operates on
characters of a string instead of elements of a list.

* `append` char to string

```clojure
(append "ab" #c) ; returns "abc"
```

* `slice` return a sub range of string

```clojure
(slice "abcd" 1 3) ; returns "bc"
```

* `str` show s-expr form of anything

> should import string extension first

* `str/contains?` like golang's `strings.Contains`
* `str/count` like golang's `strings.Count`
* `str/start-with?` like golang's `strings.HasPrefix`
* `str/end-with?` like golang's `strings.HasSuffix`
* `str/index` like golang's `strings.Index`
* `str/alpha?` check if string is all characters
* `str/digit?` check if string is all digits
* `str/join` like golang's `strings.Join`
* `str/lower` transform all to lowercase
* `str/replace` like golang's `strings.ReplaceAll`
* `str/split` like golang's `strings.Split`
* `str/title` turn first letter to upper case
* `str/title?` check if string is title case
* `str/trim-prefix` like golang's `strings.TrimPrefix`
* `str/trim-space` like golang's `strings.TrimSpace`
* `str/trim-suffix` like golang's `strings.TrimSuffix`
* `str/upper` transform all to uppercase
* `str2int` or `str2float` convert string to integer/float
* `str2float` convert string to float
* `str2bytes` convert string to byte stream

### JSON Functions

> should import json extension first

* `json/stringify` transform s-expression to json
* `json/parse` parse json string to hash/array

mapping rules:

| S-expr | JSON |
| ---- | ----   |
| integer  | integer |
| float | float |
| string | string |
| symbol | string |
| () | null |
| array | array |
| bytes | base64 encoded string(same as golang's json.Marshal) |
| list | array |
| hash | object |
| bool | bool |
| char | integer value of char |
| function | - |

* `json/parse` parse string to s-expression

mapping rules:

| JSON | S-expr |
| ---- | ----   |
| integer  | integer |
| float | float |
| string | string |
| null | () |
| array | array |
| object | hash |
| bool | bool |

### Testing Functions

* `assert` pass when condition is true, otherwise thow exception

```clojure
(assert (> 2 1)) ;; ok
(assert (> 1 2)) ;; throw exception
```

### Time Functions

* `time/now` return current time
* `time/format` format time
* `time/parse` parse string/timestamp to time
* `time/add-date` add year+month+day to time
* `time/add` add year/month/day/hour/minute/secod to time
* `time/sub` sub time1 and time2, returns in seconds
* `time/year` get year number of time
* `time/month` get month munber of time
* `time/day` get day number of time
* `time/hour` get hour number of time
* `time/minute` get minute number of time
* `time/second` get second number of time
* `time/weekday` get weekday number of time

examples:

```clojure
(assert (> (time/now) (time/parse "2001-10-01 00:00:00")))
(assert (> (time/parse 1656988237) (time/parse 1656988236)))
(assert (= (time/parse 1656988237) (time/parse 1656988237)))

(let [tm (time/parse 1656988237)]
     (assert (= 2022 (time/year tm)))
     (assert (= 7 (time/month tm)))
     (assert (= 5 (time/day tm)))
     (assert (= 10 (time/hour tm)))
     (assert (= 30 (time/minute tm)))
     (assert (= 37 (time/second tm)))
     (assert (= 2 (time/weekday tm)))
     (let [tm2 (time/add-date tm 1 1 1)]
       (assert (= 2023 (time/year tm2)))
       (assert (= 8 (time/month tm2)))
       (assert (= 6 (time/day tm2)))
     )
     (let [tm2 (time/add tm 1 'year)]
       (assert (= 2023 (time/year tm2))))
     (let [tm2 (time/add tm 1 'month)]
       (assert (= 8 (time/month tm2))))
     (let [tm2 (time/add tm 1 'day)]
       (assert (= 6 (time/day tm2))))
     (let [tm2 (time/add tm 3 'hour)]
       (assert (= 13 (time/hour tm2))))
     (let [tm2 (time/add tm 3 'minute)]
       (assert (= 33 (time/minute tm2))))
     (let [tm2 (time/add tm 3 'second)]
       (assert (= 40 (time/second tm2))))
)

(let [t1 (time/parse 1656988237) t2 (time/parse 1656988230)]
     (assert (= 7 (time/sub t1 t2)))
)
```

### Core Utils Functions

> should import core utils extension

* `alias` add alias for a function

```clojure
(defn user-define-function [arg] (+ arg 1))

(assert (= 2 (user-define-function 1)))
(alias udf user-define-function)
(assert (= 2 (udf 1)))
```

* `currying` transform a normal function to currying function

```clojure
(currying function arguments_count &optional argument)
```

```clojure
(def add2
  ((currying (fn [a b] (+ a b)) 2) 100)
  )
(add2 1) ; returns 101
(add2 3) ; returns 103
```

### High Order Functions

* `map` apply a function to each element of list/array

```clojure
;;; add3 is a function (fn [a] (+ 3 a))
(map add3 '(1 2 3)) ; returns '(4 5 6)
(map add3 [1 2 3])   ; returns [4 5 6]
```
