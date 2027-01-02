# Day 22 - Date and Time in Python

## Why do we need date and time?

Many programs need to work with dates and times, like showing the current date, calculating someone's age, finding how many days are left for an exam, adding a timestamp to a log, or measuring how long a program takes to run. Python has three built-in modules for this:

- `datetime`, the main module for dates and times
- `time`, for working with seconds, delays and timing
- `calendar`, for working with calendars (leap year, month layout)

```python
import datetime
import time
import calendar
```

# Part 1 - The datetime module

The `datetime` module has four main classes:

```
date        only the date      (year, month, day)
time        only the time      (hour, minute, second, microsecond)
datetime    date and time together
timedelta   a duration, the difference between two dates or times
```

```python
from datetime import date, time, datetime, timedelta
```

## Getting the current date and time

```python
today = date.today()
now = datetime.now()

print(today)    # 2027-01-02   (example)
print(now)      # 2027-01-02 14:30:45.123456   (example)
```

The output will be different every time, because it shows the real current date and time.

## Creating our own date and time

```python
d = date(2026, 12, 25)
t = time(14, 30)
dt = datetime(2026, 12, 25, 18, 30, 45)

print(d)     # 2026-12-25
print(t)     # 14:30:00
print(dt)    # 2026-12-25 18:30:45
```

The order is always year, month, day, then hour, minute, second. An invalid value like month 13 gives a `ValueError`.

## Getting the parts

```python
dt = datetime(2026, 12, 25, 18, 30, 45)

print(dt.year)        # 2026
print(dt.month)       # 12
print(dt.day)         # 25
print(dt.hour)        # 18
print(dt.minute)      # 30
print(dt.second)      # 45
print(dt.date())      # 2026-12-25
print(dt.time())      # 18:30:45
```

## Day of the week

```python
d = date(2026, 12, 25)

print(d.weekday())       # 4   (Monday is 0, Sunday is 6)
print(d.isoweekday())    # 5   (Monday is 1, Sunday is 7)
print(d.strftime("%A"))  # Friday
```

## Formatting dates - strftime()

`strftime()` (string format time) converts a date or datetime into a string in any format we want.

```python
dt = datetime(2026, 12, 25, 18, 30, 45)

print(dt.strftime("%d-%m-%Y"))      # 25-12-2026
print(dt.strftime("%d %B %Y"))      # 25 December 2026
print(dt.strftime("%A, %d %b"))     # Friday, 25 Dec
print(dt.strftime("%H:%M:%S"))      # 18:30:45
print(dt.strftime("%I:%M %p"))      # 06:30 PM
```

Common format codes:

```
%d   day (01-31)              %m   month number (01-12)
%Y   year, 4 digit (2026)     %y   year, 2 digit (26)
%B   month name (December)    %b   short month name (Dec)
%A   weekday name (Friday)    %a   short weekday (Fri)
%H   hour, 24 hour (18)       %I   hour, 12 hour (06)
%M   minute                   %S   second
%p   AM or PM                 %j   day of the year (359)
```

## Converting a string to a date - strptime()

`strptime()` (string parse time) does the opposite. It reads a string and converts it into a datetime object. We have to tell it the format of the string.

```python
text = "25-12-2026"
dt = datetime.strptime(text, "%d-%m-%Y")

print(dt)          # 2026-12-25 00:00:00
print(dt.year)     # 2026
```

If the string doesn't match the format, we get a `ValueError`. An easy way to remember: `strftime` goes from a date to a string, and `strptime` goes from a string to a date.

## timedelta - adding and subtracting time

A `timedelta` represents a length of time. We can add it to or subtract it from dates.

```python
d = date(2026, 12, 25)

print(d + timedelta(days=10))      # 2027-01-04
print(d - timedelta(days=30))      # 2026-11-25
print(d + timedelta(weeks=2))      # 2027-01-08
```

It works with datetime also, and supports `days`, `seconds`, `minutes`, `hours` and `weeks`.

```python
now = datetime(2026, 12, 25, 10, 0)
print(now + timedelta(hours=5, minutes=30))    # 2026-12-25 15:30:00
```

There is no `months` or `years` in `timedelta`, because months have different lengths. For that, we can use `replace()` or a library like `dateutil`.

## Difference between two dates

Subtracting two dates gives a `timedelta`.

```python
d1 = date(2026, 12, 25)
d2 = date(2027, 1, 1)

diff = d2 - d1
print(diff)              # 7 days, 0:00:00
print(diff.days)         # 7

gap = timedelta(hours=5, minutes=30)
print(gap.total_seconds())    # 19800.0
```

`.days` gives only the whole days, and `total_seconds()` gives the full duration in seconds.

