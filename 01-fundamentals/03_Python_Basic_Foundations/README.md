
<div align="center">

<sub><strong>0 1 &nbsp; · &nbsp; F U N D A M E N T A L S</strong></sub>

# 🔤 Python Basic Foundations

**Name things well. Explain your code. Control what gets printed.**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![PEP 8](https://img.shields.io/badge/PEP_8-F7C948?style=for-the-badge)

</div>

---

## Overview

This module covers the small building blocks that appear in every Python program: how to **name** things (identifiers and naming conventions), the **values** written directly in code (literals), how to **document** code (comments and docstrings), and how to **display** output precisely with `print()` and escape sequences.

## Files in this module

| Notebook | What it covers |
| :--- | :--- |
| [`Identifiers_Comments_print_escchar.ipynb`](Identifiers_Comments_print_escchar.ipynb) | Identifiers and naming rules, naming conventions, constants, literals, strings, comments and docstrings, built-in functions, `print()` with `sep` and `end`, and escape sequences |

## What you'll learn

**1. Identifiers**
- What an identifier is: the name for a variable, function, class, or module
- The naming rules, each shown with an error and a fix:

| Rule | ❌ Invalid | ✅ Valid |
| :--- | :--- | :--- |
| Only letters, digits, and `_` | `ca$h` | `cash` |
| Can't start with a digit | `123total` | `total123` |
| Can't be a keyword | `if = 100` | `if_value = 100` |
| Case-sensitive | `cost` and `Cost` are **different** names | |

- Listing every reserved word with `keyword.kwlist`

**2. Naming conventions (PEP 8)**

| Style | Example | Used for |
| :--- | :--- | :--- |
| `snake_case` | `student_name` | Variables, functions, modules |
| `PascalCase` | `BankAccount` | Classes |
| `UPPER_CASE` | `MAX_SIZE` | Constants |
| `_leading_underscore` | `_balance` | Internal use |
| `__double_leading` | `__password` | Name mangling |
| `__dunder__` | `__init__` | Special (magic) methods |
| `camelCase` | `studentName` | Common in Java/JavaScript, not recommended in Python |

**3. Constants and literals**
- Why Python has no true constants, only a naming convention (`PI`, `MAX`)
- Literal types: integer, float, string, boolean, `None`, list, tuple, set, dictionary
- Identifier vs. literal: a **name** vs. a **value**
- String literals with single, double, and triple quotes

**4. Comments and docstrings**
- Single-line and inline comments with `#`
- Commenting out code
- Docstrings for documenting functions, classes, and modules

**5. Built-in functions and `print()`**
- What built-in functions are and why they're useful
- Printing single values, multiple arguments, and empty lines
- Exploring a function with `help(print)`
- Controlling output with the `sep` and `end` parameters

**6. Escape sequences**

| Sequence | Meaning |
| :--- | :--- |
| `\n` | New line |
| `\t` | Tab |
| `\\` | Backslash |
| `\'` / `\"` | Quote inside a string |
| `\b` | Backspace |
| `\r` | Carriage return |

## Quick reference

```python
# Naming
student_name = "Sai"        # variable  → snake_case
MAX_SIZE = 100              # constant  → UPPER_CASE

# print() parameters
print("A", "B", "C", sep="--")      # A--B--C
print("Hello", end=" ")             # no new line at the end
print("World")                      # Hello World

# Escape sequences
print("Line 1\nLine 2")
print("Name:\tSai")
print("C:\\Users\\Documents")
```

## Key takeaway

> **Clear names and clear output are the start of readable code.** Follow PEP 8 naming, comment the *why* and not the *what*, and use `sep`, `end`, and escape sequences to control exactly what your program prints.

## Resources

- [PEP 8: Naming Conventions](https://peps.python.org/pep-0008/#naming-conventions)
- [PEP 257: Docstring Conventions](https://peps.python.org/pep-0257/)
- [Python docs: Identifiers and keywords](https://docs.python.org/3/reference/lexical_analysis.html#identifiers)
- [Python docs: Built-in functions](https://docs.python.org/3/library/functions.html)
- [Python docs: String and bytes literals (escape sequences)](https://docs.python.org/3/reference/lexical_analysis.html#string-and-bytes-literals)

---

<div align="center">

<sub>⬅ [Previous: Introduction to Programming & Python Internal Execution](../02_Introduction_To_Programming%26Python_Internal_Execution/) · [Main README](../../README.md) · BVSS AI Systems</sub>

</div>
