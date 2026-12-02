
<div align="center">

<sub><strong>0 1 &nbsp; · &nbsp; F U N D A M E N T A L S</strong></sub>

# 🧮 Data Types & Type Conversions

**Know what a value is, what you can do with it, and how to turn it into something else.**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Types](https://img.shields.io/badge/Type_System-7C3AED?style=for-the-badge)

</div>

---

## Overview

A data type tells Python **what kind of value** something is, **how it's stored**, and **which operations** it supports. That's why `10 + 5` adds, `"Hi" + "there"` joins, and `10 + "5"` fails. This module walks through every built-in type, compares the collection types side by side, explains surprises like `0.1 + 0.2`, and ends with implicit and explicit type conversion.

## Files in this module

| Notebook | What it covers |
| :--- | :--- |
| [`Datatypes_&_Type_Conversions .ipynb`](Datatypes_%26_Type_Conversions%20.ipynb) | Built-in data types, `type()` and `isinstance()`, numeric types and number systems, float precision, truthy/falsy values, strings, sequences, dicts, sets, `None`, a comparison of collections, and type conversion |

## What you'll learn

**1. Data type basics**
- Why the same operator (`+`, `*`) behaves differently for different types
- Every value is an object, and **the type belongs to the object, not the variable**
- Checking types with `type()`, and with `isinstance()`, which is preferred in real code

**2. Built-in types at a glance**

| Category | Types | Mutable? |
| :--- | :--- | :-: |
| Numeric | `int`, `float`, `complex` | ❌ |
| Boolean | `bool` | ❌ |
| Text | `str` | ❌ |
| Sequence | `list` · `tuple`, `range` | ✅ · ❌ |
| Mapping | `dict` | ✅ |
| Set | `set` · `frozenset` | ✅ · ❌ |
| None | `NoneType` | ❌ |

**3. Numeric types in depth**
- `int` has **no size limit**, and `1_000_000` is valid for readability
- Number systems: decimal, binary `0b`, octal `0o`, hexadecimal `0x`, and converting with `bin()`, `oct()`, `hex()`
- **Representation ≠ storage:** `25`, `0b11001`, `0o31`, and `0x19` all become the same `int` object
- `float`, scientific notation, and **why `0.1 + 0.2` gives `0.30000000000000004`** (IEEE 754)
- `complex` numbers and their `.real` / `.imag` parts

**4. Booleans and truthiness**
- `bool` is a subtype of `int` (`True + True == 2`)
- **Falsy values:** `False`, `None`, `0`, `0.0`, `""`, `[]`, `()`, `{}`, `set()`. Everything else is truthy, even `" "` and `[0]`

**5. Strings, sequences, mappings, and sets**
- Strings: quotes, indexing, slicing, immutability, and f-strings
- `list` (changeable), `tuple` (fixed, and why `(5,)` needs a comma), `range` (memory-efficient)
- `dict`: key–value pairs, `.get()` for safe lookups, insertion order (3.7+)
- `set` (unique items, union, intersection, difference) and `frozenset`
- The `{}` trap: it creates an empty **dict**, not a set
- `None`, and why a function without `return` gives back `None`

**6. Comparing the collection types**

| Type | Ordered | Indexed | Duplicates | Mutable |
| :--- | :-: | :-: | :-: | :-: |
| `str` | ✅ | ✅ | ✅ | ❌ |
| `list` | ✅ | ✅ | ✅ | ✅ |
| `tuple` | ✅ | ✅ | ✅ | ❌ |
| `range` | ✅ | ✅ | ❌ | ❌ |
| `dict` | ✅ | by key | keys ❌ | ✅ |
| `set` | ❌ | ❌ | ❌ | ✅ |
| `frozenset` | ❌ | ❌ | ❌ | ❌ |

**7. Type conversion**
- **Implicit:** Python promotes automatically (`int` + `float` → `float`)
- **Explicit:** `int()`, `float()`, `str()`, `bool()`, `list()`, `tuple()`, `set()`, `dict()`
- `int(3.9)` → `3`: it **cuts off** the decimal instead of rounding
- Conversions that fail (`int("hello")`, `int("3.5")`) and how to work around them
- **`input()` always returns a string**, so convert before doing maths

## Quick reference

```python
# Checking types
isinstance(10, (int, float))     # True

# Number systems
25 == 0b11001 == 0o31 == 0x19    # True

# Conversions
int("42")          # 42
int(3.9)           # 3   (truncates)
int(float("3.5"))  # 3
str(100)           # '100'
list("ABC")        # ['A', 'B', 'C']
set([1, 1, 2])     # {1, 2}

# Empty values
empty_set  = set()   # NOT {}
empty_dict = {}

# User input is always text
age = int(input("Age: "))
```

## Key takeaway

> **The type decides what a value can do.** Check types with `isinstance()`, remember which types are mutable, watch out for float precision and the `{}` trap, and always convert `input()` before using it as a number.

## Resources

- [Python docs: Built-in types](https://docs.python.org/3/library/stdtypes.html)
- [Python docs: Built-in functions (`int`, `float`, `str`, `isinstance` …)](https://docs.python.org/3/library/functions.html)
- [Python docs: Floating-point arithmetic, issues and limitations](https://docs.python.org/3/tutorial/floatingpoint.html)
- [Python docs: Truth value testing](https://docs.python.org/3/library/stdtypes.html#truth-value-testing)

---

<div align="center">

<sub>⬅ [Previous: Variables & Internals](../04_Variables_%26_Internals/) · [Main README](../../README.md) · BVSS AI Systems</sub>

</div>
