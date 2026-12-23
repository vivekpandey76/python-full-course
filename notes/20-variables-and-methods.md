[🏠 Home](../README.md) · **Part 20 of 20** · [▶️ Watch the course](https://www.youtube.com/watch?v=56txOonS3xQ&list=PLADwcJfRlKGw)

# OOP: Variables & Methods

Two kinds of variables, three kinds of methods. We keep building the Student Management app from [Part 19](19-classes-and-objects.md).

| | Belongs to one student | Belongs to the whole class | Belongs to neither |
|---|---|---|---|
| **Variable** | instance variable | class variable | |
| **Method** | instance method | class method | static method |

---

## 1. Constructor: `__init__`

A **constructor** runs automatically when an object is created. In Python it is always named `__init__`.

```python
class Student:
    def __init__(self, name):
        self.name = name
        print(f"{name} created")

s1 = Student("Aman")
s2 = Student("Riya")
```

```
Aman created
Riya created
```

We never called `__init__` ourselves. `Student("Aman")` did it.

---

## 2. Instance Variable vs Class Variable

```python
class Student:
    school = "ABC School"          # class variable: one copy, shared

    def __init__(self, name, age, course):
        self.name = name           # instance variables: own copy per student
        self.age = age
        self.course = course

s1 = Student("Aman", 20, "Python")
s2 = Student("Riya", 22, "Java")

print(s1.name, "|", s1.school)
print(s2.name, "|", s2.school)
```

```
Aman | ABC School
Riya | ABC School
```

| | Instance variable | Class variable |
|---|---|---|
| Written | inside `__init__`, with `self.` | inside the class, outside any method |
| Copies | one per object | one for all objects |
| Change it with | `s1.age = 21` | `Student.school = "..."` |
| Use for | name, age, course | school name, counters, shared settings |

**Q → Change `school` through the class, then through `s1`. What happens to `s2`?**

```python
Student.school = "XYZ School"
print(s1.school, "|", s2.school)

s1.school = "Delhi Public School"
print(s1.school, "|", s2.school)
```

```
XYZ School | XYZ School
Delhi Public School | XYZ School
```

- `Student.school = ...` changes the one shared copy, so **both** students see it.
- `s1.school = ...` does not touch the shared copy. It creates a **new instance variable** on `s1` that hides it.

Python looks on the **object first, then the class**. You can see it:

```python
print("school" in s1.__dict__)
print("school" in s2.__dict__)
```

```
True
False
```

> **Rule:** always change a class variable using the class name: `Student.school`, not `s1.school`.

**Q → Count how many students are created.**

```python
class Student:
    total = 0

    def __init__(self, name):
        self.name = name
        Student.total += 1

s1 = Student("Aman")
s2 = Student("Riya")
s3 = Student("Priya")

print(Student.total)
```

```
3
```

> **Common mistake:** writing `self.total += 1`. It reads the shared `0`, then saves `1` on that object only. `Student.total` stays `0`.

---

## 3. Instance Method

Works on **one object**. The first parameter is `self`. The methods from Part 19, `show()` and `change_course()`, are instance methods.

**Q → Add `is_passed()` that returns `True` if marks are 40 or more.**

```python
class Student:
    def __init__(self, name, marks):
        self.name = name
        self.marks = marks

    def is_passed(self):
        return self.marks >= 40

s1 = Student("Aman", 40)
s2 = Student("Riya", 35)

print(s1.is_passed())
print(s2.is_passed())
```

```
True
False
```

`self.marks >= 40` is already `True` or `False`, so no `if` / `else` is needed.

---

## 4. Class Method: `@classmethod`

Works on the **class**. The first parameter is `cls`, which is the class itself. It has two common uses.

### Use 1: Change shared data

**Q → Add `change_school()` that updates the school for everyone.**

```python
class Student:
    school = "ABC School"

    def __init__(self, name):
        self.name = name

    @classmethod
    def change_school(cls, new_name):
        cls.school = new_name

s1 = Student("Aman")
s2 = Student("Riya")

Student.change_school("XYZ School")
print(s1.school, "|", s2.school)
```

```
XYZ School | XYZ School
```

### Use 2: Create objects in a new way

**Q → An admission form gives `"Aman,20,Python"`. Create a student from it.**

```python
class Student:
    def __init__(self, name, age, course):
        self.name = name
        self.age = age
        self.course = course

    @classmethod
    def from_string(cls, data):
        name, age, course = data.split(",")
        return cls(name, int(age), course)

s3 = Student.from_string("Aman,20,Python")
print(s3.name, s3.age, s3.course)
```

```
Aman 20 Python
```

- `cls(...)` is the same as `Student(...)` here, so it runs `__init__`.
- `split()` gives strings, so `age` needs `int()`.
- This pattern is called an **alternative constructor**. Python uses it too: `datetime.fromisoformat("2026-01-01")`.

---

## 5. Static Method: `@staticmethod`

A normal helper function kept inside the class because it belongs to that topic. It gets **no `self` and no `cls`**.

**Q → Add `is_valid_age()` (5 to 25) and use it in `__init__`.**

```python
class Student:
    def __init__(self, name, age):
        self.name = name
        if Student.is_valid_age(age):
            self.age = age
        else:
            self.age = None
            print("Invalid age")

    @staticmethod
    def is_valid_age(age):
        return 5 <= age <= 25

s1 = Student("Aman", 20)
s2 = Student("Riya", 4)

print(s1.age, s2.age)
print(Student.is_valid_age(30))
```

```
Invalid age
20 None
False
```

- You can call it without creating any object: `Student.is_valid_age(30)`.
- `self.age = None` matters. Without it, `s2` has no `age` at all and `s2.age` gives `AttributeError`.

> In real projects, use `raise ValueError("Invalid age")` ([Part 18](18-exception-handling.md)) so a bad student is never created.

---

## 6. Which One to Use?

| Type | First parameter | Use when |
|---|---|---|
| **Instance method** | `self` | you need one object's data |
| **Class method** | `cls` | you need shared data, or a new way to create objects |
| **Static method** | none | you need neither, only a helper or a check |

Ask in this order:

1. Does it need **one object's** data? → instance method
2. Does it need **the class**? → `@classmethod`
3. Neither? → `@staticmethod`

**Q → Which type for each?**

| Task | Answer |
|---|---|
| Show one student's details | instance method |
| Get the count of all students | class method |
| Check if a phone number is valid | static method |
| Change the fees for every student | class method |
| Update one student's marks | instance method |

---

## Homework: Course Fees

- `class Course` with class variables `total_courses = 0` and `fee_discount = 0`.
- `__init__(name, fee)` → increase `total_courses`.
- `final_fee()` (instance) → fee after discount.
- `set_discount(percent)` (class) → change the discount for all courses.
- `is_valid_fee(fee)` (static) → `True` if fee is more than 0.
- Create 3 courses, set a 10% discount and print every final fee.

<details>
<summary><b>Show solution</b></summary>

```python
class Course:
    total_courses = 0
    fee_discount = 0

    def __init__(self, name, fee):
        self.name = name
        self.fee = fee
        Course.total_courses += 1

    def final_fee(self):
        return self.fee - self.fee * Course.fee_discount / 100

    @classmethod
    def set_discount(cls, percent):
        cls.fee_discount = percent

    @staticmethod
    def is_valid_fee(fee):
        return fee > 0

courses = [Course("Java", 1000), Course("Python", 2000), Course("MongoDB", 3000)]

Course.set_discount(10)

for course in courses:
    print(course.name, course.final_fee())

print("Total courses:", Course.total_courses)
print(Course.is_valid_fee(-500))
```

```
Java 900.0
Python 1800.0
MongoDB 2700.0
Total courses: 3
False
```

One call to `set_discount(10)` changed the final fee of all three courses. That is the point of a class variable.

</details>

---

## Quick Revision

| Term | Looks like | Belongs to |
|---|---|---|
| constructor | `def __init__(self):` | runs when an object is created |
| instance variable | `self.name = name` | one object |
| class variable | `school = "ABC School"` | all objects |
| instance method | `def show(self):` | one object |
| class method | `@classmethod` `def change_school(cls, name):` | the class |
| static method | `@staticmethod` `def is_valid_age(age):` | neither, a helper |

---

## Interview Questions

**1. What is the difference between an instance variable and a class variable?**

An instance variable is set with `self.` and each object has its own copy. A class variable is written in the class body and one copy is shared by all objects.

**2. What happens when you assign to a class variable through an object?**

`s1.school = "New"` creates an instance variable on `s1` that hides the class variable. The class and all other objects stay unchanged.

**3. What is the difference between `@classmethod` and `@staticmethod`?**

A class method receives the class as `cls`, so it can read and change class variables or create objects. A static method receives nothing automatically. It is a plain function grouped inside the class.

**4. Why use `cls(...)` instead of `Student(...)` in a class method?**

`cls` is whichever class the method was called on. If a child class calls `from_string()`, `cls(...)` creates a child object, while `Student(...)` would always create a `Student`.

**5. Can you call a class method or static method through an object?**

Yes. `s1.change_school("XYZ")` works and still changes the school for everyone. Prefer `Student.change_school("XYZ")` because it makes that clear.

---

| [← Part 19: Classes & Objects](19-classes-and-objects.md) | [🏠 All Parts](../README.md#course-contents) | &nbsp; |
|:---|:---:|---:|
