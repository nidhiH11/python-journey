# Day 18 - Working with JSON and CSV Files

In the file handling notes we worked with plain text files. But in real projects, data is usually stored in structured formats. Two of the most common ones are JSON and CSV, and Python has built-in modules for both (`json` and `csv`).

# Part 1 - JSON

## What is JSON?

JSON stands for JavaScript Object Notation. It is a lightweight text format used to store and exchange data, mostly between a server and a web application (APIs). Even though the name has JavaScript in it, it is used by almost every language, and it is easy for humans to read.

A JSON file has the extension `.json` and looks very similar to a Python dictionary.

```json
{
    "name": "Asha",
    "age": 21,
    "skills": ["Python", "SQL"],
    "active": true,
    "address": null
}
```

Some rules of JSON:

- Data is in key-value pairs, and keys must be strings in double quotes
- Strings must use double quotes only, single quotes are not allowed
- No trailing commas
- No comments

## Python and JSON types

When converting, Python types change into JSON types like this:

```
Python              JSON
dict                object
list, tuple         array
str                 string
int, float          number
True / False        true / false
None                null
```

Note the small differences: `True` becomes `true` (lowercase), and `None` becomes `null`.

## The json module

```python
import json
```

There are four main functions. An easy way to remember them: the ones ending with `s` work with strings, the others work with files.

```
json.dumps()   Python object  ->  JSON string
json.loads()   JSON string    ->  Python object
json.dump()    Python object  ->  JSON file
json.load()    JSON file      ->  Python object
```

## Converting Python to JSON string - dumps()

```python
import json

data = {
    "name": "Asha",
    "age": 21,
    "skills": ["Python", "SQL"],
    "active": True,
    "address": None
}

text = json.dumps(data)
print(text)
print(type(text))    # <class 'str'>
```

Output:

```
{"name": "Asha", "age": 21, "skills": ["Python", "SQL"], "active": true, "address": null}
<class 'str'>
```

To make it neat and readable, use `indent`. We can also sort the keys.

```python
print(json.dumps(data, indent=4))
print(json.dumps(data, indent=4, sort_keys=True))
```

## Converting JSON string to Python - loads()

```python
text = '{"name": "Ravi", "age": 22, "marks": [80, 90]}'

data = json.loads(text)
print(data["name"])        # Ravi
print(data["marks"][1])    # 90
print(type(data))          # <class 'dict'>
```

## Writing JSON to a file - dump()

```python
student = {"name": "Asha", "age": 21, "city": "Pune"}

with open("student.json", "w") as f:
    json.dump(student, f, indent=4)
```

This creates a file `student.json` with the data inside.

## Reading JSON from a file - load()

```python
with open("student.json", "r") as f:
    data = json.load(f)

print(data)               # {'name': 'Asha', 'age': 21, 'city': 'Pune'}
print(data["city"])       # Pune
```

After loading, we can use it like a normal dictionary, change it, and write it back with `dump()`.

## Things to be careful about

- A tuple becomes a list after converting, because JSON has no tuple

```python
print(json.dumps((1, 2)))    # [1, 2]
```

- Dictionary keys always become strings

```python
print(json.dumps({1: "a"}))    # {"1": "a"}
```

- Some Python types can't be converted, like `set` or `datetime`, and give a `TypeError`. We have to convert them first, for example `list(my_set)`.
- If the JSON text is wrong (single quotes, missing bracket), `loads()` gives a `json.JSONDecodeError`.

```python
try:
    json.loads("{'a': 1}")        # single quotes are not valid
except json.JSONDecodeError:
    print("Invalid JSON")
```

---

# Part 2 - CSV

## What is CSV?

CSV stands for Comma Separated Values. It is a simple text format to store table data (rows and columns), where each line is one row, and the values in a row are separated by commas. Excel and Google Sheets can open and save CSV files.

Example file `students.csv`:

```
name,age,marks
Asha,21,90
Ravi,22,80
Meena,20,85
```