## Comparing dates

Dates can be compared with the normal operators.

```python
print(date(2026, 1, 1) < date(2026, 6, 1))     # True
print(date(2026, 1, 1) == date(2026, 1, 1))    # True
```

## Changing a part - replace()

Dates are immutable, so `replace()` gives a new date with the changed part.

```python
d = date(2026, 12, 25)
print(d.replace(year=2027))     # 2027-12-25
```

## Combining a date and a time

```python
d = date(2026, 12, 25)
t = time(9, 0)

print(datetime.combine(d, t))    # 2026-12-25 09:00:00
```

## Example - calculating age

```python
birth = date(2000, 5, 15)
today = date(2027, 1, 2)

age = today.year - birth.year
if (today.month, today.day) < (birth.month, birth.day):
    age -= 1

print(age)    # 26
```

The `if` checks whether the birthday has already come this year. If not, we subtract 1.

## Example - days left for an event

```python
exam = date(2027, 3, 10)
today = date.today()

print("Days left:", (exam - today).days)
```

## Timestamps

A timestamp is the number of seconds that have passed since 1 January 1970 (called the Unix epoch). Computers use it a lot to store time.

```python
now = datetime.now()

ts = now.timestamp()
print(ts)                                # 1798876245.123456 (example)
print(datetime.fromtimestamp(ts))        # back to a datetime
```

## Time zones

A datetime without any time zone information is called naive. One with a time zone is called aware. By default `datetime.now()` is naive.

```python
from datetime import timezone

utc_now = datetime.now(timezone.utc)
print(utc_now)     # 2027-01-02 09:00:45+00:00   (example)

ist = timezone(timedelta(hours=5, minutes=30))
print(datetime.now(ist))
```

In Python 3.9 and above, the `zoneinfo` module lets us use named zones.

```python
from zoneinfo import ZoneInfo

print(datetime.now(ZoneInfo("Asia/Kolkata")))
print(datetime.now(ZoneInfo("America/New_York")))
```

We can't compare or subtract a naive and an aware datetime, it gives a `TypeError`. Use both of the same kind.

---

# Part 2 - The time module

This module works with time as plain seconds. Here are the most used functions.

```python
import time

print(time.time())      # seconds since 1970, as a float
print(time.ctime())     # a readable string like 'Sat Jan  2 14:30:45 2027'

time.sleep(2)           # pauses the program for 2 seconds
print("Done waiting")
```

`time.sleep()` is often used to add a delay, like in a loop that checks something every few seconds.

## Measuring how long code takes

```python
import time

start = time.perf_counter()

total = 0
for i in range(1_000_000):
    total += i

end = time.perf_counter()
print(f"Took {end - start:.4f} seconds")
```

`perf_counter()` is more accurate than `time.time()` for measuring short durations.

---

# Part 3 - The calendar module

```python
import calendar

print(calendar.isleap(2028))            # True
print(calendar.monthrange(2026, 2))     # (6, 28)
print(calendar.month(2026, 12))
```

- `isleap()` tells if a year is a leap year
- `monthrange(year, month)` gives a pair, the weekday of the 1st day (Monday is 0) and the number of days in that month. Here Feb 2026 starts on Sunday (6) and has 28 days
- `calendar.month()` prints a month calendar as text

Output of the last line:

```
   December 2026
Mo Tu We Th Fr Sa Su
    1  2  3  4  5  6
 7  8  9 10 11 12 13
14 15 16 17 18 19 20
21 22 23 24 25 26 27
28 29 30 31
```

## Common mistakes

- Mixing up `strftime()` (date to string) and `strptime()` (string to date)
- Using the wrong format code, like `%m` (month) instead of `%M` (minute), or `%Y` vs `%y`
- Trying to add a string to a date without converting it first
- Expecting `timedelta` to have `months` or `years`
- Subtracting a naive and an aware datetime
- Forgetting that `.days` of a timedelta ignores the extra hours and seconds
- Naming our own file `datetime.py` or `time.py`, which breaks the import of the real module
- Using `time.sleep()` with a big number and thinking the program is stuck

## Summary

- The `datetime` module has `date`, `time`, `datetime` and `timedelta`.
- `date.today()` and `datetime.now()` give the current date and time.
- `strftime()` formats a date as a string, and `strptime()` reads a string into a date.
- `timedelta` is used to add or subtract time and to find the difference between two dates.
- A timestamp is the number of seconds since 1 January 1970.
- Naive datetimes have no time zone, aware ones do. Use `timezone` or `zoneinfo` for zones.
- The `time` module has `time()`, `sleep()` and `perf_counter()` for delays and timing.
- The `calendar` module has `isleap()`, `monthrange()` and `month()`.
