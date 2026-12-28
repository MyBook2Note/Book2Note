**Part A: Arrays**

**2.1 What is an array?**
An array is a data structure used to store multiple values.
In traditional arrays, elements are generally stored in contiguous memory locations and usually have the same data type.

Python provides different ways to work with array-like data:
Lists.
The array module.
NumPy arrays.

The most commonly used structure for general-purpose collections in Python is the list.
**Method 1: Python Lists**
A list is an ordered, mutable collection that allows duplicate values and elements of different data types.

Example:

numbers = [10, 20, 30, 40]
print(numbers)
Output:
[10, 20, 30, 40]

**Characteristics:**
Ordered: Maintains insertion order.
Mutable: Values can be changed.
Allows duplicates.
Allows different data types.
Supports indexing and slicing.

Example:
data = [10, "Python", 20.5, True]
print(data)

**2.3 Accessing list elements**
Python uses zero-based indexing.
Positive indexing starts from zero.
Negative indexing starts from the end.

numbers = [10, 20, 30, 40, 50]

print(numbers[0])
print(numbers[2])
print(numbers[-1])
Output:
10
30
50

**2.4 List slicing**
Slicing extracts a portion of a list.

Syntax:
list[start:stop:step]

start: Starting index, included.
stop: Ending index, excluded.
step: Number of positions to skip.

Example:
numbers = [10, 20, 30, 40, 50, 60]

print(numbers[1:4])
print(numbers[:3])
print(numbers[2:])
print(numbers[::2])
print(numbers[::-1])

Output:
[20, 30, 40]
[10, 20, 30]
[30, 40, 50, 60]
[10, 30, 50]
[60, 50, 40, 30, 20, 10]

**2.5 List methods**
### Python List Methods
These are some of the important built-in list methods you should know.

| Method | Purpose |
|:---|:---|
| `append()` | Adds a single element to the end of the list. |
| `extend()` | Adds multiple elements from an iterable to the end of the list. |
| `insert()` | Inserts an element at a specified index. |
| `remove()` | Removes the first matching value from the list. |
| `pop()` | Removes and returns an element from the list. |
| `clear()` | Removes all elements from the list. |
| `index()` | Returns the index of the first matching element. |
| `count()` | Returns the number of occurrences of an element. |
| `sort()` | Sorts the list in ascending order by default (in place). |
| `reverse()` | Reverses the order of elements in the list (in place). |
| `copy()` | Creates a shallow copy of the list. |

**Method 2: Using the Array Module**

Python provides an array module to create arrays containing elements of the same type.
Syntax:
import array
array_name = array.array(typecode, elements)

Example:
import array
numbers = array.array('i', [10, 20, 30, 40, 50])
print(numbers)
Output:
array('i', [10, 20, 30, 40, 50])

Here:
import array imports the array module.
'i' represents a signed integer type.
[10, 20, 30, 40, 50] represents the elements.

**3. Indexing in Arrays**
Indexing means accessing individual elements using their positions.
Python uses zero-based indexing, which means the first element has index 0.

Example:
numbers = [10, 20, 30, 40, 50]
print(numbers[0])
print(numbers[1])
print(numbers[2])
print(numbers[3])
print(numbers[4])
Output:
10
20
30
40
50

Negative Indexing
Python also supports negative indexing.
-1 represents the last element.
-2 represents the second-last element.
-3 represents the third-last element.

Example:
numbers = [10, 20, 30, 40, 50]
print(numbers[-1])
print(numbers[-2])
print(numbers[-3])
Output:
50
40
30

**4. Traversing an Array**
Traversal means visiting each element of an array one by one.
We can traverse an array using a for loop or a while loop.

**Using a for loop**
numbers = [10, 20, 30, 40, 50]

for num in numbers:
    print(num)
Output:
10
20
30
40
50

**Using a while loop:**

numbers = [10, 20, 30, 40, 50]
i = 0
while i < len(numbers):
    print(numbers[i])
    i += 1
Output:
10
20
30
40
50

**5. Insertion in Arrays**
Insertion means adding a new element to an existing array.
Python provides different methods for inserting elements.

**A. append()**
Adds an element at the end of the list.

numbers = [10, 20, 30]
numbers.append(40)
print(numbers)
Output:
[10, 20, 30, 40]

**B. insert()**
Adds an element at a specified index.

Syntax:
list.insert(index, element)

Example:
numbers = [10, 20, 30, 40]
numbers.insert(2, 25)
print(numbers)
Output:
[10, 20, 25, 30, 40]
Here, 25 is inserted at index 2.

**C. extend()**
Adds multiple elements to the end of a list.
numbers = [10, 20, 30]
numbers.extend([40, 50, 60])
print(numbers)
Output:
[10, 20, 30, 40, 50, 60]

