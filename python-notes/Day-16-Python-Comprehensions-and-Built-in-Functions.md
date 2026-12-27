# Day 16 - Comprehensions and Useful Built-in Functions

# Part 1 - Comprehensions

## What is a comprehension?

A comprehension is a short way of creating a list, set or dictionary from an existing sequence, in a single line. It replaces a for loop that builds a collection step by step. The code becomes shorter and, once we get used to it, easier to read.

## List comprehension

First the normal way, using a loop:

```python
squares = []
for x in range(1, 6):
    squares.append(x ** 2)
print(squares)    # [1, 4, 9, 16, 25]
```

The same thing with a list comprehension:

```python
squares = [x ** 2 for x in range(1, 6)]
print(squares)    # [1, 4, 9, 16, 25]
```

Syntax:

```python
[expression for item in sequence]
```

Read it as: "give me the expression for every item in the sequence".

More examples:

```python
words = ["apple", "banana", "mango"]

print([w.upper() for w in words])    # ['APPLE', 'BANANA', 'MANGO']
print([len(w) for w in words])       # [5, 6, 5]
```

## With a condition (filter)

An `if` at the end keeps only the items that satisfy the condition.

```python
[expression for item in sequence if condition]
```

```python
evens = [x for x in range(10) if x % 2 == 0]
print(evens)    # [0, 2, 4, 6, 8]

long_words = [w for w in words if len(w) > 5]
print(long_words)    # ['banana']
```

## With if-else

When we want if-else, the condition comes before the `for`, not after.

```python
[value_if_true if condition else value_if_false for item in sequence]
```

```python
labels = ["even" if x % 2 == 0 else "odd" for x in range(5)]
print(labels)    # ['even', 'odd', 'even', 'odd', 'even']
```

An easy way to remember: `if` alone goes at the end, `if-else` goes in the front.

## Nested loops in a comprehension

```python
pairs = [(x, y) for x in [1, 2] for y in ["a", "b"]]
print(pairs)    # [(1, 'a'), (1, 'b'), (2, 'a'), (2, 'b')]
```

Flattening a nested list (a list of lists):

```python
matrix = [[1, 2], [3, 4], [5, 6]]
flat = [n for row in matrix for n in row]
print(flat)    # [1, 2, 3, 4, 5, 6]
```

## Set comprehension

Same as list comprehension but with curly brackets. Duplicates are removed automatically.

```python
remainders = {x % 3 for x in range(10)}
print(remainders)    # {0, 1, 2}
```

## Dictionary comprehension

We write the key and value separated by a colon.

```python
squares = {x: x ** 2 for x in range(1, 4)}
print(squares)    # {1: 1, 2: 4, 3: 9}

d = {"a": 1, "b": 2}
swapped = {v: k for k, v in d.items()}
print(swapped)    # {1: 'a', 2: 'b'}
```

## Generator expression

If we use round brackets instead of square ones, we get a generator expression. It doesn't make the whole list in memory, it gives one value at a time when needed, so it is good for big data.

```python
total = sum(x ** 2 for x in range(5))
print(total)    # 30
```

## When not to use comprehensions

If the logic is long or complicated, a normal loop is easier to read. A comprehension should stay short and simple. If it needs more than one line to understand, use a loop.

---

# Part 2 - Useful Built-in Functions

## map()

`map(function, sequence)` applies a function to every item and gives the results. It returns a map object, so we usually convert it to a list.

```python
nums = [1, 2, 3]

print(list(map(lambda x: x * 2, nums)))    # [2, 4, 6]
print(list(map(int, ["1", "2", "3"])))     # [1, 2, 3]
```

The second one is handy for converting input.

```python
a, b = map(int, input("Enter two numbers: ").split())
```

## filter()

`filter(function, sequence)` keeps only the items for which the function returns True.

```python
nums = [1, 2, 3, 4]
print(list(filter(lambda x: x > 2, nums)))    # [3, 4]
```

