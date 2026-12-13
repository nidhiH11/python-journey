# Day 4 - Operators in Python

## What is an operator?

An operator is a symbol that performs some operation on values. The values on which the operator works are called operands.

```python
a = 10 + 5
```

Here `+` is the operator and `10` and `5` are the operands.

Python has these types of operators:

- Arithmetic operators
- Comparison (relational) operators
- Logical operators
- Assignment operators
- Bitwise operators
- Membership operators
- Identity operators

## Arithmetic operators

These are used for mathematical calculations.

```
+     addition
-     subtraction
*     multiplication
/     division
//    floor division
%     modulus (remainder)
**    exponent (power)
```

```python
a = 10
b = 3

print(a + b)     # 13
print(a - b)     # 7
print(a * b)     # 30
print(a / b)     # 3.3333333333333335
print(a // b)    # 3
print(a % b)     # 1
print(a ** b)    # 1000
```

Some points to remember:

- `/` always gives a float, even if the answer is a whole number. For example `10 / 2` gives `5.0`.
- `//` gives the quotient after removing the decimal part. For negative numbers it rounds down, so `-7 // 2` gives `-4`, not `-3`.
- `%` gives the remainder. It is commonly used to check even or odd numbers (`n % 2 == 0`).
- `+` also works on strings and lists (joins them) and `*` repeats them, like `"Hi" * 3`.

## Comparison operators

These compare two values and give the result as `True` or `False`.

```
==    equal to
!=    not equal to
>     greater than
<     less than
>=    greater than or equal to
<=    less than or equal to
```

```python
x = 5
y = 8

print(x == y)    # False
print(x != y)    # True
print(x < y)     # True
print(x >= y)    # False
```

Python also allows chaining of comparisons, which is not possible in many other languages.

```python
age = 25
print(18 < age < 60)    # True
```

## Logical operators

These are used to combine conditions.

- `and` gives True only when both sides are True
- `or` gives True when at least one side is True
- `not` reverses the result

```python
a = True
b = False

print(a and b)    # False
print(a or b)     # True
print(not a)      # False
```

Truth table for `and` and `or`:

```
A       B       A and B     A or B
True    True    True        True
True    False   False       True
False   True    False       True
False   False   False       False
```

An interesting thing about `and` and `or` in Python is that they don't always return True or False. They return one of the actual values.

```python
print(5 and 0)           # 0
print(5 or 0)            # 5
print("" or "default")   # default
```

They also use short-circuit evaluation. That means Python stops checking as soon as the result is clear. In `False and something`, the second part is never checked because the answer is already False.

## Assignment operators

The basic assignment operator is `=`, which stores a value in a variable. The others combine an operation with assignment, to make the code shorter.

```
=      x = 5
+=     x += 3     same as  x = x + 3
-=     x -= 3     same as  x = x - 3
*=     x *= 3     same as  x = x * 3
/=     x /= 3     same as  x = x / 3
//=    x //= 3    same as  x = x // 3
%=     x %= 3     same as  x = x % 3
**=    x **= 3    same as  x = x ** 3
```

```python
x = 10
x += 5
print(x)    # 15

x *= 2
print(x)    # 30
```

Python also lets us assign many variables in one line.

```python
a, b, c = 1, 2, 3
x = y = 0
a, b = b, a      # swapping two values
```

Python doesn't have `++` or `--` like C or Java. We have to write `x += 1`.

## Bitwise operators

These work on the binary form (0s and 1s) of numbers. They are not used much in basic programs but good to know.

```
&     AND
|     OR
^     XOR
~     NOT
<<    left shift
>>    right shift
```

Taking `a = 5` (binary 0101) and `b = 3` (binary 0011):

```python
a = 5
b = 3

print(a & b)     # 1   (0001)
print(a | b)     # 7   (0111)
print(a ^ b)     # 6   (0110)
print(~a)        # -6
print(a << 1)    # 10  (shifts bits left, same as multiplying by 2)
print(a >> 1)    # 2   (shifts bits right, same as dividing by 2)
```

## Membership operators

These check whether a value is present inside a sequence like a string, list, tuple, set or dictionary.

- `in` gives True if the value is found
- `not in` gives True if the value is not found

```python
fruits = ["apple", "banana", "mango"]

print("apple" in fruits)       # True
print("grapes" not in fruits)  # True
print("a" in "banana")         # True
```

For a dictionary, `in` checks the keys, not the values.

```python
student = {"name": "Asha", "age": 21}
print("name" in student)    # True
print("Asha" in student)    # False
```

## Identity operators

These check whether two variables point to the same object in memory, not just whether their values are equal.

- `is` gives True if both are the same object
- `is not` gives True if they are different objects

```python
a = [1, 2, 3]
b = [1, 2, 3]
c = a

print(a == b)    # True   (values are same)
print(a is b)    # False  (different objects in memory)
print(a is c)    # True   (c points to the same object as a)
```

So `==` compares values and `is` compares identity. The most common use of `is` is to check for `None`:

```python
if result is None:
    print("No value")
```

## Operator precedence

When an expression has many operators, Python follows an order to decide which one to do first. This is called precedence. From highest to lowest:

1. `()` parentheses
2. `**`
3. `+x`, `-x`, `~x` (unary)
4. `*`, `/`, `//`, `%`
5. `+`, `-`
6. `<<`, `>>`
7. `&`
8. `^`
9. `|`
10. Comparison, `in`, `not in`, `is`, `is not`
11. `not`
12. `and`
13. `or`

```python
print(2 + 3 * 4)       # 14  (multiplication first)
print((2 + 3) * 4)     # 20  (brackets first)
print(2 ** 3 ** 2)     # 512 (** works right to left, so 3**2 first)
print(-2 ** 2)         # -4  (** comes before the minus sign)
```

If operators have the same precedence, Python goes from left to right (except `**`). When in doubt, use brackets. It makes the code clearer too.

## Summary

- An operator is a symbol that does an operation on operands.
- Arithmetic operators: `+ - * / // % **`
- Comparison operators give True or False, and can be chained like `1 < x < 10`.
- Logical operators `and`, `or`, `not` combine conditions and use short-circuit evaluation.
- Assignment operators like `+=` and `*=` shorten the code. There is no `++` in Python.
- Bitwise operators work on the binary form of numbers.
- `in` and `not in` check membership, `is` and `is not` check identity.
- `==` compares values, `is` compares whether it is the same object.
- Use brackets to control the order of evaluation.
