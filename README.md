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

## Strings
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
Tuples is a data structure which is similar to lists. However, they are immutable and are enclosed with the curly parentheses (optional). They are best for fixed records (coordinates, RGB values), dict keys and returning multiple values.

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
d[[1, 2]] = "bad"           # TypeError: unhashable type: 'list'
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