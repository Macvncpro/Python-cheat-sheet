# Python-cheat-sheet
A personal documentation of all the useful python cheats I've encountered.

## Python Data Types
There's a total of 8 built-in python data types, the main ones are listed below:

|   Name   |            Data Type              |
| -------- | --------------------------------- |
| Text     | `str`                             |
| Numeric  | `int`, `float`, `complex`         |
| Sequence | `list`, `tuple`, `range`          |
| Mapping  | `dict`                            |
| Set      | `set`, `frozenset`                |
| Boolean  | `bool`                            |
| Binary   | `bytes`, `bytearray`, `memoryview`|
| None     | `NoneType`                        |

## Arithmetic Operations
Some mathematic operations that you can perform on numeric datatypes.

| Operator | Purpose                         | Example     | Result |
| -------- | ------------------------------- | ----------- | ------ |
| `+`      | Addition                        | `2 + 4`     | `6`    |
| `-`      | Subtraction                     | `10 - 2.5`  | `7.5`  |
| `*`      | Multiplication                  | `-2 * 123`  | `-246` |
| `/`      | Division (floating point result)| `9 / 2`     | `4.5`  |
| `//`     | Division (integer result)       | `9 // 2`    | `4`    |
| `%`      | Modulo                          | `9 % 2`     | `1`    |
| `**`     | Exponentiation                  | `2 ** 3`    | `8`    |

## Strings `"..."`
Strings cannot be directly modified, so editing them usually involves creating a whole new string instead.

```python
s = "Python is fun"

s.replace("Python", "Java")       # returns a new string, does NOT change "s"
print(s)                          # Python is fun

s = s.replace("Python", "Java")   # reassign variable to keep the change
print(s)                          # Java is fun

# s[0] = "J"                      # TypeError: 'str' object does not support item assignment
```

## String Slicing `[x:y:z]`
You can slice strings by specifying the start index, end index and step value separated by a colon, to return a part of the string. The first character starts from 0 and is exlusive of the end index.

```python
s = "abcdef"

s[1:4]     # "bcd"   (indices 1, 2, 3)
s[:3]      # "abc"   (start at 0 until 3)
s[3:]      # "def"   (go til the end)
s[::2]     # "ace"   (every 2nd char)
s[::-1]    # "fedcba" (reversed)
```

## Discovering methods with `dir(...)`
if there is a method you can't quite remember, you can use the `dir()` function to find out which methods are available to use on a given object.

```python
dir("this is a string")
# ['__add__', ..., 'capitalize', 'casefold', ..., 'upper', 'zfill']

dir([])
# ['__add__', ..., 'append', 'clear', 'copy', 'count', 'extend', 'index', 'insert', 'pop', 'remove', 'reverse', 'sort']
```

## Lists `[]`
A list is a collection of items declared within a single variable name. Some useful operations to a list shown below:

| Method / Function | Does                                  | Modifies original? | Returns          |
| ----------------- | ------------------------------------- | ------------------ | ---------------- |
| `list.append(x)`  | Adds `x` to the end of the list       | Yes (in-place)     | `None`           |
| `list.insert(i, x)` | Inserts `x` before index `i`        | Yes (in-place)     | `None`           |
| `list.sort(...)`  | Sorts the list in place               | Yes (in-place)     | `None`           |
| `sorted(iterable, ...)` | Returns a new sorted list       | No                 | New `list`       |

```python
nums = [3, 1, 2]

nums.append(4)          # [3, 1, 2, 4]
nums.insert(1, 99)      # [3, 99, 1, 2, 4]

new_nums = sorted(nums) # [1, 2, 3, 4, 99] (nums is unchanged)
nums.sort(reverse=True) # [99, 4, 3, 2, 1] (reverses nums)
```

## Tuples `()`
Tuples are a data structure which are similar to lists. However, they are immutable and are enclosed with the curly parentheses (optional). They are best for fixed records (coordinates, RGB values), dict keys and returning multiple values.

```python
point = (10, 20)
coords = 3, 5                 # parentheses optional (packing)
x, y = coords                 # unpacking
a, b = b, a                   # swaps variables without needing a temp variable


points = {coords: "here"}     # valid dict key (unlike lists)
# point[0] = 15               # TypeError: 'tuple' object does not support item assignment
```

## Dictionaries `{}`
Dictionaries store values in pairs, specifically key-value pairs. The keys must be immutable (unchangeable) and values can be anything (including lists or other dicts). Some iterating, updating and deleting examples are below:

```python
d = {"apina": "monkey"}
d["banaani"] = "banana"
d["apina"] = "chimp"          # overwrites existing key

print("apina" in d)           # True (checks keys, not values)
d[[1, 2]] = "bad"             # TypeError: unhashable type: 'list'
```

| Operation / Method       | Does                                |
| ------------------------ | ----------------------------------- |
| `for k in d:`            | Loops over keys                     |
| `for k, v in d.items():` | Loops over key-value pairs          |
| `for k, v in d.keys():`  | Loops over keys                     |
| `for v in d.values():`   | Loops over values                   |
| `del d[k]`               | Deletes key `k` in place            |
| `d.pop(k, default)`      | Deletes `k` and returns its value   |
| `d.clear()`              | Removes all entries                 |


