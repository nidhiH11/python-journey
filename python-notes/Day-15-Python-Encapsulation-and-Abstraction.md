# Day 15 - Encapsulation and Abstraction in Python (OOP Part 3)

# Part 1 - Encapsulation

## What is encapsulation?

Encapsulation means wrapping the data (attributes) and the methods that work on that data together inside a class, and controlling who can access that data from outside. The main idea is to protect the data from being changed accidentally or in a wrong way.

Think of an ATM. We can deposit or withdraw money using the buttons, but we cannot directly open the machine and change the balance in the bank's database. The ATM gives us only a controlled way to use the data.

Why it is useful:

- Protects the data from wrong or accidental changes
- We can add rules (validation) before the data is changed
- The internal working can be changed later without affecting the outside code

## Access levels in Python

Other languages like Java have keywords like `public`, `protected` and `private`. Python doesn't have strict keywords for this. It uses naming conventions with underscores.

```
name         public       can be used from anywhere
_name        protected    a hint that it is for internal use, only by convention
__name       private      name gets changed by Python, hard to access from outside
```

### Public

Normal attributes and methods. Anyone can access and change them.

```python
class Student:
    def __init__(self, name):
        self.name = name        # public

s = Student("Asha")
print(s.name)      # Asha
s.name = "Ravi"    # can be changed freely
```

### Protected

A single underscore at the start. Python doesn't stop us from using it, but it is a message to other programmers that "this is for internal use, don't touch it". It is mostly used inside the class and its child classes.

```python
class Student:
    def __init__(self, name):
        self._name = name       # protected (by convention)
```

### Private

A double underscore at the start. Python changes the name internally (this is called name mangling), so it cannot be accessed directly from outside the class.

```python
class Account:
    def __init__(self, owner, balance):
        self.owner = owner
        self.__balance = balance      # private

acc = Account("Asha", 1000)
print(acc.owner)         # Asha
print(acc.__balance)     # AttributeError
```

Python actually renames `__balance` to `_Account__balance`. So technically it can still be reached using that name, but we should not do it.

```python
print(acc._Account__balance)    # 1000 (works, but not good practice)
```

So even private in Python is more about protection from accidents than real security.

## Getters and setters

Since we can't access a private variable directly, we write methods to read it (getter) and to change it (setter). In the setter we can add checks.

```python
class Account:
    def __init__(self, owner, balance):
        self.owner = owner
        self.__balance = balance

    def get_balance(self):
        return self.__balance

    def deposit(self, amount):
        if amount > 0:
            self.__balance += amount
        else:
            print("Invalid amount")

    def withdraw(self, amount):
        if 0 < amount <= self.__balance:
            self.__balance -= amount
        else:
            print("Invalid amount or not enough balance")

acc = Account("Asha", 1000)
acc.deposit(500)
acc.withdraw(200)
print(acc.get_balance())    # 1300
acc.deposit(-50)            # Invalid amount
```

The balance can only be changed through `deposit()` and `withdraw()`, and these make sure the rules are followed.

## The @property decorator

Python has a neater way to do getters and setters, using `@property`. With it we can use the method like a normal attribute, without brackets, and still have the validation.

```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age          # this calls the setter

    @property
    def age(self):              # getter
        return self._age

    @age.setter
    def age(self, value):       # setter
        if value < 0:
            raise ValueError("Age cannot be negative")
        self._age = value

p = Person("Asha", 21)
print(p.age)      # 21   (looks like an attribute, but runs the getter)
p.age = 25        # runs the setter
p.age = -5        # ValueError: Age cannot be negative
```

If we write only the `@property` getter and no setter, the attribute becomes read-only, and trying to change it gives an `AttributeError`.

## Private methods

Methods can also be made private using double underscore. They can only be called from inside the class.

```python
class Bank:
    def __check_pin(self):
        return True

    def transfer(self):
        if self.__check_pin():
            print("Transfer done")

Bank().transfer()    # Transfer done
```

---

# Part 2 - Abstraction

## What is abstraction?

Abstraction means hiding the complex details and showing only the important features to the user. The user only needs to know what an object does, not how it does it.

A good real-life example is driving a car. We use the steering, brake and accelerator, but we don't need to know how the engine burns fuel inside. Another one is the `print()` function, which we use daily without knowing how it works internally.

The difference to remember:

- Encapsulation is about protecting and hiding the data
- Abstraction is about hiding the complexity of how things work

## Abstract classes

In Python, abstraction is done using abstract classes. An abstract class is a class that cannot be used to create objects directly. It is made only to be a base for other classes. It can have abstract methods, which have no body (only a declaration), and the child classes must write the body.

For this we use the `abc` module (Abstract Base Classes).

```python
from abc import ABC, abstractmethod

class Shape(ABC):

    @abstractmethod
    def area(self):
        pass
```

- The class inherits from `ABC`
- `@abstractmethod` marks the method as abstract

Now if we try to make an object of this class, we get an error.

```python
s = Shape()    # TypeError: can't instantiate abstract class Shape
```

## Using an abstract class

The child classes must implement all the abstract methods.

```python
class Rectangle(Shape):
    def __init__(self, w, h):
        self.w = w
        self.h = h

    def area(self):
        return self.w * self.h

class Circle(Shape):
    def __init__(self, r):
        self.r = r

    def area(self):
        return 3.14 * self.r * self.r

shapes = [Rectangle(4, 5), Circle(2)]

for s in shapes:
    print(s.area())
```

Output:

```
20
12.56
```

If a child class forgets to write the `area()` method, then we can't create its object either, and Python gives a `TypeError`. This forces every child to follow the same structure.

## Abstract class with normal methods

An abstract class can also contain normal (concrete) methods and an `__init__`, which the children get automatically.

```python
class Vehicle(ABC):
    def __init__(self, name):
        self.name = name

    @abstractmethod
    def start(self):
        pass

    def stop(self):               # normal method
        print(f"{self.name} stopped")

class Car(Vehicle):
    def start(self):
        print(f"{self.name} started with a key")

class Bike(Vehicle):
    def start(self):
        print(f"{self.name} started with a kick")

Car("Swift").start()     # Swift started with a key
Bike("Splendor").start() # Splendor started with a kick
Car("Swift").stop()      # Swift stopped
```

The user just calls `start()` and doesn't need to know how each vehicle actually starts. That is abstraction.

## Encapsulation vs Abstraction

```
Encapsulation                      Abstraction
Hides the data                     Hides the implementation details
Done using private variables       Done using abstract classes and methods
and getters/setters
Focus: protecting the data         Focus: simplifying the use
```

## Common mistakes

- Thinking `__name` is truly secret. It can still be reached by `_ClassName__name`
- Trying to access a private attribute directly from outside, which gives `AttributeError`
- Forgetting to inherit from `ABC`, because then `@abstractmethod` doesn't stop the object creation
- Forgetting to implement all the abstract methods in the child class
- Trying to create an object of an abstract class directly
- Writing the setter with a different name than the property

## Summary

- Encapsulation wraps data and methods together and controls access to the data.
- Python uses naming conventions: public `name`, protected `_name`, private `__name`.
- Private variables are accessed through getter and setter methods.
- `@property` and `@name.setter` give a clean way to add validation.
- Abstraction hides the complexity and shows only what is necessary.
- Abstract classes are made using the `abc` module, with `ABC` and `@abstractmethod`.
- An abstract class cannot be instantiated, and the child classes must implement all its abstract methods.
- With this, the four pillars of OOP are done: encapsulation, abstraction, inheritance and polymorphism.
