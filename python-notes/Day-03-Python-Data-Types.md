# Day 3 - Data Types in Python

## What is a data type?

A data type tells Python what kind of value a variable is holding, like a number, a text, or a list of items. It also decides what operations we can do on that value. For example, we can add two numbers, but we cannot divide a text by a number.

In Python we don't have to write the data type while creating a variable. Python finds it out by itself from the value. This is called dynamic typing.

```python
x = 10          # Python treats this as int
x = "hello"     # now the same variable is str
```

To check the data type of any value we use the `type()` function.

```python
print(type(10))         # <class 'int'>
print(type("hello"))    # <class 'str'>
```

## Types of data types

The built-in data types can be divided like this:

- Numeric: `int`, `float`, `complex`
- Text: `str`
- Boolean: `bool`
- Sequence: `list`, `tuple`
- Set: `set`
- Mapping: `dict`
- None: `NoneType`

## int

`int` is used for whole numbers, positive or negative, without a decimal point. In Python there is no limit on how big an int can be (only the computer memory limits it).

```python
a = 25
b = -7
c = 1000000
print(type(a))    # <class 'int'>
```

## float

`float` is used for numbers with a decimal point.

```python
price = 99.99
pi = 3.14
print(type(price))    # <class 'float'>
```

One thing I noticed is that floats are not always exact. This happens because of how computers store decimal numbers.

```python
print(0.1 + 0.2)    # 0.30000000000000004
```

## complex

`complex` is used for complex numbers which have a real part and an imaginary part. The imaginary part is written with `j`. It is not used much in basic programs.

```python
z = 3 + 4j
print(type(z))    # <class 'complex'>
print(z.real)     # 3.0
print(z.imag)     # 4.0
```

## str

`str` is a sequence of characters inside single, double or triple quotes. (Covered in detail in the strings notes.)

```python
name = "Asha"
print(type(name))    # <class 'str'>
```

## bool

`bool` has only two values, `True` and `False`. The first letter must be capital. It is mostly used in conditions.

```python
is_pass = True
is_raining = False
print(type(is_pass))    # <class 'bool'>
```

Internally `True` is treated as 1 and `False` as 0, so we can even do `True + True` and the answer is 2.

## list

A list is an ordered collection of items written inside square brackets. It can store different types of data together, and we can change it after creating it (add, remove, update items).

```python
fruits = ["apple", "banana", "mango"]
mixed = [1, "hello", 3.5, True]

print(fruits[0])        # apple
fruits.append("orange")
fruits[1] = "grapes"
print(fruits)           # ['apple', 'grapes', 'mango', 'orange']
```

## tuple

A tuple is also an ordered collection, but it is written inside round brackets and it cannot be changed after it is created.

```python
point = (10, 20)
print(point[0])    # 10
point[0] = 5       # TypeError
```

If a tuple has only one item, we must put a comma after it, otherwise Python will not treat it as a tuple.

```python
t = (5,)     # tuple
n = (5)      # just an int
```

## set

A set is an unordered collection of unique items, written inside curly brackets. Duplicates are removed automatically. Since it is unordered, we cannot use index numbers with a set.

```python
nums = {1, 2, 2, 3, 3, 3}
print(nums)    # {1, 2, 3}
```

Be careful while creating an empty set. `{}` makes an empty dictionary, not a set. For an empty set we use `set()`.

## dict

A dictionary stores data as key-value pairs inside curly brackets. We use the key to get the value. Keys must be unique.

```python
student = {
    "name": "Asha",
    "age": 21,
    "city": "Pune"
}

print(student["name"])     # Asha
student["age"] = 22        # update a value
student["marks"] = 88      # add a new key
```

## NoneType

`None` is a special value that means "nothing" or "no value". It is used when a variable exists but doesn't have any value yet.

```python
result = None
print(type(result))    # <class 'NoneType'>
```

## Mutable and immutable

This is an important point. A mutable data type can be changed after creation, and an immutable one cannot.

- Mutable: `list`, `set`, `dict`
- Immutable: `int`, `float`, `str`, `bool`, `tuple`

When we "change" an immutable value like a string or a number, Python actually creates a new value in memory instead of changing the old one.

## Type conversion

Changing a value from one data type to another is called type conversion (or type casting). We use the type name as a function.

```python
int("10")        # 10
int(3.9)         # 3  (decimal part is cut, not rounded)
float(5)         # 5.0
str(100)         # "100"
bool(0)          # False
bool("hi")       # True
list("abc")      # ['a', 'b', 'c']
tuple([1, 2])    # (1, 2)
set([1, 1, 2])   # {1, 2}
```

If the value cannot be converted, Python gives a `ValueError`.

```python
int("abc")    # ValueError
```

This is also why we write `int(input())` when we want a number from the user, because `input()` always returns a string.

## Quick comparison of collections

```
list    [1, 2, 3]            ordered, changeable, allows duplicates
tuple   (1, 2, 3)            ordered, not changeable, allows duplicates
set     {1, 2, 3}            unordered, changeable, no duplicates
dict    {"a": 1, "b": 2}     key-value pairs, changeable, keys are unique
```

## Summary

- A data type tells Python what kind of value is stored.
- Python is dynamically typed, so we don't declare the type.
- `type()` is used to check the type of a value.
- Basic types are `int`, `float`, `complex`, `str` and `bool`.
- Collection types are `list`, `tuple`, `set` and `dict`.
- `None` means no value.
- Lists, sets and dictionaries are mutable. Numbers, strings and tuples are immutable.
- Type conversion is done using functions like `int()`, `float()`, `str()`, `list()`.
