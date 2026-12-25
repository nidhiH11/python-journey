# Day 14 - Inheritance and Polymorphism in Python (OOP Part 2)

# Part 1 - Inheritance

## What is inheritance?

Inheritance is a feature of OOP where one class can take (inherit) the attributes and methods of another class. The class that gives is called the parent class (or base class or super class), and the class that receives is called the child class (or derived class or sub class).

In real life, a child gets some features from the parents. Similarly, a `Dog` is an `Animal`, so it can use everything an `Animal` has, and can also have extra things of its own.

Why we use it:

- Code reusability, we don't have to write the same code again
- Easy to maintain, a change in the parent reflects in all children
- It shows a natural "is-a" relationship (a Dog is an Animal)

## Syntax

The parent class name is written in brackets after the child class name.

```python
class Parent:
    # parent code

class Child(Parent):
    # child code
```

```python
class Animal:
    def __init__(self, name):
        self.name = name

    def eat(self):
        print(f"{self.name} is eating")

    def speak(self):
        print("Some sound")

class Dog(Animal):
    pass

d = Dog("Tommy")
d.eat()      # Tommy is eating
d.speak()    # Some sound
```

The `Dog` class is empty, but it can still use `__init__`, `eat()` and `speak()` from `Animal`.

## Adding new things in the child class

The child can have its own methods in addition to the inherited ones.

```python
class Dog(Animal):
    def fetch(self):
        print(f"{self.name} is fetching the ball")

d = Dog("Tommy")
d.eat()       # inherited
d.fetch()     # own method
```

## Method overriding

If the child class writes a method with the same name as in the parent, the child's version is used instead. This is called method overriding.

```python
class Dog(Animal):
    def speak(self):
        print("Woof")

class Cat(Animal):
    def speak(self):
        print("Meow")

Dog("Tommy").speak()    # Woof
Cat("Kitty").speak()    # Meow
```

## The super() function

`super()` is used to call the methods of the parent class from the child class. It is mostly used inside `__init__`, when the child has extra attributes but we still want the parent's setup to run.

```python
class Dog(Animal):
    def __init__(self, name, breed):
        super().__init__(name)       # parent sets the name
        self.breed = breed           # child's own attribute

    def speak(self):
        super().speak()              # calls parent's speak first
        print("Woof")

d = Dog("Tommy", "Labrador")
print(d.name, d.breed)    # Tommy Labrador
d.speak()
```

Output of `d.speak()`:

```
Some sound
Woof
```

If the child defines its own `__init__` and doesn't call `super().__init__()`, then the parent's `__init__` does not run, and the parent's attributes will not be created.

## Types of inheritance

### 1. Single inheritance

One child, one parent. This is what we did above.

```python
class A:
    pass

class B(A):
    pass
```

### 2. Multilevel inheritance

A chain of inheritance, where a child becomes a parent of another class.

```python
class Grandparent:
    def home(self):
        print("Big house")

class Parent(Grandparent):
    def car(self):
        print("Family car")

class Child(Parent):
    def bike(self):
        print("My bike")

c = Child()
c.home()    # from Grandparent
c.car()     # from Parent
c.bike()    # own
```

### 3. Multiple inheritance

One child with more than one parent. The parents are written separated by commas.

```python
class Father:
    def skills(self):
        print("Driving")

class Mother:
    def talent(self):
        print("Singing")

class Child(Father, Mother):
    pass

c = Child()
c.skills()    # Driving
c.talent()    # Singing
```

If both parents have a method with the same name, Python uses the one from the class written first. The order in which Python searches the classes is called MRO (Method Resolution Order), and we can see it with `Child.mro()`.

### 4. Hierarchical inheritance

Many children from one parent, like `Dog` and `Cat` both from `Animal`.

### 5. Hybrid inheritance

A mix of two or more of the above types.

## Checking relationships

```python
d = Dog("Tommy", "Labrador")

print(isinstance(d, Dog))        # True
print(isinstance(d, Animal))     # True  (a Dog is also an Animal)
print(issubclass(Dog, Animal))   # True
print(issubclass(Animal, Dog))   # False
```

---

# Part 2 - Polymorphism

## What is polymorphism?

The word means "many forms". In programming it means that the same method name or operator can behave differently depending on the object or data it is used with.

## Polymorphism with method overriding

This is the most common way. Different classes have the same method name, and each does its own thing. We can then call the method without caring about the exact class.

```python
class Dog:
    def speak(self):
        print("Woof")

class Cat:
    def speak(self):
        print("Meow")

class Cow:
    def speak(self):
        print("Moo")

animals = [Dog(), Cat(), Cow()]

for a in animals:
    a.speak()
```

Output:

```
Woof
Meow
Moo
```

The loop calls the same `speak()` every time, but the result is different for each object. These classes don't even need to be related by inheritance. Python only checks that the object has the method we are calling. This is known as duck typing ("if it walks like a duck and quacks like a duck, it is a duck").

## Polymorphism with inheritance

```python
class Shape:
    def area(self):
        return 0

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

shapes = [Rectangle(4, 5), Circle(3)]

for s in shapes:
    print(s.area())
```

Output:

```
20
28.26
```

## Built-in polymorphism

Python's own functions and operators already behave differently for different types.

```python
print(len("abc"))      # 3   (works on a string)
print(len([1, 2]))     # 2   (works on a list)

print(5 + 3)           # 8   (adds numbers)
print("a" + "b")       # ab  (joins strings)
print([1] + [2])       # [1, 2]  (joins lists)
```

## Operator overloading

We can make the operators work with our own objects by writing special methods. For `+` the method is `__add__`.

```python
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __add__(self, other):
        return Point(self.x + other.x, self.y + other.y)

    def __str__(self):
        return f"({self.x}, {self.y})"

p1 = Point(1, 2)
p2 = Point(3, 4)
print(p1 + p2)    # (4, 6)
```

Some other special methods:

```
__add__      +          __sub__     -
__mul__      *          __eq__      ==
__lt__       <          __gt__      >
__len__      len()      __str__     print()
```

## Method overloading

In languages like Java, we can write many methods with the same name but different parameters. Python doesn't support this. If we write two methods with the same name, the last one replaces the earlier one. The usual way in Python is to use default arguments.

```python
class Calc:
    def add(self, a, b, c=0):
        return a + b + c

c = Calc()
print(c.add(2, 3))       # 5
print(c.add(2, 3, 4))    # 9
```

## Common mistakes

- Writing `class Child(Parent)` but forgetting to call `super().__init__()`, so the parent's attributes are missing
- Forgetting the brackets and parent name in the child class definition
- Using inheritance when there is no "is-a" relationship (a `Car` is not a `Engine`, it has an engine, so use a normal attribute instead)
- Misspelling the method name while overriding, which creates a new method and the parent's one is used
- Expecting method overloading to work like in Java

## Summary

- Inheritance lets a child class reuse the attributes and methods of a parent class, written as `class Child(Parent)`.
- A child can add new methods or override the parent's methods.
- `super()` is used to call the parent's methods, especially `__init__`.
- Types of inheritance: single, multilevel, multiple, hierarchical and hybrid.
- `isinstance()` and `issubclass()` check relationships.
- Polymorphism means the same method name or operator works differently for different objects.
- Python supports polymorphism using method overriding, duck typing and operator overloading.
- Python does not support method overloading directly, so use default arguments.
- Encapsulation and abstraction will be in the next notes.
