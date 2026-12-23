<div align="center">

# 🐍 Python Full Course: Notes

**Beginner-friendly Python notes, from your first `print()` to Object-Oriented Programming.**

Every part of the video course has one clear, example-first markdown file.

<a href="https://www.youtube.com/watch?v=56txOonS3xQ&list=PLADwcJfRlKGw">
  <img src="https://img.youtube.com/vi/56txOonS3xQ/maxresdefault.jpg" alt="Watch the Python Full Course on YouTube" width="720">
</a>

**▶️ [Watch the full course on YouTube](https://www.youtube.com/watch?v=56txOonS3xQ&list=PLADwcJfRlKGw)**

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Parts](https://img.shields.io/badge/Parts-20-success)
![Level](https://img.shields.io/badge/Level-Beginner-orange)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

</div>

---

## 📑 Table of Contents

- [Who This Is For](#-who-this-is-for)
- [Course Contents](#course-contents)
- [Getting Started](#-getting-started)
- [How to Use These Notes](#-how-to-use-these-notes)
- [Repository Structure](#-repository-structure)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🎯 Who This Is For

- Complete beginners with no programming experience
- Students preparing for Python interviews
- Developers from other languages who want a quick, practical Python refresher

Each note follows the same pattern: **code first, short explanation, practice question, quick revision, interview questions.**

---

## Course Contents

### 🧱 Module 1: Python Basics

| Part | Topic | What You Learn |
|:---:|---|---|
| 01 | [Introduction to Python](notes/01-introduction-to-python.md) | What Python is, setup with VS Code, first program, comments, bytecode and the PVM |
| 02 | [Variables & Data Types](notes/02-variables-and-data-types.md) | Variables, naming rules, dynamic typing, `int` `float` `bool` `str` `None`, mutable vs immutable |
| 03 | [Type Conversion & User Input](notes/03-type-conversion-and-user-input.md) | `int()` `float()` `str()` `bool()`, truthy and falsy, `input()`, `split()` and `map()` |

### 🔀 Module 2: Operators & Control Flow

| Part | Topic | What You Learn |
|:---:|---|---|
| 04 | [Operators](notes/04-operators.md) | Arithmetic, assignment, comparison, logical operators, short-circuiting, precedence |
| 05 | [Conditional Statements](notes/05-conditional-statements.md) | `if` / `elif` / `else`, nested conditions, ternary operator |
| 06 | [Loops](notes/06-loops.md) | `for`, `while`, `range()`, nested loops and patterns, `break` / `continue` / `pass` |

### 📦 Module 3: Strings & Collections

| Part | Topic | What You Learn |
|:---:|---|---|
| 07 | [Strings](notes/07-strings.md) | Indexing, slicing, string methods, `split()` / `join()`, f-strings |
| 08 | [Lists](notes/08-lists.md) | List methods, `sort()` vs `sorted()`, copying, list comprehension |
| 09 | [Tuples](notes/09-tuples.md) | Immutability, unpacking, `*rest`, tuple vs list |
| 10 | [Sets](notes/10-sets.md) | Unique values, set operations, subset / superset, `frozenset` |
| 11 | [Dictionaries](notes/11-dictionaries.md) | `get()`, `update()`, looping with `items()`, nested dicts, dict comprehension |
| 12 | [Interview Questions on Collections](notes/12-interview-questions-on-collections.md) | Frequency count, anagrams, grouping, Two Sum and more |

### ⚙️ Module 4: Functions & Modules

| Part | Topic | What You Learn |
|:---:|---|---|
| 13 | [Functions](notes/13-functions.md) | `return` vs `print`, default args, `*args`, `**kwargs`, recursion |
| 14 | [Scope & Lambda](notes/14-scope-and-lambda.md) | LEGB rule, `global` / `nonlocal`, `lambda`, `map()`, `filter()` |
| 15 | [Modules](notes/15-modules.md) | Your own modules, `__name__ == "__main__"`, `math` `random` `datetime` `os` |
| 16 | [Packages, pip & Virtual Environment](notes/16-packages-pip-and-virtual-environment.md) | Packages, `pip`, `requirements.txt`, `venv` |

### 🛡️ Module 5: Files & Errors

| Part | Topic | What You Learn |
|:---:|---|---|
| 17 | [File Handling](notes/17-file-handling.md) | `open()` modes, `with`, reading and writing, JSON |
| 18 | [Exception Handling](notes/18-exception-handling.md) | `try` / `except` / `else` / `finally`, `raise`, custom exceptions |

### 🏗️ Module 6: Object-Oriented Programming

| Part | Topic | What You Learn |
|:---:|---|---|
| 19 | [Classes & Objects](notes/19-classes-and-objects.md) | Class vs object, `__init__`, `self`, methods, list of objects |
| 20 | [Variables & Methods](notes/20-variables-and-methods.md) | Instance vs class variables, instance methods, `@classmethod`, `@staticmethod` |

> 🚧 More OOP parts are on the way. Star or watch the repo to get updates.

---

## 🚀 Getting Started

**1. Install Python 3** from [python.org/downloads](https://www.python.org/downloads/).
On Windows, tick **"Add Python to PATH"** during installation.

```bash
python --version      # Windows
python3 --version     # macOS / Linux
```

**2. Install VS Code** from [code.visualstudio.com](https://code.visualstudio.com/) and add the **Python** extension by Microsoft.
Pick your interpreter with `Ctrl + Shift + P` / `Cmd + Shift + P` → *Python: Select Interpreter*.

**3. Clone this repo and run the practice file**

```bash
git clone https://github.com/vivekpandey76/python-full-course.git
cd python-full-course
python3 main.py       # use `python` on Windows
```

> Parts 1 to 15 need no external libraries. From Part 16 on, create a virtual environment first ([see Part 16](notes/16-packages-pip-and-virtual-environment.md)).

---

## 📖 How to Use These Notes

1. **Watch** the part on YouTube.
2. **Read** the matching note in [`notes/`](notes/).
3. **Type** every example yourself in `main.py`. Do not copy-paste; typing is how it sticks.
4. **Solve** the practice questions and homework before moving on.
5. **Revise** with the *Quick Revision* and *Interview Questions* sections.

Every note has **Previous / Next** links at the bottom, so you can read the course straight through.

---

## 🗂️ Repository Structure

```
python-full-course/
├── notes/                  # One markdown file per part, numbered 01 to 20
│   ├── 01-introduction-to-python.md
│   ├── ...
│   └── 20-variables-and-methods.md
├── main.py                 # Practice code for the current part
├── notes.txt               # Rough notes for the part being recorded
├── LICENSE
└── README.md
```

---

## 🤝 Contributing

Found a typo, a wrong output, or an unclear explanation?

1. Open an [issue](https://github.com/vivekpandey76/python-full-course/issues), or
2. Fork the repo, fix it, and open a pull request.

Keep the same style: short sentences, code first, real outputs.

---

## 📄 License

This project is licensed under the [MIT License](LICENSE). You are free to use, share and adapt these notes with attribution.

<div align="center">

**If these notes help you, give the repo a ⭐ and share it with a friend who is learning Python.**

</div>
