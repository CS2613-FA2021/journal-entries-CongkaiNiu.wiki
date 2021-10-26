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

```JavaScript
var carname;
var carname="Volvo";

var lastname="Doe", age=30, job="carpenter";
```

##Comments
JavaScript can add comments to explain the JavaScript or improve the readability of the code.
1. Single-line comments start with ***//***
```JavaScript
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
```JavaScript
 function functionname()
{
    // Execute code
}
```
2. When calling a function, you can pass values ​​to it, these values ​​are called parameters
```JavaScript
function myFunction(var1,var2)
{
//code
}
```
3.Sometimes, we want the function to return the value to the place where it was called. This can be achieved by using the return statement. When using the return statement, the function will stop execution and return the specified value.

```JavaScript
function myFunction()
{
    var x=5;
    return x;
}
```
```JavaScript
function myFunction()
{
    var x=5;
    return x;
}
```
## Loop
### For Loop
```JavaScript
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
```JavaScript
//Example
for (i = 0, len = a.length, b = ""; i < len; i++) { 
    b+= a[i];
}
```

### While Loop
```JavaScript
/*
Format
*/
while (condition) {
    Execute
}
```
```JavaScript
//Example
while (i < 10) {
    text +=  i;
    i++;
}
```
## If..Else  statements
Used to perform different actions based on different conditions.
```JavaScript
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
```JavaScript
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
```JavaScript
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
```JavaScript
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
```JavaScript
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
```JavaScript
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
The essence of data structure is how to put all kinds of data in the real world into memory and how to operate these data in memory.
## Stack 
Stack is characterized by last in first out. A common example of stack in life, such as a pile of books, you will take the last one you put on later.
![stack](https://image.fundebug.com/2019-08-12-stack.png)

Stack generally has the following methods:
1. Push: push an element to the top of the stack
2. Pop: removes the top element of the stack and returns the removed element
3. Peek: return stack top element
4. Length: returns the number of elements in the stack

```JavaScript
//Example
function Stack() {
  this.count = 0;
  this.storage = {};

  this.push = function (value) {
    this.storage[this.count] = value;
    this.count++;
  }

  this.pop = function () {
    if (this.count === 0) {
      return undefined;
    }
    this.count--;
    var result = this.storage[this.count];
    delete this.storage[this.count];
    return result;
  }

  this.peek = function () {
    return this.storage[this.count - 1];
  }

  this.size = function () {
    return this.count;
  }
}
```

## Queue
Queue is first in first out. Examples of queue in life, such as waiting in line to get on the bus, the first in line is always the first to get on the bus.
![Queue](https://image.fundebug.com/2019-08-12-queue.png)

Queue generally has the following common methods:
1. Enqueue: enter a column and add an element to the end of the queue
2. Dequeue: dequeue, remove an element from the queue header and return the removed element
3. Front: get the first element of the queue
4. Isempty: judge whether the queue is empty
5. Size: get the number of elements in the queue 
```JavaScript
//Example
function Queue() {
  var collection = [];

  this.print = function () {
    console.log(collection);
  }

  this.enqueue = function (element) {
    collection.push(element);
  }

  this.dequeue = function () {
    return collection.shift();
  }

  this.front = function () {
    return collection[0];
  }

  this.isEmpty = function () {
    return collection.length === 0;
  }

  this.size = function () {
    return collection.length;
  }
}
```
## Linked List
A linked list is a linked data structure. Each node in the chain contains two kinds of information: the data of the node itself and the pointer to the next node.
![LinkedList](https://image.fundebug.com/2019-08-12-linked-list.png)

Linked lists usually have the following methods:
1. Size: returns the number of nodes in the linked list
2. Head: returns the header element in the linked list
3. Add: add a node to the end of the linked list
4. Remove: deletes a node
5. Indexof: returns the index of a node
6. Elementat: returns the node at an index
7. AddAt: insert a node at an index
8. Removeat: delete a node at an index

```JavaScript
//Example
let myList = new SingleList();
let arr = [3, 4, 5, 6, 7, 8, 9];

for(let i=0; i<arr.length; i++){
    myList.append(arr[i]);
}

myList.display();  

console.log(myList.find(4)); 

myList.insert(9, 9.1);
myList.insert(3, 3.1);
myList.display(); 

myList.remove(9.1);
myList.remove(3);
myList.display(); 

console.log(myList.findLast());  

console.log(myList.advance(4)); 

console.log(myList.getLength()); 

myList.clear();
myList.display(); 
```
## Hash Table
Hash table is a data structure used to store key value pairs. Because hash table queries value according to key very quickly, it is often used to implement map, binary, object and other data structures.
![HashTable](https://image.fundebug.com/2019-08-12-hash%20table.png)

A hash table usually has the following methods:
1. Add: add a group of key value pairs
2. Remove: deletes a set of key value pairs
3. Lookup: find the value corresponding to a key

```JavaScript
//Example
const HashTable = (function () {
     function HashCode(key) {
         if (typeof key === "number") return key
         if (typeof key !== "string") throw TypeError('key error');
         let hash = 0;
        
         for (let i = 0, len = key.length; i < len; i++) {
             hash += key.charCodeAt(i);
         };
         return hash;
     }
     return class {
         constructor() {
             this.table = []
         }
         put(key, value){
             let hashkey = HashCode(key);
             this.table[hashkey] = value;
             console.log(this.table)
         }
         get(key){
             let hashkey = HashCode(key);
             return this.table[hashkey]
         }
          remove(key){
              return Reflect.deleteProperty(this.table,HashCode(key))
          }
     }
 })();

let hashTable = new HashTable();
hashTable.put('person',"Mike");
console.log(hashTable.get('person'))
```
## Tree 
Tree is a multi-layer data structure. Compared with array, stack and queue, it is a nonlinear data structure, which is very efficient in inserting and searching.
![Tree](https://image.fundebug.com/2019-08-12-tree.png)
The following concepts are often used when describing a tree:
1. Root: represents the root node of the tree. The root node has no parent node
2. Parent node: the direct parent node of a node. There is only one parent node
3. Child node: the direct child node of a node. There may be multiple child nodes
4. Siblings: nodes with the same parent
5. Leaf node: a node that has no children
6. Edge: the connecting line between two nodes
7. Path: a continuous edge from the source node to the destination node
8. Height of node: indicates the number of edges on the longest path between the node and the leaf node
9. Height of tree: the height of the root node
10. Depth of node: indicates the number of edges from the root node to the node
11. Degree of node: indicates the number of child nodes
```JavaScript
//Example
var tree = new Tree('one');

tree._root.children.push(new Node('two'));
tree._root.children[0].parent = tree;

tree._root.children.push(new Node('three'));
tree._root.children[1].parent = tree;

tree._root.children.push(new Node('four'));
tree._root.children[2].parent = tree;

tree._root.children[0].children.push(new Node('five'));
tree._root.children[0].children[0].parent = tree._root.children[0];

tree._root.children[0].children.push(new Node('six'));
tree._root.children[0].children[1].parent = tree._root.children[0];

tree._root.children[2].children.push(new Node('seven'));
tree._root.children[2].children[0].parent = tree._root.children[2];
```

## Graph
A graph is a collection of nodes (or vertices) and the connections (or edges) between them. A graph can also be called a network.
![Graph](https://image.fundebug.com/2019-08-12-graph.png)
```JavaScript
//Example
function bfs(graph, root) {
  var nodesLen = {};

  for (var i = 0; i < graph.length; i++) {
    nodesLen[i] = Infinity;
  }

  nodesLen[root] = 0;

  var queue = [root];
  var current;

  while (queue.length != 0) {
    current = queue.shift();

    var curConnected = graph[current];
    var neighborIdx = [];
    var idx = curConnected.indexOf(1);
    while (idx != -1) {
      neighborIdx.push(idx);
      idx = curConnected.indexOf(1, idx + 1);
    }

    for (var j = 0; j < neighborIdx.length; j++) {
      if (nodesLen[neighborIdx[j]] == Infinity) {
        nodesLen[neighborIdx[j]] = nodesLen[current] + 1;
        queue.push(neighborIdx[j]);
      }
    }
  }

  return nodesLen;
}
```
## Libraries 

1. JQuery:is currently the most popular JavaScript framework. It uses CSS selectors to access and manipulate HTML elements (DOM objects) on Web pages, and provides company UI (user interface) and plug-ins.
2. Prototype: Provides a simple API for performing common web tasks, and enhances JavaScript by providing classes and inheritance.
3. MooTools:It provides an API that can make common JavaScript programming simpler, including some lightweight effects and animation functions.
4.YUI - Yahoo! User interface framework, a large library covering a large number of functions, from simple JavaScript functions to complete Internet widgets.
5.Ext JS - customizable widget for building rich Internet applications.
6.Dojo - toolkit for DOM operations, events, widgets, etc.
7.Script.aculo.us - an open source JavaScript framework for visual effects and interface behavior.
8.Uize - widgets, AJAX, DOM, templates, and so on.


# Under the Hood
JS engine is mainly responsible for converting JS code into machine code that can be executed by machine, while some WEB API invoked in JS code is provided by its running environment, JS is running on single thread, and each time the code is extracted from the call stack, the code is invoked. If the current code is very time-consuming, it will block the current thread and cause the browser to jam. The callback function is called by adding to the event queue, waiting for the event loop to be taken out and put into the call stack. Only when event loop listens that the call stack is empty, it will take the callback function from the queue head from the event queue and put it into the call stack.

## JS Engine
JS engine mainly analyzes the morphology and syntax of JS code, and compiles the code into executable machine code through the compiler for the computer to execute.
```JavaScript
//Example

```
