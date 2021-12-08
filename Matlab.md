# What is Matlab?
MATLAB (Matrix Lab) is the fourth-generation high-level programming language and interactive environment for digital computing, visualization and programming.It allows matrix manipulation; function and data drawing; algorithm realization; creation of user interface; interaction with programs written in other languages; analysis of data; development of algorithms; and creation of models and applications.
# Syntax and Sementics
## Data type
1. int:Signed integer
2. uint: Unsigned integer
3. single: Single-precision numerical data
4. double: Double-precision numeric data
5. logical: Logical value 1 or 0, representing true and false respectively
6. char: Character data (strings are stored as character vectors)
```MatLab
str = 'Hello World!'
n = 2345
d = double(n)
un = uint32(789.50)
rn = 5678.92347
c = int32(rn)

```
### Data type conversion
MATLAB provides various functions for converting values ​​from one data type to another.
1. int2str: Convert integer data to string
2. mat2str: Convert matrix to string
3. num2str: Convert number to string
4. str2double: Convert string to double precision value
5. str2num: Convert string to number

### Data type determination
MATLAB provides various functions to identify the data type of a variable.
1. isinteger: Determine if the input is an integer array
2. isfloat: Determine if the input is a float array
3. isvector: Determine if the input is a vector
4. isscalar: Determine whether the input is a scalar
5. isnumeric:Determine if the input is a numeric array
```MatLab
x = 'Hello'
isinteger(x)
isfloat(x)
isvector(x)
isscalar(x)
isnumeric(x)
```
## Operator
An operator is a symbol that tells the compiler to perform specific mathematical or logical operations
### Arithmetic Operator
1.  +: add
2.  -: minus
3.  *: Matrix multiplication
4.  .*:Array multiplication.
5.  /:Slash or matrix right division.
6.  ./: Array right division. 
7.  ^: Matrix power
8.  .^:Array power

### Relational operator
1. ==: equal value
2. ~=: not equal
3. &gt;: bigger
4. <: smaller
5. &gt;=: bigger or equal
6. <=: small or equal

### Set operator
1. intersect(A,B): Sets the intersection of two arrays; returns the common value of A and B. The returned values ​​are arranged in order.
2. ismember(A,B): Returns an array of the same size as A, which contains 1 (true), where the elements of A are located in B. In other positions, it returns 0 (false).
3. issorted(A): If the elements are arranged in sorted order, it returns logic 1 (true), otherwise it returns logic 0 (false).
4. setdiff(A,B): Set the difference between two arrays; return the value in A that is not in B.

