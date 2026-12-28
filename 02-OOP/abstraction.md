1. What is Abstraction?
Abstraction is one of the four fundamental pillars of Object-Oriented Programming (OOP).

The four pillars are:

Encapsulation

Inheritance

Polymorphism

Abstraction

Definition:

Abstraction is the process of hiding internal implementation details and showing only the essential functionality to the user.

In simple words:

It tells the user what an object does.

It hides how the object does it.

It reduces complexity.

It allows users to interact with an object without understanding its internal implementation.

Real-world example
Consider an ATM machine.

When you withdraw money, you perform the following steps:

Insert your ATM card.

Enter your PIN.

Select the withdrawal option.

Enter the amount.

Receive your money.

Do you know what happens internally?

How the ATM verifies your PIN.

How it communicates with the bank server.

How it checks your account balance.

How it updates your account.

How it processes the transaction.

No.

You only interact with the necessary functionality.

This is abstraction.

The ATM exposes essential operations while hiding its internal implementation.

2. Why do we need Abstraction?
Suppose you are developing a banking application.

Without abstraction, every developer using your banking functionality might need to understand all the internal logic of:

Account validation.

Balance checking.

Transaction processing.

Database communication.

Security verification.

This creates unnecessary complexity.

Abstraction solves this problem.

Advantages of abstraction:

Reduces complexity: Users only see necessary functionality.

Hides implementation details: Internal logic remains hidden behind a public interface.

Improves maintainability: Internal implementation can change without changing how users interact with the object.

Improves code reusability: Common interfaces can be implemented by multiple classes.

Improves security boundaries: Users do not need direct access to internal implementation details.

Supports loose coupling: Code can depend on an interface instead of a particular implementation.

Important interview point:

Abstraction does not necessarily mean that data is protected or inaccessible. That is more closely associated with encapsulation and access control.

3. How to achieve Abstraction in Python?
Python provides abstraction primarily through:

Abstract classes.

Abstract methods.

The abc module.

abc stands for Abstract Base Classes.

It is a built-in Python module used to create abstract classes and enforce implementation requirements in subclasses.

Let's understand each concept.

4. What is an Abstract Class?
An abstract class is a class that cannot be instantiated directly when it contains abstract methods.

It acts as a blueprint for other classes.

It defines what functionality its child classes must implement.

Syntax:


python
from abc import ABC, abstractmethod

class Animal(ABC):

    @abstractmethod
    def sound(self):
        pass
Let's understand this code:

ABC: Abstract Base Class.

abstractmethod: Decorator used to declare an abstract method.

Animal: Abstract class.

sound(): Abstract method.

pass: Indicates that no implementation is provided here.

Here, Animal defines a contract that its subclasses must follow.

Can we create an object of an abstract class?
No, not if it has unimplemented abstract methods.


python
from abc import ABC, abstractmethod

class Animal(ABC):

    @abstractmethod
    def sound(self):
        pass


obj = Animal()
Output:


text
TypeError: Can't instantiate abstract class Animal
with abstract method sound
Interview point:

An abstract class cannot be instantiated while it has one or more unimplemented abstract methods.

However, an abstract class can contain both abstract and normal methods.

5. What is an Abstract Method?
An abstract method is a method declared in an abstract class but intended to be implemented by its concrete subclasses.

It defines what a subclass must implement.

Example:


python
from abc import ABC, abstractmethod

class Vehicle(ABC):

    @abstractmethod
    def start(self):
        pass

    @abstractmethod
    def stop(self):
        pass
Here:

start() is an abstract method.

stop() is an abstract method.

Any concrete subclass must implement both methods.

Let's implement them.


python
from abc import ABC, abstractmethod

class Vehicle(ABC):

    @abstractmethod
    def start(self):
        pass

    @abstractmethod
    def stop(self):
        pass


class Car(Vehicle):

    def start(self):
        print("Car started")

    def stop(self):
        print("Car stopped")


obj = Car()

obj.start()
obj.stop()
Output:


text
Car started
Car stopped
Here:

Vehicle defines the required functionality.

Car provides the actual implementation.

We can create an object of Car because all abstract methods are implemented.

What happens if a subclass does not implement all abstract methods?
Example:


