# Day 11 - File Handling in Python

## What is file handling?

Till now, all the data in our programs was stored in variables, and it disappears when the program ends. If we want to save data permanently, we store it in a file. File handling means reading data from files and writing data into files using Python.

Mainly there are two types of files:

- Text files, which store normal readable text (`.txt`, `.csv`, `.py`)
- Binary files, which store data in bytes, not readable directly (images, videos, PDFs, `.exe`)

These notes are mostly about text files.

## Steps to work with a file

1. Open the file
2. Read or write the data
3. Close the file

## Opening a file

The `open()` function is used to open a file. It takes the file name and the mode.

```python
f = open("notes.txt", "r")
```

`open()` returns a file object, and we use this object to do operations on the file. If the file is in some other folder, we have to give the full path.

## File modes

The mode tells Python what we want to do with the file.

```
r     read (default). Error if the file does not exist
w     write. Creates the file if not present, erases old content if present
a     append. Creates the file if not present, adds at the end of old content
x     create. Gives error if the file already exists
r+    read and write
t     text mode (default)
b     binary mode, like "rb" or "wb"
```

The most important thing to remember is that `w` deletes everything already in the file, so use it carefully. If we only want to add something at the end, use `a`.

## Reading a file

Let's say we have a file `notes.txt` with these three lines:

```
Hello
Python
File Handling
```

```python
f = open("notes.txt", "r")

print(f.read())     # reads the whole file as one string
f.close()
```

Output:

```
Hello
Python
File Handling
```

Other ways of reading:

```python
f = open("notes.txt", "r")

print(f.read(5))        # reads only the first 5 characters -> Hello
print(f.readline())     # reads the rest of the current line
print(f.readline())     # reads the next line -> Python
f.close()
```

```python
f = open("notes.txt", "r")
print(f.readlines())    # ['Hello\n', 'Python\n', 'File Handling']
f.close()
```

`readlines()` gives a list where each line is one item, and each line (except maybe the last) has `\n` at the end.

## Reading line by line using a loop

The best way to read a big file is to loop through the file object. It reads one line at a time and doesn't load everything into memory.

```python
f = open("notes.txt", "r")

for line in f:
    print(line.strip())    # strip() removes the extra \n

f.close()
```

## Writing to a file

```python
f = open("output.txt", "w")

f.write("Hello World\n")
f.write("This is Python\n")

f.close()
```

`write()` does not add a new line automatically, so we have to write `\n` ourselves. Also remember that opening in `w` mode erases the old content of the file.

To write many lines at once, we use `writelines()` with a list.

```python
lines = ["apple\n", "banana\n", "mango\n"]

f = open("fruits.txt", "w")
f.writelines(lines)
f.close()
```

## Appending to a file

In `a` mode the old content stays and the new content is added at the end.

```python
f = open("output.txt", "a")
f.write("This line is added at the end\n")
f.close()
```

## The with statement

If we forget to close a file, the data may not be saved properly and the file stays open. To avoid this, the better way is to use the `with` statement. It closes the file automatically when the block ends, even if some error comes in between.

```python
with open("notes.txt", "r") as f:
    content = f.read()
    print(content)

# file is closed automatically here
```

Writing with `with`:

```python
with open("output.txt", "w") as f:
    f.write("Learning file handling\n")
```

From now on, it is a good habit to always use `with open(...)`.

## File pointer: tell() and seek()

When we read a file, Python keeps a pointer that remembers the current position. After reading, the pointer is at the end, so reading again gives an empty string.

- `tell()` tells the current position of the pointer
- `seek(n)` moves the pointer to position n

```python
with open("notes.txt", "r") as f:
    print(f.read(5))     # Hello
    print(f.tell())      # 5
    f.seek(0)            # go back to the start
    print(f.read(5))     # Hello again
```

## Checking, renaming and deleting files

For these we use the `os` module.

```python
import os

print(os.path.exists("notes.txt"))    # True or False

os.rename("old.txt", "new.txt")       # rename a file
os.remove("new.txt")                  # delete a file
```

`os.remove()` deletes the file permanently (it doesn't go to the recycle bin), and it gives an error if the file does not exist, so checking with `os.path.exists()` first is a good idea.

```python
if os.path.exists("temp.txt"):
    os.remove("temp.txt")
else:
    print("File not found")
```

## File paths

- Relative path: just the file name or a path from the current folder, like `"notes.txt"` or `"data/notes.txt"`
- Absolute path: the complete path from the drive, like `"C:/Users/Asha/notes.txt"`

On Windows the backslash `\` is also used for escape characters, so a path like `"C:\new\test.txt"` goes wrong because `\n` and `\t` are treated as special characters. To avoid this, use forward slashes or put an `r` before the string (raw string).

```python
open("C:/Users/Asha/notes.txt")
open(r"C:\Users\Asha\notes.txt")
```

## Handling a missing file

If we try to read a file that doesn't exist, Python gives a `FileNotFoundError`. We can handle it using `try` and `except` (exception handling will be covered in detail later).

```python
try:
    with open("missing.txt", "r") as f:
        print(f.read())
except FileNotFoundError:
    print("File does not exist")
```

## Binary files

For files like images, we open them in binary mode by adding `b` to the mode. The data is read as bytes instead of text.

```python
with open("photo.jpg", "rb") as src:
    data = src.read()

with open("copy.jpg", "wb") as dst:
    dst.write(data)
```

This copies an image file.

## Common mistakes

- Using `w` mode on a file that already has data, which erases it
- Forgetting to close the file (use `with` to avoid this)
- Forgetting `\n` while writing, so all the text comes in one line
- Reading the file twice without moving the pointer back, which gives an empty result the second time
- Wrong file name or wrong folder, which gives `FileNotFoundError`
- Writing a number directly with `write()`. It only accepts strings, so use `str()` first

## Summary

- File handling is used to store data permanently by reading and writing files.
- `open(filename, mode)` opens a file. Main modes are `r`, `w`, `a`, `x`, and `b` for binary.
- Reading: `read()`, `readline()`, `readlines()`, or loop through the file.
- Writing: `write()` and `writelines()`. They don't add new lines automatically.
- `w` erases the old content, `a` adds at the end.
- Use `with open(...) as f` so that the file closes automatically.
- `tell()` and `seek()` work with the file pointer.
- The `os` module is used to check, rename and delete files.
- A missing file gives `FileNotFoundError`.
