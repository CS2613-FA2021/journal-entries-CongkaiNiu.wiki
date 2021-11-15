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
# Supported Paradigms
# Under the Hood