python
from abc import ABC, abstractmethod

class Vehicle(ABC):

    @abstractmethod
    def start(self):
        pass

    @abstractmethod
    def stop(self):
        pass


class Car(Vehicle):

    def start(self):
        print("Car started")


obj = Car()
Output:


text
TypeError: Can't instantiate abstract class Car
with abstract method stop
Why?

Because Car has not implemented the stop() method.

Therefore, Python still considers Car an abstract class.

Important: A subclass can remain abstract if it does not implement all inherited abstract methods.

6. Abstract Class with Abstract and Concrete Methods
This is a very important interview concept.

An abstract class can contain:

Abstract methods.

Concrete methods (normal methods).

Constructors.

Class variables.

Instance variables.

Static methods.

Class methods.

Example:


python
from abc import ABC, abstractmethod

class Employee(ABC):

    def __init__(self, name):
        self.name = name

    @abstractmethod
    def calculate_salary(self):
        pass

    def display(self):
        print("Employee Name:", self.name)


class Developer(Employee):

    def calculate_salary(self):
        print("Salary: 80000")


obj = Developer("John")

obj.display()
obj.calculate_salary()
Output:


text
Employee Name: John
Salary: 80000
Explanation:

Employee is an abstract class.

calculate_salary() is an abstract method.

display() is a concrete method.

__init__() is a constructor.

Developer implements the abstract method.

Important interview question: Can an abstract class have a constructor?

Yes.

An abstract class can have a constructor, and its constructor is executed when an instance of a concrete subclass is created.

7. Complete Real-World Example: Payment System
This is one of the best examples to understand abstraction and explain it during interviews.

Imagine an e-commerce application that supports multiple payment methods:

Credit card.

UPI.

PayPal.

The application should provide a common payment interface.

Every payment method must implement its own payment processing logic.

Let's implement it.


python
from abc import ABC, abstractmethod


class Payment(ABC):

    @abstractmethod
    def pay(self, amount):
        pass


class CreditCard(Payment):

    def pay(self, amount):
        print(f"Paid Rs.{amount} using Credit Card")


class UPI(Payment):

    def pay(self, amount):
        print(f"Paid Rs.{amount} using UPI")


class PayPal(Payment):

    def pay(self, amount):
        print(f"Paid Rs.{amount} using PayPal")


# Creating objects

payment1 = CreditCard()
payment2 = UPI()
payment3 = PayPal()

payment1.pay(1000)
payment2.pay(2000)
payment3.pay(3000)
Output:


text
Paid Rs.1000 using Credit Card
Paid Rs.2000 using UPI
Paid Rs.3000 using PayPal
Understanding the abstraction here
Component

Purpose

Payment

Abstract class

pay()

Abstract method

CreditCard

Concrete class

UPI

Concrete class

PayPal

Concrete class

pay() implementations

Actual implementation

What is being abstracted?

The user only needs to know that every payment method provides a pay() operation.

The internal payment processing logic differs between payment methods.

The calling code does not need to know those implementation details.

Why is this useful?
Suppose tomorrow we introduce a new payment method called NetBanking.

We can simply create another subclass:


python
class NetBanking(Payment):

    def pay(self, amount):
        print(f"Paid Rs.{amount} using NetBanking")
We do not need to modify the existing payment classes.

This makes the system extensible.

8. Difference Between Abstraction and Encapsulation
This is one of the most frequently asked OOP interview questions.

Both concepts are related, but they solve different problems.

Abstraction

Encapsulation

Hides implementation details.

Bundles data and methods together and controls access to them.

Focuses on what an object does.

Focuses on how data and operations are organized and protected.

Achieved using abstract classes and interfaces.

Achieved using classes, properties and access conventions.

Reduces complexity.

Helps maintain data integrity.

Exposes essential functionality.

Controls access to internal state.

Example of Abstraction

python
from abc import ABC, abstractmethod

class Shape(ABC):

    @abstractmethod
    def area(self):
        pass


class Circle(Shape):

    def area(self):
        return 3.14 * 5 * 5


obj = Circle()
print(obj.area())
The user calls area() without needing to know the implementation.

This demonstrates abstraction.

