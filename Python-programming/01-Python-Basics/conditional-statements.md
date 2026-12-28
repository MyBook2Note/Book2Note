**3. Conditional Statements**

**3.1 What are conditional statements?**
Conditional statements are used to make decisions based on conditions.
They allow a program to execute different code blocks depending on whether a condition is true or false.

Python supports:
if
if-else
if-elif-else
Nested if

**3.2 If statement**
Executes a block only when the condition is true.
Syntax:
if condition:
    statement
    
Example:
age = 20
if age >= 18:
    print("Eligible to vote")
Output:
Eligible to vote

**3.3 If-else statement**
Used when there are two possible execution paths.

num = 7
if num % 2 == 0:
    print("Even number")
else:
    print("Odd number")
Output:
Odd number

**3.4 If-elif-else statement**
Used when multiple conditions need to be checked.

marks = 85
if marks >= 90:
    print("Grade A")
elif marks >= 75:
    print("Grade B")
elif marks >= 60:
    print("Grade C")
else:
    print("Fail")
Output:

Grade B
Python checks conditions from top to bottom and executes the first matching branch.

**3.5 Nested if statement**
An if statement inside another if statement is called a nested if statement.

age = 22
has_id = True
if age >= 18:
    if has_id:
        print("Allowed")
    else:
        print("ID required")
else:
    print("Not allowed")
______________________________________________________________________

**3.6 Ternary conditional expression**
Python allows a conditional expression in a single line.

Syntax:
**value_if_true if condition else value_if_false**
Eg:
age = 20
result = "Adult" if age >= 18 else "Minor"
print(result)

**3.7 Match-case statement**
Python 3.10 introduced structural pattern matching through match and case.

day = 2
match day:
    case 1:
        print("Monday")
    case 2:
        print("Tuesday")
    case 3:
        print("Wednesday")
    case _:
        print("Invalid day")
Output:
Tuesday
_____________________________________________
**Interview questions**

Q1. Difference between if-else and if-elif-else?
if-else handles two alternatives, whereas if-elif-else handles multiple conditions.

Q2. What is nested if?
An if statement placed inside another conditional statement.

Q3. What is a ternary operator in Python?
It is a one-line conditional expression that selects a value based on a condition.

Q4. What is indentation?
Indentation refers to the spaces at the beginning of a line. Python uses indentation to define code blocks.
