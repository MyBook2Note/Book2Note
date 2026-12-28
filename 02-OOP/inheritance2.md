What is Inheritance in Python?
Inheritance is an Object-Oriented Programming (OOP) concept in which one class acquires the properties and methods of another class.

It allows us to:

Reuse existing code.

Avoid code duplication.

Extend the functionality of an existing class.

Create relationships between classes.

Make code easier to maintain.

In Python, inheritance allows a child class to access the attributes and methods of a parent class.

Basic terminology:

Parent class (Base class): The class whose properties and methods are inherited.

Child class (Derived class): The class that inherits properties and methods from another class.

Basic syntax

python
class Parent:
    # Parent class properties and methods
    pass

class Child(Parent):
    # Child class properties and methods
    pass
Here:

Parent is the parent class.

Child is the child class.

Child(Parent) means Child inherits from Parent.

2. Basic example of inheritance

python
class Animal:

    def eat(self):
        print("Animal is eating")

    def sleep(self):
        print("Animal is sleeping")


class Dog(Animal):

    def bark(self):
        print("Dog is barking")


# Creating object of child class
d = Dog()

d.eat()
d.sleep()
d.bark()
Output:


text
Animal is eating
Animal is sleeping
Dog is barking
Explanation:

Animal is the parent class.

Dog is the child class.

Dog inherits the eat() and sleep() methods.

Dog also has its own method bark().

We can access both parent and child methods using the child class object.

Important interview point: A child class can access inherited methods and attributes of its parent class, subject to Python's attribute-access rules.

3. Types of Inheritance in Python
Python supports five commonly discussed types of inheritance.

Single Inheritance

Multiple Inheritance

Multilevel Inheritance

Hierarchical Inheritance

Hybrid Inheritance

Let's understand each with examples.

3.1 Single Inheritance
When a child class inherits from only one parent class, it is called Single Inheritance.

Structure:


text
Parent
   |
 Child
Example:


python
class Vehicle:

    def start(self):
        print("Vehicle started")


class Car(Vehicle):

    def drive(self):
        print("Car is driving")


c = Car()

c.start()
c.drive()
Output:


text
Vehicle started
Car is driving
Explanation:

Car inherits from Vehicle.

The Car object can access the start() method.

The Car class also defines its own drive() method.

Real-world example: A car is a type of vehicle, so it can inherit common vehicle functionality.

3.2 Multiple Inheritance
When a child class inherits from more than one parent class, it is called Multiple Inheritance.

Structure:


text
Parent1    Parent2
    \        /
      Child
Example:


python
class Father:

    def father_property(self):
        print("Father's property")


class Mother:

    def mother_property(self):
        print("Mother's property")


class Child(Father, Mother):

    def child_property(self):
        print("Child's property")


c = Child()

c.father_property()
c.mother_property()
c.child_property()
Output:


text
Father's property
Mother's property
Child's property
Explanation:

Child inherits from both Father and Mother.

It can access methods from both parent classes.

It can also define its own methods.

Important: Python supports multiple inheritance, unlike Java's class inheritance (although Java supports multiple interfaces).

What happens if both parent classes have the same method?
This is a very important interview question.

Example:


python
class Father:

    def show(self):
        print("Father class")


class Mother:

    def show(self):
        print("Mother class")


class Child(Father, Mother):
    pass


c = Child()
c.show()
Output:


text
Father class
Why?

Because Python follows the Method Resolution Order (MRO) to decide which method should be executed.

Since Father appears first in the inheritance declaration, Python checks it before Mother in this example.

We will understand MRO in detail below.

3.3 Multilevel Inheritance
When a class inherits from another child class, forming a chain of inheritance, it is called Multilevel Inheritance.

Structure:


text
Grandparent
     |
   Parent
     |
   Child
Example:


python
class Grandparent:

    def house(self):
        print("Grandparent has a house")


class Parent(Grandparent):

    def car(self):
        print("Parent has a car")


class Child(Parent):

    def bike(self):
        print("Child has a bike")


c = Child()

c.house()
c.car()
c.bike()
Output:


text
Grandparent has a house
Parent has a car
Child has a bike
Explanation:

Parent inherits from Grandparent.

Child inherits from Parent.

Therefore, Child can access methods from both Parent and Grandparent.

Interview point: Multilevel inheritance represents an inheritance chain.

3.4 Hierarchical Inheritance
When multiple child classes inherit from the same parent class, it is called Hierarchical Inheritance.

Structure:


text
         Parent
        /      \
    Child1    Child2
Example:


python
class Employee:

    def company(self):
        print("Works in ABC company")


class Developer(Employee):

    def develop(self):
        print("Developer writes code")


class Tester(Employee):

    def test(self):
        print("Tester tests applications")


d = Developer()
t = Tester()

d.company()
d.develop()

t.company()
t.test()
Output:


text
Works in ABC company
Developer writes code
Works in ABC company
Tester tests applications
Explanation:

Employee is the parent class.

