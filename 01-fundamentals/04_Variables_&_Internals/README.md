
<div align="center">

<sub><strong>0 1 &nbsp; · &nbsp; F U N D A M E N T A L S</strong></sub>

# 📦 Variables & Internals

**A variable is a name, not a box. Learn what it points to and where that object lives.**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![CPython](https://img.shields.io/badge/Memory_Internals-7C3AED?style=for-the-badge)

</div>

---

## Overview

In Python, variables don't store values. They are **names bound to objects** in memory. This module starts with the everyday use of variables, then goes underneath: object identity, `is` vs `==`, mutable vs immutable objects, the stack and the heap, reference counting, garbage collection, and the CPython optimisations that make `a is b` behave in surprising ways.

```
  a ──┐
      ├──►  [ 100 ]   ← one int object in memory, two names
  b ──┘
```

## Files in this module

| # | Notebook | What it covers |
| :-: | :--- | :--- |
| 1 | [`Variables.ipynb`](Variables.ipynb) | What a variable is, everything is an object, assignment, dynamic typing, naming rules, multiple assignment, swapping, unpacking with `*`, `id()` and `is`, mutable vs. immutable, `del`, and common errors |
| 2 | [`is_trap&varibales _memory_internals.ipynb`](is_trap%26varibales%20_memory_internals.ipynb) | Objects in memory, the integer interning trap, stack vs. heap, namespaces and frames, pass by object reference, reference counting and garbage collection, CPython memory optimisations, and measuring memory |

**Suggested order:** notebook 1 first for the fundamentals, then notebook 2 for the internals.

## What you'll learn

**Part 1: Variables**
- A variable is a **label** on an object: every object has an **identity, a type, and a value**
- Assignment with `=` (and why it isn't `==`); no type declarations needed
- **Dynamic typing** (the type belongs to the value) and **strong typing** (`"5" + 5` → `TypeError`)
- Naming rules and case sensitivity (`age`, `Age`, `AGE` are three variables)
- Multiple assignment, the Pythonic swap `a, b = b, a`, and unpacking with `*`
- `id()`, `is` vs. `==`
- **Mutable vs. immutable** objects, and why `list2 = list1` is not a copy
- Removing names with `del`
- Common errors: `NameError`, `SyntaxError`, `TypeError`, `ValueError`

**Part 2: Memory internals**
- No primitives: even `42` is a full object (`sys.getsizeof(42)` → 28 bytes)
- **The `is` trap:** CPython caches integers from **-5 to 256**, so `100 is 100` is `True` but `1000 is 1000` can be `False`
- When `is` is the right choice: `None`, `True` / `False`, and type identity
- **Stack vs. heap:** names and frames on the stack, objects on the heap
- Namespaces, frames, and the call stack
- `a = a + [30]` (new list) vs. `a += [30]` (modifies the same list)
- **Pass by object reference:** why functions can change your list but not your integer
- How Python frees memory: **reference counting** (`sys.getrefcount`) and the **garbage collector** for reference cycles
- CPython optimisations: small integer caching, string interning, and `pymalloc`
- Python vs. C memory, side by side

## Quick reference

| Concept | Remember |
| :--- | :--- |
| `==` | Same **value**? |
| `is` | Same **object**? Use it for `None` checks |
| Immutable | `int`, `float`, `bool`, `str`, `tuple`, `frozenset` |
| Mutable | `list`, `dict`, `set` |
| `b = a` | Two names, **one** object, not a copy |
| `a = a + x` | Creates a **new** object |
| `a += x` | Changes a mutable object **in place** |
| `del name` | Removes the **name**; the object is freed when no references remain |

```python
a = [10, 20]
b = a
a += [30]
print(a, b)        # [10, 20, 30] [10, 20, 30]  → same list

a = [10, 20]
b = a
a = a + [30]
print(a, b)        # [10, 20, 30] [10, 20]      → a now points to a new list
```

## Key takeaway

> **Names point to objects; objects live in memory.** Use `==` to compare values and `is` only for identity checks like `is None`. Copying a reference is not copying the data, and that one idea explains most "strange" behaviour with lists and functions in Python.

## Practice

Notebook 2 ends with practice exercises on references, mutability, and memory. Predict each output before you run it.

## Resources

- [Python docs: Data model (objects, values, and types)](https://docs.python.org/3/reference/datamodel.html#objects-values-and-types)
- [Python docs: Naming and binding](https://docs.python.org/3/reference/executionmodel.html#naming-and-binding)
- [Python docs: `sys.getrefcount` and `sys.getsizeof`](https://docs.python.org/3/library/sys.html)
- [Python docs: `gc`, the garbage collector interface](https://docs.python.org/3/library/gc.html)
- [Python docs: Memory management](https://docs.python.org/3/c-api/memory.html)

---

<div align="center">

<sub>⬅ [Previous: Python Basic Foundations](../03_Python_Basic_Foundations/) · [Main README](../../README.md) · BVSS AI Systems</sub>

</div>
