# Day 21 - Regular Expressions (Regex) in Python

## What is a regular expression?

A regular expression (regex) is a pattern used to search, match and manipulate text. Instead of searching for one fixed word, we can describe the shape of the text we want, for example "any 10 digit number" or "anything that looks like an email address".

Some places where regex is used:

- Validating user input (email, phone number, password)
- Searching and extracting data from big text
- Replacing or cleaning text
- Splitting text in a smart way

In Python, regex is available in the built-in `re` module.

```python
import re
```

## Raw strings

Regex patterns contain a lot of backslashes (like `\d`), and Python also uses backslash for escape characters (like `\n`). To avoid confusion, we write regex patterns as raw strings by putting an `r` before the quotes. In a raw string, the backslash is treated as a normal character.

```python
pattern = r"\d+"        # good
pattern = "\d+"         # works but gives a warning in newer Python versions
```

From now on all the patterns here are written as raw strings.

## Main functions of the re module

### re.search()

Looks for the pattern anywhere in the string and returns the first match. If nothing is found, it returns `None`.

```python
result = re.search(r"Python", "I love Python")

print(result)              # a match object
print(result.group())      # Python
print(result.span())       # (7, 13)
```

Because `search()` can return `None`, it is common to check it first:

```python
if re.search(r"Python", text):
    print("Found")
else:
    print("Not found")
```

### re.match()

Checks for the pattern only at the beginning of the string.

```python
print(re.match(r"Python", "Python is fun"))    # match found
print(re.match(r"fun", "Python is fun"))       # None, not at the start
```

### re.fullmatch()

The pattern must match the entire string.

```python
print(re.fullmatch(r"\d{3}", "123"))     # match found
print(re.fullmatch(r"\d{3}", "1234"))    # None
```

### re.findall()

Returns all the matches as a list of strings.

```python
print(re.findall(r"\d+", "I have 2 cats and 15 dogs"))    # ['2', '15']
```

### re.finditer()

Gives each match as a match object, so we can also get the positions.

```python
for m in re.finditer(r"\d+", "a1b22"):
    print(m.group(), m.span())
```

Output:

```
1 (1, 2)
22 (3, 5)
```

### re.sub()

Replaces the matches with some other text.

```python
print(re.sub(r"\d", "#", "a1b2"))                   # a#b#
print(re.sub(r"\s+", " ", "Hello    world   !"))    # Hello world !
```

### re.split()

Splits the string at every match.

```python
print(re.split(r"[,;]", "a,b;c"))    # ['a', 'b', 'c']
```

### re.compile()

If we use the same pattern many times, we can compile it once and reuse it. It is faster and cleaner.

```python
pattern = re.compile(r"\d+")

print(pattern.findall("a1b22"))     # ['1', '22']
print(pattern.search("abc 7"))
```

## The match object

When `search()` or `match()` finds something, it gives a match object. Useful methods:

```python
m = re.search(r"\d+", "Order 456 placed")

print(m.group())    # 456   the matched text
print(m.start())    # 6     starting index
print(m.end())      # 9     ending index
print(m.span())     # (6, 9)
```

## Metacharacters

These are special characters that have a special meaning in a pattern.

```
.     any single character except new line
^     start of the string
$     end of the string
*     zero or more times
+     one or more times
?     zero or one time
{}    exact number of times
[]    a set of characters
\     escape a special character
|     OR
()    group
```

### Dot, caret and dollar

```python
print(re.findall(r"c.t", "cat cot cut"))      # ['cat', 'cot', 'cut']

print(re.search(r"^Hello", "Hello world"))    # match found
print(re.search(r"world$", "Hello world"))    # match found
```

### Quantifiers

```
a*       zero or more a
a+       one or more a
a?       zero or one a
a{3}     exactly 3 a
a{2,4}   2 to 4 a
a{2,}    2 or more a
```

```python
print(re.findall(r"\d{3}", "12 345 6789"))    # ['345', '678']
print(re.findall(r"ab+", "a ab abb"))         # ['ab', 'abb']
```

### Character sets

```python
print(re.findall(r"[aeiou]", "hello world"))    # ['e', 'o', 'o']
print(re.findall(r"[a-z]+", "abc 123 def"))     # ['abc', 'def']
print(re.findall(r"[^0-9]+", "ab12cd"))         # ['ab', 'cd']
```

Inside `[]`, a `-` gives a range, and `^` at the start means NOT.

### OR

```python
print(re.findall(r"cat|dog", "cat and dog"))    # ['cat', 'dog']
```

### Escaping special characters

