# Introduction
***JavaScript*** (usually abbreviated as JS) is a high-level, interpreted programming language. It supports an object programming, imperative programming, and functional programming. It provides syntax to perform text, array, date and regular expressions, etc. It does not support I/O。
# Syntax and semantics 
## Data type
Note: JavaScript has ***dynamic typing***. This means that the same variable can be used as different types.
1. String: Variables to store characters.
2. Number: Any numbers,it can be with or without a decimal point.
3. Boolean: return True or False
4. Null: Null value
5. Undefined: Contains no value.
6. Symbol: Represents a unique value.

## Operators
### Arithmetic Operator
1. +: add	
2. -:  substract	
3. *:  multiply	
4. /:  divde	
5. %: modulo	
6. ++: increase one
7. --: decrease one

### Assignment operator
1. =:	x = y	
2. +=:	x += y	x = x + y
3. -=:	x -= y	x = x - y
4. *=:	x *= y	x = x * y
5. /=:	x /= y	x = x / y
6. %=:	x %= y	x = x % y

### Comparison operator
1. ==: equal value
2. ===: equal value and type
3. !=: not equal
4. !==: not equal value or not equal type
5. &gt;: bigger
6. <: smaller
7. &gt;=: bigger or equal
8. <=: small or equal
9. ?: used in conditional statements

### Logical Operators
1. && : and
2. || : or
3. ! : negation

### Type Operators
1. typeof: Returns the type of the variable.
2. instanceof:	Returns true if the object is an instance of the object type.
### Bit operator
1. &: and	
2. |: or 	
3. ~: negation	
4. ^: XOR	
5. <<:	Zero padding left shift	
6. &gt;&gt;: Signed right shift
7. &gt;&gt;&gt;: Zero padding right shift
## Variables
1. Variables must start with a letter
2. Variables can also start with a symbol
3. Variable names are case sensitive
### Declare (create) JavaScript variables
Note: Use the ***var*** keyword to declare JavaScript variables. , Use the ***const*** keyword to define a constant, and use the ***let*** keyword to define a variable within a limited scope
1. Declare JavaScript variables through the var keyword
2. After the declaration, the variable has no value. (Technically, its value is undefined.)
3. Assign a value to a variable, please use the equal sign
4. One statement, multiple variables

```
var carname;
var carname="Volvo";

var lastname="Doe", age=30, job="carpenter";
```

##Comments
JavaScript can add comments to explain the JavaScript or improve the readability of the code.
1. Single-line comments start with ***//***
```
// Output title：
document.getElementById("myH1").innerHTML="Welcome to my homepage";
 
```
2. Multi-line comments start with/* and end with */ .
/*
The following codes will output
A heading and a paragraph
And will represent the beginning of the homepage
*/
document.getElementById("myH1").innerHTML="Welcome to my homepage";
document.getElementById("myP").innerHTML="This is my first paragraph";

## Function
A function is a reusable block of code that is event-driven or executed when it is called.
### Fuction grammer
1. A function is a code block wrapped in curly braces, and the keyword functio is used in front of it
```
 function functionname()
{
    // Execute code
}
```
2. When calling a function, you can pass values ​​to it, these values ​​are called parameters
```
function myFunction(var1,var2)
{
//code
}
```
3.Sometimes, we want the function to return the value to the place where it was called. This can be achieved by using the return statement. When using the return statement, the function will stop execution and return the specified value.

```
function myFunction()
{
    var x=5;
    return x;
}
```
