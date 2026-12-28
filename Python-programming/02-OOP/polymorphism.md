POLYMORPHISM IN PYTHON
1. What is polymorphism?
Polymorphism means one name, many forms.

In OOP, polymorphism allows the same method, function or operator to behave differently depending on the object or the arguments passed to it.

In simple words:

The same method name can perform different operations for different objects.

Real-world example:

Consider a person who performs different roles:

At home → Parent.

At office → Employee.

At college → Student.

The same person behaves differently depending on the situation.

Similarly, in Python, the same method can behave differently depending on the object calling it.

2. Basic example of polymorphism

python
class Dog:

    def sound(self):
        print("Dog barks")


class Cat:

    def sound(self):
        print("Cat meows")


class Cow:

    def sound(self):
        print("Cow moos")


dog = Dog()
cat = Cat()
cow = Cow()

dog.sound()
cat.sound()
cow.sound()
Output:


text
Dog barks
Cat meows
Cow moos
Explanation:

All three classes have the same method name:


python
sound()
But each class provides a different implementation.

Dog.sound() → Dog barks.

Cat.sound() → Cat meows.

Cow.sound() → Cow moos.

This is polymorphism.

Interview point: Polymorphism allows us to write flexible and reusable code without needing to write separate logic for every object type.

3. Types of polymorphism in Python
The commonly discussed forms of polymorphism are:

Compile-time polymorphism (conceptual classification).

Runtime polymorphism.

In Python, you will also frequently encounter:

Method overloading-like behaviour.

Method overriding.

Duck typing.

Operator overloading.

Let's understand each one.

4. Method overloading
Method overloading means defining multiple methods with the same name but different parameter lists.

For example, in languages like Java:


java
add(int a, int b)
add(int a, int b, int c)
Both methods have the same name but different numbers of parameters.

Does Python support method overloading?
Python does not support traditional method overloading based only on different parameter signatures.

If you define multiple methods with the same name inside a class, the latest definition replaces the earlier definition.

Example:


python
class Calculator:

    def add(self, a, b):
        return a + b

    def add(self, a, b, c):
        return a + b + c


obj = Calculator()

print(obj.add(10, 20))
Output:


text
TypeError: Calculator.add() missing 1 required positional argument: 'c'
Why?

Because the second add() definition replaces the first one.

Python does not maintain both definitions as overloaded methods.

How can we achieve method overloading-like behaviour in Python?
There are three common approaches.

Approach 1: Using default arguments


python
class Calculator:

    def add(self, a, b=0, c=0):
        return a + b + c


obj = Calculator()

print(obj.add(10, 20))
print(obj.add(10, 20, 30))
print(obj.add(10))
Output:


text
30
60
10
Explanation:

If two arguments are passed, c takes its default value of 0.

If three arguments are passed, all three are added.

If one argument is passed, both optional arguments use their default values.

*Approach 2: Using args

*args allows a function to accept a variable number of positional arguments.


python
class Calculator:

    def add(self, *args):
        return sum(args)


obj = Calculator()

print(obj.add(10, 20))
print(obj.add(10, 20, 30))
print(obj.add(10, 20, 30, 40))
Output:


text
30
60
100
Explanation:

*args collects positional arguments into a tuple.

For example:


python
obj.add(10, 20, 30)
Inside the method:


python
args = (10, 20, 30)
Approach 3: Using type-based dispatch

Python also provides functools.singledispatch for implementing function behaviour based on the type of the first argument.

Example:


python
from functools import singledispatch


@singledispatch
def display(value):
    print("Default:", value)


@display.register
def _(value: int):
    print("Integer:", value)


@display.register
def _(value: str):
    print("String:", value)


display(100)
display("Hello")
display(10.5)
Output:


text
Integer: 100
String: Hello
Default: 10.5
Important points:

singledispatch dispatches based on the type of the first argument.

It is useful when different types require different implementations.

It is not traditional method overloading based on multiple parameter signatures.

Interview question: Does Python support method overloading?

Answer:

Python does not support traditional method overloading based on different parameter signatures. If multiple methods have the same name, the latest definition replaces the previous one. However, similar functionality can be implemented using default arguments, *args, **kwargs and tools such as singledispatch.

5. Method overriding
Method overriding occurs when a child class provides its own implementation of a method that is already defined in its parent class.

It is commonly associated with runtime polymorphism.

Example:


python
class Animal:

    def sound(self):
        print("Animal makes a sound")


class Dog(Animal):

    def sound(self):
        print("Dog barks")


class Cat(Animal):

    def sound(self):
        print("Cat meows")


a = Animal()
d = Dog()
c = Cat()

a.sound()
d.sound()
c.sound()
Output:


text
Animal makes a sound
Dog barks
Cat meows
Explanation:

Animal is the parent class.

Dog and Cat are child classes.

Both child classes override the sound() method.

Python executes the implementation corresponding to the actual object.

How does method overriding work internally?
Consider:


python
d = Dog()
d.sound()
Python searches for the sound() method in this order:

Dog class.

Parent classes according to MRO.

Base object class.

Since Dog contains its own sound() method, Python executes that method.

Method overriding using super()
Sometimes, we want to execute the parent class method along with the child class method.

We can use super().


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
Explanation:


python
super().sound()
Calls the next implementation of sound() according to the Method Resolution Order.

Important interview points:

Method overriding requires inheritance.

The child class provides a new implementation.

The method name must match for ordinary overriding.

Python does not enforce traditional method signatures for overrides.

super() can be used to invoke the next implementation in MRO.