**6. Deletion in Arrays**
Deletion means removing an element from an array.
Python provides several methods.

**A. remove()**
Removes the first occurrence of a specified value.

numbers = [10, 20, 30, 40]
numbers.remove(20)
print(numbers)
Output:
[10, 30, 40]

**B. pop()**
Removes and returns an element from a specified index.

numbers = [10, 20, 30, 40]
numbers.pop(2)
print(numbers)
Output:
[10, 20, 40]
If no index is specified, pop() removes the last element.

numbers = [10, 20, 30, 40]
numbers.pop()
print(numbers)
Output:
[10, 20, 30]

**C. del keyword**
Deletes an element or a range of elements.

numbers = [10, 20, 30, 40, 50]
del numbers[1]
print(numbers)
Output:
[10, 30, 40, 50]

**D. clear()**
Removes all elements from a list.

numbers = [10, 20, 30]
numbers.clear()
print(numbers)
Output:
[]

**7. Updating Elements in Arrays**
Updating means changing an existing element.

Example:
numbers = [10, 20, 30, 40]
numbers[1] = 100
print(numbers)
Output:
[10, 100, 30, 40]
Here, the element at index 1 is changed from 20 to 100.

**8. Searching in Arrays**
Searching means finding whether a particular element exists in an array.
There are two common searching techniques.
A. Linear Search
Linear search checks each element one by one until the required element is found.

Example:
numbers = [10, 20, 30, 40, 50]
target = 30
for i in range(len(numbers)):
    if numbers[i] == target:
        print("Element found at index", i)
        break
else:
    print("Element not found")
    
Output:
Element found at index 2
Time complexity: O(n).

**B. Binary Search**
Binary search repeatedly divides a sorted array into two halves to find an element.
Important: Binary search requires the array to be sorted.

Example:
numbers = [10, 20, 30, 40, 50]
target = 40
low = 0
high = len(numbers) - 1

while low <= high:
    mid = (low + high) // 2

    if numbers[mid] == target:
        print("Element found at index", mid)
        break

    elif numbers[mid] < target:
        low = mid + 1

    else:
        high = mid - 1
else:
    print("Element not found")
    
Output:
Element found at index 3
Time complexity: O(log n).

**9. Sorting Arrays**
Sorting means arranging elements in ascending or descending order.
A. Ascending Order

numbers = [50, 10, 40, 20, 30]
numbers.sort()
print(numbers)
Output:
[10, 20, 30, 40, 50]

**B. Descending Order**

numbers = [50, 10, 40, 20, 30]
numbers.sort(reverse=True)
print(numbers)
Output:
[50, 40, 30, 20, 10]

**C. Using sorted()**
The sorted() function returns a new sorted list without modifying the original list.

numbers = [40, 10, 30, 20]
new_numbers = sorted(numbers)
print(new_numbers)
print(numbers)
Output:
[10, 20, 30, 40]
[40, 10, 30, 20]

12. Multidimensional Arrays
A multidimensional array is an array containing other arrays.
A two-dimensional array is commonly represented as rows and columns.
In basic Python, we can represent it using nested lists.

Example:
matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]
print(matrix[0])
print(matrix[1][2])

Output:
[1, 2, 3]
6
Here:
matrix[0] accesses the first row.
matrix[1][2] accesses the element in the second row and third column.

**Traversing a 2D array:**

matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]
for row in matrix:
    for element in row:
        print(element, end=" ")

    print()
    
Output:
1 2 3
4 5 6
7 8 9

**13. Time Complexity of Array Operations**
Time complexity describes how the execution time of an operation changes as the number of elements increases.
### Time Complexity of Python Lists

| Operation | Time Complexity |
|:---|:---:|
| Access by index | `O(1)` |
| Update by index | `O(1)` |
| Traversal | `O(n)` |
| Search | `O(n)` |
| Append | `O(1)` amortized |
| Insert at beginning | `O(n)` |
| Insert in middle | `O(n)` |
| Delete from beginning | `O(n)` |
| Delete from middle | `O(n)` |
| Sorting | `O(n log n)` |
_____________________________________________________________________________


**2.2 Strings in Python**

**1. What is a String?**
A string is a sequence of characters enclosed within single quotes, double quotes, or triple quotes.
Strings are used to store text, names, sentences, messages, and other character-based information.

Example:
name = "Python"
message = 'Hello World'
print(name)
print(message)

Output:
Python
Hello World

**2. Creating Strings in Python**
Python supports three common ways to create strings.

A. Single Quotes
name = 'Python'
print(name)

B. Double Quotes
name = "Python"
print(name)

C. Triple Quotes
Triple quotes are used for multiline strings.
message = """Welcome to
Python Programming
Language"""
print(message)