## F-strings `f""`
F strings help format strings or add function values into strings. Some formatting examples are shown below:

| Pattern          | Meaning                          | Example (`x = 1/3`, `name = "Ada"`) | Result              |
| ---------------- | -------------------------------- | ----------------------------------- | ------------------- |
| `{x:.2f}`        | Fixed-point decimals             | `f"{x:.2f}"`                        | `"0.33"`            |
| `{name:15}`      | Left-align in 15-char width      | `f"{name:15}"`                      | `"Ada            "` |
| `{name:>15}`     | Right-align in 15-char width     | `f"{name:>15}"`                     | `"            Ada"` |
| `{name:^15}`     | Center in 15-char width          | `f"{name:^15}"`                     | `"      Ada      "` |

```python
name, age, city = "Larry", 48, "Palo Alto"
greeting = f"Hi {name}, you are {age}"
full = greeting + f" in {city}" # Hi Larry, you are 48 in Palo Alto

for n in ["Steve", "Jean"]:
    print(f"{n:15} | {n:>15}")

# Steve           |           Steve
# Jean            |            Jean
```

## Reading & Writing files

### Reading files
The `with open(...)` commands provides automatic opening and closing of the file, saving resources. Some examples showcased below:

```python
with open("example.txt") as file:
    for i, line in enumerate(file):
        clean = line.rstrip("\n") # strips newlines from  each line
        print(f"Line {i}: {clean}")
```

```python
text = "monkey,banana,harpsichord"
words = text.split(",")          # ['monkey', 'banana', 'harpsichord']

"  tryout  ".strip()             # 'tryout'
"  teststring  ".lstrip()        # 'teststring  '
"  teststring  ".rstrip()        # '  teststring'
```

### Writing files
Specifying an additional argument for the `open(...)` function, helps inform the code whether to read, write or append text.

| Mode           | Purpose                  | If file exists | If missing          |
| -------------- | ------------------------ | -------------- | ------------------- |
| `"r"`          | Read text                | Opens          | `FileNotFoundError` |
| `"w"`          | Write text               | Replaces       | Creates             |
| `"a"`          | Append text              | Appends        | Creates             |
| `"r+"` / `"x"` | Read/write / create-only | Error on `"x"` | Error on `"r+"`     |

```python
with open("file.txt", "r") as f:
    lines = [line.rstrip("\n") for line in f] # removes "\n" from from each line in file.txt

with open("out.txt", "w") as f:
    f.write("line 1\n")                       # writes each line and adds a new line after
```

## Error Handling
Syntax errors stop the program execution before it even starts. There are ways to predict these errors and "handle" them accordingly. Some common exceptions are shown below:

| Exception               | Typical trigger                                             |
| ----------------------- | ----------------------------------------------------------- |
| `ValueError`            | Right type, bad value (`int("abc")`, `float("1,23")`)       |
| `TypeError`             | Wrong type for operation (`len(10)`)                        |
| `IndexError`            | Out-of-range sequence index (`"abc"[5]`)                    |
| `ZeroDivisionError`     | Dividing by `0` / empty list average                        |
| `FileNotFoundError`     | Missing file path in `open()`                               |
| `PermissionError`       | Lacking read/write permissions                              |

```python
while True:
    try:
        n = int(input("Number: "))
        break
    except ValueError:
        print("Invalid integer")
# Number: abc  -> Invalid integer
# Number: 5    -> exits loop with n = 5

# You can also raise exceptions manually
if n < 0:
    raise ValueError("n must be non-negative")
```

## Handy Python features
Here are some compact syntax for conditionals, loops, empty blocks, and flexible function signatures.

```python
x, y = 4, 1 # multi-variable assignment

# if-else one liners
label = "even" if x % 2 == 0 else "odd"   # label equals "even" since x is even
y = y + 1 if x % 2 == 0 else 0            # even -> y = 2

# for else blocks
for n in [3, 5, 2, 8]:
    if n % 2 == 0:
        print(f"found {n}")               # found 2
        break
else:
    print("none found")                   # skipped on break

# default parameter, type hinting and *args
def greet(name: str = "Emily", *extra: int) -> None:
    print(name, extra)

greet()                                   # Emily () as name has placeholdertext
greet("", 1, 2)                           # converts the extra parameters into a tuple (1, 2)
```

## Class
Classes are usually PascalCase which means that all the words in the class name are written together, without spaces, and each word is capitalised (e.g `BankAccount`, `LibraryDatabase`).

### `__str__` (String Representation)
Dunder (double underscore) `str` returns the string representation of an object. The return type must be a str type or else it errors.

```python
class Rectangle:
    def __init__(self, top_left: tuple[int, int], bottom_right: tuple[int, int]):
        self.top_left = top_left
        self.bottom_right = bottom_right

    def __str__(self) -> str:
        return f"rectangle {self.top_left} ... {self.bottom_right}"

rect = Rectangle((1, 1), (4, 3))
print(rect)        # rectangle (1, 1) ... (4, 3)
```

