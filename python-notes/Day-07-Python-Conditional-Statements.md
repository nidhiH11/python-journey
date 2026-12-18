# Day 7 - Conditional Statements (if, elif, else)

## What are conditional statements?

Till now our programs ran line by line from top to bottom. But in real programs we need to make decisions, like "if the user is above 18 then allow, otherwise don't allow". Conditional statements are used for this. They check a condition, and run a block of code only when that condition is True.

In Python we have three keywords for this: `if`, `elif` and `else`.

## The if statement

Syntax:

```python
if condition:
    # code runs only if condition is True
```

Example:

```python
age = 20

if age >= 18:
    print("You can vote")
```

Output:

```
You can vote
```

Two things to remember here. There must be a colon `:` at the end of the if line, and the code inside must be indented (4 spaces). If the condition is False, Python just skips the block and moves on.

## The if-else statement

`else` is used when we want to do something in the other case, that is when the condition is False.

```python
age = 15

if age >= 18:
    print("You can vote")
else:
    print("You cannot vote yet")
```

Output:

```
You cannot vote yet
```

`else` does not have any condition of its own, and it also needs a colon.

## The if-elif-else statement

When there are more than two possibilities, we use `elif` (short for else if). Python checks the conditions from top to bottom, and as soon as one of them is True, it runs that block and skips the rest.

```python
marks = 82

if marks >= 90:
    print("Grade A")
elif marks >= 75:
    print("Grade B")
elif marks >= 50:
    print("Grade C")
else:
    print("Fail")
```

Output:

```
Grade B
```

Here 82 is not >= 90, so the first block is skipped. Then 82 >= 75 is True, so it prints Grade B and the remaining elif and else are not checked at all.

We can use as many `elif` blocks as we want, but only one `if` and at most one `else`.

## Comparison operators

These are used to write conditions. They always give True or False.

```
==    equal to
!=    not equal to
>     greater than
<     less than
>=    greater than or equal to
<=    less than or equal to
```

A common mistake is using `=` instead of `==`. Single `=` is for assigning a value to a variable, and double `==` is for comparing.

```python
x = 5        # assigning
x == 5       # comparing, gives True
```

## Logical operators

When we want to check more than one condition together, we use `and`, `or` and `not`.

- `and` gives True only if both conditions are True
- `or` gives True if at least one condition is True
- `not` reverses the result

```python
age = 25
has_id = True

if age >= 18 and has_id:
    print("Entry allowed")

if age < 18 or not has_id:
    print("Entry denied")
```

Output:

```
Entry allowed
```

## Nested if

An if statement written inside another if statement is called a nested if. The inner one is checked only when the outer condition is True.

```python
age = 22
has_license = True

if age >= 18:
    if has_license:
        print("You can drive")
    else:
        print("Get a license first")
else:
    print("You are too young to drive")
```

Output:

```
You can drive
```

Nested if works fine, but too many levels make the code hard to read. Most of the time the same thing can be done with `and`.

## Checking with the in keyword

We can use `in` inside a condition to check if a value is present in a string or a list.

```python
vowels = "aeiou"
ch = "e"

if ch in vowels:
    print("It is a vowel")
else:
    print("It is not a vowel")
```

## Truthy and falsy values

Python can also use normal values as conditions, not only True and False. Some values are treated as False, and everything else is treated as True.

Values that are treated as False:

- `False`
- `0` and `0.0`
- `""` (empty string)
- `[]`, `()`, `{}` (empty list, tuple, dictionary)
- `None`

```python
name = ""

if name:
    print("Name is entered")
else:
    print("Name is empty")
```

Output:

```
Name is empty
```

## One line if-else

If the code is very small, we can write if-else in a single line. This is also called the ternary operator.

Syntax: `value_if_true if condition else value_if_false`

```python
num = 7
result = "Even" if num % 2 == 0 else "Odd"
print(result)    # Odd
```

## The pass statement

Python does not allow an empty block. If we want to leave the block empty for now (maybe to write the code later), we put `pass` there, otherwise we get an error.

```python
if age > 18:
    pass
```

## Taking input and using conditions

`input()` gives a string, so we must convert it to a number before comparing.

```python
num = int(input("Enter a number: "))

if num > 0:
    print("Positive")
elif num < 0:
    print("Negative")
else:
    print("Zero")
```

## Common mistakes

- Forgetting the colon `:` at the end of if, elif or else
- Wrong indentation, which gives an `IndentationError`
- Using `=` instead of `==` in the condition
- Comparing a string with a number without converting, for example `input()` value with an int
- Writing a condition after `else`, which is not allowed (use `elif` for that)

## Summary

- Conditional statements are used to make decisions in a program.
- `if` runs a block when the condition is True, `else` runs when it is False, and `elif` is for checking more conditions.
- Only the first True block runs in an if-elif-else chain.
- Conditions are written using comparison operators and combined using `and`, `or`, `not`.
- Python uses indentation to know which code belongs to which block.
- Empty values like `0`, `""`, `[]` and `None` are treated as False.
- A short if-else can be written in one line using the ternary form.