Example of Encapsulation

python
class BankAccount:

    def __init__(self, balance):
        self.__balance = balance

    def get_balance(self):
        return self.__balance


account = BankAccount(5000)

print(account.get_balance())
Here:

__balance uses Python's name-mangling mechanism.

The balance is accessed through a method.

The class controls how the balance is exposed.

This demonstrates encapsulation.

Interview answer:

Abstraction hides implementation complexity, whereas encapsulation bundles data and methods together and controls access to the internal state.

9. Difference Between Abstract Class and Concrete Class
Abstract class

Concrete class

Cannot be instantiated while abstract methods remain unimplemented.

Can be instantiated.

Can contain abstract methods.

Must implement inherited abstract methods to be instantiable.

Can contain concrete methods.

Usually provides complete implementation.

Acts as a blueprint.

Provides actual implementation.

Can be inherited by other classes.

Can also be inherited by other classes.

Example:


python
from abc import ABC, abstractmethod

class Animal(ABC):

    @abstractmethod
    def sound(self):
        pass


class Dog(Animal):

    def sound(self):
        print("Bark")


dog = Dog()
dog.sound()
Animal is abstract, while Dog is concrete.

10. Difference Between Abstract Method and Normal Method
Abstract method

Normal method

Declared using @abstractmethod.

No abstractmethod decorator required.

Defines a required operation.

Provides an implementation.

Must be implemented for a subclass to become concrete.

Can be inherited directly.

Usually declared in an abstract class.

Can be declared in any class.

Example:


python
from abc import ABC, abstractmethod

class Database(ABC):

    @abstractmethod
    def connect(self):
        pass

    def status(self):
        print("Database operation")
Here:

connect() is abstract.

status() is a normal method.

11. Does Python support Interfaces?
Python does not have a separate interface keyword like Java.

However, interface-like behavior can be achieved through:

Abstract Base Classes (ABCs).

Protocols from the typing module.

Method 1: Using ABC

python
from abc import ABC, abstractmethod

class DatabaseInterface(ABC):

    @abstractmethod
    def connect(self):
        pass

    @abstractmethod
    def disconnect(self):
        pass


class MySQL(DatabaseInterface):

    def connect(self):
        print("MySQL connected")

    def disconnect(self):
        print("MySQL disconnected")
Here, DatabaseInterface defines a contract.

Any concrete subclass must implement the required methods.

Method 2: Using Protocol
Python provides Protocol through the typing module.

It supports structural subtyping, commonly known as duck typing.

Example:


python
from typing import Protocol

class PaymentProtocol(Protocol):

    def pay(self, amount: float) -> None:
        ...


class UPI:

    def pay(self, amount: float) -> None:
        print("Payment using UPI")


def process_payment(payment: PaymentProtocol):
    payment.pay(1000)


obj = UPI()

process_payment(obj)
Notice that UPI does not explicitly inherit from PaymentProtocol.

Still, it can be used because it provides the required method.

Important interview distinction:

ABC generally uses nominal inheritance and runtime enforcement of abstract methods.

Protocol supports structural subtyping, primarily checked by static type checkers.

@runtime_checkable can enable limited runtime structural checks for protocols, but it does not enforce complete method signatures at runtime.

12. Can an Abstract Class Have a Fully Implemented Method?
Yes.

Example:


python
from abc import ABC, abstractmethod

class Animal(ABC):

    @abstractmethod
    def sound(self):
        pass

    def eat(self):
        print("Animal is eating")


class Dog(Animal):

    def sound(self):
        print("Dog barks")


obj = Dog()

obj.sound()
obj.eat()
Output:


text
Dog barks
Animal is eating
The child class inherits the concrete method without needing to override it.

13. Can an Abstract Method Have an Implementation?
Yes. This is an important Python-specific concept.

An abstract method can contain an implementation.

Example:


python
from abc import ABC, abstractmethod

class Parent(ABC):

    @abstractmethod
    def show(self):
        print("Parent implementation")


class Child(Parent):

    def show(self):
        super().show()
        print("Child implementation")


obj = Child()
obj.show()
Output:


text
Parent implementation
Child implementation
Explanation:

show() is abstract because of the decorator.