Overriding is an important mechanism for runtime polymorphism.

6. Runtime polymorphism
Runtime polymorphism means that the method implementation used depends on the actual object involved when the method is called.

Example:


python
class Payment:

    def pay(self):
        print("General payment")


class UPI(Payment):

    def pay(self):
        print("Payment through UPI")


class CreditCard(Payment):

    def pay(self):
        print("Payment through Credit Card")


class NetBanking(Payment):

    def pay(self):
        print("Payment through Net Banking")


def make_payment(payment):
    payment.pay()


p1 = UPI()
p2 = CreditCard()
p3 = NetBanking()

make_payment(p1)
make_payment(p2)
make_payment(p3)
Output:


text
Payment through UPI
Payment through Credit Card
Payment through Net Banking
What is happening here?

The function:


python
def make_payment(payment):
    payment.pay()
does not need to know which payment object is passed.

It simply calls the pay() method.

Depending on the actual object:

UPI object → UPI implementation.

CreditCard object → CreditCard implementation.

NetBanking object → NetBanking implementation.

This makes the code extensible.

For example, if we introduce a new payment type called Wallet, we can create another class without changing the make_payment() function, provided it supports pay().

Interview point: Runtime polymorphism is commonly implemented through method overriding and duck typing in Python.

7. Duck typing
Duck typing is one of the most important Python-specific concepts related to polymorphism.

Python follows the philosophy:

"If it walks like a duck and quacks like a duck, treat it like a duck."

This means Python focuses on an object's behaviour rather than its actual class or type.

In simple words:

If an object has the required method or behaviour, Python allows us to use it without checking its class.

Example:


python
class Dog:

    def sound(self):
        print("Bark")


class Cat:

    def sound(self):
        print("Meow")


class Robot:

    def sound(self):
        print("Robot sound")


def make_sound(obj):
    obj.sound()


d = Dog()
c = Cat()
r = Robot()

make_sound(d)
make_sound(c)
make_sound(r)
Output:


text
Bark
Meow
Robot sound
Notice something important:

Robot does not inherit from Animal or any common parent class.

Still, it works.

Why?

Because all three objects have the required sound() method.

Python does not require them to belong to the same inheritance hierarchy.

Duck typing vs inheritance-based polymorphism
Duck typing

Inheritance-based polymorphism

Does not require a common parent class

Usually involves a common parent class or interface

Focuses on behaviour

Uses inherited or overridden methods

More flexible

Provides an explicit class relationship

Common in Python

Common in many OOP languages

Important interview question: Is duck typing polymorphism?

Yes. Duck typing is a form of polymorphic behaviour in Python because different objects can be used through the same interface while providing different implementations.

8. Operator overloading
Operator overloading means giving additional meaning to operators when they are used with user-defined objects.

For example:


python
a = 10
b = 20

print(a + b)
Output:


text
30
Here, + performs addition.

But what if we want to use + with our own objects?

Python allows this through special methods, also called magic methods or dunder methods.

Example: Overloading the + operator

python
class Student:

    def __init__(self, marks):
        self.marks = marks

    def __add__(self, other):
        return self.marks + other.marks


s1 = Student(80)
s2 = Student(90)

print(s1 + s2)
Output:


text
170
Explanation:

When Python executes:


python
s1 + s2
It internally invokes:


python
s1.__add__(s2)
The __add__() method defines how the + operator should behave for Student objects.

Common magic methods used in operator overloading
Magic method

Operator/operation

__add__()

+

__sub__()

-

__mul__()

*

__truediv__()

/

__floordiv__()

//

__mod__()

%

__eq__()

==

__lt__()

<

__gt__()

>

__le__()

<=

__ge__()

>=

Example: Overloading comparison operator

python
class Student:

    def __init__(self, marks):
        self.marks = marks

    def __gt__(self, other):
        return self.marks > other.marks


s1 = Student(80)
s2 = Student(90)

print(s1 > s2)
Output:


text
False
Important interview points:

Operator overloading is achieved through magic methods.

It allows operators to work with user-defined objects.

It improves code readability when used appropriately.

It is an example of polymorphism.

9. Function polymorphism
Python built-in functions can work with different types of objects.

For example:


python
print(len("Python"))
print(len([10, 20, 30]))
print(len({"a": 1, "b": 2}))
Output:


text
6
3
2
The same function len() works with:

Strings.

Lists.

Dictionaries.

Each object provides its own implementation of the length protocol.

This is another example of polymorphic behaviour.

10. Advantages of polymorphism
Code reusability: The same function can work with different objects.

Flexibility: New classes can be introduced without rewriting existing calling code.

Maintainability: Reduces duplicate code.

Extensibility: Makes it easier to add new functionality.

Loose coupling: Calling code can depend on an interface rather than a specific implementation.

Readability: Common operations can be represented through consistent method names.


### Polymorphism – Interview Comparison Table

| Concept | Meaning | Python Support |
|:---|:---|:---|
| **Method Overloading** | Same method name with different parameter signatures. | Not traditionally supported (can be achieved using default arguments or `*args`). |
| **Method Overriding** | Child class redefines a method inherited from the parent class. | Supported. |
| **Runtime Polymorphism** | Method behaviour depends on the actual object at runtime. | Supported. |
| **Duck Typing** | Behaviour matters more than the object's class or type. | Supported. |
| **Operator Overloading** | Operators are given custom behaviour for user-defined objects. | Supported. |
| **Function Polymorphism** | Same function works with different object types. | Supported. |