## reduce()

`reduce()` combines all the items into a single value by applying a function again and again. It is in the `functools` module, so it has to be imported.

```python
from functools import reduce

print(reduce(lambda a, b: a + b, [1, 2, 3, 4]))    # 10
```

It works like this: `((1 + 2) + 3) + 4`.

Most of the time a list comprehension is clearer than `map` and `filter`, but it is good to know them because we see them in other people's code.

## zip()

`zip()` joins two or more sequences together item by item, making pairs.

```python
names = ["Asha", "Ravi", "Meena"]
marks = [90, 80, 70]

print(list(zip(names, marks)))
# [('Asha', 90), ('Ravi', 80), ('Meena', 70)]

for name, mark in zip(names, marks):
    print(name, mark)

print(dict(zip(names, marks)))
# {'Asha': 90, 'Ravi': 80, 'Meena': 70}
```

If the sequences have different lengths, `zip()` stops at the shortest one.

## enumerate()

Gives the index and the item together while looping. We can also choose the starting number.

```python
fruits = ["apple", "banana"]

for i, fruit in enumerate(fruits, start=1):
    print(i, fruit)
```

Output:

```
1 apple
2 banana
```

## any() and all()

- `any()` gives True if at least one item is True
- `all()` gives True only if every item is True

```python
print(any([0, 0, 1]))    # True
print(any([0, 0, 0]))    # False
print(all([1, 1, 1]))    # True
print(all([1, 1, 0]))    # False
```

Using them with conditions:

```python
marks = [45, 67, 80]
print(all(m >= 40 for m in marks))    # True  (everyone passed)
print(any(m > 75 for m in marks))     # True  (someone scored above 75)
```

For an empty sequence, `all([])` is True and `any([])` is False.

## sorted(), min() and max() with key

The `key` parameter lets us decide on what basis to sort or compare.

```python
words = ["pear", "fig", "banana"]

print(sorted(words))                         # ['banana', 'fig', 'pear']
print(sorted(words, key=len))                # ['fig', 'pear', 'banana']
print(sorted(words, key=len, reverse=True))  # ['banana', 'pear', 'fig']
print(max(words, key=len))                   # banana
print(min(words, key=len))                   # fig
```

## reversed()

```python
print(list(reversed([1, 2, 3])))    # [3, 2, 1]
```

`reversed()` doesn't change the original and returns an iterator, so we wrap it in `list()`.

## Quick list of other handy functions

```
sum(list)        total of the numbers
abs(-5)          5, the absolute value
round(3.567, 2)  3.57, rounds to given digits
pow(2, 3)        8, same as 2 ** 3
divmod(7, 2)     (3, 1), quotient and remainder together
isinstance(x, int)   checks the type
```

## Common mistakes

- Using a comprehension for very complex logic, which makes it unreadable
- Putting a lone `if` in the front or an `if-else` at the end, which gives a `SyntaxError`
- Forgetting `list()` around `map()`, `filter()`, `zip()` or `reversed()`, and then printing a strange object like `<map object at 0x...>`
- Using `zip()` on lists of different lengths and losing the extra items without noticing
- Using `reduce()` without importing it from `functools`

## Summary

- A comprehension builds a list, set or dictionary in one line: `[expr for item in seq if cond]`.
- `if` alone goes at the end, `if-else` goes before the `for`.
- Set comprehension uses `{}` and dictionary comprehension uses `{key: value ...}`.
- Round brackets make a generator expression, which saves memory.
- `map()` applies a function to every item and `filter()` keeps the items that pass a test.
- `reduce()` (from `functools`) reduces a sequence to a single value.
- `zip()` pairs up items from many sequences and `enumerate()` gives index and item.
- `any()` and `all()` check conditions over a whole sequence.
- `key=` in `sorted()`, `min()` and `max()` decides the basis of comparison.
