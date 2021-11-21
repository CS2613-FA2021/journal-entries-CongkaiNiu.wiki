# What is Racket?
Racket is a computer programming language, which adds objects, types, lazy evaluation, etc. on the basis of LISP and scheme. It is also a programming environment that allows people to design their own programming language. At the same time, it comes with a rich third-party library, which is authorized as LGPL.
# Syntax and semantics
## Data Type
Note:In the DrRacket and document examples (when you read the document in a colored state), the value expression is displayed in green.
1. Numbers: written in the usual way, including fractions and imaginary numbers
```Racket
1  3.14  1/2   6.02e+23  1+2i  

```
2. Booleans: ​​use #t for true and #f for false. However, in the conditional expression, all non-#f values ​​are treated as true.

3. Strings: Written between double quotation marks (""). In a string, a backslash (/) is an escape character.

```Racket
"Hello, world!"
"Benjamin \"Bugsy\" Siegel"
"λx:(μα.α→α).xx" 

```
4. Byte and Byte String: A byte is an exact integer between 0 and 255. byte? Determines the number representing the byte.

## Expressions
```Racket
#lang ‹langname› ‹topform›*
<topform> is both a <definition> and an <expr>. REPL also evaluates <topform>.

```
## Identifier
Racket's identifier syntax is particularly free. No special characters.
```Racket
( ) [ ] { } " , ' ` ; # | \

```
## Function
### Apply Function
The function call syntax supports any number of parameters, but a specific call always specifies a fixed number of parameters. Therefore, a function with a parameter list cannot directly apply a function similar to + to all items in the list.
```Racket
(define (avg lst) ; doesn’t work...
  (/ (+ lst) (length lst)))

