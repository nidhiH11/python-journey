# Day 6 - Sets and Dictionaries in Python

# Part 1 - Sets

## What is a set?

A set is a collection of items written inside curly brackets `{}`. It has three main properties:

- It is unordered, so items don't have a fixed position and we cannot use indexes
- It does not allow duplicates, repeated values are removed automatically
- It is mutable, we can add and remove items (but the items themselves must be immutable, like numbers, strings or tuples)

```python
nums = {1, 2, 3, 3, 2}
print(nums)    # {1, 2, 3}

fruits = {"apple", "banana", "mango"}
```

We can also create a set from a list or a string using `set()`.

```python
s = set([1, 2, 2, 3])
print(s)    # {1, 2, 3}
```

Be careful with an empty set. `{}` creates an empty dictionary, not a set. For an empty set we have to write `set()`.

```python
a = {}
b = set()
print(type(a))    # <class 'dict'>
print(type(b))    # <class 'set'>
```

Since sets have no order, `nums[0]` gives a `TypeError`.

## Adding items

```python
s = {1, 2, 3}

s.add(4)              # adds one item
s.update([5, 6, 7])   # adds many items
print(s)              # {1, 2, 3, 4, 5, 6, 7}
```

## Removing items

```python
s = {1, 2, 3, 4}

s.remove(2)     # removes 2, gives KeyError if not present
s.discard(10)   # removes if present, no error if not present
s.pop()         # removes a random item
s.clear()       # empties the set
```

The difference between `remove()` and `discard()` is only that `remove()` gives an error when the item is missing and `discard()` does not.

## Set operations

Sets are mostly used for mathematical operations like union and intersection.

```python
a = {1, 2, 3, 4}
b = {3, 4, 5, 6}

print(a | b)    # {1, 2, 3, 4, 5, 6}   union, all items from both
print(a & b)    # {3, 4}               intersection, common items
print(a - b)    # {1, 2}               difference, in a but not in b
print(a ^ b)    # {1, 2, 5, 6}         symmetric difference, not common
```

The same can be done with methods: `a.union(b)`, `a.intersection(b)`, `a.difference(b)` and `a.symmetric_difference(b)`.

Checking relations between sets:

```python
x = {1, 2}
y = {1, 2, 3, 4}

print(x.issubset(y))      # True
print(y.issuperset(x))    # True
print(x.isdisjoint({7}))  # True  (nothing in common)
```

## Other things to know

```python
s = {10, 20, 30}

print(len(s))       # 3
print(20 in s)      # True

for item in s:
    print(item)
```

A very common use of sets is removing duplicates from a list.

```python
data = [1, 2, 2, 3, 3, 3]
unique = list(set(data))
print(unique)    # [1, 2, 3]
```

Searching with `in` is also faster in a set than in a list when there is a lot of data.

There is also a `frozenset`, which is the same as a set but cannot be changed after creating. It is rarely used in basic programs.

---

# Part 2 - Dictionaries

## What is a dictionary?

A dictionary stores data as key-value pairs inside curly brackets. Each key is linked to a value, and we use the key to get the value, just like we use a word to find its meaning in a real dictionary.

```python
student = {
    "name": "Asha",
    "age": 21,
    "city": "Pune"
}
```

Points to remember:

- Keys must be unique. If the same key is repeated, the last value overwrites the earlier one
- Keys must be immutable (string, number or tuple). A list cannot be a key
- Values can be of any type and can repeat
- From Python 3.7 onwards a dictionary remembers the order in which items were added
- It is mutable

```python
d = {"a": 1, "a": 2}
print(d)    # {'a': 2}
```

An empty dictionary can be made with `{}` or `dict()`.

## Accessing values

```python
student = {"name": "Asha", "age": 21, "city": "Pune"}

print(student["name"])           # Asha
print(student.get("age"))        # 21
print(student.get("marks"))      # None
print(student.get("marks", 0))   # 0  (default value)
```

If we use square brackets with a key that doesn't exist, we get a `KeyError`. With `get()` there is no error, it returns `None` or the default value we give. So `get()` is safer.

## Adding and updating items

```python
student = {"name": "Asha", "age": 21}

student["city"] = "Pune"       # new key, so it is added
student["age"] = 22            # existing key, so it is updated
student.update({"marks": 88, "grade": "A"})   # add or update many

print(student)
# {'name': 'Asha', 'age': 22, 'city': 'Pune', 'marks': 88, 'grade': 'A'}
```

## Removing items

```python
student = {"name": "Asha", "age": 21, "city": "Pune"}

student.pop("city")     # removes the key and returns its value
student.popitem()       # removes the last added item
del student["age"]      # removes by key
student.clear()         # empties the dictionary
```

## keys(), values() and items()

```python
student = {"name": "Asha", "age": 21, "city": "Pune"}

print(student.keys())     # dict_keys(['name', 'age', 'city'])
print(student.values())   # dict_values(['Asha', 21, 'Pune'])
print(student.items())    # dict_items([('name', 'Asha'), ('age', 21), ('city', 'Pune')])
```

## Looping through a dictionary

```python
student = {"name": "Asha", "age": 21, "city": "Pune"}

for key in student:                  # loops through keys
    print(key)

for value in student.values():       # loops through values
    print(value)

for key, value in student.items():   # both together
    print(key, ":", value)
```

## Checking if a key exists

The `in` keyword checks keys, not values.

```python
print("name" in student)     # True
print("Asha" in student)     # False
print("Asha" in student.values())   # True
```

## Nested dictionaries

A dictionary can contain another dictionary as a value.

```python
students = {
    "s1": {"name": "Asha", "age": 21},
    "s2": {"name": "Ravi", "age": 22}
}

print(students["s1"]["name"])    # Asha
```

## Copying

Same problem as lists, `b = a` does not create a new dictionary. Use `copy()`.

```python
a = {"x": 1}
b = a.copy()
b["x"] = 100
print(a)    # {'x': 1}
```

---

# Set vs Dictionary

```
                Set                  Dictionary
Brackets        { }                  { }
Stores          single values        key-value pairs
Ordered         No                   Yes (insertion order)
Duplicates      Not allowed          Keys not allowed to repeat
Access          by looping           by key
Empty           set()                {}
```

## Summary

- A set is an unordered collection of unique items. No indexing, no duplicates.
- Set methods to remember: `add()`, `update()`, `remove()`, `discard()`, `pop()`, `clear()`.
- Set operations: union `|`, intersection `&`, difference `-`, symmetric difference `^`.
- Sets are handy for removing duplicates from a list.
- A dictionary stores key-value pairs. Keys are unique and immutable.
- Use `get()` instead of `[]` to avoid a `KeyError`.
- Dictionary methods to remember: `get()`, `update()`, `pop()`, `popitem()`, `keys()`, `values()`, `items()`, `copy()`.
- Use `for key, value in d.items()` to loop through both.
- `{}` makes an empty dictionary, `set()` makes an empty set.
