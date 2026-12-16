# Day 6 - Lists and Tuples in Python

## Why do we need them?

Till now a variable stored only one value. But if we want to store marks of 50 students, making 50 variables is not practical. For this Python gives us collections, where many values are stored under one name. Two of the most used ones are lists and tuples.

---

# Part 1 - Lists

## What is a list?

A list is an ordered collection of items written inside square brackets `[]`, with items separated by commas. Lists are mutable, which means we can change them after creating (add, remove, update). They also allow duplicate values and can store different data types together.

```python
numbers = [10, 20, 30, 40]
fruits = ["apple", "banana", "mango"]
mixed = [1, "hello", 3.5, True]
empty = []
```

We can also make a list using the `list()` function.

```python
letters = list("abc")    # ['a', 'b', 'c']
```

## Indexing and slicing

Works the same as in strings. Index starts from 0 and negative index starts from the end.

```python
fruits = ["apple", "banana", "mango", "orange"]

print(fruits[0])      # apple
print(fruits[-1])     # orange
print(fruits[1:3])    # ['banana', 'mango']
print(fruits[::-1])   # ['orange', 'mango', 'banana', 'apple']
```

## Changing items

Since a list is mutable, we can directly replace an item or a range of items.

```python
fruits = ["apple", "banana", "mango"]
fruits[1] = "grapes"
print(fruits)    # ['apple', 'grapes', 'mango']
```

## Adding items

```python
fruits = ["apple", "banana"]

fruits.append("mango")           # adds at the end
fruits.insert(1, "kiwi")         # adds at a given index
fruits.extend(["pear", "plum"])  # adds many items at the end

print(fruits)
# ['apple', 'kiwi', 'banana', 'mango', 'pear', 'plum']
```

A small difference to remember: `append()` adds the whole thing as one item, while `extend()` adds each element separately.

```python
a = [1, 2]
a.append([3, 4])     # [1, 2, [3, 4]]

b = [1, 2]
b.extend([3, 4])     # [1, 2, 3, 4]
```

## Removing items

```python
fruits = ["apple", "banana", "mango", "orange"]

fruits.remove("banana")   # removes by value
fruits.pop()              # removes the last item and returns it
fruits.pop(0)             # removes the item at index 0
del fruits[0]             # removes by index
fruits.clear()            # empties the whole list
```

`remove()` gives a `ValueError` if the value is not present in the list.

## Other useful methods and functions

```python
nums = [5, 2, 8, 2, 1]

len(nums)        # 5
max(nums)        # 8
min(nums)        # 1
sum(nums)        # 18
nums.count(2)    # 2   (how many times 2 is present)
nums.index(8)    # 2   (position of the first 8)
```

Sorting and reversing:

```python
nums = [5, 2, 8, 1]

nums.sort()                 # [1, 2, 5, 8]   changes the original list
nums.sort(reverse=True)     # [8, 5, 2, 1]
nums.reverse()              # reverses the order in place

new_list = sorted(nums)     # returns a new sorted list, original not changed
```

## Joining, repeating and checking

```python
a = [1, 2]
b = [3, 4]

print(a + b)         # [1, 2, 3, 4]
print(a * 2)         # [1, 2, 1, 2]
print(3 in b)        # True
```

## Looping through a list

```python
fruits = ["apple", "banana", "mango"]

for fruit in fruits:
    print(fruit)

for i in range(len(fruits)):
    print(i, fruits[i])
```

## Nested lists

A list can have another list inside it. This is used to represent things like a table or a matrix.

```python
matrix = [[1, 2, 3],
          [4, 5, 6]]

print(matrix[1])       # [4, 5, 6]
print(matrix[1][2])    # 6
```

## Copying a list

This is a common mistake. If we write `b = a`, it does not make a new list. Both names point to the same list, so changing one changes the other.

```python
a = [1, 2, 3]
b = a
b.append(4)
print(a)    # [1, 2, 3, 4]   a also changed
```

To make a real copy we use `copy()` or slicing.

```python
a = [1, 2, 3]
b = a.copy()     # or b = a[:]
b.append(4)
print(a)    # [1, 2, 3]
print(b)    # [1, 2, 3, 4]
```

---

# Part 2 - Tuples

## What is a tuple?

A tuple is also an ordered collection of items, but it is written inside round brackets `()` and it is immutable, which means it cannot be changed after it is created. Like lists, it allows duplicates and different data types.

```python
point = (10, 20)
colors = ("red", "green", "blue")
mixed = (1, "hi", 2.5)
```

Brackets are actually optional, the commas are what make it a tuple.

```python
t = 1, 2, 3
print(type(t))    # <class 'tuple'>
```

For a tuple with only one item, the comma is necessary.

```python
a = (5,)    # tuple
b = (5)     # int
```

## Indexing, slicing and looping

All of these work exactly like lists.

```python
colors = ("red", "green", "blue", "yellow")

print(colors[0])       # red
print(colors[-1])      # yellow
print(colors[1:3])     # ('green', 'blue')

for c in colors:
    print(c)
```

## Tuples cannot be changed

```python
colors = ("red", "green")
colors[0] = "pink"       # TypeError
colors.append("blue")    # AttributeError
```

If we really need to change a tuple, one way is to convert it to a list, change it, and convert it back.

```python
t = (1, 2, 3)
temp = list(t)
temp.append(4)
t = tuple(temp)
print(t)    # (1, 2, 3, 4)
```

One catch: if a tuple contains a mutable item like a list, that inner list can still be changed.

```python
t = (1, [2, 3])
t[1].append(4)
print(t)    # (1, [2, 3, 4])
```

## Tuple methods

Since tuples can't be changed, they have only two methods.

```python
t = (1, 2, 2, 3, 2)

print(t.count(2))    # 3
print(t.index(3))    # 3
```

Functions like `len()`, `max()`, `min()`, `sum()` and operators like `+`, `*`, `in` also work on tuples.

## Packing and unpacking

Packing means putting values into a tuple. Unpacking means taking them out into separate variables.

```python
person = ("Asha", 21, "Pune")     # packing

name, age, city = person          # unpacking
print(name)    # Asha
print(age)     # 21
```

The number of variables must match the number of items, otherwise we get a `ValueError`. To handle extra items we can use `*`.

```python
first, *rest = (1, 2, 3, 4)
print(first)    # 1
print(rest)     # [2, 3, 4]
```

Swapping two variables in Python (`a, b = b, a`) actually uses tuple packing and unpacking behind the scenes.

## Why use a tuple when we have lists?

- Tuples are a bit faster and use less memory than lists
- The data is safe from accidental changes, good for fixed values like days of the week or coordinates
- Tuples can be used as keys in a dictionary, but lists cannot
- A function can return many values together as a tuple

---

# List vs Tuple

```
                List                  Tuple
Brackets        [ ]                   ( )
Mutable         Yes                   No
Methods         Many                  Only count() and index()
Speed           Slightly slower       Slightly faster
Use when        data will change      data should stay fixed
```

## Summary

- A list is an ordered, mutable collection written in `[]`. A tuple is an ordered, immutable collection written in `()`.
- Both support indexing, slicing, looping, `len()`, `in`, `+` and `*`.
- List methods to remember: `append()`, `insert()`, `extend()`, `remove()`, `pop()`, `sort()`, `reverse()`, `count()`, `index()`, `copy()`.
- `b = a` does not copy a list, use `a.copy()` instead.
- A tuple with one item needs a comma, like `(5,)`.
- Tuples support packing and unpacking.
- Use a list when the data changes and a tuple when it should stay fixed.
