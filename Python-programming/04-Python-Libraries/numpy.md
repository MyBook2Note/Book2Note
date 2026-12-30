 What is NumPy in Python?
NumPy (Numerical Python) is a popular Python library used for numerical computations, mathematical operations, and working with large amounts of data.
It provides a powerful multidimensional array object called ndarray, which allows us to perform mathematical operations efficiently.
NumPy is widely used in:
Data Science
Machine Learning
Artificial Intelligence
Data Analytics
Scientific Computing
Statistical Analysis
Image Processing

Example:

import numpy as np
arr = np.array([10, 20, 30, 40, 50])

print(arr)
print(type(arr))
Output:
[10 20 30 40 50]
<class 'numpy.ndarray'>
Here:

import numpy as np imports NumPy.
np is the standard alias for NumPy.
np.array() creates a NumPy array.
ndarray is the NumPy array data type.

2. Why do we use NumPy?
In Python, we can perform mathematical operations using lists, but NumPy provides better performance and convenient mathematical functionality.

Example: Python list vs NumPy array
Using Python list:

a = [10, 20, 30]
b = [1, 2, 3]

result = []

for i in range(len(a)):
    result.append(a[i] + b[i])

print(result)
Output:
[11, 22, 33]

Using NumPy:
import numpy as np

a = np.array([10, 20, 30])
b = np.array([1, 2, 3])

result = a + b
print(result)

Output:
[11 22 33]
NumPy performs element-wise operations without requiring an explicit loop.

Advantages of NumPy
Fast execution: NumPy operations are generally faster than equivalent Python loops over lists.
Memory efficient: NumPy arrays generally use less memory than Python lists containing the same numerical data.
Multidimensional arrays: Supports 1D, 2D, 3D and higher-dimensional arrays.
Mathematical operations: Provides built-in mathematical functions.
Broadcasting: Allows operations between compatible arrays of different shapes.
Integration: Works well with Pandas, Matplotlib, SciPy, and Scikit-learn.

3. How to install NumPy?
You can install NumPy using pip.
bash
pip install numpy
To upgrade NumPy:

bash
pip install --upgrade numpy
To check the installed version:

python
import numpy as np

print(np.__version__)

4. What is an ndarray in NumPy?
ndarray stands for N-dimensional array.
It is the primary data structure of NumPy.
It can store elements in one or more dimensions.

Types of NumPy arrays
1. One-dimensional array (1D)
An array containing a single row of elements.

import numpy as np
arr = np.array([10, 20, 30, 40])
print(arr)
print(arr.ndim)

Output:
[10 20 30 40]
1

2. Two-dimensional array (2D)
An array containing rows and columns.

python
arr = np.array([
    [10, 20, 30],
    [40, 50, 60]
])

print(arr)
print(arr.ndim)

Output:
[[10 20 30]
 [40 50 60]]
2

3. Three-dimensional array (3D)
An array containing multiple 2D arrays.

python
arr = np.array([
    [[1, 2], [3, 4]],
    [[5, 6], [7, 8]]
])

print(arr)
print(arr.ndim)

Output:
3

**Important Difference: Array Dimensions**

- **1D Array** | Single dimension | `(4,)`
- **2D Array** | Rows and columns | `(2, 3)`
- **3D Array** | Multiple 2D arrays | `(2, 2, 2)`
- 
5. Important NumPy array attributes
NumPy provides several attributes to understand an array.
Consider:

python
import numpy as np

arr = np.array([
    [10, 20, 30],
    [40, 50, 60]
])
1. ndim
Returns the number of dimensions.

python
print(arr.ndim)
Output:
2

2. shape
Returns the number of rows and columns.

python
print(arr.shape)
Output:
(2, 3)

Meaning:
2 rows
3 columns

3. size
Returns the total number of elements.

python
print(arr.size)
Output:
6

4. dtype
Returns the data type of array elements.

python
print(arr.dtype)
Output:
int64
Note: The exact integer type may vary depending on the platform and how the array was created.

5. itemsize
Returns the memory occupied by each element in bytes.

print(arr.itemsize)
For an int64 array:
8

6. nbytes
Returns the total memory occupied by array elements.

python
print(arr.nbytes)
For six int64 elements:
48

Interview tip
Remember these five attributes:
Attribute - Purpose
ndim - Number of dimensions
shape - Dimensions of array
size - Total elements
dtype - Data type
nbytes - Total memory used by elements

6. How to create NumPy arrays?
NumPy provides multiple methods to create arrays.

1. np.array()
Creates an array from a Python list or tuple.

python
arr = np.array([10, 20, 30])
print(arr)
Output:
[10 20 30]

2. np.zeros()
Creates an array filled with zeros.

python
arr = np.zeros((2, 3))
print(arr)
Output:
[[0. 0. 0.]
 [0. 0. 0.]]
 
3. np.ones()
Creates an array filled with ones.

python
arr = np.ones((2, 3))
print(arr)
Output
[[1. 1. 1.]
 [1. 1. 1.]]
 
4. np.full()
Creates an array filled with a specified value.

python
arr = np.full((2, 3), 5)
print(arr)
Output:
[[5 5 5]
 [5 5 5]]
 