Output:
Welcome to
Python Programming
Language

**3. String Indexing**
Indexing means accessing individual characters using their positions.
Python follows zero-based indexing.

Example:
text = "PYTHON"

print(text[0])
print(text[1])
print(text[2])
print(text[3])
Output:
P
Y
T
H

Negative Indexing
Negative indexing allows us to access characters from the end of a string.

text = "PYTHON"
print(text[-1])
print(text[-2])
print(text[-3])

Output:
N
O
H

**4. String Traversal**
Traversal means accessing each character of a string one by one.
Using a for loop:

text = "PYTHON"
for ch in text:
    print(ch)
    
Output:
P
Y
T
H
O
N

**Using a while loop:**
text = "PYTHON"
i = 0
while i < len(text):
    print(text[i])
    i += 1
    
Output:
P
Y
T
H
O
N

**5. String Slicing**
String slicing allows us to extract a particular portion of a string.
Syntax:
string[start:end:step]

Example:
text = "PROGRAMMING"
print(text[0:4])
print(text[4:8])
print(text[:5])
print(text[5:])
print(text[::-1])

Output:
PROG
RAMM
PROGR
AMMING
GNIMMARGORP

**Important points:**
The starting index is included.
The ending index is excluded.
Negative indexes are supported.
A negative step can reverse a string.

**6. String Immutability**
One of the most important properties of strings in Python is that strings are immutable.
Immutable means that once a string is created, its individual characters cannot be modified directly.

Example:
text = "Python"
text[0] = "J"
print(text)

Output:
TypeError

This happens because strings do not support item assignment.
However, we can create a new string.


text = "Python"
new_text = "J" + text[1:]
print(new_text)

Output:
Jython
The original string remains unchanged.

**7. String Concatenation**
Concatenation means joining two or more strings together.
The + operator is used for concatenation.

Example:
first = "Hello"
second = "World"
result = first + " " + second
print(result)

Output:
Hello World
8

**B. Repetition (*)**
The repetition operator repeats a string multiple times.

Example:
text = "Python "
print(text * 3)

**C. Membership Operators (in and not in)**
These operators check whether a particular character or substring exists in a string.

**D. Comparison Operators**
Strings can be compared using operators such as ==, !=, >, and <.
String comparisons are based on Unicode character values.

### D. String Comparison Operators

Strings can be compared using comparison operators such as `==`, `!=`, `>`, `<`, `>=`, and `<=`.
String comparisons are performed lexicographically based on Unicode character values.
_______________________________________________________________________________


| Operator | Description |
|:---:|:---|
| `==` | Checks whether two strings are equal. |
| `!=` | Checks whether two strings are not equal. |
| `>` | Checks whether the first string is greater than the second string. |
| `<` | Checks whether the first string is less than the second string. |
| `>=` | Checks whether the first string is greater than or equal to the second string. |
| `<=` | Checks whether the first string is less than or equal to the second string. |

## 7. Important String Methods
Python provides many built-in string methods to perform different operations.
### A. Case Conversion Methods
Used to change the case of characters in a string.

| Method | Description |
|:---|:---|
| `upper()` | Converts all characters to uppercase. |
| `lower()` | Converts all characters to lowercase. |
| `title()` | Converts the first character of each word to uppercase. |
| `capitalize()` | Converts the first character of the string to uppercase and the remaining characters to lowercase. |
| `swapcase()` | Converts uppercase characters to lowercase and lowercase characters to uppercase. |
| `casefold()` | Performs aggressive lowercase conversion for case-insensitive comparisons. |

### B. Searching Methods
Used to search for characters or substrings within a string.
| Method | Description |
|:---|:---|
| `find()` | Returns the first position of a substring, or `-1` if not found. |
| `rfind()` | Returns the last position of a substring, or `-1` if not found. |
| `index()` | Returns the first position of a substring; raises a `ValueError` if not found. |
| `count()` | Returns the number of occurrences of a substring. |

**C. Replacing Methods**
The replace() method replaces a particular substring with another substring.
Syntax:
string.replace(old, new, count)

### D. Removing Spaces
Used to remove unwanted whitespace from the beginning and/or end of a string.
| Method | Description |
|:---|:---|
| `strip()` | Removes leading and trailing whitespace. |
| `lstrip()` | Removes leading whitespace (from the left side). |
| `rstrip()` | Removes trailing whitespace (from the right side). |

**E. Splitting and Joining Strings**
split() divides a string into a list of substrings.
join() combines multiple strings into a single string using a separator.

text = "Python is easy to learn"
words = text.split()
print(words)
result = "-".join(words)
print(result)

Output:
['Python', 'is', 'easy', 'to', 'learn']
Python-is-easy-to-learn



