**1.1 What is a function?**
A function is a reusable block of code that performs a specific task.
Instead of writing the same code multiple times, we can write it once inside a function and call it whenever required.
For example, suppose you want to add two numbers. You could write the addition code multiple times, or create a function that performs addition.
Syntax:

def function_name(parameters):
    # Code to execute
    return result
Explanation:
def: Keyword used to define a function.
function_name: Name of the function.
parameters: Inputs accepted by the function.
return: Sends the result back to the caller.

Eg:
def greet():
    print("Hello, Welcome to Python!")

greet()

Benefits of functions:
Code reusability.
Reduces code duplication.
Makes programs easier to understand.
Makes debugging easier.
Improves code organization.
Makes testing easier.

### A. Built-in Functions

Built-in functions are predefined functions provided by Python. They can be used directly without defining them manually.

**Common Built-in Functions:**
| Function | Purpose |
|:---|:---|
| `print()` | Displays output on the screen. |
| `input()` | Takes input from the user. |
| `len()` | Returns the number of items in an object. |
| `type()` | Returns the data type of a value. |
| `int()` | Converts a value into an integer. |
| `float()` | Converts a value into a floating-point number. |
| `str()` | Converts a value into a string. |
| `max()` | Returns the maximum value. |
| `min()` | Returns the minimum value. |
| `sum()` | Calculates the sum of iterable elements. |
| `sorted()` | Returns a sorted list of elements. |
| `range()` | Generates a sequence of numbers. |
| `abs()` | Returns the absolute value of a number. |
| `round()` | Rounds a number to the specified number of decimal places. |

**B. User-defined functions**
Functions created by programmers using the def keyword.
def calculate_square(number):
    return number * number

print(calculate_square(5))

**1.4 Function arguments and parameters**

These are important concepts.
Parameters are variables mentioned in the function definition.
Arguments are actual values passed when calling the function.

Example:

def greet(name):  # name is parameter
    print("Hello", name)

greet("Rahul")    # Rahul is argument
Python supports several ways of passing arguments.

**A. Positional arguments**
Arguments are passed according to their position.
def student(name, age):
    print(name, age)

student("Rahul", 21)

**B. Keyword arguments**
Arguments are passed using parameter names.
def student(name, age):
    print(name, age)

student(age=21, name="Rahul")

**C. Default arguments**
A parameter can have a default value.
If the caller does not provide an argument, Python uses the default.

def greet(name="Guest"):
    print("Hello", name)
greet("Rahul")
greet()

**Important: Parameters with default values must generally come after parameters without default values.**
Correct:
def student(name, age=20):
    pass

**D. Variable-length arguments (*args)**
Used when we don't know how many positional arguments will be passed.
def add(*numbers):
    total = 0
    for n in numbers:
        total += n

    return total

print(add(10, 20))

**E. Variable-length keyword arguments** (**kwargs)
Used when we don't know how many keyword arguments will be passed.

def student(**details):
    for key, value in details.items():
        print(key, ":", value)

student(name="Rahul", age=21, city="Pune")
    
**1.5 Return statement**
The return statement sends a value from a function back to its caller.

### Difference Between `print()` and `return`

| `print()` | `return` |
|:---|:---|
| Displays output on the screen. | Sends a value back to the calling function. |
| Does not return a value by default (`None`). | Returns a value that can be stored and reused. |
| Mainly used for displaying information. | Mainly used for returning results from a function. |

def add1(a, b):
    print(a + b)
x = add1(10, 20)
print("x:", x)
x: None

Why is x None?
Because add1() displays the result but does not return anything.
If a function does not explicitly return a value, Python returns None.

**1.6 Lambda functions**
A lambda function is a small anonymous function created using the lambda keyword.

Syntax:
lambda arguments: expression
Eg:
square = lambda x: x * x
print(square(5))

**1.7 Recursion**
Recursion occurs when a function calls itself.
Every recursive function should have:
Base condition: Stops recursion.
Recursive call: Calls the same function with a smaller or simpler problem.

Example: Factorial.
def factorial(n):
    if n == 0 or n == 1:
        return 1

    return n * factorial(n - 1)
print(factorial(5))

**1.8 Scope of variables**
Scope determines where a variable can be accessed.
Python has four commonly discussed scopes, known as LEGB:
Local
Enclosing
Global
Built-in

**A. Local variable**
A variable created inside a function.

def test():
    x = 10
    print(x)
test()

**B. Global variable**
A variable declared outside functions.

x = 100
def test():
    print(x)
test()

**C. global keyword**
Used when you want to reassign a global variable inside a function.
x = 10
def change():
    global x
    x = 50
change()
print(x)

**D. nonlocal keyword**
Used to modify a variable in an enclosing function.

def outer():
    x = 10
    def inner():
        nonlocal x
        x = 20
    inner()
    print(x)
outer()

____________________________________________

**1.9 Important advanced function concepts**

**First-class functions**
In Python, functions are objects. They can be assigned to variables, passed as arguments, and returned from other functions.

def greet():
    return "Hello"
message = greet
print(message())

**Higher-order functions**
A function that accepts another function as an argument or returns a function.

def calculate(func, a, b):
    return func(a, b)

def add(a, b):
    return a + b
print(calculate(add, 10, 20))
Output:
30

**Decorators**
A decorator adds functionality to an existing function without modifying its original code.

def decorator(func):
    def wrapper():
        print("Before function")
        func()

        print("After function")
    return wrapper
    
@decorator
def greet():
    print("Hello")
greet()

**Decorators are widely used in:**
Authentication.
Logging.
Performance measurement.
Web frameworks.
Access control.

**Generators**
Generators produce values one at a time using yield.

def numbers():
    yield 1
    yield 2
    yield 3

for n in numbers():
    print(n)
**Unlike a function that returns a complete list, a generator can produce values lazily, which can save memory.**

**Function annotations**
You can add type hints to parameters and return values.
Python does not automatically enforce these type hints at runtime.

def add(a: int, b: int) -> int:
    return a + b

    
    

    
