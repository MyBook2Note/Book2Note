 What is Pandas?
Pandas is an open-source Python library used for data manipulation, data analysis, and data cleaning.
It provides powerful data structures and functions to work with structured data such as:
CSV files
Excel files
SQL database tables
JSON files
Time-series data
Structured and tabular datasets

Pandas is widely used in:
Data Analysis
Data Science
Machine Learning
Data Engineering
ETL (Extract, Transform, Load)
Exploratory Data Analysis (EDA)

Why do we use Pandas?
Suppose you have an employee dataset containing 10,000 records.
You want to:
Find employees whose salary is greater than ₹50,000.
Calculate the average salary.
Find missing values.
Remove duplicate records.
Group employees by department.
Export the result into an Excel file.
Without Pandas, you might need to write a lot of Python code using lists and dictionaries.
Pandas provides built-in functions to perform these operations easily.

2. Installation and Import
Installation
Install Pandas using pip:
bash
pip install pandas

If you are using Jupyter Notebook:
!pip install pandas

Import Pandas
import pandas as pd
Here:
import pandas imports the Pandas library.
as pd creates an alias.
pd is the standard convention used by Python developers.

**print(pd.__version__)**
print(pd.__version__)

Important Data Structures in Pandas
Pandas mainly provides two important data structures:
Series
DataFrame

Pandas data structures
Series
One-dimensional labeled array.
Example: One column of employee salaries.

DataFrame
Two-dimensional labeled data structure.
Example: An employee table containing ID, name, age, and salary.

3.1 Series
A Series is a one-dimensional labeled array that can store different types of data.
It contains:
Values
Index labels

Example 1: Create a Series

python
import pandas as pd
data = [100, 200, 300, 400]

s = pd.Series(data)
print(s)

Output:
0    100
1    200
2    300
3    400
dtype: int64

Explanation:
**Array Indexing**

- **Index 0** | Value: `100`
- **Index 1** | Value: `200`
- **Index 2** | Value: `300`
- **Index 3** | Value: `400`
By default, Pandas creates an integer index starting from zero.

Example 2: Create Series with Custom Index
python
import pandas as pd

data = [50000, 60000, 70000]
s = pd.Series(
    data,
    index=["John", "David", "Smith"]
)
print(s)

Output:
John     50000
David    60000
Smith    70000
dtype: int64
Here, employee names are used as index labels.

Example 3: Access Series Elements
python
print(s["John"])

Output:
50000

Access by position:
python
print(s.iloc[0])

Output:
50000

Example 4: Series from Dictionary

python
import pandas as pd

data = {
    "Python": 90,
    "Java": 80,
    "SQL": 95
}

s = pd.Series(data)

print(s)
Output:


text
Python    90
Java      80
SQL       95
dtype: int64

**Important Series Attributes**

- **s.index** | Returns index labels
- **s.values** | Returns underlying values
- **s.dtype** | Returns data type
- **s.shape** | Returns dimensions
- **s.size** | Returns number of elements
- **s.ndim** | Returns number of dimensions
- **s.name** | Returns Series name
Example:


python
print(s.index)
print(s.values)
print(s.dtype)
print(s.shape)
print(s.size)
print(s.ndim)
Interview Question: What is a Series in Pandas?

Answer: A Series is a one-dimensional labeled data structure capable of storing values of different data types. Each element has an associated index label.

3.2 DataFrame
A DataFrame is a two-dimensional tabular data structure containing rows and columns.
You can think of a DataFrame as:
An Excel sheet.
A SQL database table.
A table with rows and columns.

Example 1: Create DataFrame Using Dictionary
python
import pandas as pd

data = {
    "Name": ["John", "David", "Smith", "Alice"],
    "Age": [25, 30, 35, 28],
    "Salary": [40000, 50000, 60000, 45000],
    "Department": ["IT", "HR", "IT", "Finance"]
}

df = pd.DataFrame(data)
print(df)

Output:

    Name  Age  Salary Department
0   John   25   40000         IT
1  David   30   50000         HR
2  Smith   35   60000         IT
3  Alice   28   45000    Finance

Explanation:
Each dictionary key becomes a column name.
Each dictionary value becomes column data.
Each row represents one record.
By default, Pandas generates an integer index.

Example 2: Create DataFrame with Custom Index
python
df = pd.DataFrame(
    data,
    index=["E101", "E102", "E103", "E104"]
)
print(df)

Output:
      Name  Age  Salary Department