It also contains executable code.

Child provides its own implementation.

super().show() calls the parent implementation.

Interview point: @abstractmethod does not mean that the method body must be empty.

14. Can We Create an Abstract Class Without Abstract Methods?
Technically, yes.

Example:


python
from abc import ABC

class Animal(ABC):

    def sound(self):
        print("Animal sound")


obj = Animal()
obj.sound()
Output:


text
Animal sound
This class inherits from ABC, but it does not contain any abstract methods.

Therefore, it can be instantiated.

Important: Inheriting from ABC alone does not make a class non-instantiable. At least one unresolved abstract method is needed.

15. Can We Override an Abstract Method?
Yes.

In fact, a concrete subclass must implement inherited abstract methods.

Example:


python
from abc import ABC, abstractmethod

class Parent(ABC):

    @abstractmethod
    def display(self):
        pass


class Child(Parent):

    def display(self):
        print("Method overridden")


obj = Child()
obj.display()
Output:


text
Method overridden
This is an example of implementing an abstract method in a child class.

16. Can an Abstract Class Inherit Another Abstract Class?
Yes.

Example:


python
from abc import ABC, abstractmethod

class A(ABC):

    @abstractmethod
    def method1(self):
        pass


class B(A):

    @abstractmethod
    def method2(self):
        pass


class C(B):

    def method1(self):
        print("Method 1 implemented")

    def method2(self):
        print("Method 2 implemented")


obj = C()

obj.method1()
obj.method2()
Output:


text
Method 1 implemented
Method 2 implemented
Explanation:

A contains method1().

B inherits A and introduces method2().

B remains abstract.

C implements both methods and becomes concrete.

17. Can Abstract Classes Have Static Methods and Class Methods?
Yes.

Abstract classes support static methods and class methods.

They can also be combined with @abstractmethod.

Example:


python
from abc import ABC, abstractmethod

class Example(ABC):

    @staticmethod
    @abstractmethod
    def show():
        pass

    @classmethod
    @abstractmethod
    def display(cls):
        pass
A concrete subclass must implement both abstract methods.

For abstract class methods and static methods, use the appropriate decorator combination. The recommended decorator order is to place @abstractmethod closest to the function.

18. Abstraction vs Polymorphism
These concepts are often used together, but they are different.

Abstraction

Polymorphism

Hides implementation details.

Allows the same interface to have different behaviors.

Focuses on exposing essential operations.

Focuses on different implementations of the same operation.

Defines a contract.

Allows different objects to fulfill that contract differently.

Example:


python
from abc import ABC, abstractmethod

class Animal(ABC):

    @abstractmethod
    def sound(self):
        pass


class Dog(Animal):

    def sound(self):
        print("Bark")


class Cat(Animal):

    def sound(self):
        print("Meow")


animals = [Dog(), Cat()]

for animal in animals:
    animal.sound()
Output:


text
Bark
Meow
Here:

Animal provides abstraction.

sound() provides a common interface.

Dog and Cat provide different implementations.

Calling sound() on different objects demonstrates polymorphism.

19. Important Rules of Abstraction in Python
Remember these points for interviews.

Python provides abstract classes through the abc module.

ABC is the standard base class for creating abstract base classes.

@abstractmethod is used to declare abstract methods.

An abstract class cannot be instantiated while it has unresolved abstract methods.

Abstract classes can contain both abstract and concrete methods.

Abstract classes can have constructors.

Abstract classes can contain instance variables and class variables.

Abstract classes can contain static methods and class methods.

A subclass must implement all inherited abstract methods to become concrete.

A subclass that does not implement every abstract method remains abstract.

Abstract methods can contain actual implementation code.

Abstract classes can inherit from other abstract classes.

A concrete class can be instantiated.

Python does not have a separate interface keyword.

ABC and Protocol can both be used to define interface-like contracts.

Abstraction and encapsulation are different concepts.

In Python, abstraction is generally enforced at runtime through ABCs, while Protocol is primarily useful for structural typing and static type checking.

20. Common Interview Questions and Answers
Here are the questions you should prepare.

Q1. What is abstraction in Python?

Abstraction is an OOP concept that hides internal implementation details and exposes only essential functionality to the user.

