7.1 Encapsulation
Encapsulation means combining data (variables) and methods (functions) into a single unit (class), while controlling how the data is accessed or modified.

In simple words:

Encapsulation = Data + Methods + Controlled access

Consider a bank account.

We should not allow anyone to directly modify the account balance without following proper rules.

Example:


python
class BankAccount:

    def __init__(self, balance):
        self.__balance = balance

    def deposit(self, amount):
        if amount > 0:
            self.__balance += amount

    def withdraw(self, amount):
        if 0 < amount <= self.__balance:
            self.__balance -= amount
        else:
            print("Insufficient balance or invalid amount")

    def get_balance(self):
        return self.__balance


account = BankAccount(10000)

account.deposit(5000)
account.withdraw(2000)

print(account.get_balance())
Output:


text
13000
Explanation:


python
self.__balance = balance
We used double underscores before balance.

This is called name mangling.

Python internally changes the attribute name approximately to:


python
_BankAccount__balance
Therefore, directly accessing:


python
account.__balance
will normally raise an AttributeError.

However, Python does not provide strict private access control. Name mangling mainly prevents accidental access and name collisions.

Access modifiers in Python
Python uses naming conventions rather than strict access modifiers.

There are three commonly discussed access levels:

1. Public

Can be accessed from anywhere.


python
class Student:

    def __init__(self):
        self.name = "Rahul"


s = Student()
print(s.name)
2. Protected

A single underscore indicates that an attribute is intended for internal or subclass use.


python
class Student:

    def __init__(self):
        self._name = "Rahul"


s = Student()
print(s._name)
It can still be accessed outside the class, but doing so is discouraged by convention.

3. Private

Double underscore triggers name mangling.


python
class Student:

    def __init__(self):
        self.__name = "Rahul"


s = Student()
# print(s.__name)  # AttributeError
Comparison:

Type

Syntax

Meaning

Public

name

Publicly accessible

Protected

_name

Intended for internal/subclass use

Private

__name

Name mangling is applied

Getter and setter methods
Getter and setter methods allow controlled access to attributes.

Example:


python
class Student:

    def __init__(self, marks):
        self.__marks = marks

    def get_marks(self):
        return self.__marks

    def set_marks(self, marks):
        if 0 <= marks <= 100:
            self.__marks = marks
        else:
            print("Invalid marks")


s = Student(80)

print(s.get_marks())

s.set_marks(95)

print(s.get_marks())
Output:


text
80
95
Python also provides the @property decorator for a cleaner getter/setter approach.


python
class Student:

    def __init__(self, marks):
        self._marks = marks

    @property
    def marks(self):
        return self._marks

    @marks.setter
    def marks(self, value):
        if 0 <= value <= 100:
            self._marks = value
        else:
            raise ValueError("Marks must be between 0 and 100")


s = Student(80)

print(s.marks)

s.marks = 95

print(s.marks)
Output:


text
80
95
Real-world examples of encapsulation:

Bank account balance management.

Employee salary management.

User account details.

Password management.

Product price validation.
