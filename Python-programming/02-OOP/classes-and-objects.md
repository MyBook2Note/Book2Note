**1. Class**
A class is a blueprint or template used to create objects.
A class itself is just a blueprint. Memory for an instance's attributes is generally allocated when objects are created.

It defines:
Attributes (variables/data)
Methods (functions/behaviour)

Example:

class Student:
    # Attribute
    name = "Rahul"
    age = 22

    # Method
    def study(self):
        print("Student is studying")
Here:
Student is a class.
name and age are attributes.
study() is a method.


**2. Object**
An object is an instance of a class.
In simple words:
Class = Blueprint
Object = Actual entity created using that blueprint.

Example:
class Student:
    def study(self):
        print("Student is studying")


# Creating objects
s1 = Student()
s2 = Student()

s1.study()
s2.study()
Output:
Student is studying
Student is studying
Here:
s1 is an object of Student.
s2 is another object of Student.
Both objects belong to the same class, but they are separate instances.
You can create multiple objects from a single class.

**3. Constructor (__init__)**
A constructor is used to initialize an object's attributes when an object is created.
In Python, __init__() is the initializer method.

Example
class Student:

    def __init__(self, name, age):
        self.name = name
        self.age = age

    def display(self):
        print(self.name)
        print(self.age)

s1 = Student("Rahul", 22)
s2 = Student("Priya", 24)

s1.display()
s2.display()
Output:
Rahul
22
Priya
24

Explanation:
When we write:

s1 = Student("Rahul", 22)
Python:
Creates a new Student object.
Calls __init__() to initialize the object.
Passes the object as self.
Assigns "Rahul" to self.name.
Assigns 22 to self.age.

Important points:
__init__() is automatically called during object initialization.
It does not create the object; __new__() is responsible for creating it.
__init__() should return None.
It can accept parameters.
You can define default parameter values.

Example with default values:
class Employee:
    def __init__(self, name, salary=30000):
        self.name = name
        self.salary = salary

e1 = Employee("Rahul")
e2 = Employee("Priya", 50000)

print(e1.salary)
print(e2.salary)
Output:
30000
50000

**4. self keyword**
self represents the current object (instance) of a class.
It allows us to access the attributes and methods belonging to that particular object.

Example
class Employee:
    def __init__(self, name, salary):
        self.name = name
        self.salary = salary

    def display(self):
        print(self.name)
        print(self.salary)

e1 = Employee("Rahul", 50000)
e2 = Employee("Priya", 60000)

e1.display()
e2.display()
Output
Rahul
50000
Priya
60000

How does self work?
When you call:
e1.display()
Python internally behaves approximately like:

Employee.display(e1)
Therefore, self refers to e1.

When you call:
e2.display()
self refers to e2.

Important points:
self is not a Python keyword.
It is a naming convention.
You can technically use another name, but self is strongly recommended.
It is the first parameter of normal instance methods.
It allows each object to maintain its own instance attributes.

**5. Types of variables in Python OOP**
Python primarily has two commonly used categories of class-related variables.

**A. Instance variables**
Instance variables belong to individual objects.
Each object can have its own values.
Example:
class Employee:

    def __init__(self, name, salary):
        self.name = name
        self.salary = salary

e1 = Employee("Rahul", 50000)
e2 = Employee("Priya", 60000)

print(e1.name)
print(e2.name)
Output:
Rahul
Priya

Here:
name is an instance variable.
salary is an instance variable.
Each object has its own values.

**B. Class variables (static variables)**
Class variables are shared by instances through the class.

Example:
class Employee:
    company = "Google"
    def __init__(self, name):
        self.name = name

e1 = Employee("Rahul")
e2 = Employee("Priya")

print(e1.company)
print(e2.company)
print(Employee.company)
Output:
Google
Google
Google

Here, company is a class variable.
Both objects can access the same class variable.
### Difference Between Instance and Class Variables

| Instance Variable | Class Variable |
|:---|:---|
| Belongs to an individual object. | Belongs to the class. |
| Usually defined using `self`. | Usually defined directly inside the class. |
| Each object can have its own value. | Shared among instances unless overridden by an instance attribute. |
| Changes generally affect only that object's attribute. | Changes to the class attribute can be visible to instances that do not override it. |


**Important interview point:**

class Employee:
    company = "Google"

e1 = Employee()
e2 = Employee()

e1.company = "Amazon"

print(e1.company)
print(e2.company)
print(Employee.company)

Output:
Amazon
Google
Google

Why?
Because e1.company = "Amazon" creates an instance attribute that shadows the class attribute. It does not change the class variable.

**6. Types of methods in Python**
Python has three commonly used method types.

**A. Instance method**
An instance method works with individual object data.
It takes self as its first parameter.

class Student:

    def __init__(self, name):
        self.name = name

    def display(self):
        print(self.name)

s1 = Student("Rahul")
s1.display()
Output:
Rahul

Use instance methods when you need to access or modify instance attributes.

B. Class method
A class method works with class-level data.
It takes cls as its first parameter.
We use the @classmethod decorator.

class Employee:
    company = "Google"

    @classmethod
    def change_company(cls, new_company):
        cls.company = new_company


Employee.change_company("Amazon")

print(Employee.company)
Output:
Amazon

Here:
@classmethod converts the method into a class method.
cls represents the class.
It can access and modify class attributes.
A class method can be called using either the class or an instance.

**C. Static method**
A static method does not automatically receive self or cls.
It is defined using @staticmethod.

class Calculator:

    @staticmethod
    def add(a, b):
        return a + b

print(Calculator.add(10, 20))
Output:
30

Use static methods when a function logically belongs to a class but does not need instance or class data.

### Difference Between Instance, Class and Static Methods

| Feature | Instance Method | Class Method | Static Method |
|:---|:---|:---|:---|
| **Decorator** | Not required | `@classmethod` | `@staticmethod` |
| **First Parameter** | `self` | `cls` | No automatic parameter |
| **Access Instance Data** | Yes | Not directly | Not directly |
| **Access Class Data** | Yes | Yes | Only through explicit references |
| **Main Purpose** | Performs object-specific operations. | Performs class-level operations. | Performs utility operations related to the class. |

