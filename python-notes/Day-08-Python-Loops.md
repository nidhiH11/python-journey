# Day 8 - Loops in Python

## What is a loop?

A loop is used to run the same block of code again and again. Suppose we want to print "Hello" 100 times. Writing `print("Hello")` 100 times is not a good way, so we use a loop and write it only once.

Python has two types of loops:

- `for` loop, used when we know how many times to repeat, or when we want to go through items one by one
- `while` loop, used when we want to repeat as long as a condition is True

## The for loop

A `for` loop goes through each item of a sequence (string, list, tuple, set, dictionary or range) one at a time.

Syntax:

```python
for variable in sequence:
    # code to repeat
```

```python
fruits = ["apple", "banana", "mango"]

for fruit in fruits:
    print(fruit)
```

Output:

```
apple
banana
mango
```

It works on strings also, where it gives one character at a time.

```python
for ch in "Hi!":
    print(ch)
```

As always, the colon `:` at the end and the indentation of the loop body are necessary.

## The range() function

`range()` is used to generate a sequence of numbers. It is mostly used with the for loop.

It can be used in three ways:

- `range(stop)` - starts from 0 and goes till stop - 1
- `range(start, stop)` - starts from start and goes till stop - 1
- `range(start, stop, step)` - jumps by the step value each time

```python
for i in range(5):
    print(i, end=" ")        # 0 1 2 3 4

for i in range(1, 6):
    print(i, end=" ")        # 1 2 3 4 5

for i in range(1, 10, 2):
    print(i, end=" ")        # 1 3 5 7 9

for i in range(10, 0, -2):
    print(i, end=" ")        # 10 8 6 4 2
```

The stop value is never included. So `range(1, 6)` gives 1 to 5, not 1 to 6. For counting backwards we use a negative step.

`end=" "` inside `print()` just keeps the output on the same line separated by a space, instead of going to a new line.

## Using range() with len()

If we need the index of items in a list, we can combine `range()` and `len()`.

```python
fruits = ["apple", "banana", "mango"]

for i in range(len(fruits)):
    print(i, fruits[i])
```

A cleaner way is `enumerate()`, which gives the index and the item together.

```python
for i, fruit in enumerate(fruits):
    print(i, fruit)
```

Output:

```
0 apple
1 banana
2 mango
```

## The while loop

A `while` loop keeps running as long as its condition is True. The moment the condition becomes False, the loop stops.

Syntax:

```python
while condition:
    # code to repeat
```

```python
count = 1

while count <= 5:
    print(count)
    count += 1
```

Output:

```
1
2
3
4
5
```

Here `count += 1` is very important. If we forget to change the variable inside the loop, the condition will always stay True and the loop will never stop. This is called an infinite loop. (If this happens in the terminal, press Ctrl + C to stop the program.)

Another example, finding the sum of numbers from 1 to 5:

```python
total = 0
n = 1

while n <= 5:
    total += n
    n += 1

print(total)    # 15
```

## for vs while

Use a `for` loop when we are going through a sequence or know the number of repetitions. Use a `while` loop when we don't know in advance how many times it will run, for example, repeating until the user types the correct password.

## The break statement

`break` is used to stop the loop immediately, even if the loop condition is still True or there are items left.

```python
for n in [1, 3, 5, 6, 7, 9]:
    if n % 2 == 0:
        print("Even number found:", n)
        break
```

Output:

```
Even number found: 6
```

After the break, the numbers 7 and 9 are never checked.

`break` is also used with `while True`, which is a loop that runs forever until we break out of it.

```python
while True:
    answer = input("Type 'exit' to stop: ")
    if answer == "exit":
        break
```

## The continue statement

`continue` skips the rest of the code for the current round and goes back to the start of the loop for the next round. The loop does not stop, only that one round is skipped.

```python
for i in range(1, 6):
    if i == 3:
        continue
    print(i)
```

Output:

```
1
2
4
5
```

The difference to remember: `break` ends the whole loop, `continue` skips only the current round.

## The else block with loops

This is a feature that is not there in many other languages. A loop can have an `else` block, and it runs only when the loop finishes normally, that is without hitting a `break`.

```python
for i in range(3):
    print(i)
else:
    print("Loop finished")
```

Output:

```
0
1
2
Loop finished
```

A common use is checking for a prime number.

```python
n = 7

for i in range(2, n):
    if n % i == 0:
        print("Not prime")
        break
else:
    print("Prime")
```

Output:

```
Prime
```

If a divisor was found, `break` would run and the `else` part would be skipped.

## Nested loops

A loop inside another loop is called a nested loop. The inner loop runs fully for every single round of the outer loop.

```python
for i in range(1, 4):
    for j in range(1, 4):
        print(i * j, end=" ")
    print()
```

Output:

```
1 2 3
2 4 6
3 6 9
```

Nested loops are mostly used for printing patterns and working with tables (rows and columns).

```python
for i in range(1, 5):
    print("*" * i)
```

Output:

```
*
**
***
****
```

## Printing a multiplication table

```python
n = 5

for i in range(1, 11):
    print(f"{n} x {i} = {n * i}")
```

The first lines of the output are `5 x 1 = 5`, `5 x 2 = 10`, and so on till `5 x 10 = 50`.

## Looping through a dictionary

```python
student = {"name": "Asha", "age": 21}

for key, value in student.items():
    print(key, ":", value)
```

## Common mistakes

- Forgetting to update the variable in a while loop, which causes an infinite loop
- Forgetting that the stop value of `range()` is not included, which gives an off-by-one error
- Missing the colon or the indentation
- Adding or removing items from a list while looping over the same list, which gives unexpected results

## Summary

- Loops are used to repeat a block of code.
- `for` goes through a sequence item by item. `while` runs as long as the condition is True.
- `range(start, stop, step)` generates numbers, and the stop value is not included.
- `enumerate()` gives the index and the item together.
- `break` stops the loop completely and `continue` skips only the current round.
- The `else` block of a loop runs only if the loop was not stopped by `break`.
- A loop inside a loop is called a nested loop, used for patterns and tables.
- Always make sure the condition of a while loop will become False at some point.