E101  John   25   40000         IT
E102 David   30   50000         HR
E103 Smith   35   60000         IT
E104 Alice   28   45000    Finance

Example 3: Create DataFrame from List of Lists
python
data = [
    ["John", 25, 40000],
    ["David", 30, 50000],
    ["Smith", 35, 60000]
]

df = pd.DataFrame(
    data,
    columns=["Name", "Age", "Salary"]
)
print(df)

Example 4: Create DataFrame from List of Dictionaries

python
data = [
    {"Name": "John", "Age": 25},
    {"Name": "David", "Age": 30},
    {"Name": "Smith", "Age": 35}
]

df = pd.DataFrame(data)
print(df)

**Series vs DataFrame**

- **Dimension** | Series: `1D` | DataFrame: `2D`
- **Structure** | Series: Single labeled array | DataFrame: Rows and columns
- **Index** | Series: Yes | DataFrame: Yes
- **Column labels** | Series: No | DataFrame: Yes
- **Data types** | Series: Can hold different types | DataFrame: Each column can have a different type

Example
Single column
Complete table

Interview Question: What is the difference between Series and DataFrame?
Answer: Series is a one-dimensional labeled array, whereas DataFrame is a two-dimensional labeled tabular structure consisting of multiple Series as columns.

4. Reading and Writing Files in Pandas
One of the most important features of Pandas is reading data from different file formats.

4.1 Read CSV File
CSV stands for Comma-Separated Values.
Example employees.csv:

csv
Name,Age,Salary,Department
John,25,40000,IT
David,30,50000,HR
Smith,35,60000,IT
Alice,28,45000,Finance

Read CSV:
python
import pandas as pd
df = pd.read_csv("employees.csv")
print(df)

Pandas automatically identifies column names and loads the data into a DataFrame.

**Important read_csv() Parameters**

- **filepath_or_buffer** | File path
- **sep** | Delimiter
- **header** | Row containing column names
- **names** | Custom column names
- **index_col** | Column to use as index
- **usecols** | Select specific columns
- **nrows** | Read specified number of rows
- **skiprows** | Skip specified rows
- **dtype** | Specify column data types
- **na_values** | Specify additional missing-value markers
- **encoding** | File encoding
-

Example: Read Specific Columns
python
df = pd.read_csv(
    "employees.csv",
    usecols=["Name", "Salary"]
)

print(df)
Output:
    Name  Salary
0   John   40000
1  David   50000
2  Smith   60000
3  Alice   45000

Example: Read First 2 Rows

python
df = pd.read_csv("employees.csv", nrows=2)
print(df)

Example: Read CSV with Custom Separator
Suppose your file uses | instead of commas.

df = pd.read_csv("employees.txt", sep="|")

Example: Set Index Column
python
df = pd.read_csv(
    "employees.csv",
    index_col="Name"
)

4.2 Write DataFrame to CSV
Use to_csv().

python
df.to_csv("output.csv", index=False)
Explanation:
output.csv: Output filename.
index=False: Does not save the DataFrame index as an additional column.

If you want to save the index:
python
df.to_csv("output.csv", index=True)

4.3 Read Excel File
Use read_excel().
python
df = pd.read_excel("employees.xlsx")
print(df)

Install Excel support if required:
bash
pip install openpyxl

Read Specific Sheet
python
df = pd.read_excel(
    "employees.xlsx",
    sheet_name="Employee"
)

Read all sheets:
python
data = pd.read_excel(
    "employees.xlsx",
    sheet_name=None
)
This returns a dictionary of DataFrames, with sheet names as keys.

4.4 Write Excel File

python
df.to_excel(
    "output.xlsx",
    index=False
)

4.5 Read JSON File
python
df = pd.read_json("employees.json")

4.6 Write JSON File
python
df.to_json("output.json", orient="records")
**Important File Operations**

- **pd.read_csv()** | Read CSV
- **df.to_csv()** | Write CSV
- **pd.read_excel()** | Read Excel
- **df.to_excel()** | Write Excel
- **pd.read_json()** | Read JSON
- **df.to_json()** | Write JSON
- **pd.read_sql()** | Read SQL query/table
- **df.to_sql()** | Write DataFrame to SQL
  
Interview Question: What is the difference between read_csv() and to_csv()?
Answer:
read_csv() loads CSV data into a DataFrame.
to_csv() exports a DataFrame into a CSV file.

