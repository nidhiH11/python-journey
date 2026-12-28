# Day 17 - Iterators, Generators and Decorators

# Part 1 - Iterators

## Iterable and iterator

These two words look similar, but they are different.

- An iterable is any object that we can loop through, like a list, tuple, string, set, dictionary or range
- An iterator is an object that gives the items of an iterable one at a time, and remembers where it stopped

To get an iterator from an iterable we use `iter()`, and to get the next item we use `next()`.

```python
nums = [1, 2, 3]

it = iter(nums)

print(next(it))    # 1
print(next(it))    # 2
print(next(it))    # 3
print(next(it))    # StopIteration error, no items left
```

When there are no more items, Python raises a `StopIteration` exception.

## How the for loop works

A `for` loop does exactly this work behind the scenes. It calls `iter()` on the object, then keeps calling `next()` again and again, and stops silently when `StopIteration` comes.

```python
for n in [1, 2, 3]:
    print(n)
```

## Making our own iterator

A class becomes an iterator if it has two special methods:

- `__iter__()` which returns the iterator object (usually `self`)
- `__next__()` which returns the next value, and raises `StopIteration` when finished

```python
class Counter:
    def __init__(self, limit):
        self.limit = limit

    def __iter__(self):
        self.n = 1
        return self

    def __next__(self):
        if self.n > self.limit:
            raise StopIteration
        value = self.n
        self.n += 1
        return value

for i in Counter(3):
    print(i)
```

Output:

```
1
2
3
```

---

# Part 2 - Generators

## What is a generator?

Writing a class with `__iter__` and `__next__` is a lot of work. A generator is an easier way to create an iterator. It is a function that uses the `yield` keyword instead of `return`.

```python
def count_up(n):
    i = 1
    while i <= n:
        yield i
        i += 1

for x in count_up(3):
    print(x)
```

Output:

```
1
2
3
```

## How yield works

When a normal function reaches `return`, it ends and everything is forgotten. But when a generator reaches `yield`, it gives a value and pauses. All its variables are saved. The next time a value is asked, it continues from the same place.

```python
g = count_up(2)

print(next(g))    # 1
print(next(g))    # 2
print(next(g))    # StopIteration
```

Calling a generator function doesn't run the code immediately. It just returns a generator object, and the code runs only when we ask for values.

## Why use generators?

- They are lazy, they produce one value at a time only when needed
- They save a lot of memory, because the whole list is never stored. Very useful for big data or large files
- They can even be infinite, since the values are not stored

## Fibonacci example

```python
def fib(n):
    a, b = 0, 1
    for _ in range(n):
        yield a
        a, b = b, a + b

print(list(fib(6)))    # [0, 1, 1, 2, 3, 5]
```

## return vs yield

```
return                          yield
Ends the function               Pauses the function
Gives one value                 Can give many values one by one
Local variables are lost        Local variables are remembered
```

Also remember the generator expression from the last notes. It is the short form of a generator.

```python
squares = (x ** 2 for x in range(5))
print(next(squares))    # 0
print(next(squares))    # 1
```

A generator can be used only once. After it is finished, we have to create it again to loop again.

---

# Part 3 - Decorators

## Functions are objects

To understand decorators, we first need to know that in Python a function is just like any other object. We can store it in a variable, pass it to another function and return it from a function.

```python
def hello():
    print("Hello")

greet = hello      # no brackets, so the function is not called
greet()            # Hello
```

```python
def run(func):
    func()         # calling the function that was passed

run(hello)         # Hello
```

A function can also be defined inside another function and returned.

```python
def outer():
    def inner():
        print("I am inner")
    return inner

f = outer()
f()    # I am inner
```

## What is a decorator?

A decorator is a function that takes another function, adds some extra behavior to it, and returns the new function, without changing the original function's code. It is like wrapping a gift, the gift is the same, but it now has a wrapper around it.

```python
def my_decorator(func):
    def wrapper():
        print("Before the function")
        func()
        print("After the function")
    return wrapper

def hello():
    print("Hello")

hello = my_decorator(hello)
hello()
```

Output:

```
Before the function
Hello
After the function
```

## The @ syntax

Python gives a shortcut. Writing `@my_decorator` above a function is the same as writing `hello = my_decorator(hello)`.

```python
@my_decorator
def hello():
    print("Hello")

hello()
```

The output is the same as above.

## Decorating functions with arguments and return values

The wrapper should accept any arguments using `*args` and `**kwargs`, and return the result of the original function.

```python
def log(func):
    def wrapper(*args, **kwargs):
        print(f"Calling {func.__name__}")
        result = func(*args, **kwargs)
        return result
    return wrapper

@log
def add(a, b):
    return a + b

print(add(2, 3))
```

Output:

```
Calling add
5
```

## A useful example - timer

A decorator to measure how long a function takes.

```python
import time

def timer(func):
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        end = time.time()
        print(f"{func.__name__} took {end - start:.4f} seconds")
        return result
    return wrapper

@timer
def slow():
    time.sleep(1)

slow()    # slow took 1.0010 seconds (example)
```

Now we can put `@timer` on any function without touching its code.

## Keeping the function name with functools.wraps

After decoration, the function's name and docstring become those of `wrapper`. To avoid this we use `functools.wraps`.

```python
from functools import wraps

def log(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        print(f"Calling {func.__name__}")
        return func(*args, **kwargs)
    return wrapper
```

Without `@wraps`, `add.__name__` would give `"wrapper"`. With it, we get `"add"`.

## Multiple decorators

We can stack decorators. They are applied from the bottom one to the top one.

```python
@timer
@log
def add(a, b):
    return a + b
```

This is the same as `add = timer(log(add))`.

## Where decorators are used

Decorators are used a lot in real projects, for logging, timing, checking login or permissions, caching results, and in web frameworks like Flask and Django. We have also already seen some built-in ones, like `@property` and `@abstractmethod`.

## Common mistakes

- Calling `next()` on an iterable like a list directly, instead of making an iterator with `iter()` first
- Forgetting to raise `StopIteration` in a custom iterator, which gives an infinite loop
- Trying to loop over a generator a second time, and getting nothing
- Writing `greet = hello()` with brackets when we only want to store the function
- Forgetting `return wrapper` at the end of the decorator
- Forgetting `*args, **kwargs` in the wrapper, so the decorated function fails with arguments
- Forgetting to return the result inside the wrapper, so the function returns `None`

## Summary

- An iterable can be looped over, an iterator gives the items one by one using `next()`.
- `iter()` makes an iterator from an iterable and `StopIteration` marks the end.
- A custom iterator needs the `__iter__` and `__next__` methods.
- A generator is a function that uses `yield`. It pauses and resumes, and produces values lazily.
- Generators save memory and can be used only once.
- A decorator is a function that wraps another function to add behavior without changing its code.
- `@decorator` above a function is a shortcut for `func = decorator(func)`.
- Use `*args` and `**kwargs` in the wrapper, and `functools.wraps` to keep the original name.
