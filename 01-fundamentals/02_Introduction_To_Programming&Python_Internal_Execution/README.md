
<div align="center">

<sub><strong>0 1 &nbsp; · &nbsp; F U N D A M E N T A L S</strong></sub>

# 🧠 Introduction to Programming & Python Internal Execution

**What a computer does. What a program is. What Python does with your code before it runs.**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![CPython](https://img.shields.io/badge/CPython_Internals-7C3AED?style=for-the-badge)

</div>

---

## Overview

Before writing real Python, it helps to understand what is underneath it. This module starts with how a computer works and why programming languages exist, then follows a single line of Python through every stage inside CPython: **source code → tokens → AST → bytecode → Python Virtual Machine → CPU**.

## Files in this module

| # | Notebook | What it covers |
| :-: | :--- | :--- |
| 1 | [`1_Introduction_to_Programming.ipynb`](1_Introduction_to_Programming.ipynb) | How a computer works, what a program is, how to read error messages, why programming languages exist, compiler vs. interpreter, and why Python |
| 2 | [`2_python_execution_model.ipynb`](2_python_execution_model.ipynb) | Is Python compiled or interpreted? What gets installed with Python, and the four stages of execution: tokenization, parsing (AST), bytecode compilation, and the PVM |

**Suggested order:** run notebook 1 first, then notebook 2. Run the cells from top to bottom.

## What you'll learn

**Part 1: Introduction to Programming**
- The four jobs of every computer: **input, process, output, store**
- CPU, RAM, and storage explained with a kitchen analogy (chef, countertop, fridge)
- Why everything inside a computer is **0s and 1s**: bits, bytes, and character codes
- What a program is, and the three rules computers follow: **order matters**, **exact means exact**, and **it does what you wrote, not what you meant**
- Bugs, debugging, and how to read an error message (`NameError`, `ZeroDivisionError`)
- Machine code, high-level languages, and **abstraction**
- **Compiler vs. interpreter**, and why Python is easy to start with

**Part 2: The Python Execution Model**
- Compiled vs. interpreted languages, explained as a conversation (C, Java, Python)
- Learning by debugging: why a `SyntaxError` is reported **before** any line runs, but a `ZeroDivisionError` only appears **at runtime**
- What gets installed with Python: the CPython interpreter, the standard library, and the bytecode compiler (`.pyc` files in `__pycache__`)
- The stages of execution:

| Stage | Phase | Output |
| :--- | :--- | :--- |
| 1. Lexical analysis | Scanning | **Tokens**: `x`, `=`, `5`, `+`, `3` |
| 2. Syntax analysis | Parsing | **Abstract Syntax Tree (AST)** |
| 3. Bytecode compilation | Compiling | **Bytecode** (`.pyc`) |
| 4. Execution | Running | **PVM** runs bytecode → CPU executes machine instructions |

- Seeing real bytecode with `compile()` and the `dis` module
- What the PVM also handles: memory, garbage collection, and the GIL

## Try it yourself

```python
import dis

code_obj = compile("x = a + b", "", "exec")
dis.dis(code_obj)
```

This prints the bytecode instructions (`LOAD_NAME`, `BINARY_OP`, `STORE_NAME` …) that the PVM actually runs.

## Key takeaway

> **Python is an interpreted, high-level language, but CPython also compiles.** Your code is first checked and turned into bytecode, and only then executed by the Python Virtual Machine. That's why syntax errors are caught before anything runs, and other errors are caught only while the program is running.

## Check yourself

Notebook 1 ends with quiz questions and hands-on exercises, with hidden answers. Try them before opening the solutions.

## Resources

- [Internal working of Python (GeeksforGeeks)](https://www.geeksforgeeks.org/internal-working-of-python/)
- [Python is a compiled language (Eddie Antonio Santos)](https://eddieantonio.ca/blog/2023/10/25/python-is-a-compiled-language/)
- [`dis`: Disassembler for Python bytecode](https://docs.python.org/3/library/dis.html)
- [`ast`: Abstract Syntax Trees](https://docs.python.org/3/library/ast.html)

---

<div align="center">

<sub>⬅ [Previous: Anaconda Installation & Virtual Environment Setup](../01_Anaconda_Installation%2BVirtual_Enviroment_Setup/) · [Main README](../../README.md) · BVSS AI Systems</sub>

</div>
