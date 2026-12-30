# Day 19 - OOP Part 4: Class Methods, Static Methods, Composition and Special Methods

We already covered classes, objects, inheritance, polymorphism, encapsulation and abstraction. Today's notes are about the remaining important parts of OOP that are used a lot in real programs.

# Part 1 - Types of methods

Inside a class, there are three kinds of methods.

## 1. Instance method

This is the normal method we have been writing. It takes `self` as the first parameter and works with the data of a particular object.

```python
class Student:
    def __init__(self, name):
        self.name = name

    def show(self):               # instance method
        print(self.name)
```

## 2. Class method

A class method works with the class itself, not with a single object. It is written with the `@classmethod` decorator and takes `cls` as the first parameter (cls means the class). It can read and change class variables.

```python
class Student:
    count = 0

    def __init__(self, name):
        self.name = name
        Student.count += 1

    @classmethod
    def get_count(cls):
        return cls.count

Student("Asha")
Student("Ravi")
print(Student.get_count())    # 2
```

We can call it using the class name or an object.

### Alternative constructors

A very common use of class methods is to create objects in a different way, from some other format of data. These are called alternative constructors.

```python
class Student:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    @classmethod
    def from_string(cls, text):
        name, age = text.split("-")
        return cls(name, int(age))

s = Student.from_string("Asha-21")
print(s.name, s.age)    # Asha 21
```

Here `cls(name, int(age))` is the same as `Student(name, int(age))`, but it also works properly for child classes.

## 3. Static method

A static method doesn't take `self` or `cls`. It doesn't use any object or class data. It is just a normal function that is kept inside the class because it is related to it. It is written with `@staticmethod`.

```python
class Student:
    @staticmethod
    def is_adult(age):
        return age >= 18

print(Student.is_adult(20))    # True
print(Student.is_adult(15))    # False
```

## Comparison

```
Method type      First parameter    Can access          Decorator
Instance         self               object and class    none
Class            cls                class only          @classmethod
Static           none               nothing special     @staticmethod
```

A simple rule to choose: if the method needs the object's data, use an instance method. If it needs only the class data, use a class method. If it needs neither, use a static method.

---

# Part 2 - Composition and Aggregation

Inheritance is an "is-a" relationship (a Dog is an Animal). But sometimes the relationship is "has-a" (a Car has an Engine). In that case we don't use inheritance. We make an object of one class inside another class. This is called composition.

```python
class Engine:
    def start(self):
        print("Engine started")

class Car:
    def __init__(self):
        self.engine = Engine()      # Car has an Engine

    def start(self):
        self.engine.start()
        print("Car is moving")

c = Car()
c.start()
```

Output:

```
Engine started
Car is moving
```

In composition the part cannot live without the whole. If the car is destroyed, its engine goes with it.

In aggregation the "has-a" relationship is weaker. The part is created outside and passed in, so it can exist on its own.

```python
class Book:
    def __init__(self, title):
        self.title = title

class Library:
    def __init__(self):
        self.books = []

    def add_book(self, book):
        self.books.append(book)     # book object is created outside

b1 = Book("Python Basics")
lib = Library()
lib.add_book(b1)
print(lib.books[0].title)    # Python Basics
```

If the library is deleted, the `Book` objects still exist. Many programmers prefer composition over inheritance when the relationship is "has-a", because it keeps the classes simpler and less tightly connected.

---

# Part 3 - More special (magic) methods

Special methods have double underscores before and after the name, so they are also called dunder methods. We don't call them directly. Python calls them automatically in certain situations. We have already seen `__init__`, `__str__` and `__add__`. Here are some more.

## __str__ and __repr__

- `__str__` gives a readable string for users, used by `print()`
- `__repr__` gives an unambiguous string for developers, mostly showing how to recreate the object. It is used in the console and when we call `repr()`

