# Day 2 - Strings in Python

## What is a string?

A string is a sequence of characters written inside quotes. It is used to store text like a name, a sentence, an address, etc. The data type of a string in Python is `str`.

```python
name = "Asha"
city = 'Pune'
print(type(name))    # <class 'str'>
```

We can use single quotes or double quotes, both work the same. The only rule is that the starting and ending quote should be of the same type.

If we want to write a string in more than one line, we use triple quotes:

```python
address = """Flat 101,
MG Road,
Pune"""
print(address)
```

## Indexing

Every character in a string has a position number called an index. Indexing starts from 0, not 1.

```python
s = "Python"
```

```
character   P   y   t   h   o   n
index       0   1   2   3   4   5
negative   -6  -5  -4  -3  -2  -1
```

```python
print(s[0])     # P
print(s[3])     # h
print(s[-1])    # n  (negative index counts from the end)
```

If we try to use an index that does not exist, Python gives an `IndexError`.

## Slicing

Slicing is used to take a part of the string. The format is `string[start:stop:step]`. The start index is included but the stop index is not included.

```python
s = "Python"

print(s[0:3])     # Pyt
print(s[2:])      # thon
print(s[:4])      # Pyth
print(s[::2])     # Pto  (every second character)
print(s[::-1])    # nohtyP  (reverses the string)
```

If start is not given, it begins from the first character. If stop is not given, it goes till the end.

## Strings are immutable

Immutable means we cannot change a string after it is created. If we try to change a single character, we get an error.

```python
s = "Python"
s[0] = "J"      # TypeError
```

To change it, we have to make a new string:

```python
s = "J" + s[1:]
print(s)        # Jython
```

## Length of a string

The `len()` function gives the number of characters in a string. Spaces are also counted.

```python
print(len("Hello World"))    # 11
```

## Joining and repeating strings

Joining two strings is called concatenation and uses `+`. Repeating a string uses `*`.

```python
first = "Hello"
second = "World"
print(first + " " + second)    # Hello World
print("Hi" * 3)                # HiHiHi
```

We cannot add a string and a number directly. `"Age: " + 21` gives a `TypeError`. We have to convert the number first using `str(21)`.

## Escape characters

Some characters have a special meaning, so we use a backslash `\` to write them.

```
\n    new line
\t    tab space
\\    a backslash
\'    single quote
\"    double quote
```

```python
print("Hello\nWorld")
print("She said \"Hi\"")
```

## Common string methods

A method is a function that belongs to an object. For strings we write it after a dot, like `s.upper()`. These methods do not change the original string, they return a new one.

```python
s = "  hello world  "

s.upper()          # "  HELLO WORLD  "
s.lower()          # "  hello world  "
s.strip()          # "hello world"  (removes spaces from both sides)
s.title()          # "  Hello World  "
s.replace("l", "L")    # "  heLLo worLd  "
```

More useful ones:

```python
text = "python is easy"

text.capitalize()          # "Python is easy"
text.split()               # ["python", "is", "easy"]
"-".join(["a", "b", "c"])  # "a-b-c"
text.find("is")            # 7  (index where it is found, -1 if not found)
text.count("y")            # 2
text.startswith("py")      # True
text.endswith("sy")        # True
```

Checking methods, these return True or False:

```python
"abc".isalpha()     # True, only letters
"123".isdigit()     # True, only digits
"abc123".isalnum()  # True, letters and digits
"hello".islower()   # True
```

## Checking if something is in a string

The `in` keyword checks if a smaller string is present inside a bigger one.

```python
print("Py" in "Python")      # True
print("Java" in "Python")    # False
print("x" not in "Python")   # True
```

## Looping through a string

A string can be used directly in a `for` loop, it gives one character at a time.

```python
for ch in "Hi!":
    print(ch)
```

Output:

```
H
i
!
```

## String formatting

The easiest way to put variables inside a string is the f-string. We write `f` before the quotes and put the variable inside curly brackets.

```python
name = "Asha"
age = 21
print(f"My name is {name} and I am {age} years old.")
```

Older ways also exist, like `.format()` and `%`, but f-strings are shorter and easier to read, so I will mostly use them.

```python
print("My name is {} and I am {}".format(name, age))
```

## Comparing strings

Strings can be compared using `==`, `!=`, `<`, `>` and so on. The comparison is case sensitive, so "a" and "A" are not equal. Python compares them using the character codes, so uppercase letters come before lowercase ones.

```python
print("apple" == "apple")    # True
print("apple" == "Apple")    # False
print("a" < "b")             # True
```

## Summary

- A string is a sequence of characters inside quotes, type is `str`.
- Indexing starts from 0, negative indexing starts from -1 at the end.
- Slicing uses `[start:stop:step]` and the stop index is not included.
- Strings are immutable, so any change creates a new string.
- `len()`, `+`, `*` and `in` work with strings.
- Methods like `upper()`, `lower()`, `strip()`, `replace()`, `split()` and `join()` are used a lot.
- f-strings are the easiest way to format strings.