> (avg '(1 2 3))
+: contract violation
  expected: number?
  given: '(1 2 3)

(define (avg lst) ; doesn’t always work...
  (/ (+ (list-ref lst 0) (list-ref lst 1) (list-ref lst 2))
     (length lst)))

> (avg '(1 2 3))
2
> (avg '(1 2))
list-ref: index too large for list
  index: 2
  in: '(1 2)

```
### Lambda Function
1. Lambda expressions create functions. In the simplest case, lambda expressions have the form:
```Racket
(lambda (arg-id ...)
  body ...+)

```
2. A lambda table with n arg-ids accepts n parameters
```Racket
> ((lambda (x) x)
   1)
1

> ((lambda (x y) (+ x y))
   1 2)
3

> ((lambda (x y) (+ x y))
   1)

```
## Conditional statement
1. The simplest expression of if condition：
```Racket
( if ‹expr› ‹expr› ‹expr› )

```
The first ‹expr› is always evaluated. If it produces a value other than #f, then the second ‹expr› is evaluated as the result of the entire if expression, otherwise the third ‹expr› is evaluated as the result.
```Racket
 (if (> 2 3)
          "bigger"
          "smaller")
          
    "smaller"

    (define (reply s)
      (if (equal? "hello" (substring s 0 5))
          "hi!"
          "huh?"))
     
   

```
2. Provides more readable shortcuts through the and and or tables, which can be used with any number of expressions:
```Racket
( and ‹expr›* )
( or ‹expr›* )

```
 ```Racket
(define (reply s)
  (if (and (string? s)
           (>= (string-length s) 5)
           (equal? "hello" (substring s 0 5)))
      "hi!"
      "huh?"))
 


```
3. The shortcut for testing a sequence is the cond table:
```Racket
( cond {[ ‹expr› ‹expr›* ]}* )

```
The first ‹expr› is the test expression. If it is true, then the remaining clause tables are evaluated, and the entire cond expression result is provided at the end of these clause tables, while the rest are ignored. If it is false, then the remaining ‹expr› of the clause table is ignored, and the evaluation of the next clause table continues。
```Racket
(define (reply-more s)
  (cond
   [(equal? "hello" (substring s 0 5))
    "hi!"]
   [(equal? "goodbye" (substring s 0 7))
    "bye!"]
   [(equal? "?" (substring s (- (string-length s) 1)))
    "I don't know"]
   [else "huh?"]))


```

# Data Structures and Libraries
## List 
The list function accepts any number of values and returns a list containing the values.
```Racket
> (length (list "hop" "skip" "jump"))  
3

> (list-ref (list "hop" "skip" "jump") 0)  
"hop"

> (list-ref (list "hop" "skip" "jump") 1)
"skip"

> (append (list "hop" "skip") (list "jump")) 
'("hop" "skip" "jump")

> (reverse (list "hop" "skip" "jump"))  
'("jump" "skip" "hop")

> (member "fall" (list "hop" "skip" "jump")) 

```
## Iteration
Although map and other iteration functions are predefined, they are not primitive in any interesting sense. Use a few list primitives to write equivalent iterations.
```Racket
(define (my-length lst)
      (cond
       [(empty? lst) 0]
       [else (+ 1 (my-length (rest lst)))]))
     
    > (my-length empty)
    0
    > (my-length (list "a" "b" "c"))
    3

    (define (my-map f lst)
      (cond
       [(empty? lst) empty]
       [else (cons (f (first lst))
                   (my-map f (rest lst)))]))

    > (my-map string-upcase (list "ready" "set" "go"))
    '("READY" "SET" "GO")


```
## Recursion
You can manipulate the list, you can also manipulate the length of the current list.
```Racket
(define (my-map f lst)
  (define (iter lst backward-result)
    (cond
     [(empty? lst) (reverse backward-result)]
     [else (iter (rest lst)
                 (cons (f (first lst))
                       backward-result))]))
  (iter lst empty))


```
## Vector
A vector is a fixed-length array of arbitrary values. Unlike lists, vectors support constant-time access and element updates.
Note: Like strings, vectors are either mutable or immutable, and vectors written directly as expressions are immutable.
```Racket
> #5(cat dog)
'#(cat dog dog dog dog)

> (list->vector (map string-titlecase
                     (vector->list #("three" "blind" "mice"))))

'#("Three" "Blind" "Mice")

```
## Hash Table
The hash table implements the mapping from key to value
![Racket](https://tyrchen.github.io/racket-book/hash_table.png)

```Racket
> (define ht (hash "apple" 'red "banana" 'yellow))
> (hash-ref ht "apple")
'red

> (define ht2 (hash-set ht "coconut" 'brown))
> (hash-ref ht "coconut")
hash-ref: no value found for key
  key: "coconut"
> (hash-ref ht2 "coconut")
'brown

```
## Libraries 
1. GUI and Graphics Libraries
2. Network Libraries
3. Parsing Libraries
4. Tool Libraries

# Supported Paradigms
Racket supports object-oriented programming, functional programming, language-oriented programming, as well as macros and various libraries.
## Object-oriented programming
```Racket
(define (make-account)
   (let ((my-balance 0))

      ;; return the current balance
      (define (balance)
         my-balance)

      ;; make a withdrawal
     (define (withdraw amount)
        (if (>= my-balance amount)
           (begin (set! my-balance (- my-balance amount))
                   my-balance)
           "Insufficient funds"))

     ;; make a deposit
     (define (deposit amount)
        (set! my-balance (+ my-balance amount))
        my-balance)

     ;; the dispatching function -- decide what to do with the request
     (define (dispatch m)
        (cond ((eq? m 'balance) balance)
              ((eq? m 'withdraw) withdraw)
              ((eq? m 'deposit) deposit)
              (else (error "Unknown request -- MAKE-ACCOUNT"  m))))

      dispatch))

```
## functional programming
```Racket
(define stack empty)

(define (pop-stack!)
  (define arg (first stack))
  (set! stack (rest stack))
  arg)

(define (push-stack! arg)
  (set! stack (cons arg stack)))

(define (handle [arg #f])
  (cond
    [(number? arg) (push-stack! arg)]
    [(or (equal? * arg) (equal? + arg))
     (define op-result (arg (pop-stack!) (pop-stack!)))
     (push-stack! op-result)]))
(provide handle)

```
## Macros
Macros are extensions of the Racket compiler. Racket provides pattern-based macros, which makes simple conversions easy to implement and reliable to use. It also supports arbitrary macro converters, which are implemented in Racket or in the macro expansion variants of Racket.
```Racket
#lang racket/base
 (require (for-syntax racket/base))
  
 (module helper racket/base
   (require (for-template racket/base)) ; binds `let` and `set!` at phase -1
   (provide swap-stx)
   (define (swap-stx a-stx b-stx)
     #`(let ([tmp #,a-stx])
           (set! #,a-stx #,b-stx)
           (set! #,b-stx tmp))))
  
 (require (for-syntax 'helper))
  
 (define-syntax (shell-game stx)
   (syntax-case stx ()
     [(_ a b c)
      #`(begin
          #,(swap-stx #'a #'b)
          #,(swap-stx #'b #'c)
          #,(swap-stx #'a #'c)
          (list a b c))]))
  
 (define x 3)
 (define y 4)
 (define z 5)
 (shell-game x y z)
 (shell-game x y z)
 (shell-game x y z)

```
# Under the Hood
## Interactive mode
1. When racket is run with no command-line arguments (other thanconfguration options, like-j), then it starts a REPLwith a >  prompt.
2. Racket first needs the racket/init module, which provides all of racket and installs pretty-print in order to display the results. Finally, if it exists, racket loads the file report via (find-system-path'init-file) before starting the REPL.
3. If any command line parameters are provided (except configuration options), add -i or --repl to restart the REPL.

```Racket
 racket -e '(display "hi\n")' -i

```
4. If the module import flag appears before -i/--repl, they cancel the automatic import of rack/init.

```Racket
 racket -l racket/base -i
```
## Module mode
1. If a file parameter is provided to racket before any command line switches (except for other configuration options), then the file is imported as a module and there is no REPL startup。
 ```Racket
   racket hello.rkt
```
2. Any parameters after the file name, logo or other file name are saved as command line parameters so that they can be used by the imported module through current-command-line-arguments.
3. If the command line flags are used, the -u or --require-script flags can be used to explicitly import a file as a module. The -t or --require flags are similar, except that the additional command line flags are handled by racket instead of being saved as an imported module.
## Loading mode
1. The -f or --load flag supports the direct load of the top-level expression in a file, rather than the expression in a module file.
2. For file loading and expression evaluation, the top-level environment is created in the same way as interactive mode: unless another module is specified first, rack/init must be imported.

# Reference
1. https://blog.csdn.net/chinazhangyong/article/details/79704294
2. https://tyrchen.github.io/racket-book/basics.html
3. https://beautifulracket.com/funstacker/
4. https://cn.ntcdoon.org/179168-what-is-define-struct-in-HFSIRK
5. https://en.wikipedia.org/wiki/Racket_(programming_language)
