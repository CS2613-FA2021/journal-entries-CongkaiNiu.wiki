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
```
function myFunction()
{
    var x=5;
    return x;
}
```
## Loop
### For Loop
```
/*
Format:
sentense 1:Execute before the loop (code block) starts.

sentense 2 :Define the conditions under which to run a loop

sentense 3 :It is executed after each execution of the loop

*/
for (sentense 1; sentense2; sentense3) {
    Execute
}
```
```
//Example
for (i = 0, len = a.length, b = ""; i < len; i++) { 
    b+= a[i];
}
```

### While Loop
```
/*
Format
*/
while (condition) {
    Execute
}
```
```
//Example
while (i < 10) {
    text +=  i;
    i++;
}
```
## If..Else  statements
Used to perform different actions based on different conditions.
```
/*
Format
*/
if (condition 1) {
    Executed when condition 1 is true
} else if (condition 2) {
    Executed when condition 1 is false and condition 2 is true
 } else {
    Executed when condition 1 and condition 2 are both false
}
```
```
//Example
if (a< 10) {
    b= "Smaller";
 } else if (a< 10) {
    b= "Bigger";
 } else {
    b= "Equal";
 } 
```
## Switch Statements
Used to perform different actions based on different conditions.
```
/*
Format
*/
switch(expression) {
     case n:
        Code
        break;
     case n:
        Code
        break;
     default:
        Default code
} 
```
```
//Example
 var i ="9"; 
    
     switch (i)  
     { 
        case 0: 
           text= "i is zero." ; 
            break ; 
        case 1: 
            text= "i is one."; 
            break ; 
        case 2: 
           text= "i is two." ; 
            break ; 
        default : 
            text="i is greater than 2." ; 
     }
```

# Supporting Paradigms
Similar to C + + and other languages, JS supports multi paradigm programming. We often mix these paradigms to complete some large web projects.
## Imperative JavaScript
It is simply to complete the task from top to bottom. The daily account process coding style.
```
function task(nums) {
    var i, sum=0, squares = [];
 
    for (i=0; i<nums.length; i++) {
        squares.push(nums[i]*nums[i]);
    }
 
    for (i=0; i<squares.length; i++) {
        sum += squares[i];
    }
 
    return sum;
}
 
console.log(task([2,4,6])); 
```
## Object-Oriented JavaScript
The core idea of object-oriented is to abstract the task into the data and operation of an object. These abstract objects can facilitate the reuse of interface or implementation and access control. Because there is no concept of interface in JS, it can only be the reuse of function implementation.
```
(function() {
  "use strict";
  var Task = function(nums) {
    this.nums = nums;
  };
 
  Task.prototype.square = function() {
    var squares = [];
    for (var i=0; i<this.nums.length; i++) {
        squares.push(this.nums[i]*this.nums[i]);
    }
    return squares;
  };
  Task.prototype.sum = function(arr) {
    var res = 0;
    for (var i=0; i<arr.length; i++) {
        res += arr[i];
    }
    return res;
  };
 
  var t = new Task([2,4,6]);
  console.log(t.sum(t.square()));
}()); 
```
# Data Structures and Libraries