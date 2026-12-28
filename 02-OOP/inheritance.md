 Inheritance
Inheritance means one class can acquire the attributes and methods of another class.

It promotes code reusability.

The class being inherited from is called the:

Parent class

Base class

Superclass

The class that inherits is called the:

Child class

Derived class

Subclass

Example:


python
class Animal:

    def eat(self):
        print("Animal is eating")


class Dog(Animal):

    def bark(self):
        print("Dog is barking")


d = Dog()

d.eat()
d.bark()
Output:


text
Animal is eating
Dog is barking
Explanation:

Animal is the parent class.

Dog is the child class.

Dog inherits the eat() method from Animal.

Dog also has its own bark() method.

Types of inheritance
Python supports five commonly discussed inheritance patterns.

1. Single inheritance

One child class inherits from one parent class.


python
class Parent:

    def show(self):
        print("Parent class")


class Child(Parent):
    pass


c = Child()
c.show()
Output:


text
Parent class
2. Multiple inheritance

One child class inherits from multiple parent classes.


python
class Father:

    def father_property(self):
        print("Father's property")


class Mother:

    def mother_property(self):
        print("Mother's property")


class Child(Father, Mother):
    pass


c = Child()

c.father_property()
c.mother_property()
Output:


text
Father's property
Mother's property
Here, Child inherits from both Father and Mother.

3. Multilevel inheritance

A class inherits from another child class, creating multiple levels.


python
class Grandparent:

    def house(self):
        print("Grandparent's house")


class Parent(Grandparent):

    def car(self):
        print("Parent's car")


class Child(Parent):

    def bike(self):
        print("Child's bike")


c = Child()

c.house()
c.car()
c.bike()
Output:


text
Grandparent's house
Parent's car
Child's bike
Inheritance chain:

Grandparent → Parent → Child

4. Hierarchical inheritance

Multiple child classes inherit from one parent class.


python
class Animal:

    def eat(self):
        print("Eating")


class Dog(Animal):

    def bark(self):
        print("Barking")


class Cat(Animal):

    def meow(self):
        print("Meowing")


d = Dog()
c = Cat()

d.eat()
d.bark()

c.eat()
c.meow()
Both Dog and Cat inherit from Animal.

5. Hybrid inheritance

Hybrid inheritance is a combination of two or more inheritance types.

Example:


python
class A:

    def show(self):
        print("Class A")


class B(A):
    pass


class C(A):
    pass


class D(B, C):
    pass


d = D()
d.show()
Output:


text
Class A
This example combines hierarchical and multiple inheritance.

Method overriding
Method overriding happens when a child class provides its own implementation of a method already defined in the parent class.

Example:


python
class Animal:

    def sound(self):
        print("Animal makes sound")


class Dog(Animal):

    def sound(self):
        print("Dog barks")


d = Dog()
d.sound()
Output:


text
Dog barks
The child class overrides the parent class method.

Important points:

Method names should match for overriding.

The child class provides its own implementation.

The parent implementation can still be called using super().

super() keyword
super() is used to access methods from the next class in the Method Resolution Order (MRO).

Most commonly, it is used to call a parent class's initializer or method.

Example:


python
class Parent:

    def __init__(self, name):
        self.name = name

    def display(self):
        print("Parent method")


class Child(Parent):

    def __init__(self, name, age):
        super().__init__(name)
        self.age = age

    def display(self):
        super().display()
        print(self.name)
        print(self.age)


c = Child("Rahul", 22)
c.display()
Output:


text
Parent method
Rahul
22
Explanation:


python
super().__init__(name)
Calls the next class's initializer according to MRO.

It avoids manually writing:


python
Parent.__init__(self, name)
It is particularly useful in multiple inheritance because it follows the MRO.

Method Resolution Order (MRO)
MRO determines the order in which Python searches for methods and attributes in an inheritance hierarchy.

Example:


python
class A:
    def show(self):
        print("A")


class B(A):
    def show(self):
        print("B")


class C(A):
    def show(self):
        print("C")


class D(B, C):
    pass


d = D()

d.show()

print(D.mro())
Output:


text
B
[<class '__main__.D'>,
 <class '__main__.B'>,
 <class '__main__.C'>,
 <class '__main__.A'>,
 <class 'object'>]
The method lookup order is:

D → B → C → A → object

Python uses the C3 linearization algorithm to determine MRO.

Important interview points about inheritance:

Python supports multiple inheritance.

A child class can override parent methods.

super() follows MRO.

Every normal Python class ultimately inherits from object (directly or indirectly).

Inheritance promotes code reuse.

Constructors are not automatically executed for every class in the inheritance hierarchy; use super() to initialize cooperative parent classes.