5. np.arange()
Creates an array with values in a given range.
Syntax:

np.arange(start, stop, step)
Example:
python
arr = np.arange(1, 10, 2)

print(arr)
Output:
[1 3 5 7 9]
Remember: The stop value is excluded.

6. np.linspace()
Creates evenly spaced values between two numbers.

python
np.linspace(start, stop, number_of_values)
Example:

python
arr = np.linspace(1, 10, 5)
print(arr)
Output:
[ 1.    3.25  5.5   7.75 10.  ]
Unlike arange(), linspace() includes the stop value by default.

7. np.eye()
Creates an identity matrix.

python
arr = np.eye(3)
print(arr)
Output:
[[1. 0. 0.]
 [0. 1. 0.]
 [0. 0. 1.]]
 
8. np.random.rand()
Creates an array with random values between 0 and 1.

python
arr = np.random.rand(2, 3)
print(arr)
Example output:
[[0.12 0.45 0.78]
 [0.32 0.67 0.91]]
Actual output changes each time.

9. np.random.randint()
Generates random integers.

python
arr = np.random.randint(1, 100, size=5)
print(arr)
Example output
[12 45 67 23 89]
The upper limit, 100, is excluded.

7. Data types in NumPy
**NumPy Data Types**

- **int32** | 32-bit integer
- **int64** | 64-bit integer
- **float32** | 32-bit floating-point
- **float64** | 64-bit floating-point
- **bool_** | Boolean
- **complex128** | Complex numbers
- **str_** | String data

How to specify a data type?
Use the dtype parameter.

python
arr = np.array([10, 20, 30], dtype=np.float32)
print(arr)
print(arr.dtype)
Output:
[10. 20. 30.]
float32

How to convert data types?
Use astype().

python
arr = np.array([10, 20, 30])
new_arr = arr.astype(float)
print(new_arr)
print(new_arr.dtype)
Output:
[10. 20. 30.]
float64

Important interview point:
astype() returns a new array with the converted data type. It does not change the original array.

8. Indexing and slicing in NumPy
Indexing is used to access individual elements.
Slicing is used to access multiple elements.

1D array indexing

python
arr = np.array([10, 20, 30, 40, 50])

print(arr[0])
print(arr[2])
print(arr[-1])

Output:
10
30
50

1D array slicing
Syntax:

arr[start:stop:step]

Example:
arr = np.array([10, 20, 30, 40, 50])

print(arr[1:4])
print(arr[:3])
print(arr[::2])

Output:
[20 30 40]
[10 20 30]
[10 30 50]

2D array indexing
python
arr = np.array([
    [10, 20, 30],
    [40, 50, 60],
    [70, 80, 90]
])

print(arr[0, 1])
print(arr[1, 2])

Output:
20
60
Explanation:
arr[row_index, column_index]

2D array slicing
python
print(arr[0:2, 1:3])

Output:
[[20 30]
 [50 60]]
Here:
0:2 selects the first two rows.
1:3 selects the second and third columns.

9. Array operations in NumPy
One of the biggest advantages of NumPy is that it supports vectorized operations.
Vectorization means performing operations on entire arrays without writing explicit Python loops.

Consider:
python
a = np.array([10, 20, 30])
b = np.array([1, 2, 3])
1. Addition
python
print(a + b)
Output:
[11 22 33]

3. Subtraction
python
print(a - b)
Output:
[ 9 18 27]


3. Multiplication
print(a * b)
Output
[10 40 90]


5. Division
print(a / b)
Output
[10. 10. 10.]


5. Power
print(a ** 2)
Output:
[100 400 900]


7. Modulus
print(a % 3)
Output:
[1 2 0]


Important interview question
What is the difference between * and @ in NumPy?
* performs element-wise multiplication.
@ performs matrix multiplication.

Example:
python
a = np.array([[1, 2],
              [3, 4]])

b = np.array([[5, 6],
              [7, 8]])

print(a * b)
print(a @ b)
Output:
[[ 5 12]
 [21 32]]

[[19 22]
 [43 50]]
 
10. Mathematical functions in NumPy
NumPy provides many built-in mathematical functions.

python
arr = np.array([10, 20, 30, 40])
**NumPy Functions**
**NumPy Mathematical Functions**

- **np.sum()** | Sum of elements | `np.sum(arr)`
- **np.mean()** | Average of elements | `np.mean(arr)`
- **np.min()** | Minimum value | `np.min(arr)`
- **np.max()** | Maximum value | `np.max(arr)`
- **np.prod()** | Product of elements | `np.prod(arr)`
- **np.std()** | Standard deviation | `np.std(arr)`
- **np.var()** | Variance | `np.var(arr)`
- **np.median()** | Median value | `np.median(arr)`
- **np.sqrt()** | Square root | `np.sqrt(arr)`
- **np.square()** | Square of elements | `np.square(arr)`
- **np.abs()** | Absolute values | `np.abs(arr)`
- **np.power()** | Power of elements | `np.power(arr, 2)`
- **np.round()** | Round values | `np.round(arr, 2)`
- **np.floor()** | Round down | `np.floor(arr)`
