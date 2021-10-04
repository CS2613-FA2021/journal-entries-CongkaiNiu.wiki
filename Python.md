Welcome to the journal-entries-CongkaiNiu wiki!

# What is python

Python is a scripting language that combines interpretation, compilation, interactivity, and object-oriented.And python is designed to be very readable, and it has a more distinctive grammatical structure than other languages.

# Features of Python

1. Easy to learn
2. free
3. open source 
4. rich library 
5. easy to maintain

# Data Type

1. int,Assign an integer variable
```
a = 100
```
2. str,Assign a string variable
```
b = "page"
```
3. float,Assign a float variable
```
c = 100.0
``` 

# Operator
## Arithmetic Operator
1. +:plus
2. -:Subtraction
3. *:multiply
4. /:division
5. %:mode 
6. **:power 
7. //:Divide-returns the integer part of the quotient (rounded down)

## Comparison operator
1. ==:equal
2. !=:not equal to
3. &gt;:bigger
4. <:smaller
5. &gt;=：greater or equal to
6. <=：Less than or equal to

## Assignment operator

 1. =	：c = a + b Assign the result of a + b to c
 2. +=	：c += a Equivalent to c = c + a
 3. -=	：c -= a Equivalent to c = c - a
 4. *=	：c *= a Equivalent to c = c * a
 5. /=	：c /= a Equivalent to c = c / a
 6. %=	：c %= a Equivalent to c = c % a
 7. **=	：c **= a Equivalent to c = c ** a
 8. //=	：c //= a Equivalent to c = c // a


# Conditional statements
```
if Analyzing conditions 1:
   Execute statement 1……
elif Analyzing conditions 2:
   Execute statement 2……
elif Analyzing conditions 3:
   Execute statement 3……
else:
    Execute statement 4……
```
# Loop
## For loop
```
for iterating_var in sequence:
   statements(s)
```
## While loop
```
while  Analyzing conditions (condition)：
     Execute statement (statements)……
```
## break and continue
1. break:The interrupt statement terminates the loop statement, that is, there is no error condition in the loop condition or the sequence has not been completely restored, and the execution of the loop statement will also stop.
2. continue: The continue statement is used to tell Python to skip the remaining statements in the current loop, and then continue to the next loop.

# Object-oriented
Python has been an object-oriented language since the beginning of its design. Because of this, it is easy to create a class and object in Python.
## Introduction to Object-Oriented Technology
1. Class: Used to describe a collection of objects with the same properties and methods. It defines the attributes and methods common to each object in 
  the collection. Objects are instances of classes.
2. Method: The function defined in the class.
3. Class variables: Class variables are common in the entire instantiated object. Class variables are defined in the class and outside the function body. 4. Class variables are usually not used as instance variables.
5. Data members: class variables or instance variables are used to process data related to the class and its instance objects.
6. Method rewriting: If the method inherited from the parent class cannot meet the needs of the child class, it can be rewritten. This process is called 
   method override, also known as method rewriting.
7. Local variable: The variable defined in the method only acts on the class of the current instance.
8. Instance variable: In the declaration of a class, attributes are represented by variables. This kind of variable is called an instance variable, and 
   an instance variable is a variable modified with self.
9. Inheritance: That is, a derived class inherits the fields and methods of the base class. Inheritance also allows an object of a derived class to be 
   treated as a base class object. For example, there is such a design: a Dog type object derives from the Animal class, which simulates an "is-a" 
   relationship (example diagram, Dog is an Animal).
10. Instantiation: Create an instance of a class, a specific object of the class.
11. Object: An instance of a data structure defined by a class. The object includes two data members (class variables and instance variables) and 
    methods.
# Standard library overview
1. Operating system interface：import os
2. Command line parameters: import glob
3. Regular string matching: import re
4. Math :import math
5. Random:  import random
6. Access the internet : from urllib.request import urlopen
7. Date and time: from datetime import date
8. data compression: import zlib
9. Performance measurement: from timeit import Timer

# Classes and objects
Python is an object-oriented programming language.Almost everything in Python is an object, with attributes and methods.
## Create class
```
class FClass:
  x = 5
```
## Create object
```
p1 = FClass()
print(p1.x)
```
## __init__()Function
All classes have a function called __init__(), which is always executed when the class is started.Use the __init__() function to assign values ​​to object properties, or other operations that need to be performed when the object is created.

```
class S:
  def __init__(self, n, a):
    self.n= n
    self.a= a

p1 = s("Bill", 63)

print(p1.n)
print(p1.a)
```

# Python inheritance
Inheritance allows us to define a class that inherits all the methods and properties of another class.
## Create a parent class
Any class can be a parent class, so the syntax is the same as creating any other class
```
class Person:
  def __init__(self, fname, lname):
    self.f= fname
    self.l= lname

  def p(self):
    print(self.f, self.l)

x = Person("Kai", "Niu")
x.p()
```
## Create subclass
```
class Student(Person):
  pass
```
If you don't want to add any other attributes or methods to this class, use the pass keyword.
Now, the Student class has the same properties and methods as the Person class.

## super()
Make the child class inherit all methods and properties from its parent.
```
class Student(Person):
  def __init__(self, fname, lname):
    super().__init__(fname, lname)
```