## Conditional statements
![cs](https://www.cainiaojc.com/static/upload/210417/1041380.jpg)

### if statements
```MatLab
a = 100;
b = 200;
    % check the boolean condition 
   if( a == 100 )
   
       % if condition is true then check the following 
       if( b == 200 )
       
          % if condition is true then print the following 
          fprintf('Value of a is 100 and b is 200
' );
       end
       
   end
   fprintf('Exact value of a is : %d
', a );
   fprintf('Exact value of b is : %d
', b );
```
### switch statement
```MatLab
grade = 'B';
   switch(grade)
   case 'A' 
      fprintf('Excellent!
' );
   case 'B' 
       fprintf('Well done
' );
   case 'C' 
      fprintf('Well done
' );
   case 'D'
      fprintf('You passed
' );
   
   case 'F' 
     fprintf('Better try again
' );
     
   otherwise
     fprintf('Invalid grade
' );
   end

```
## Loop statement
![ls](https://www.cainiaojc.com/static/upload/210417/1049150.jpg)

### while loop
```MatLab
a = 10;
% while loop execution 
while( a < 20 )
  fprintf('value of a: %d\n', a);
  a = a + 1;
end

```

### for loop
```MatLab
for i=2:100
       for j=2:100
        if(~mod(i,j)) 
            break; % if factor found, not prime
        end 
      end
      if(j > (i/j))
          fprintf('%d is prime
', i);
      end
end

```
## Function
A function is a group of statements that perform a task together. In MATLAB, functions are defined in separate files. The file name and function name should be the same.
### Grammer
```MatLab
function [out1,out2, ..., outN] = myfun(in1,in2,in3, ..., inN)
```
### Lambda function
It is defined in a single MATLAB statement. It consists of a MATLAB expression and any number of input and output parameters.
```MatLab
f = @(arglist)expression
```
### Main and sub-functions
Any function other than anonymous functions must be defined in the file. Each function file contains a required main function that appears first, and any number of optional sub-functions that follow and are used by the main function.
### Private function
Private functions are main functions that are visible only to a limited set of other functions.

## Graph
### Bar
![bar](https://www.cainiaojc.com/static/upload/210417/1313120.jpg)
```MatLab
x = [1:10];
y = [75, 58, 90, 87, 50, 85, 92, 75, 60, 95];
bar(x,y), xlabel('Student'),ylabel('Score'),
title('First Sem:')
print -deps graph.eps
```
### contour line
![cl](https://www.cainiaojc.com/static/upload/210417/1313121.jpg)
```MatLab
[x,y] = meshgrid(-5:0.1:5,-3:0.1:3);   
g = x.^2 + y.^2;                       
contour(x,y,g)                         
print -deps graph.eps
```
### Three-dimensional map
![tdm](https://www.cainiaojc.com/static/upload/210417/1313123.jpg)
```MatLab
[x,y] = meshgrid(-2:.2:2);
g = x .* exp(-x.^2 - y.^2);
surf(x, y, g)
print -deps graph.eps
```

# Data Structures and Libraries
## Array
All variables of all data types in MATLAB are multidimensional arrays. A vector is a one-dimensional array, and a matrix is ​​a two-dimensional array.

### Magic squre
The magic() function creates a magic square. It takes a singular parameter, which gives the size of the square. The parameter must be a scalar greater than or equal to 3.
```MatLab
ans =
   16     2     3    13
   5    11    10     8
   9     7     6    12
   4    14    15     1
```
### Multidimensional Arrays
An array with more than two dimensions is called a multidimensional array in MATLAB.
```MatLab
ans(:,:,1) =

   0   0   0
   0   0   0
   0   0   0

ans(:,:,2) =

   1   2   3
   4   5   6
   7   8   9
```

## Vector
A vector is a one-dimensional array of numbers. 
```MatLab
A = [7, 11, 15, 23, 9];
B = [2, 5, 13, 16, 20];
C = A + B;
D = A - B;
disp(C);
disp(D)
```

## Matrix
The matrix is ​​a two-dimensional array of numbers.
```MatLab
a = [ 1 2 3 ; 4 5 6; 7 8 9];
new_mat = a([2,3,2,3],:)
```

# Supported Paradigms
Matlab supports object-oriented programming, functional programming,Imperative programming.

## Object-oriented programming
Object-oriented programming (OOP) allows you to group the solver’s configuration parameters (properties) with its functions (methods) into a single definition, or class. Everything a user will need to properly execute this solver is defined in this class.
```MatLab
classdef mydate
   % write a description of the class here.
       properties
       % define the properties of the class here, (like fields of a struct)
           minute = 0;
           hour;
           day;
           month;
           year;
       end
       methods
       % methods, including the constructor are defined in this block
           function obj = mydate(minute,hour,day,month,year)
           % class constructor
               if(nargin > 0)
                 obj.minute = minute;
                 obj.hour   = hour;
                 obj.day    = day;
                 obj.month  = month;
                 obj.year   = year;
               end
           end
           function obj = rollDay(obj,numdays)
               obj.day = obj.day + numdays;
           end
       end
   end

```
## Functional programming
They're nice and compact and almost invisible in their simplicity. Plus, if I can write an anonymous function to do something, I don't need to write a .m file, and that can save me from file clutter on larger projects and from having to send someone a dozen files instead of sending one clean script.
```MatLab
% First, calculate a state transition matrix that represents a harmonic
% oscillator with damping.
Phi = expm(0.5*[0 1; -1 -0.2]);

% Now create the loop.
x   = loop({[1; 0], 1}, ...                  % Initial state
           @(x,k) k <= 100, ...              % While k <= 100
           @(x,k) {[x, Phi * x(:, end)], ... %   Update x
                   k + 1}, ...               %   Update k
           @(x,k) x);                        % End, return x

% Create a plot function.
plot_it = @(n, x, y, t) {subplot(2, 1, n), ...            % Select subplot.
                         plot(x), ...                     % Plot the data.
                         iif(nargin==4, @() title(t), ... % If there's a
                             true,        []), ...        % title, add it.
                         ylabel(y), ...                   % Label y
                         xlabel('Time (s)')};             % and x axes.

% Plot the result.
plot_it(1, x(1, :), 'Position (m)', 'Harmonic Oscillator');
plot_it(2, x(2, :), 'Velocity (m/s)');
```
## Imperative programming
It commands the machine how to process a thing to achieve the results you want, but it can only execute user commands unconditionally without making changes. It will tell the program step by step how to run, and it makes the code more refined and more refined. Rigorous and easier to understand.

# Under the Hood
## Simulink
Simulink is integrated with MATLAB, a simulation and model-based design environment for dynamic and embedded systems. Simulink, also developed by MathWorks, is a data flow graphical programming language tool for modeling, simulating and analyzing multi-domain dynamic systems. It is basically a graphical block diagram drawing tool with a customizable block library set.
###  Simulink support:
1. System level design
2. simulation
3. Automatic code generation
4. Embedded system testing and verification
### Special notes
1. Stateflow allows the development of state machines and flowcharts.
2. Simulink Coder allows the generation of C source code for automatic real-time implementation of the system.
3. xPC Target and x86-based real-time systems provide an environment for real-time simulation and testing of Simulink and Stateflow models on physical systems.
4. Embedded Coder supports specific embedded targets.
5. HDL Coder allows automatic generation of synthesizable VHDL and Verilog.
6. SimEvents provides a graphical component library for modeling the queuing system.

## Octave
Most MATLAB programs run in Octave, but some Octave programs may not run in MATLAB because Octave allows certain syntax that MATLAB cannot use.
```MatLab
[x,y] = meshgrid(-2:.2:2);
g = x .* exp(-x.^2 - y.^2);
surf(x, y, g)
print -deps graph.eps
```

# Reference
1. https://www.cainiaojc.com/matlab/matlab-matrics.html
2. https://www.w3cschool.cn/matlab/matlab-o7xk28j0.html
3. https://www.mathworks.com/company/newsletters/articles/introduction-to-object-oriented-programming-in-matlab.html
4. https://www.cs.ubc.ca/~murphyk/Software/matlabTutorial/html/objectOriented.html#25
5. https://www.mathworks.com/matlabcentral/mlc-downloads/downloads/submissions/39735/versions/4/previews/html/functional_programming_examples.html
6. https://zhuanlan.zhihu.com/p/34445114