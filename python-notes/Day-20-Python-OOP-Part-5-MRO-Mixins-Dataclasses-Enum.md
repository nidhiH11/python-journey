# Day 20 - OOP Part 5: MRO, Mixins, Dataclasses, Enum and Copying Objects

In the previous notes we covered the main parts of OOP. These notes cover the remaining useful topics that are often used in real projects and asked in interviews.

# Part 1 - Multiple inheritance and MRO

## The diamond problem

In multiple inheritance, a class can have more than one parent. A confusing situation comes when two parents inherit from the same grandparent, and the shape of the classes looks like a diamond.

```
        A
       / \
      B   C
       \ /
        D
```

If `B` and `C` both have a method with the same name, which one will `D` use? And will `A` run twice? Python solves this with a fixed order called MRO.

## What is MRO?

MRO means Method Resolution Order. It is the order in which Python searches the classes for a method or an attribute. Python uses an algorithm called C3 linearization, and the basic rules are:

- A child class is always checked before its parents
- The parents are checked in the same order in which they are written in the brackets
- Every class appears only once

```python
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

D().show()    # B
print([c.__name__ for c in D.mro()])
# ['D', 'B', 'C', 'A', 'object']
```

`D` has no `show()` of its own, so Python goes along the MRO and finds it in `B` first. We can always check the order using `ClassName.mro()` or `ClassName.__mro__`. Every class in Python finally inherits from `object`, so it is always the last one.

## super() and MRO

`super()` doesn't just mean "my parent". It means "the next class in the MRO". That is why, when every class calls `super()`, each class runs exactly once.

```python
class A:
    def show(self):
        print("A")

class B(A):
    def show(self):
        print("B")
        super().show()

class C(A):
    def show(self):
        print("C")
        super().show()

class D(B, C):
    def show(self):
        print("D")
        super().show()

D().show()
```

Output:

```
D
B
C
A
```

Notice that after `B`, it goes to `C` and not to `A`, because `C` is the next one in the MRO of `D`. And `A` runs only once.

---

# Part 2 - Mixins

A mixin is a small class that provides one extra feature, and it is meant to be mixed into other classes using multiple inheritance. A mixin is not used alone, and usually has no `__init__` of its own. It is a neat way to reuse the same feature in many unrelated classes.

```python
import json

class JsonMixin:
    def to_json(self):
        return json.dumps(self.__dict__)

class LogMixin:
    def log(self, message):
        print(f"[{self.__class__.__name__}] {message}")

class Student(LogMixin, JsonMixin):
    def __init__(self, name, age):
        self.name = name
        self.age = age

s = Student("Asha", 21)
s.log("created")        # [Student] created
print(s.to_json())      # {"name": "Asha", "age": 21}
```

By convention, mixin class names end with `Mixin`.

---

# Part 3 - Dataclasses

Many classes just store data, and we end up writing the same `__init__`, `__repr__` and `__eq__` again and again. The `@dataclass` decorator (from the `dataclasses` module) writes these for us automatically.

Normal way:

```python
class Student:
    def __init__(self, name, age, marks=0):
        self.name = name
        self.age = age
        self.marks = marks
```

With a dataclass:

```python
from dataclasses import dataclass

@dataclass
class Student:
    name: str
    age: int
    marks: int = 0

s = Student("Asha", 21)
print(s)                                # Student(name='Asha', age=21, marks=0)
print(s == Student("Asha", 21, 0))      # True
```

We write the fields as variables with type hints, and the class gets an `__init__`, a readable `__repr__` and an `__eq__` for free. Type hints are only for readability here, Python doesn't check the types.

### Mutable defaults

For a list or dictionary as a default value, we must use `field(default_factory=...)`, so that every object gets its own list.

```python
from dataclasses import dataclass, field

@dataclass
class Student:
    name: str
    subjects: list = field(default_factory=list)
```

### Useful options

