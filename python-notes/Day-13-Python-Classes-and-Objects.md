# Day 13 - Classes and Objects in Python (OOP Part 1)

## What is OOP?

OOP stands for Object-Oriented Programming. It is a style of programming where we organize code around objects instead of just functions and lines of code. Till now we were writing procedural programs, where the data and the functions that work on that data are separate. In OOP we keep them together.

Think of real life. A car has some properties (color, brand, speed) and some actions (start, stop, accelerate). In OOP, the properties are called attributes and the actions are called methods, and both are packed together inside one object.

Why OOP is useful:

- Code becomes more organized and easier to manage in big programs
- We can reuse code
- It models real-world things in a natural way

Python supports OOP completely. In fact, everything in Python is an object, even numbers and strings.

## Class and object

A class is a blueprint or template for creating objects. It describes what attributes and methods the objects will have. An object is an actual thing made from that class. It is also called an instance of the class.

For example, `Student` can be a class, and Asha and Ravi are two objects made from it. The class is made once, but we can create as many objects as we want.

## Creating a class and an object

We use the `class` keyword. By convention, class names start with a capital letter (PascalCase), like `Student` or `BankAccount`.

```python
class Student:
    pass

s1 = Student()       # creating an object
print(type(s1))      # <class '__main__.Student'>
```

Creating an object is also called instantiation. The `pass` is used here because the class body can't be empty.

## The __init__ method (constructor)

`__init__` is a special method that runs automatically when an object is created. It is used to set up the initial values of the object, so it is called the constructor.

```python
class Student:
    def __init__(self, name, age):
        self.name = name
        self.age = age

s1 = Student("Asha", 21)
s2 = Student("Ravi", 22)

print(s1.name)    # Asha
print(s2.age)     # 22
```

When we write `Student("Asha", 21)`, Python creates the object and calls `__init__` with those values.

## What is self?

`self` refers to the current object, the one that is calling the method. It must be the first parameter of every instance method. While calling the method we don't pass it, Python sends it automatically.

In the example above, `self.name = name` means "store this name value inside this particular object". That is why `s1` and `s2` can have different names, because each one keeps its own copy.

The name `self` is just a convention, but everyone uses it, so we should too.

## Attributes

Variables that belong to an object are called attributes (or instance variables). They are written using `self.` inside the class and accessed using the dot operator outside.

```python
print(s1.name)       # reading
s1.age = 25          # changing
s1.city = "Pune"     # adding a new attribute to this object only
del s1.city          # deleting an attribute
```

There are also functions to work with attributes using their names as strings:

```python
hasattr(s1, "name")        # True
getattr(s1, "name")        # Asha
setattr(s1, "age", 30)     # same as s1.age = 30
delattr(s1, "age")         # same as del s1.age
```

## Methods

Functions written inside a class are called methods. They describe what an object can do. An instance method always takes `self` as the first parameter.

```python
class Student:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def introduce(self):
        print(f"Hi, I am {self.name} and I am {self.age} years old")

    def is_adult(self):
        return self.age >= 18

s1 = Student("Asha", 21)
s1.introduce()            # Hi, I am Asha and I am 21 years old
print(s1.is_adult())      # True
```

Methods can take extra parameters and can return values just like normal functions.

## A bigger example - Bank account

```python
class BankAccount:
    def __init__(self, owner, balance=0):
        self.owner = owner
        self.balance = balance

    def deposit(self, amount):
        self.balance += amount
        print(f"Deposited {amount}. Balance: {self.balance}")

    def withdraw(self, amount):
        if amount > self.balance:
            print("Not enough balance")
        else:
            self.balance -= amount
            print(f"Withdrawn {amount}. Balance: {self.balance}")

acc = BankAccount("Asha", 1000)
acc.deposit(500)       # Deposited 500. Balance: 1500
acc.withdraw(2000)     # Not enough balance
acc.withdraw(300)      # Withdrawn 300. Balance: 1200
```

Here the data (owner, balance) and the actions (deposit, withdraw) are together in one place, which is the main idea of OOP.

## Class variables vs instance variables

- Instance variables are different for each object, written with `self.` inside `__init__`
- Class variables are shared by all the objects of the class, written directly inside the class

```python
class Student:
    school = "ABC School"       # class variable

    def __init__(self, name):
        self.name = name        # instance variable

s1 = Student("Asha")
s2 = Student("Ravi")

print(s1.school)    # ABC School
print(s2.school)    # ABC School

Student.school = "XYZ School"    # change using the class name
print(s1.school)    # XYZ School   (changed for all)
```

If we write `s1.school = "New School"`, it doesn't change the class variable. It only creates a new instance variable in `s1`, and other objects are not affected. So to change a shared value, always use the class name.

A common use of a class variable is to count how many objects are created.

```python
class Student:
    count = 0

    def __init__(self, name):
        self.name = name
        Student.count += 1

Student("Asha")
Student("Ravi")
print(Student.count)    # 2
```

## The __str__ method

If we print an object directly, we get something unreadable like `<__main__.Student object at 0x000001...>`. To control what is displayed, we write the `__str__` method, which must return a string.

```python
class Student:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def __str__(self):
        return f"Student({self.name}, {self.age})"

s1 = Student("Asha", 21)
print(s1)    # Student(Asha, 21)
```

Methods with double underscores on both sides like `__init__` and `__str__` are called special methods (or magic methods, or dunder methods).

## Checking the type of an object

```python
print(isinstance(s1, Student))    # True
print(type(s1))                   # <class '__main__.Student'>
```

## Deleting an object

```python
del s1
```

After this, `s1` no longer exists and using it gives a `NameError`.

## Common mistakes

- Forgetting `self` as the first parameter of a method, which gives a `TypeError` about the number of arguments
- Forgetting `self.` before the attribute, so `name = name` just creates a local variable and nothing is saved in the object
- Writing `_init_` or `__int__` instead of `__init__`
- Changing a class variable through an object instead of the class name
- Calling a method without brackets, like `s1.introduce` instead of `s1.introduce()`

## Summary

- OOP organizes code using classes and objects, keeping data and functions together.
- A class is a blueprint, an object is an instance made from that blueprint.
- `__init__` is the constructor and runs automatically when an object is created.
- `self` refers to the current object and is the first parameter of instance methods.
- Attributes store the data of an object and methods define its behavior.
- Instance variables are separate for each object, class variables are shared by all.
- `__str__` controls how an object is shown when printed.
- Class names use PascalCase.
- The four pillars of OOP (inheritance, polymorphism, encapsulation, abstraction) will be covered in the next notes.
