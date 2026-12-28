**2.1 What are operators?**
Operators are special symbols or keywords used to perform operations on variables and values.
An expression is a combination of operands and operators that produces a value.

a and b are operands.
+ is an operator.
a + b is an expression.

**2.2 Types of operators**
**A. Arithmetic operators**
Used to perform mathematical operations.
| Operator | Description |
|:---:|:---|
| `+` | Performs addition of two values. |
| `-` | Performs subtraction of two values. |
| `*` | Performs multiplication of two values. |
| `/` | Performs division and returns a floating-point result. |
| `//` | Performs floor division and returns the quotient rounded down. |
| `%` | Returns the remainder after division (modulus). |
| `**` | Performs exponentiation (raises a number to a power). |

**B. Comparison operators**
Used to compare two values.
| Operator | Description |
|:---:|:---|
| `==` | Checks whether two values are equal. |
| `!=` | Checks whether two values are not equal. |
| `>` | Checks whether the left value is greater than the right value. |
| `<` | Checks whether the left value is less than the right value. |
| `>=` | Checks whether the left value is greater than or equal to the right value. |
| `<=` | Checks whether the left value is less than or equal to the right value. |

**C. Logical operators**
Used to combine multiple conditions.
| Operator | Description |
|:---:|:---|
| `and` | Returns `True` when both conditions are true. |
| `or` | Returns `True` when at least one condition is true. |
| `not` | Reverses the Boolean result (`True` becomes `False` and vice versa). |

**Interview concept: Short-circuit evaluation**
Python does not always evaluate every condition in a logical expression.
x = 0
result = x != 0 and 10 / x > 2
print(result)
False
**The second condition is not evaluated because the first condition is false.**

**D. Assignment operators**
Used to assign or update variable values.
| Operator | Description |
|:---:|:---|
| `=` | Assigns a value to a variable. |
| `+=` | Adds a value to the variable and assigns the result (`x = x + 5`). |
| `-=` | Subtracts a value from the variable and assigns the result (`x = x - 5`). |
| `*=` | Multiplies the variable by a value and assigns the result (`x = x * 2`). |
| `/=` | Divides the variable by a value and assigns the result (`x = x / 2`). |
| `//=` | Performs floor division and assigns the result (`x = x // 2`). |
| `%=` | Calculates the remainder and assigns the result (`x = x % 3`). |

**E. Membership operators**
Used to check whether a value exists in a sequence or collection.
| Operator | Description |
|:---:|:---|
| `in` | Returns `True` if a value exists in a sequence or collection. |
| `not in` | Returns `True` if a value does not exist in a sequence or collection. 

**F. Identity operators**
Used to check whether two references point to the same object.
| Operator | Description |
|:---:|:---|
| `is` | Returns `True` if two variables refer to the same object. |
| `is not` | Returns `True` if two variables do not refer to the same object. |
eg:
a = [1, 2, 3]
b = a
print(a is b) -> True
print(a is c)  -> false

### G. Bitwise Operators
These operators work on the binary representation of integers.
| Operator | Description |
|:---:|:---|
| `&` | Performs bitwise AND operation. |
| `\|` | Performs bitwise OR operation. |
| `^` | Performs bitwise XOR operation. |
| `~` | Performs bitwise NOT operation (inverts all bits). |
| `<<` | Shifts the bits to the left by the specified number of positions. |
| `>>` | Shifts the bits to the right by the specified number of positions. |

**2.3 Operator precedence**
Operator precedence determines which operation is performed first.
A simplified precedence order:
Parentheses ()
Exponentiation **
Unary operators
Multiplication, division, floor division and modulus
Addition and subtraction
Comparison operators
not
and
or

**Interview questions**
**Q1. Difference between / and //?**
/ performs true division and returns a float.
// performs floor division.

**Q2. What is the modulus operator?**
It returns the remainder after division.

**Q3. What is short-circuit evaluation?**
It means Python stops evaluating a logical expression when the result is already determined.

**Q4. Difference between is and ==?**
is checks identity; == checks equality.