```python
@dataclass(frozen=True)       # object cannot be changed after creation
class Point:
    x: int
    y: int

p = Point(1, 2)
p.x = 5          # FrozenInstanceError

@dataclass(order=True)        # adds <, >, <=, >= comparison
class Item:
    price: int
```

If we need some extra work after the automatic `__init__`, we can write a method named `__post_init__`.

---

# Part 4 - Enum

An Enum (enumeration) is a set of fixed named constants. It is used when a value can be only one of a few choices, like days of the week, order status or colors. It is safer than using plain numbers or strings, because it avoids typing mistakes.

```python
from enum import Enum

class Color(Enum):
    RED = 1
    GREEN = 2
    BLUE = 3

print(Color.RED)           # Color.RED
print(Color.RED.name)      # RED
print(Color.RED.value)     # 1
print(Color(2))            # Color.GREEN   (get by value)
print(Color["BLUE"])       # Color.BLUE    (get by name)
```

We can loop through all the members and compare them.

```python
for c in Color:
    print(c.name, c.value)

if Color.RED == Color.RED:
    print("Same color")
```

The members of an enum can't be changed after creation, and two members can't have the same name.

---

# Part 5 - Looking inside objects (introspection)

Python lets us inspect an object while the program is running.

```python
class Student:
    def __init__(self, name, age):
        self.name = name
        self.age = age

s = Student("Asha", 21)

print(s.__dict__)              # {'name': 'Asha', 'age': 21}
print(vars(s))                 # same as above
print(s.__class__.__name__)    # Student
print(type(s) is Student)      # True
print(dir(s))                  # list of all attributes and methods
```

- `__dict__` and `vars()` show all the attributes of an object as a dictionary
- `dir()` lists every attribute and method, including the inherited ones
- `__class__` tells which class the object belongs to

---

# Part 6 - Copying objects

Just like lists, writing `b = a` for objects doesn't make a copy. Both names point to the same object. For real copies we use the `copy` module.

- `copy.copy()` makes a shallow copy. The new object is separate, but the inner objects (like a list inside it) are still shared
- `copy.deepcopy()` makes a deep copy. Everything inside is copied too, so nothing is shared

```python
import copy

class Team:
    def __init__(self, members):
        self.members = members

t1 = Team(["A", "B"])

t2 = copy.copy(t1)
t2.members.append("C")
print(t1.members)     # ['A', 'B', 'C']   shared list, so t1 also changed

t3 = copy.deepcopy(t1)
t3.members.append("D")
print(t1.members)     # ['A', 'B', 'C']   t1 is not affected
print(t3.members)     # ['A', 'B', 'C', 'D']
```

If an object has no inner mutable objects, then shallow copy is enough. If it has lists, dictionaries or other objects inside, use `deepcopy()`.

## Common mistakes

- Thinking `super()` always means the direct parent, when it actually means the next class in the MRO
- Forgetting that the order of parents in `class D(B, C)` matters
- Using a mutable default like `subjects: list = []` in a dataclass, which gives an error. Use `field(default_factory=list)`
- Forgetting that dataclass type hints are not enforced
- Comparing enum members with plain values, like `Color.RED == 1`, which is `False`
- Using `copy.copy()` on an object that contains lists and expecting a fully separate copy

## Summary

- MRO is the order in which Python searches classes for a method. It can be seen with `ClassName.mro()`.
- `super()` follows the MRO and moves to the next class, so every class runs once in a diamond structure.
- A mixin is a small helper class that adds one feature to other classes.
- `@dataclass` automatically creates `__init__`, `__repr__` and `__eq__` for classes that mainly store data. `frozen=True` makes them unchangeable.
- `Enum` creates a fixed set of named constants.
- `__dict__`, `vars()`, `dir()` and `__class__` are used to inspect objects.
- `copy.copy()` is a shallow copy and `copy.deepcopy()` copies everything inside too.
- With this, OOP is complete. The next topics will move to other areas of Python.
