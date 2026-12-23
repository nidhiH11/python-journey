# Day 12 - Exception Handling in Python

## What is an error?

While writing programs, things can go wrong. We can make a mistake in the code, or the user can enter wrong input, or a file we want to open may not be there. When this happens, Python stops the program and shows an error message.

There are mainly three kinds of errors:

- Syntax errors, which come from breaking the rules of the language, like a missing colon or bracket. The program doesn't even start.
- Runtime errors (exceptions), which happen while the program is running, like dividing by zero.
- Logical errors, where the program runs without any error but gives a wrong answer because our logic is wrong. Python can't detect these.

```python
print("Hello"          # SyntaxError, bracket not closed

print(10 / 0)          # ZeroDivisionError, happens while running
```

## What is an exception?

An exception is an error that happens during the execution of a program. If we don't handle it, the program crashes immediately and the remaining code doesn't run. Exception handling means writing code to deal with these errors, so that the program doesn't crash and can continue or end properly.

## Common built-in exceptions

```
ZeroDivisionError      dividing by zero, like 10 / 0
ValueError             right type but wrong value, like int("abc")
TypeError              wrong type used, like "5" + 2
NameError              using a variable that is not defined
IndexError             index is out of range, like [1, 2, 3][5]
KeyError               key not found in a dictionary
FileNotFoundError      file does not exist
ModuleNotFoundError    module cannot be found while importing
AttributeError         object doesn't have that attribute or method
IndentationError       wrong indentation
```

## try and except

The code that might cause an error is written inside the `try` block. If an error comes, Python jumps to the `except` block instead of crashing.

```python
try:
    num = int(input("Enter a number: "))
    print(10 / num)
except:
    print("Something went wrong")
```

This works, but writing a plain `except` is not a good practice because it catches every kind of error, and we don't know what exactly went wrong. It is better to mention the error type.

## Handling specific exceptions

```python
try:
    num = int(input("Enter a number: "))
    print(10 / num)
except ZeroDivisionError:
    print("Cannot divide by zero")
except ValueError:
    print("Please enter a valid number")
```

If the user enters `0`, the output is `Cannot divide by zero`. If the user enters `abc`, the output is `Please enter a valid number`. Python runs only the first matching `except` block.

We can also handle many exceptions in a single block using a tuple.

```python
try:
    # some code
    pass
except (ValueError, TypeError):
    print("Wrong value or type")
```

## Getting the error message

Using `as`, we can store the exception object in a variable and print the actual error message.

```python
try:
    print(10 / 0)
except ZeroDivisionError as e:
    print("Error:", e)
```

Output:

```
Error: division by zero
```

## Catching any exception

`Exception` is the parent class of almost all the common exceptions, so `except Exception` catches them all, and we still get the message.

```python
try:
    x = [1, 2, 3]
    print(x[10])
except Exception as e:
    print("Error:", e)    # Error: list index out of range
```

If we write both a specific and a general `except`, the specific one must come first. Python checks them from top to bottom.

## The else block

The `else` block runs only if no exception occurred in the `try` block.

```python
try:
    num = int(input("Enter a number: "))
except ValueError:
    print("Invalid number")
else:
    print("You entered", num)
```

## The finally block

The `finally` block runs always, whether an exception occurred or not. It is mostly used for cleanup work like closing a file or a connection.

```python
try:
    f = open("data.txt", "r")
    print(f.read())
except FileNotFoundError:
    print("File not found")
finally:
    print("This always runs")
```

Even if there is a `return` or `break` in the try block, the `finally` block still runs before leaving.

## Full structure

```python
try:
    # code that may cause an error
except SomeError:
    # runs if that error occurs
else:
    # runs if no error occurred
finally:
    # runs always
```

The order must be `try`, `except`, `else`, `finally`. Out of these, `try` needs at least one `except` or a `finally`. The `else` and `finally` are optional.

## Raising an exception

We can also raise an exception ourselves using the `raise` keyword, when we find that something is wrong according to our own rules.

```python
age = -5

if age < 0:
    raise ValueError("Age cannot be negative")
```

Output:

```
ValueError: Age cannot be negative
```

This is useful in functions, to stop wrong values from being used.

```python
def set_age(age):
    if age < 0:
        raise ValueError("Age cannot be negative")
    return age

try:
    set_age(-1)
except ValueError as e:
    print(e)    # Age cannot be negative
```

## The assert statement

`assert` is used to check if a condition is True while testing the program. If it is False, it raises an `AssertionError` with the message we give.

```python
x = 5
assert x > 10, "x should be greater than 10"
```

Output:

```
AssertionError: x should be greater than 10
```

## Custom exceptions

We can make our own exception type by creating a class that inherits from `Exception`. (Classes will be covered later, so for now just note the format.)

```python
class NegativeNumberError(Exception):
    pass

def check(n):
    if n < 0:
        raise NegativeNumberError("Negative numbers are not allowed")

try:
    check(-3)
except NegativeNumberError as e:
    print(e)
```

## A practical example

Asking the user for a number again and again until a valid one is entered.

```python
while True:
    try:
        age = int(input("Enter your age: "))
        break
    except ValueError:
        print("That was not a number, try again")

print("Your age is", age)
```

## Good practices

- Catch specific exceptions instead of a plain `except`
- Keep the `try` block small, only the lines that can actually fail
- Don't use `except: pass`, because it hides the errors and makes debugging hard
- Use `finally` or the `with` statement for cleanup
- Give clear messages in `raise`

## Common mistakes

- Putting a general `except Exception` before the specific ones, so the specific ones never run
- Forgetting that `input()` gives a string, which leads to a `TypeError` or `ValueError` later
- Writing too much code inside the `try` block
- Using exception handling to hide a bug instead of fixing it

## Summary

- An exception is an error that occurs while the program is running, and it crashes the program if not handled.
- `try` holds the risky code and `except` handles the error.
- We can handle specific exceptions, many exceptions together, or get the message using `as e`.
- `else` runs when there is no error, and `finally` runs always.
- `raise` is used to throw our own exception and `assert` is used for checking conditions.
- Custom exceptions are made by inheriting from `Exception`.
- Always prefer catching specific exceptions.