```python
class Book:
    def __init__(self, title, pages):
        self.title = title
        self.pages = pages

    def __str__(self):
        return f"{self.title} ({self.pages} pages)"

    def __repr__(self):
        return f"Book('{self.title}', {self.pages})"

b = Book("Python", 300)
print(b)          # Python (300 pages)
print(repr(b))    # Book('Python', 300)
```

If only `__repr__` is written, `print()` uses it as well. So if we are going to write only one of them, `__repr__` is the better choice.

## __len__

Makes `len()` work with our object.

```python
class Book:
    def __init__(self, title, pages):
        self.title = title
        self.pages = pages

    def __len__(self):
        return self.pages

b = Book("Python", 300)
print(len(b))    # 300
```

## Comparison methods

```
__eq__    ==        __ne__    !=
__lt__    <         __le__    <=
__gt__    >         __ge__    >=
```

```python
class Book:
    def __init__(self, title, pages):
        self.title = title
        self.pages = pages

    def __eq__(self, other):
        return self.pages == other.pages

    def __lt__(self, other):
        return self.pages < other.pages

b1 = Book("Python", 300)
b2 = Book("Java", 250)

print(b1 == b2)    # False
print(b2 < b1)     # True
```

Once `__lt__` is written, we can also sort a list of these objects.

```python
books = [b1, b2]
books.sort()
print(books[0].title)    # Java
```

Without `__eq__`, two different objects are never equal even if their data is the same, because Python compares their memory identity by default.

## __getitem__

Makes indexing like `obj[0]` work, and also lets us loop over the object.

```python
class Playlist:
    def __init__(self, songs):
        self.songs = songs

    def __getitem__(self, index):
        return self.songs[index]

    def __len__(self):
        return len(self.songs)

p = Playlist(["Song A", "Song B", "Song C"])
print(p[0])       # Song A
print(len(p))     # 3

for song in p:
    print(song)
```

## __call__

Makes an object behave like a function, so we can write `obj()`.

```python
class Greeter:
    def __init__(self, greeting):
        self.greeting = greeting

    def __call__(self, name):
        print(f"{self.greeting}, {name}")

hello = Greeter("Hello")
hello("Asha")    # Hello, Asha
```

## __del__ (destructor)

`__del__` runs when an object is about to be destroyed, for example after `del obj` or when the program ends. It is used for cleanup work like closing a file or a connection.

```python
class Demo:
    def __init__(self):
        print("Object created")

    def __del__(self):
        print("Object destroyed")

d = Demo()
del d
```

Output:

```
Object created
Object destroyed
```

We can't depend on exactly when it will run, because Python decides that by itself (garbage collection), so it is better not to put important code in it.

## Quick list of special methods

```
__init__      when the object is created
__str__       print(obj)
__repr__      repr(obj)
__len__       len(obj)
__add__       obj1 + obj2
__eq__        obj1 == obj2
__lt__        obj1 < obj2
__getitem__   obj[index]
__call__      obj()
__del__       when the object is destroyed
```

## Common mistakes

- Using `self` in a class method or `cls` in an instance method
- Forgetting the `@classmethod` or `@staticmethod` decorator, which causes a `TypeError` about arguments
- Using a static method when the method actually needs the object's data
- Using inheritance for a "has-a" relationship, like making `Car` inherit from `Engine`
- Returning a non-string from `__str__` or a non-integer from `__len__`, which gives a `TypeError`
- Writing `__eq__` with a wrong parameter list. It must take `self` and `other`
- Putting important logic in `__del__`

## Summary

- Instance methods use `self`, class methods use `cls` with `@classmethod`, and static methods use neither and have `@staticmethod`.
- Class methods are often used as alternative constructors, like `from_string()`.
- Composition and aggregation are "has-a" relationships, where one object holds another object. Inheritance is an "is-a" relationship.
- `__str__` is for users and `__repr__` is for developers.
- `__len__`, `__eq__`, `__lt__`, `__getitem__` and `__call__` let our objects work with built-in functions and operators.
- `__del__` runs when an object is destroyed, but the timing is not guaranteed.
- With this, the main OOP concepts are done.