Q2. How do you achieve abstraction in Python?

Using abstract classes and abstract methods provided by the built-in abc module. Protocols can also be used for interface-like structural typing.

Q3. What is ABC?

ABC stands for Abstract Base Class. It is used as a base class for defining abstract classes in Python.

Q4. What is the purpose of @abstractmethod?

It declares a method that must be implemented by a concrete subclass.

Q5. Can we instantiate an abstract class?

Not if it contains unresolved abstract methods.

Q6. Can an abstract class have normal methods?

Yes. It can have both abstract and concrete methods.

Q7. Can an abstract class have a constructor?

Yes. The constructor executes when an object of a concrete subclass is created.

Q8. Can an abstract method contain implementation?

Yes. An abstract method can have executable code, which a subclass can reuse using super().

Q9. What happens if a child class does not implement an abstract method?

The child class remains abstract and cannot be instantiated until all inherited abstract methods are implemented.

Q10. Does Python support interfaces?

Python does not have a dedicated interface keyword. ABC and Protocol provide interface-like functionality.

Q11. What is the difference between ABC and Protocol?

ABC generally relies on explicit inheritance and runtime abstract-method enforcement. Protocol supports structural subtyping, allowing unrelated classes to satisfy an interface based on their methods and attributes.

Q12. What is the difference between abstraction and encapsulation?

Abstraction hides implementation complexity, whereas encapsulation bundles data and methods together and controls access to internal state.

Q13. Can we have an abstract class without an abstract method?

Yes. Such a class can be instantiated because it has no unresolved abstract methods.

Q14. Can an abstract class inherit another abstract class?

Yes. The child abstract class can inherit abstract methods and introduce additional abstract methods.

Q15. What is the real-world use of abstraction?

Payment systems, banking applications, database connections, notification services and vehicle management systems.

21. Practice Programs for Interviews
Try solving these without looking at the solutions first.

Question 1. Create an abstract class Shape with an abstract method area(). Implement it in Circle and Rectangle.

Question 2. Create an abstract class Employee with calculate_salary(). Implement it in Developer and Manager.

Question 3. Create an abstract class Database with connect() and disconnect(). Implement it in MySQL and PostgreSQL.

Question 4. Create an abstract class Notification with send_message(). Implement EmailNotification and SMSNotification.

Question 5. What happens when a child class implements only one of two abstract methods?

22. Most Important Things to Remember – Quick Revision
### Important OOP Interview Terms

This is an important section to revise before an interview.

| Term | Meaning |
|:---|:---|
| **Abstraction** | Hiding implementation details and exposing only essential features. |
| **ABC** | Abstract Base Class; a base class used to define abstract methods. |
| **abc** | Python module that provides support for Abstract Base Classes. |
| **ABC** | Base class provided by the `abc` module for defining abstract classes. |
| **@abstractmethod** | Decorator used to declare an abstract method. |
| **Abstract Class** | A class that contains one or more abstract methods that must be implemented by subclasses. |
| **Abstract Method** | A method that concrete subclasses are required to implement. |
| **Concrete Class** | A class that implements all inherited abstract methods. |
| **Protocol** | Supports structural subtyping, allowing objects to be compatible based on their structure and behaviour. |
| **Encapsulation** | Bundling data and methods together and controlling access to them. |
| **Polymorphism** | Allows the same interface to represent different behaviours. |
Most important code pattern
Memorize this structure:


python
from abc import ABC, abstractmethod


# Abstract class
class Parent(ABC):

    @abstractmethod
    def show(self):
        pass


# Concrete child class
class Child(Parent):

    def show(self):
        print("Implementation provided")


# Object creation
obj = Child()

obj.show()
Output:


text
Implementation provided
How to explain abstraction in an interview (30-second answer)
"Abstraction is one of the four pillars of OOP. It is the process of hiding internal implementation details and exposing only essential functionality to the user. In Python, we can achieve abstraction using abstract classes and abstract methods from the abc module. An abstract class acts as a blueprint, and its concrete subclasses must implement all inherited abstract methods. For example, in a payment system, we can define an abstract Payment class with a pay() method, and CreditCard, UPI and PayPal can provide their own implementations."