Developer and Tester are child classes.

Both child classes inherit the company() method.

Each child class has its own functionality.

3.5 Hybrid Inheritance
Hybrid inheritance is a combination of two or more types of inheritance.

Example structure:


text
        A
       / \
      B   C
       \ /
        D
Example:


python
class A:

    def method_a(self):
        print("Class A")


class B(A):

    def method_b(self):
        print("Class B")


class C(A):

    def method_c(self):
        print("Class C")


class D(B, C):

    def method_d(self):
        print("Class D")


obj = D()

obj.method_a()
obj.method_b()
obj.method_c()
obj.method_d()
Output:


text
Class A
Class B
Class C
Class D
Explanation:

B and C inherit from A.

D inherits from both B and C.

This combines hierarchical and multiple inheritance.

This structure is also called the diamond inheritance pattern.

Important: Python handles this kind of inheritance using MRO.

4. The super() Function in Python
This is one of the most important inheritance concepts for interviews.

What is super()?
super() is a built-in Python function used to access methods and constructors from the next class in the Method Resolution Order (MRO).

It is commonly used to:

Call the parent class constructor.

Call parent class methods.

Extend parent class functionality without rewriting its code.

Support cooperative multiple inheritance.

Example 1: Using super() to call the parent constructor

python
class Parent:

    def __init__(self):
        print("Parent constructor")


class Child(Parent):

    def __init__(self):
        super().__init__()
        print("Child constructor")


obj = Child()
Output:


text
Parent constructor
Child constructor
Explanation:

We create an object of Child.

Python executes the Child constructor.

super().__init__() calls the next constructor in the MRO, which is Parent.

The parent constructor executes.

Then the child constructor continues.

Example 2: Using super() to call a parent method

python
class Parent:

    def show(self):
        print("Parent show method")


class Child(Parent):

    def show(self):
        super().show()
        print("Child show method")


obj = Child()
obj.show()
Output:


text
Parent show method
Child show method
Explanation:

The child overrides the parent's show() method.

super().show() invokes the next implementation in the MRO.

After that, the child executes its own implementation.

Example 3: Extending parent functionality

python
class Employee:

    def __init__(self, name, salary):
        self.name = name
        self.salary = salary

    def display(self):
        print("Name:", self.name)
        print("Salary:", self.salary)


class Manager(Employee):

    def __init__(self, name, salary, department):
        super().__init__(name, salary)
        self.department = department

    def display(self):
        super().display()
        print("Department:", self.department)


m = Manager("John", 50000, "IT")
m.display()
Output:


text
Name: John
Salary: 50000
Department: IT
Interview question: Why do we use super() instead of directly calling the parent class?

Answer:

It avoids hardcoding the parent class name.

It follows the MRO.

It supports cooperative multiple inheritance.

It makes code easier to maintain when the inheritance structure changes.

5. Method Overriding in Python
What is Method Overriding?
When a child class defines a method with the same name as a method in its parent class, the child class method overrides the parent class method.

In simple words, the child class provides its own implementation of an inherited method.

Example:


python
class Animal:

    def sound(self):
        print("Animal makes a sound")


class Dog(Animal):

    def sound(self):
        print("Dog barks")


d = Dog()
d.sound()
Output:


text
Dog barks
Explanation:

Both classes have a method named sound().

The child class provides its own implementation.

When we call sound() using a Dog object, Python executes the child implementation.

Can we still call the parent method after overriding?
Yes, using super().


python
class Animal:

    def sound(self):
        print("Animal makes a sound")


class Dog(Animal):

    def sound(self):
        super().sound()
        print("Dog barks")


d = Dog()
d.sound()
Output:


text
Animal makes a sound
Dog barks
Method Overriding vs Method Overloading
These are different concepts.

Method Overriding

Method Overloading

Same method name in parent and child classes.

Same method name with different parameter signatures in traditional overloading.

Child provides a new implementation.

Different implementations are selected based on arguments.

Supported through inheritance.

Python does not support traditional signature-based method overloading directly.

Example: Dog.sound() overrides Animal.sound().

Python alternatives include default arguments and *args.

Example of a Python alternative to method overloading:


python
class Calculator:

    def add(self, a, b, c=0):
        return a + b + c


obj = Calculator()

print(obj.add(10, 20))
print(obj.add(10, 20, 30))
Output:


text
30
60
6. Method Resolution Order (MRO)
What is MRO?
MRO stands for Method Resolution Order.

It defines the order in which Python searches for methods and attributes in an inheritance hierarchy.

It is especially important in multiple and hybrid inheritance.

Example

python
class A:

    def show(self):
        print("Class A")


class B(A):

    def show(self):
        print("Class B")


class C(A):

    def show(self):
        print("Class C")


class D(B, C):
    pass


obj = D()
obj.show()
Output:


text
Class B
Why?

Because Python searches for the method according to the MRO.

For this example:


python
print(D.mro())
Output:


