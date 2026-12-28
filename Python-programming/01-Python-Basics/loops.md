**4.1 What are loops?**

Loops are used to execute a block of code repeatedly.
Python has two main types of loops:
For loop
While loop

**4.2 For loop**
A for loop iterates over a sequence such as a list, tuple, string or range.

Syntax:
for variable in sequence:
    statements
    
Example:
for i in range(1, 4):
    print(i)
Output:
1
2
3

**4.3 Understanding range()**
The range() function generates a sequence of integers.
Syntax:
range(start, stop, step)

| Expression | Generated Values |
|:---|:---|
| `range(5)` | `0, 1, 2, 3, 4` |
| `range(1, 5)` | `1, 2, 3, 4` |
| `range(1, 10, 2)` | `1, 3, 5, 7, 9` |
| `range(5, 0, -1)` | `5, 4, 3, 2, 1` |
The stop value is excluded.

**4.4 While loop**
A while loop executes as long as a condition remains true.
Example:

i = 1
while i <= 5:
    print(i)
    i += 1
Output:
1
2
3
4
5
Important: If the condition never becomes false, an infinite loop may occur.

**4.5 Loop control statements**

Break
Terminates the loop immediately.
for i in range(1, 6):
    if i == 3:
        break

    print(i)
Output:
1
2

**Continue**

Skips the current iteration and moves to the next iteration.

for i in range(1, 6):
    if i == 3:
        continue

    print(i)
Output:
1
2
4
5

**Pass**
Acts as a placeholder and performs no operation.

for i in range(5):
    if i == 2:
        pass
    print(i)

**4.6 Nested loops**
A loop inside another loop is called a nested loop.

for i in range(1, 4):
    for j in range(1, 4):
        print(i, j)

### 4.7 For Loop vs While Loop
| For Loop | While Loop |
|:---|:---|
| Iterates over a sequence of items. | Runs as long as a condition is `True`. |
| Often used when iterating over a known number of items. | Often used when the stopping condition is dynamic. |
| Commonly used with `range()`. | Requires condition management. |
| Usually handles iteration automatically. | May require manual updates to control the loop. |

**4.8 Loop else clause**
Python also supports an else clause with loops.
The else block executes when the loop finishes normally, not when it is terminated by break.

for i in range(3):
    print(i)
else:
    print("Loop completed")
Output:
0
1
2
Loop completed
_____________________________________________

**Interview questions**

Q1. Difference between break and continue?
break terminates the entire loop.
continue skips only the current iteration.

Q2. What is an infinite loop?
A loop that never terminates because its stopping condition is never reached.

Q3. What is a nested loop?
A loop inside another loop.

Q4. Does Python support do-while loops?
No. Python does not have a built-in do-while statement. Similar behavior can be implemented using while True and break.
