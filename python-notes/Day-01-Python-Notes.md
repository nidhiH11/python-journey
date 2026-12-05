# Day 1 - Python Basics

## What is Python?

Python is a high-level, interpreted programming language. It was created by Guido van Rossum and first released in 1991. The name comes from a comedy show called Monty Python's Flying Circus, not from the snake.

A few words that came up while reading:

- High-level means the code is close to normal English, so we don't have to deal with memory or hardware directly.
- Interpreted means Python runs the code line by line. There is no separate compiling step like in C or C++.
- General-purpose means it can be used for many kinds of work, not just one thing.
- Open source means it is free to download and use.

Python files are saved with the extension `.py`.

## Why learn Python?

- The syntax is simple and easy to read
- Programs are shorter compared to Java or C++
- It works on Windows, Mac and Linux
- It has a big standard library, so a lot of things are already built in
- The community is huge, so it is easy to find help

## Where is Python used?

- Web development (Django, Flask)
- Data analysis (Pandas, NumPy)
- Machine learning and AI
- Automation and small scripts
- Game development
- Cybersecurity

## Installing Python

1. Go to python.org and download the latest version.
2. On Windows, tick the box "Add Python to PATH" during installation.
3. Open the terminal and check the version:

```
python --version
```

For writing code I am using VS Code. IDLE also comes with Python and is fine for practice.

## Two ways to run Python

Interactive mode: type `python` in the terminal and write code one line at a time. The result shows immediately.

Script mode: write the code in a `.py` file and run it using `python filename.py`.

## First program

```python
print("Hello, World!")
```

Output:

```
Hello, World!
```

`print()` is a built-in function used to show output on the screen.

## Comments

Python ignores comments. They are only there to explain the code.

```python
# this is a single line comment

"""
this is a multi line comment
"""
```

## Variables

A variable is a name that stores a value. We don't need to write the data type, Python understands it by itself (this is called dynamic typing).

```python
name = "Asha"
age = 21
height = 5.6
is_student = True
```

Rules for naming variables:

- Must start with a letter or an underscore
- Cannot start with a number
- Only letters, numbers and underscore are allowed
- Case sensitive, so `age` and `Age` are different
- Cannot use keywords like `if`, `for`, `class`

```python
my_name = "Ravi"    # correct
_count = 10         # correct
2name = "Ravi"      # wrong, starts with a number
my-name = "Ravi"    # wrong, hyphen not allowed
```

The usual style in Python is snake_case, like `total_marks`.

## Data types

The basic ones:

- `int` - whole numbers, like 10 or -5
- `float` - decimal numbers, like 3.14
- `str` - text, like "Hello"
- `bool` - True or False

Collections (will study these in detail later):

- `list` - ordered and changeable, `[1, 2, 3]`
- `tuple` - ordered but cannot be changed, `(1, 2, 3)`
- `set` - unordered, no duplicates, `{1, 2, 3}`
- `dict` - key and value pairs, `{"name": "Asha"}`

To check the type of something we use `type()`:

```python
x = 10
print(type(x))    # <class 'int'>
```

## Input and output

```python
name = input("Enter your name: ")
print("Welcome", name)
```

`input()` always gives the value as a string. If we want a number, we have to convert it:

```python
age = int(input("Enter your age: "))
```

## Operators

Arithmetic operators:

```
+    addition          5 + 2  = 7
-    subtraction       5 - 2  = 3
*    multiplication    5 * 2  = 10
/    division          5 / 2  = 2.5
//   floor division    5 // 2 = 2
%    remainder         5 % 2  = 1
**   power             5 ** 2 = 25
```

Other operators:

- Comparison: `==`, `!=`, `>`, `<`, `>=`, `<=`
- Logical: `and`, `or`, `not`
- Assignment: `=`, `+=`, `-=`, `*=`, `/=`

## Indentation

Other languages use curly brackets for blocks, but Python uses indentation (spaces at the start of the line). Usually 4 spaces are used.

```python
if 5 > 2:
    print("Five is greater than two")
```

If the indentation is wrong, Python gives an `IndentationError`.

## Summary

- Python is a high-level, interpreted, general-purpose language made by Guido van Rossum in 1991.
- `print()` is for output and `input()` is for taking input.
- Variables store data and Python decides the type on its own.
- Basic types are int, float, str and bool.
- Python uses indentation instead of curly brackets.

## Practice

1. Print your name and city.
2. Take two numbers from the user and print their sum.
3. What is the difference between `/` and `//`?
4. Make one variable each of type int, float, str and bool and print their types.

Next: strings, type conversion and if-else.