5. Inspecting and Understanding Data
After loading a dataset, the first step is to understand its structure.
Consider this dataset:

python
import pandas as pd

data = {
    "Name": ["John", "David", "Smith", "Alice", "Robert"],
    "Age": [25, 30, 35, 28, 40],
    "Salary": [40000, 50000, 60000, 45000, 70000],
    "Department": ["IT", "HR", "IT", "Finance", "HR"]
}
df = pd.DataFrame(data)

5.1 head()
Returns the first five rows by default.
df.head()
Get first two rows:

python
df.head(2)

5.2 tail()
Returns the last five rows by default.
df.tail()
Get last two rows:

python
df.tail(2)

5.3 shape
Returns the number of rows and columns.

print(df.shape)
Output:
(5, 4)
Meaning:
5 rows
4 columns

Note: shape is an attribute, not a method. Do not use parentheses.

5.4 columns
Returns all column names.
print(df.columns)

5.5 index
Returns row index labels.

print(df.index)

5.6 dtypes
Returns the data type of every column.
print(df.dtypes)

Example output:
Name          object
Age            int64
Salary         int64
Department    object
dtype: object

Common Pandas data types:
**Important Pandas Data Types**

- **int64** | Integer values
- **float64** | Decimal values
- **object** | Often strings or mixed objects
- **bool** | True/False
- **datetime64[ns]** | Date and time
- **category** | Categorical values
- **string** | Pandas string data type5.7 info()
- 
Provides a concise summary of the DataFrame.
python
df.info()
It displays:
Number of rows
Number of columns
Column names
Non-null values
Data types
Memory usage

5.8 describe()
Provides statistical information about numerical columns.
**df.describe() – Output Statistics**

- **count** | Number of non-missing values
- **mean** | Average
- **std** | Standard deviation
- **min** | Minimum value
- **25%** | First quartile (Q1)
- **50%** | Median (Q2)
- **75%** | Third quartile (Q3)
- **max** | Maximum value
  
Include all columns:
df.describe(include="all")

5.9 Other Useful Inspection Methods
python
df.count()          # Non-null values per column
df.nunique()        # Number of unique values
df["Department"].unique()  # Unique department values
df["Department"].value_counts()  # Frequency of each department
df.memory_usage()   # Memory usage by column
df.sample(3)        # Random 3 rows
________________________________________________________________________

Interview Questions

Q1. What is the difference between head() and tail()?
head() returns the first rows.
tail() returns the last rows.

Q2. What is the difference between shape and info()?
shape returns a tuple containing the number of rows and columns.
info() provides detailed information about the DataFrame, including column types, non-null counts, and memory usage.

Q3. What is the difference between describe() and info()?
describe() provides descriptive statistics.
info() provides structural information about the DataFrame.

6. Selecting Columns and Rows
Selecting data is one of the most frequently used operations in Pandas.

6.1 Select a Single Column
python
df["Name"]
Output:
0     John
1    David
2    Smith
3    Alice
4   Robert
Name: Name, dtype: object
Important: Selecting a single column using df["Name"] returns a Series.

6.2 Select Multiple Columns
python
df[["Name", "Salary"]]

Output:
    Name  Salary
0   John   40000
1  David   50000
2  Smith   60000
3  Alice   45000
4 Robert   70000
Important: Selecting multiple columns returns a DataFrame.

6.3 Select Rows Using loc[]
loc[] is label-based indexing.
Syntax:
df.loc[row_label, column_label]

Example:
print(df.loc[0])

Select a particular row and column:

python
print(df.loc[0, "Name"])
Output:
John

Select multiple rows:
python
df.loc[0:2]
Important: With label-based slicing, the ending label is included.

Select specific rows and columns:

python
df.loc[0:2, ["Name", "Salary"]]
6.4 Select Rows Using iloc[]
iloc[] is integer-position-based indexing.
Syntax:
df.iloc[row_position, column_position]

Examples:
Select first row:

python
df.iloc[0]
Select first column:

python
df.iloc[:, 0]
Select first three rows:
python
df.iloc[0:3]

Select first three rows and first two columns:
python
df.iloc[0:3, 0:2]
Important: Unlike loc[], the ending position in iloc[] is excluded.

**6.5 Difference Between loc[] and iloc[]**

- **Selection** | loc[]: Label-based | iloc[]: Position-based
- **Row selection** | loc[]: Index labels | iloc[]: Integer positions
- **Column selection** | loc[]: Column names/labels | iloc[]: Integer positions