If we want to search for a special character itself, like a dot or a plus sign, we put a backslash before it.

```python
print(re.findall(r"\.", "a.b.c"))    # ['.', '.']
```

`re.escape()` does this automatically for a whole string.

## Special sequences

```
\d    any digit (0-9)           \D    anything that is not a digit
\w    letter, digit or _        \W    anything that is not \w
\s    whitespace (space, tab)   \S    anything that is not whitespace
\b    word boundary
```

```python
print(re.findall(r"\w+", "Hi, Asha!"))               # ['Hi', 'Asha']
print(re.findall(r"\bcat\b", "cat concat cat."))     # ['cat', 'cat']
```

The `\b` makes sure we match the whole word `cat`, and not the `cat` inside `concat`.

## Groups

Round brackets make a group. We can use them to get separate parts of a match.

```python
m = re.search(r"(\d{3})-(\d{4})", "Call 555-1234")

print(m.group(0))     # 555-1234   the whole match
print(m.group(1))     # 555
print(m.group(2))     # 1234
print(m.groups())     # ('555', '1234')
```

Named groups make it easier to read. The format is `(?P<name>pattern)`.

```python
m = re.search(r"(?P<year>\d{4})-(?P<month>\d{2})", "Date: 2026-12")

print(m.group("year"))     # 2026
print(m.groupdict())       # {'year': '2026', 'month': '12'}
```

If the pattern has groups, `findall()` returns the groups as tuples.

```python
print(re.findall(r"(\w+)@(\w+)\.com", "a@x.com b@y.com"))
# [('a', 'x'), ('b', 'y')]
```

## Greedy and non-greedy

By default, quantifiers are greedy, they match as much text as possible. Adding `?` after them makes them non-greedy, so they match as little as possible.

```python
text = "<a><b>"

print(re.search(r"<.+>", text).group())     # <a><b>   (greedy)
print(re.search(r"<.+?>", text).group())    # <a>      (non-greedy)
```

## Flags

Flags change how the pattern works. They are passed as the last argument.

```python
print(re.findall(r"python", "Python PYTHON python", re.IGNORECASE))
# ['Python', 'PYTHON', 'python']
```

```
re.IGNORECASE  (re.I)   ignore upper/lower case
re.MULTILINE   (re.M)   ^ and $ work on every line
re.DOTALL      (re.S)   dot also matches the new line
```

## Practical examples

### Validating a mobile number (10 digits, starting from 6 to 9)

```python
def is_valid_mobile(number):
    return re.fullmatch(r"[6-9]\d{9}", number) is not None

print(is_valid_mobile("9876543210"))    # True
print(is_valid_mobile("1234567890"))    # False
```

### A simple email check

```python
pattern = r"[\w.+-]+@[\w-]+\.[\w.-]+"

print(bool(re.fullmatch(pattern, "asha@example.com")))    # True
print(bool(re.fullmatch(pattern, "asha@example")))        # False
```

This is a basic check only. Real email rules are much more complicated.

### Extracting all numbers from a text

```python
text = "Rice 50, Milk 30, Eggs 72"
numbers = re.findall(r"\d+", text)
print(numbers)                       # ['50', '30', '72']
print(sum(map(int, numbers)))        # 152
```

### Removing extra spaces

```python
messy = "Python    is   fun"
print(re.sub(r"\s+", " ", messy))    # Python is fun
```

## Common mistakes

- Forgetting the `r` before the pattern string
- Using `match()` when we wanted `search()`, because `match()` only checks the start
- Calling `.group()` on `None` when nothing was found, which gives an `AttributeError`. Always check first
- Forgetting to escape special characters like `.`, `+`, `?` and `(`
- Writing greedy patterns like `.*` and getting more text than expected
- Using regex for everything. For a simple check, string methods like `in`, `startswith()` and `replace()` are easier

## Summary

- Regex is a pattern language used to search, match, replace and split text, available through the `re` module.
- Always write patterns as raw strings, like `r"\d+"`.
- Main functions: `search()`, `match()`, `fullmatch()`, `findall()`, `finditer()`, `sub()`, `split()` and `compile()`.
- `search()` and `match()` return a match object (or `None`), used with `group()`, `start()`, `end()` and `span()`.
- Metacharacters: `. ^ $ * + ? {} [] | ()`. Special sequences: `\d \w \s \b` and their capital opposites.
- Round brackets create groups, and `(?P<name>...)` creates named groups.
- Adding `?` after a quantifier makes it non-greedy.
- Flags like `re.IGNORECASE` change the matching behavior.