text
[D, B, C, A, object]
The search order is:

D

B

C

A

object

Since B contains the show() method, Python executes it.

How to check MRO?
There are two ways:


python
print(D.mro())
Or:


python
print(D.__mro__)
Both show the class resolution order.

How does Python calculate MRO?
Python uses an algorithm called C3 Linearization.

You don't generally need to implement this algorithm in interviews, but you should know:

It provides a consistent method lookup order.

It preserves the order of parent classes specified in the inheritance declaration.

It maintains the local precedence order.

It avoids visiting the same class multiple times in the final MRO.

Important interview question: What is the difference between super() and calling the parent class directly?


python
Parent.show(self)
Direct parent call explicitly invokes Parent.show().


python
super().show()
This invokes the next method according to MRO.

This distinction is particularly important in multiple inheritance.

7. Constructor Inheritance in Python
What is a constructor?
A constructor is a special method used to initialize an object.

In Python, the commonly used constructor is:


python
__init__()
Case 1: Child class does not have a constructor
If the child class does not define its own __init__(), it can use the inherited constructor.

Example:


python
class Parent:

    def __init__(self):
        print("Parent constructor")


class Child(Parent):
    pass


obj = Child()
Output:


text
Parent constructor
Case 2: Child class has its own constructor
If the child class defines its own __init__(), the parent constructor is not automatically called.

Example:


python
class Parent:

    def __init__(self):
        print("Parent constructor")


class Child(Parent):

    def __init__(self):
        print("Child constructor")


obj = Child()
Output:


text
Child constructor
Notice that the parent constructor is not executed.

Case 3: Calling parent constructor using super()

python
class Parent:

    def __init__(self):
        print("Parent constructor")


class Child(Parent):

    def __init__(self):
        super().__init__()
        print("Child constructor")


obj = Child()
Output:


text
Parent constructor
Child constructor
Interview point: The parent constructor is not automatically called when the child defines its own constructor. We can explicitly invoke it using super().

8. Types of Variables in Inheritance
Python has different types of variables, and understanding their behavior in inheritance is important.

8.1 Instance variables
Instance variables belong to an individual object.

They are usually defined using self.


python
class Parent:

    def __init__(self):
        self.name = "John"


class Child(Parent):
    pass


obj = Child()

print(obj.name)
Output:


text
John
8.2 Class variables
Class variables are defined inside the class but outside methods.


python
class Parent:

    company = "Google"


class Child(Parent):
    pass


obj = Child()

print(obj.company)
Output:


text
Google
Important: If a child class assigns a new value to an inherited class variable, it creates or updates the child class's own attribute rather than changing the parent's class variable.

Example:


python
class Parent:
    company = "Google"


class Child(Parent):
    pass


Child.company = "Microsoft"

print(Parent.company)
print(Child.company)
Output:


text
Google
Microsoft
8.3 Local variables
Local variables are defined inside methods and are accessible only within their scope.


python
class Parent:

    def show(self):
        x = 10
        print(x)


class Child(Parent):
    pass


obj = Child()
obj.show()
Output:


text
10
The child can call the inherited method, but it cannot directly access the local variable x outside that method.

9. Access Modifiers in Inheritance
Python does not have strict access modifiers like Java or C++.

However, it supports naming conventions.

There are three commonly discussed categories.

Type

Syntax

Meaning

Public

name

Accessible from anywhere.

Protected

_name

Intended for internal use and subclasses by convention.

Private

__name

Name-mangled to reduce accidental access and name clashes.

9.1 Public members

python
class Parent:

    def __init__(self):
        self.name = "John"


class Child(Parent):
    pass


obj = Child()

print(obj.name)
Output:


text
John
Public members can be accessed through child objects.

9.2 Protected members

python
class Parent:

    def __init__(self):
        self._salary = 50000


class Child(Parent):

    def show(self):
        print(self._salary)


obj = Child()
obj.show()
Output:


text
50000
The single underscore is a convention indicating that the member is intended for internal use.

Python does not prevent external access.

9.3 Private members

python
class Parent:

    def __init__(self):
        self.__salary = 50000


class Child(Parent):

    def show(self):
        print(self.__salary)


obj = Child()
obj.show()
Output:


text
AttributeError
Why?

Because Python performs name mangling.

The private attribute:


python
__salary
is internally renamed approximately to:


python
_Parent__salary
It can technically be accessed using:


python
print(obj._Parent__salary)
But this is generally discouraged because it bypasses the intended encapsulation.

Interview point: Python's double underscore does not create true private variables. It performs name mangling.

10. isinstance() and issubclass()
These are useful built-in functions related to inheritance.

isinstance()
Checks whether an object is an instance of a particular class or its subclasses.

Example:


python
class Animal:
    pass


class Dog(Animal):
    pass


d = Dog()

print(isinstance(d, Dog))
print(isinstance(d, Animal))
Output:


text
True
True
Why is the second result also True?

Because Dog inherits from Animal.

issubclass()