The first line is usually the header, which has the column names.

## The csv module

```python
import csv
```

## Reading a CSV file - csv.reader

`csv.reader` reads each row as a list of strings.

```python
import csv

with open("students.csv", "r") as f:
    reader = csv.reader(f)
    for row in reader:
        print(row)
```

Output:

```
['name', 'age', 'marks']
['Asha', '21', '90']
['Ravi', '22', '80']
['Meena', '20', '85']
```

Important point: every value comes as a string, even numbers. We have to convert them ourselves using `int()` or `float()`.

To skip the header row we use `next()`.

```python
with open("students.csv", "r") as f:
    reader = csv.reader(f)
    next(reader)                  # skips the header
    for row in reader:
        print(row[0], int(row[2]) + 5)
```

## Reading as dictionaries - csv.DictReader

`DictReader` uses the header as keys, so each row becomes a dictionary. We can access values by column name, which is easier to read than using index numbers.

```python
with open("students.csv", "r") as f:
    reader = csv.DictReader(f)
    for row in reader:
        print(row["name"], row["marks"])
```

Output:

```
Asha 90
Ravi 80
Meena 85
```

## Writing a CSV file - csv.writer

```python
with open("output.csv", "w", newline="") as f:
    writer = csv.writer(f)
    writer.writerow(["name", "age"])          # one row
    writer.writerows([["Asha", 21],           # many rows
                      ["Ravi", 22]])
```

The `newline=""` is important when writing CSV files. Without it, on Windows we may get blank lines between the rows.

## Writing dictionaries - csv.DictWriter

```python
rows = [
    {"name": "Asha", "age": 21},
    {"name": "Ravi", "age": 22}
]

with open("output.csv", "w", newline="") as f:
    writer = csv.DictWriter(f, fieldnames=["name", "age"])
    writer.writeheader()
    writer.writerows(rows)
```

## Appending and different separators

To add rows at the end of an existing file, open it with `"a"` mode.

```python
with open("output.csv", "a", newline="") as f:
    csv.writer(f).writerow(["Meena", 20])
```

Some files use another separator, like a semicolon or a tab. We can tell this using `delimiter`.

```python
reader = csv.reader(f, delimiter=";")
writer = csv.writer(f, delimiter="\t")
```

## Converting CSV to JSON

A small practical example using both modules together.

```python
import csv
import json

with open("students.csv", "r") as f:
    rows = list(csv.DictReader(f))

with open("students.json", "w") as f:
    json.dump(rows, f, indent=4)
```

## JSON vs CSV

```
JSON                                  CSV
Stores nested/complex data            Stores flat table data only
Keeps data types (numbers, bool)      Everything is text
Used mostly in APIs and web apps      Used mostly for spreadsheets and reports
Larger and more flexible              Small and simple
```

For large and serious data work, there is also a library called `pandas`, which can read and write CSV and JSON in one line. We will see it later.

## Common mistakes

- Forgetting `import json` or `import csv`
- Mixing up `dump`/`load` (files) with `dumps`/`loads` (strings)
- Using single quotes in JSON text
- Forgetting that CSV values are strings and doing maths on them directly
- Forgetting `newline=""` while writing CSV
- Opening a file in `"w"` mode, which erases the old data, when we wanted `"a"`
- Trying to convert a `set` or `datetime` to JSON directly

## Summary

- JSON is a text format for storing and exchanging structured data and looks like a Python dictionary.
- Use the `json` module: `dumps()` and `loads()` for strings, `dump()` and `load()` for files.
- `indent=4` makes JSON output neat.
- `True`, `False` and `None` become `true`, `false` and `null` in JSON. Tuples become lists.
- CSV is a simple text format for table data, with values separated by commas.
- `csv.reader` and `csv.writer` work with lists, `DictReader` and `DictWriter` work with dictionaries.
- Values read from a CSV file are always strings.
- Use `newline=""` while writing CSV files.
