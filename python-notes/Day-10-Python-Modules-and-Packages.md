# Day 10 - Modules and Packages in Python

## What is a module?

A module is simply a Python file (`.py`) that contains code like functions, variables and classes, which we can use in other programs. Instead of writing everything in one big file, we keep related code in separate files and import it when needed.

Why we use modules:

- Code stays organized and easy to read
- We can reuse the same code in many programs
- We don't have to write everything from scratch, Python already comes with many ready-made modules

There are three kinds of modules:

- Built-in modules, which come with Python (math, random, datetime, os, sys)
- Third-party modules, which we install separately (numpy, pandas, requests)
- User-defined modules, which we create ourselves

## Importing a module

We use the `import` keyword. There are a few ways to do it.

```python
import math
print(math.sqrt(16))    # 4.0
```

Here we have to write the module name before the function (`math.sqrt`).

Importing with a short name (alias) using `as`:

```python
import math as m
print(m.sqrt(25))    # 5.0
```

Importing only specific things using `from`:

```python
from math import sqrt, pi

print(sqrt(36))    # 6.0
print(pi)          # 3.141592653589793
```

Now we can use them directly without writing `math.` before them.

Importing everything using `*`:

```python
from math import *
```

This works but it is not recommended, because it can mix up names with our own variables and functions, and it is not clear where a name came from.

## The math module

The `math` module has many mathematical functions.

```python
import math

print(math.sqrt(16))        # 4.0
print(math.pow(2, 3))       # 8.0
print(math.ceil(4.2))       # 5   (rounds up)
print(math.floor(4.8))      # 4   (rounds down)
print(math.factorial(5))    # 120
print(math.gcd(12, 18))     # 6
print(math.pi)              # 3.141592653589793
```

## The random module

Used to generate random numbers and make random choices.

```python
import random

print(random.random())          # random float between 0 and 1
print(random.randint(1, 10))    # random integer from 1 to 10 (both included)
print(random.randrange(1, 10))  # random integer from 1 to 9
print(random.uniform(1, 5))     # random float between 1 and 5

colors = ["red", "green", "blue"]
print(random.choice(colors))    # picks one random item

random.shuffle(colors)          # shuffles the list in place
print(colors)
```

The output changes every time we run the program, because the values are random.

## The datetime module

Used to work with dates and time.

```python
from datetime import datetime, date

now = datetime.now()
print(now)                          # current date and time

today = date.today()
print(today)                        # 2026-12-21 (example)

print(now.year, now.month, now.day)
print(now.strftime("%d-%m-%Y"))     # 21-12-2026 (example)
print(now.strftime("%H:%M:%S"))     # 14:30:45 (example)
```

`strftime()` is used to format the date in the way we want. Some common codes:

```
%d   day            %m   month (number)
%Y   year (4 digit) %y   year (2 digit)
%H   hour (24 hr)   %M   minute
%S   second         %B   month name
```

## Some other useful built-in modules

- `os` - to work with files, folders and the operating system
- `sys` - to get information about the Python system, like the version
- `time` - to work with time, for example `time.sleep(2)` pauses the program for 2 seconds
- `json` - to work with JSON data
- `statistics` - for mean, median and so on

```python
import time
import sys

print(sys.version)
time.sleep(2)
print("Done waiting")
```

## Seeing what is inside a module

The `dir()` function lists all the names (functions, variables) inside a module, and `help()` shows the documentation.

```python
import math

print(dir(math))
help(math.sqrt)
```

## Creating our own module

Any `.py` file we write can be used as a module. Let's say we create a file called `mymath.py`:

```python
# mymath.py

PI = 3.14

def add(a, b):
    return a + b

def square(x):
    return x * x
```

Now in another file in the same folder, we can import it:

```python
# main.py

import mymath

print(mymath.add(2, 3))     # 5
print(mymath.square(4))     # 16
print(mymath.PI)            # 3.14
```

Note that the file name should not have spaces or hyphens, and we should not give our file the same name as an existing module (like `random.py` or `math.py`), otherwise Python will import our file instead of the real one and things will break.

## The __name__ == "__main__" check

Whenever Python runs a file, it sets a special variable `__name__`. If the file is run directly, `__name__` is `"__main__"`. If the file is imported into another file, `__name__` is the module's name.

This helps us write code that runs only when the file is run directly, and not when it is imported.

```python
# mymath.py

def add(a, b):
    return a + b

if __name__ == "__main__":
    print(add(2, 3))    # runs only when mymath.py is run directly
```

If we don't add this check, the `print` line would also run every time some other file imports `mymath`.

## Packages

A package is a folder that contains many modules. It is a way of organizing modules into groups. A package folder normally has a file named `__init__.py` (it can be empty), which tells Python that the folder is a package.

```
myproject/
    main.py
    utils/
        __init__.py
        maths.py
        strings.py
```

Importing from the package:

```python
from utils import maths
from utils.strings import some_function
```

## Installing third-party modules with pip

`pip` is the package installer of Python. It downloads modules from the internet (from PyPI, the Python Package Index). We run it in the terminal, not inside the Python code.

```
pip install requests
pip uninstall requests
pip list
pip show requests
```

After installing, we can import it like any other module.

```python
import requests
```

If `pip` doesn't work directly, try `python -m pip install requests`.

## Common mistakes

- Giving our file the same name as a module we want to import
- Forgetting to import the module before using it, which gives a `NameError`
- Trying to import a third-party module without installing it first, which gives `ModuleNotFoundError`
- Writing `from math import *` and then getting name conflicts
- Importing a module from a different folder without the correct path

## Summary

- A module is a `.py` file with code that we can import and use in other files.
- Modules can be built-in, third-party or user-defined.
- Ways to import: `import x`, `import x as y`, `from x import y`.
- Useful built-in modules: `math`, `random`, `datetime`, `os`, `sys`, `time`.
- `dir()` shows what is inside a module and `help()` shows its documentation.
- We can create our own module just by saving code in a `.py` file.
- `if __name__ == "__main__":` runs code only when the file is run directly.
- A package is a folder of modules, usually with an `__init__.py` file.
- `pip install` is used to install third-party modules.