### Encapsulation (`__attr`)
Prefixing class attributes with `__` triggers name mangling (`_ClassName__attr`), which prevents accidental name collisions (especially in subclasses via inheritance).

```python
class CreditCard:
    def __init__(self, number: str, balance: float):
        self.__number = number
        self.__balance = balance

    def balance(self) -> float:
        return self.__balance
```

| Access Modifier| Example       | Use when                                      | Why                                                                  |
| -------------- | ------------- | --------------------------------------------- | -------------------------------------------------------------------- |
| **Public**     | `self.name`   | Callers should read or change it freely       | Zero boilerplate; clear API contract                                 |
| **Protected**  | `self._name`  | Subclasses or internal helpers need it        | Signals "don't rely on this" without blocking subclasses             |
| **Private**    | `self.__name` | Base state must stay isolated from subclasses | Name-mangled (`_Class__attr`) to prevent collisions, not true privacy |

### Getters & Setters (`@property`)
`@property` and `@attr.setter` lets callers read and write an object's data with normal attribute syntax (`obj.attr`) instead of relying on methods like `obj.get_age()`. These setters also help adding, tightening or change validaton rules for specific attributes. 

```python
class Wallet:
    def __init__(self, money: float = 0.0):
        self.__money = 0.0
        self.money = money

    @property
    def money(self) -> float:
        return self.__money

    @money.setter
    def money(self, value: float) -> None:
        if value < 0:
            raise ValueError("Amount must be non-negative")
        self.__money = value
```

### Class variables & `@classmethod`
Class attributes live in the class body and are shared across all objects of the class. The `@classmethod` requires `cls` infront of it instead of `self` and can be run without an instance of the object.

```python
class SavingsAccount:
    general_rate = 0.03                                      # shared across all instances

    def __init__(self, balance: float, rate: float):
        self.balance = balance
        self.rate = rate

    @property
    def total_interest(self) -> float:
        return self.rate + type(self).general_rate

    @classmethod
    def from_percent(cls, balance: float, rate_pct: float):
        return cls(balance, rate_pct / 100)

acc = SavingsAccount.from_percent(1000, 5)
SavingsAccount.general_rate = 0.10                           # updates total_interest for all instances
```

### Inheritance
Inheritance lets a child class reuse a parent class's attributes and methods so you don't duplicate logic. You can use `super()` to reuse the parent class methods instead of rewriting them.

```python
class BonusCard:
    def __init__(self):
        self.total = 0.0

    def calculate_bonus(self) -> float:
        return self.total * 0.05

class PlatinumCard(BonusCard):
    def __init__(self, tier_note: str = ""):
        super().__init__()                      # runs BonusCard.__init__ so self.total exists
        self.tier_note = tier_note              # PlatinumCard specific attributes

    def calculate_bonus(self) -> float:
        return super().calculate_bonus() * 1.05 # overrides base clas calcluate_bonus and adds 5%
```

### Operator Overloading
Python contains built in methods for working with standard arithmetic and comparison operators. We can write special methods in classes to allow certain operators to work on self-defined class objects. It is not necessary to use all of these operators at once, however, for each specific use-case it may be beneficial. The table below has some examples:

| Operator | Traditional meaning       | Name of method                |
| -------- | ------------------------- | ----------------------------- |
| `<`      | Less than                 | `__lt__(self, another)`       |
| `>`      | Greater than              | `__gt__(self, another)`       |
| `==`     | Equal to                  | `__eq__(self, another)`       |
| `!=`     | Not equal to              | `__ne__(self, another)`       |
| `<=`     | Less than or equal to     | `__le__(self, another)`       |
| `>=`     | Greater than or equal to  | `__ge__(self, another)`       |
| `+`      | Addition                  | `__add__(self, another)`      |
| `-`      | Subtraction               | `__sub__(self, another)`      |
| `*`      | Multiplication            | `__mul__(self, another)`      |
| `/`      | Division (floating point) | `__truediv__(self, another)`  |
| `//`     | Division (integer)        | `__floordiv__(self, another)` |
| `str()`  | String representation     | `__str__(self)`               |
| `repr()` | Debug representation      | `__repr__(self)`              |
| `iter()` | Iterator initialization   | `__iter__(self)`              |
| `next()` | Next item in iteration    | `__next__(self)`              |

### List Comprehension
List comprehension allows for concise single line list construction by combining mapping and filtering functions.

```python
numbers = [1, 2, 3, 6, 5, 4, 7]

# Map
strings = [str(n) for n in numbers]                           # ["1", "2", "3", "6", "5", "4", "7"]

# Filter (at the end; shortens the list)
even_x10 = [n * 10 for n in numbers if n % 2 == 0]            # [20, 60, 40]

# Conditional value (ternary before `for`; preserves length)
abs_vals = [n if n >= 0 else -n for n in numbers]             # [1, 3, 45, 110, 2, 9, 11]

# Filter + map into tuples
pairs = [(n, fn(n)) for n in numbers if n > 0 and n % 2 == 0] # [(2, fn(2)), (4, fn(4)), (6, fn(6))]
```