[🏠 Home](../README.md) · **Part 19 of 19** · [▶️ Watch the course](https://www.youtube.com/watch?v=56txOonS3xQ&list=PLADwcJfRlKGw)

# Classes & Objects

This is the start of **OOP (Object-Oriented Programming)**. We build a small Student Management app step by step: one class, many students, each with their own data.

---

## 1. Why OOP?

You have 1,000 students. Each one needs a name, age, email and course.

With plain variables:

```python
s1_name = "Aman"
s1_age = 20
s1_email = "aman@gmail.com"
s1_course = "Python"

s2_name = "Riya"
s2_age = 22
s2_email = "riya@gmail.com"
s2_course = "Java"

# ... × 1,000 students
```

That is **4,000 variables**. Impossible to manage, easy to mix up, and adding one new field (like `phone`) means 1,000 more variables.

A **class** solves this.

| Term | Meaning | Real life |
|---|---|---|
| **Class** | the blueprint | "Every student has a name, age, email and course." |
| **Object** | one real thing made from the blueprint | Aman, 20, aman@gmail.com, Python |

One class, as many objects as you want. Each object keeps its own data.

---

## 2. Class & Object

```python
class Student:
    pass

s1 = Student()
s2 = Student()

print(type(s1))
print(s1 == s2)
```

```
<class '__main__.Student'>
False
```

| Code | Does |
|---|---|
| `class Student:` | creates the blueprint |
| `pass` | an empty body, so Python does not complain |
| `s1 = Student()` | creates an object (also called an **instance**) |

- Class names use **PascalCase**: `Student`, `BankAccount`, `OrderItem`.
- `s1` and `s2` come from the same class but are **two separate objects**, so `s1 == s2` is `False`.

**Q → Create an empty class `Student`. Make `s1` and `s2`. Print `type(s1)`.**

The code above is the answer. `__main__` means the class was defined in the file you ran.

---

## 3. `__init__` & `self`

An empty class holds no data. `__init__` fills each object with its starting data.

```python
class Student:
    def __init__(self, name, age, email, course):
        self.name = name
        self.age = age
        self.email = email
        self.course = course

s1 = Student("Aman", 20, "aman@gmail.com", "Python")
s2 = Student("Riya", 22, "riya@gmail.com", "Java")

print(s1.name)
print(s2.course)
```

```
Aman
Java
```

| Word | Meaning |
|---|---|
| `__init__` | runs **automatically** when an object is created. Sets its data. |
| `self` | the current object. `self.name = name` means "**this** student's name". |
| attribute | data stored on an object: `s1.name`, `s1.age` |

What happens on `Student("Aman", 20, "aman@gmail.com", "Python")`:

1. Python creates an empty `Student` object.
2. It calls `__init__`, passing that new object as `self`.
3. `self.name = "Aman"` and the rest store the data on that object.
4. The object is returned and saved in `s1`.

You never pass `self` yourself. Python does it for you. That is why `__init__` has 5 parameters but you pass only 4 values.

> **Common mistake:** writing `name = name` instead of `self.name = name`. Without `self.`, the value is a local variable that disappears when `__init__` ends, and `s1.name` gives `AttributeError`.

**Q → Change `s1.age` to 21. Does `s2.age` change? Why not?**

```python
s1.age = 21

print(s1.age)
print(s2.age)
```

```
21
22
```

No. Each object has its **own copy** of its attributes. Changing Aman's age does not touch Riya.

---

## 4. Methods

A **method** is a function inside a class. Its first parameter is always `self`, so it can read and change that object's data.

```python
class Student:
    def __init__(self, name, age, email, course):
        self.name = name
        self.age = age
        self.email = email
        self.course = course

    def show(self):
        print(f"{self.name} | {self.age} | {self.email} | {self.course}")

    def change_course(self, new_course):
        self.course = new_course

s1 = Student("Aman", 20, "aman@gmail.com", "Python")

s1.show()
s1.change_course("Javascript")
s1.show()
```

```
Aman | 20 | aman@gmail.com | Python
Aman | 20 | aman@gmail.com | Javascript
```

- `s1.show()` is the same as `Student.show(s1)`. Python passes `s1` as `self`.
- `change_course` changes `self.course`, so the change stays on the object.

| Function | Method |
|---|---|
| defined outside a class | defined inside a class |
| called as `show(s1)` | called as `s1.show()` |
| no `self` | first parameter is `self` |

**Q → Add `show()` that prints `"Aman | 20 | aman@gmail.com | Python"`.**

**Q → Add `change_course(new_course)` that updates the course.**

Both are in the code above.

---

## 5. Many Students

Objects go in a list like any other value. Loop over the list and call methods on each one.

```python
s1 = Student("Aman", 20, "aman@gmail.com", "Python")
s2 = Student("Riya", 22, "riya@gmail.com", "Java")
s3 = Student("Priya", 22, "priya@gmail.com", "Python")
s4 = Student("Karan", 21, "karan@gmail.com", "Javascript")

students = [s1, s2, s3, s4]

for student in students:
    student.show()
```

```
Aman | 20 | aman@gmail.com | Python
Riya | 22 | riya@gmail.com | Java
Priya | 22 | priya@gmail.com | Python
Karan | 21 | karan@gmail.com | Javascript
```

**Q → Print only students in the `"Python"` course.**

```python
for student in students:
    if student.course == "Python":
        student.show()
```

```
Aman | 20 | aman@gmail.com | Python
Priya | 22 | priya@gmail.com | Python
```

This is the same filter pattern from the Loops and Lists parts. The only new thing is `student.course` instead of a plain value.

---

## Homework: Student Marks

- Add `marks = []` to `Student`.
- `add_mark(m)` → add a mark.
- `average()` → return the average.
- Create 3 students and print who has the highest average.

```python
class Student:
    def __init__(self, name, age, email, course):
        self.name = name
        self.age = age
        self.email = email
        self.course = course
        self.marks = []

    def show(self):
        print(f"{self.name} | {self.age} | {self.email} | {self.course}")

    def add_mark(self, mark):
        self.marks.append(mark)

    def average(self):
        if len(self.marks) == 0:
            return 0
        return sum(self.marks) / len(self.marks)

s1 = Student("Aman", 20, "aman@gmail.com", "Python")
s2 = Student("Riya", 22, "riya@gmail.com", "Java")
s3 = Student("Priya", 22, "priya@gmail.com", "Javascript")

for m in [50, 50, 60]:
    s1.add_mark(m)
for m in [60, 60, 70]:
    s2.add_mark(m)
for m in [90, 90, 100]:
    s3.add_mark(m)

students = [s1, s2, s3]

highest = students[0]
for student in students:
    if student.average() > highest.average():
        highest = student

print(f"Top student: {highest.name} with average {highest.average():.2f}")
```

```
Top student: Priya with average 93.33
```

- `self.marks = []` goes **inside** `__init__`, so every student gets their own empty list.
- `average()` checks for an empty list first. Without it, `sum([]) / len([])` is `0 / 0` → `ZeroDivisionError`.
- Finding the highest is the same "keep the best so far" pattern as finding the largest number in a list. You compare `student.average()` instead of the number.
- `highest = max(students, key=lambda s: s.average())` does the same in one line (lambda from Part 14).

> **Common mistake:** `print(highest.show())`. `show()` already prints and returns nothing, so this prints the student and then `None`. Call `highest.show()` on its own, or print `highest.name`.

---

## Quick Revision

| Term | Meaning | Example |
|---|---|---|
| class | blueprint | `class Student:` |
| object | one real student | `s1 = Student(...)` |
| attribute | data on an object | `s1.name` |
| `__init__` | sets starting data, runs automatically | `def __init__(self, name):` |
| `self` | the current object | `self.name = name` |
| method | function inside a class | `s1.show()` |

---

## Interview Questions

**1. What is the difference between a class and an object?**

A class is the blueprint that says what data and behaviour something has. An object is one real instance made from that class, with its own values. `Student` is the class; `s1 = Student("Aman", ...)` is an object.

**2. What is `self`?**

`self` is the object the method is being called on. When you write `s1.show()`, Python runs `Student.show(s1)`, so inside `show`, `self` is `s1`. The name `self` is a convention, not a keyword, but always use it.

**3. What is `__init__`? Is it a constructor?**

`__init__` is the method Python calls automatically right after an object is created, to set its starting data. People call it the constructor. Strictly, `__new__` creates the object and `__init__` initialises it.

**4. What happens if you forget `self` in a method definition?**

```python
class Student:
    def show():
        print("hi")

Student().show()
```

`TypeError: Student.show() takes 0 positional arguments but 1 was given`. Python always passes the object as the first argument, and the method has no parameter to receive it.

**5. If you change `s1.age`, why does `s2.age` stay the same?**

Attributes set with `self.` in `__init__` are **instance attributes**. Each object stores its own copy, so changing one object never affects another.

**6. Why put `self.marks = []` inside `__init__`, not directly in the class body?**

A list written in the class body is shared by **every** object. `s1.marks.append(90)` would add 90 to all students' marks. Inside `__init__`, each object gets its own new list. This is the same trap as the mutable default argument from Part 13.

---

| [← Part 18: Exception Handling](18-exception-handling.md) | [🏠 All Parts](../README.md#course-contents) | &nbsp; |
|:---|:---:|---:|
