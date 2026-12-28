
**1.1 What is a variable?**
A variable is a named reference used to store or access data in a Python program.

Python is dynamically typed, which means we do not need to explicitly declare the data type of a variable. Python determines its type at runtime.

Syntax:
variable_name = value

Example:
name = "Rahul"
age = 22
salary = 25000.50
is_employee = True

print(name)
print(age)

**1.2 Rules for naming variables**
Variable names can contain letters, numbers and underscores.

A variable name cannot start with a number.

Spaces are not allowed.

Python keywords cannot be used as variable names.

Variable names are case-sensitive.

Use meaningful variable names.

**1.3 Types of data types in Python**
A data type defines the kind of value a variable represents.

Python provides several built-in data types.
| Data Type | Description | Example |
|-----------|-------------|---------|
| `int` | Integer numbers | `10`, `100` |
| `float` | Decimal numbers | `10.5`, `3.14` |
| `complex` | Complex numbers | `2+3j` |
| `str` | String/text | `"Python"` |
| `bool` | Boolean values | `True`, `False` |
| `list` | Ordered, mutable collection | `[1, 2, 3]` |
| `tuple` | Ordered, immutable collection | `(1, 2, 3)` |
| `set` | Collection of unique elements | `{1, 2, 3}` |
| `dict` | Key-value collection | `{"name": "Rahul"}` |
| `NoneType` | Represents absence of a value | `None` |

Example:
a = 10
b = 10.5
print(type(a))
print(type(b))
o/p
<class 'int'>
<class 'float'>

**1.4 Mutable and immutable data types**
**Mutable**: Objects whose contents can be modified after creation.
Examples:
List
Dictionary
Set

**Immutable**: Objects whose values cannot be modified after creation.
Examples:
Integer
Float
String
Tuple
Boolean
Frozen set
# Mutable example
numbers = [10, 20, 30]
numbers[0] = 100
print(numbers)
O/P - [100, 20, 30]

# Immutable example
name = "Python"
# name[0] = "J"  # TypeError
name = "Java"
print(name)
O/p - Java

**1.5 Type conversion**
Type conversion means converting one data type into another.
There are two types:

Implicit type conversion – Python automatically converts a value when appropriate.
Explicit type conversion – The programmer converts a value using functions.

**Example of implicit conversion:**
a = 10
b = 2.5
result = a + b
print(result)
print(type(result))
O/P - 12.5
     <class 'float'>

**Example of explicit conversion:**
age = "22"
age = int(age)
print(age)
print(type(age))
O/P - 22
<class 'int'>

**1.6 Taking input from the user**
The input() function accepts user input.
Important: input() always returns a string.
Eg:
name = input("Enter your name: ")

**Interview questions**

Q1. What is dynamic typing in Python?
Python does not require variables to have explicitly declared types. A variable can refer to objects of different types during program execution.
x = 10
x = "Python"

Q2. Difference between mutable and immutable objects?
Mutable objects can be modified after creation, whereas immutable objects cannot be modified.

Q3. What is the difference between is and ==?
== checks whether two objects have equal values.
is checks whether two references point to the same object.

Q4. What does type() do?
It returns the type of an object.
