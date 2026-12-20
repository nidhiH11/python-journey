# Day 9 - Functions in Python

## What is a function?

A function is a block of code with a name, which runs only when we call it. We write the code once and then use it as many times as we want, instead of writing the same code again and again.

We have already used some functions like `print()`, `len()`, `input()` and `type()`. These are built-in functions, which are already available in Python. Functions that we write ourselves are called user-defined functions.

Why do we use functions:

- To avoid repeating the same code
- To break a big program into small parts, so it is easier to read and fix
- To reuse code anywhere in the program

## Defining and calling a function

A function is created using the `def` keyword. Then comes the function name, round brackets and a colon. The body of the function is indented.

```python
def greet():
    print("Hello, welcome to Python")

greet()      # calling the function
greet()      # can be called again
```

Output:

```
Hello, welcome to Python
Hello, welcome to Python
```

Defining a function does not run it. It runs only when we call it by writing its name with brackets.

Function names follow the same rules as variable names, and the style is snake_case, like `calculate_total`.

## Parameters and arguments

We can send values into a function. The names written inside the brackets while defining the function are called parameters. The actual values we send while calling it are called arguments.

```python
def greet(name):          # name is the parameter
    print("Hello", name)

greet("Asha")             # "Asha" is the argument
greet("Ravi")
```

Output:

```
Hello Asha
Hello Ravi
```

A function can take more than one parameter. The number of arguments must match the number of parameters, otherwise we get a `TypeError`.

```python
def add(a, b):
    print(a + b)

add(5, 3)    # 8
```

## The return statement

`return` sends a value back from the function to the place where it was called. After `return` runs, the function ends immediately.

```python
def add(a, b):
    return a + b

result = add(5, 3)
print(result)    # 8
print(add(10, 20) * 2)    # 60
```

The difference between `print` and `return` is important. `print()` only shows the value on the screen. `return` gives the value back so we can store it in a variable or use it in further calculation.

If a function has no `return` statement, it automatically returns `None`.

```python
def say_hi():
    print("Hi")

x = say_hi()
print(x)    # None
```

A function can return more than one value. They come back together as a tuple, and we can unpack them.

```python
def min_max(numbers):
    return min(numbers), max(numbers)

low, high = min_max([4, 1, 9, 6])
print(low, high)    # 1 9
```

## Types of arguments

### Positional arguments

The values are matched to the parameters in the same order.

```python
def info(name, age):
    print(name, age)

info("Asha", 21)    # name = "Asha", age = 21
```

### Keyword arguments

We write the parameter name along with the value, so the order does not matter.

```python
info(age=21, name="Asha")    # same result
```

### Default arguments

We can give a default value to a parameter. If no value is sent while calling, the default value is used.

```python
def greet(name="Guest"):
    print("Hello", name)

greet()           # Hello Guest
greet("Asha")     # Hello Asha
```

Parameters with default values must come after the ones without default values. So `def f(a, b=5)` is fine but `def f(a=5, b)` is an error.

### Variable length arguments (*args)

When we don't know how many arguments will be passed, we use `*args`. Python collects all the extra positional arguments into a tuple.

```python
def total(*nums):
    return sum(nums)

print(total(1, 2, 3))        # 6
print(total(1, 2, 3, 4, 5))  # 15
```

### Keyword variable length arguments (**kwargs)

`**kwargs` collects any number of keyword arguments into a dictionary.

```python
def show(**details):
    for key, value in details.items():
        print(key, ":", value)

show(name="Asha", age=21, city="Pune")
```

Output:

```
name : Asha
age : 21
city : Pune
```

The names `args` and `kwargs` are just a convention. The `*` and `**` are what matter.

## Docstring

A string written in triple quotes just after the function line is called a docstring. It explains what the function does.

```python
def add(a, b):
    """Returns the sum of a and b."""
    return a + b

print(add.__doc__)    # Returns the sum of a and b.
```

## Scope of variables

Scope means the part of the program where a variable can be used.

- A variable created inside a function is a local variable. It exists only inside that function.
- A variable created outside all functions is a global variable. It can be used anywhere in the file.

```python
x = 10             # global

def show():
    x = 5          # local, a different variable
    print(x)       # 5

show()
print(x)           # 10
```

If we use a local variable outside its function, we get a `NameError`.

To change a global variable from inside a function, we have to use the `global` keyword.

```python
count = 0

def increase():
    global count
    count += 1

increase()
increase()
print(count)    # 2
```

Using too many global variables is not considered good practice. It is better to pass values as arguments and return the result.

## Lambda functions

A lambda is a small function written in one line without a name. It can take any number of arguments but has only one expression, and the result of that expression is returned automatically.

Syntax: `lambda arguments: expression`

```python
square = lambda x: x ** 2
print(square(4))        # 16

add = lambda a, b: a + b
print(add(2, 3))        # 5
```

Lambda is mostly used for short, one-time work, for example as a key while sorting.

```python
words = ["pear", "fig", "banana"]
print(sorted(words, key=lambda w: len(w)))    # ['fig', 'pear', 'banana']
```

## Recursion

When a function calls itself, it is called recursion. There must always be a base case (a condition where it stops), otherwise it will keep calling itself and give a `RecursionError`.

```python
def factorial(n):
    if n == 1:             # base case
        return 1
    return n * factorial(n - 1)

print(factorial(5))    # 120
```

Here `factorial(5)` becomes `5 * 4 * 3 * 2 * 1`.

## The pass statement

If we want to define a function but write its code later, we can use `pass` so that Python does not give an error for the empty body.

```python
def future_function():
    pass
```

## Common mistakes

- Forgetting the brackets while calling, `greet` instead of `greet()`, which does nothing
- Forgetting the colon after the `def` line, or wrong indentation
- Using `print` when `return` was needed
- Sending a wrong number of arguments
- Using a mutable value like a list as a default argument (`def f(x, lst=[])`), because the same list gets reused in every call

## Summary

- A function is a named block of code that runs when it is called, defined using `def`.
- Parameters are in the definition, arguments are the values we pass while calling.
- `return` sends a value back and ends the function. Without it the function returns `None`.
- Argument types: positional, keyword, default, `*args` and `**kwargs`.
- A function can return multiple values as a tuple.
- Variables inside a function are local. Use `global` to change a global variable.
- A lambda is a small one-line anonymous function.
- Recursion is when a function calls itself, and it needs a base case.
- A docstring describes what a function does.
