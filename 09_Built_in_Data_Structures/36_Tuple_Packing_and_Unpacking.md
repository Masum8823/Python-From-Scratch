# **36. Nested Tuples in Python**

## 1. Introduction

Python-এ একটি Tuple-এর ভিতরে অন্য Tuple রাখাকে **Nested Tuple** বলে।

অর্থাৎ, যখন একটি Tuple-এর element হিসেবে আরেকটি Tuple থাকে, তখন তাকে Nested Tuple বলা হয়।

```python
student = ("Masum", 22, ("CSE", "NUB"))

print(student)
```

**Output:**
```text
('Masum', 22, ('CSE', 'NUB'))
```

এখানে `("CSE", "NUB")` হলো একটি Tuple, যা `student` Tuple-এর ভিতরে রয়েছে।

## 2. Creating a Nested Tuple

একটি Tuple-এর ভিতরে একাধিক Tuple রাখা যায়।

```python
students = (
    ("Masum", 3.95),
    ("Rahim", 3.80),
    ("Karim", 3.75)
)

print(students)
```

**Output:**
```text
(('Masum', 3.95), ('Rahim', 3.8), ('Karim', 3.75))
```

এখানে `students` Tuple-এর ভিতরে তিনটি আলাদা Tuple রয়েছে।

## 3. Accessing Elements in a Nested Tuple

Nested Tuple-এর element access করতে একাধিক index ব্যবহার করা হয়।

**Syntax:**

```python
tuple_name[outer_index][inner_index]
```

- `outer_index` = বাইরের Tuple-এর index।
- `inner_index` = ভিতরের Tuple-এর index।

**Example:**

```python
students = (
    ("Masum", 3.95),
    ("Rahim", 3.80),
    ("Karim", 3.75)
)

print(students[0][0])
print(students[0][1])
```

**Output:**
```text
Masum
3.95
```

এখানে:
- `students[0]` = `("Masum", 3.95)`
- `students[0][0]` = `"Masum"`
- `students[0][1]` = `3.95`

## 4. Accessing Inner Tuples

শুধু বাইরের Tuple-এর index ব্যবহার করে সম্পূর্ণ ভিতরের Tuple access করা যায়।

```python
students = (
    ("Masum", 3.95),
    ("Rahim", 3.80),
    ("Karim", 3.75)
)

print(students[0])
print(students[1])
print(students[2])
```

**Output:**
```text
('Masum', 3.95)
('Rahim', 3.8)
('Karim', 3.75)
```

## 5. Using Negative Indexing in Nested Tuples

Nested Tuple-এর ক্ষেত্রে Negative Indexing ব্যবহার করা যায়।

```python
data = (
    ("Python", "Java"),
    ("C", "C++"),
    ("HTML", "CSS")
)

print(data[-1])
print(data[-1][-1])
```

**Output:**
```text
('HTML', 'CSS')
CSS
```

এখানে:
- `data[-1]` = শেষ Inner Tuple।
- `data[-1][-1]` = শেষ Inner Tuple-এর শেষ element।

## 6. Looping Through a Nested Tuple

Nested Tuple-এর element access করার জন্য Nested Loop ব্যবহার করা যায়।

```python
students = (
    ("Masum", 3.95),
    ("Rahim", 3.80),
    ("Karim", 3.75)
)

for student in students:
    for item in student:
        print(item)
```

**Output:**
```text
Masum
3.95
Rahim
3.8
Karim
3.75
```

**Explanation:**

- Outer loop প্রতিটি Inner Tuple access করে।
- Inner loop প্রতিটি Inner Tuple-এর element access করে।

## 7. Using Nested Tuple with Different Data Types

Nested Tuple-এর ভিতরে বিভিন্ন data type রাখা যায়।

```python
data = (
    "Masum",
    22,
    (3.95, True),
    ["Python", "Java"]
)

print(data)
```

**Output:**
```text
('Masum', 22, (3.95, True), ['Python', 'Java'])
```

এখানে:
- String রয়েছে।
- Integer রয়েছে।
- একটি Nested Tuple রয়েছে।
- একটি List রয়েছে।

## 8. Finding the Length of a Nested Tuple

`len()` ব্যবহার করে বাইরের Tuple-এর মোট element সংখ্যা জানা যায়।

```python
data = (
    ("A", "B"),
    ("C", "D"),
    ("E", "F")
)

print(len(data))
print(len(data[0]))
```

**Output:**
```text
3
2
```

এখানে:
- `len(data)` = বাইরের Tuple-এ 3টি element।
- `len(data[0])` = প্রথম Inner Tuple-এ 2টি element।

## 9. Nested Tuple Unpacking

Nested Tuple Unpacking ব্যবহার করে ভিতরের Tuple-এর value আলাদা variable-এ রাখা যায়।

```python
student = ("Masum", (22, "CSE"))

name, (age, department) = student

print(name)
print(age)
print(department)
```

**Output:**
```text
Masum
22
CSE
```

এখানে Nested Tuple-এর value-গুলো আলাদা variable-এ unpack হয়েছে।

## 10. Important Rules

1. একটি Tuple-এর ভিতরে অন্য Tuple রাখা যায়।
2. Nested Tuple-এর element access করতে একাধিক index ব্যবহার করা যায়।
3. Outer Tuple-এর index প্রথমে ব্যবহার করতে হয়।
4. Inner Tuple-এর element access করতে পরের index ব্যবহার করতে হয়।
5. Nested Tuple-এর জন্য Nested Loop ব্যবহার করা যায়।
6. `len()` দিয়ে Outer এবং Inner Tuple-এর element সংখ্যা জানা যায়।
7. Nested Tuple Unpacking ব্যবহার করে একাধিক value আলাদা করা যায়।

## 11. Common Mistakes

**Mistake 1: Using the wrong index**

```python
data = (("A", "B"), ("C", "D"))

print(data[1][0])
```

**Output:**
```text
C
```

মনে রাখতে হবে, `data[1]` দ্বিতীয় Inner Tuple এবং `data[1][0]` তার প্রথম element।

**Mistake 2: Accessing an invalid index**

```python
data = (("A", "B"), ("C", "D"))

print(data[2][0])
```

**Output:**
```text
IndexError: tuple index out of range
```

কারণ Outer Tuple-এ মাত্র দুটি element রয়েছে। Valid index হলো `0` এবং `1`।

**Mistake 3: Confusing outer and inner length**

```python
data = (("A", "B"), ("C", "D"))

print(len(data))
```

**Output:**
```text
2
```

এখানে `len(data)` শুধু বাইরের Tuple-এর element সংখ্যা গণনা করে।

## 12. Practice Exercises

**Exercise 1:** নিচের Nested Tuple থেকে `Java` print করো।

```python
languages = (
    ("Python", "Java"),
    ("C", "C++")
)
```

**Solution:**
```python
languages = (
    ("Python", "Java"),
    ("C", "C++")
)

print(languages[0][1])
```

**Output:**
```text
Java
```

**Exercise 2:** Nested Tuple থেকে শেষ Inner Tuple access করো।

```python
numbers = (
    (10, 20),
    (30, 40),
    (50, 60)
)
```

**Solution:**
```python
numbers = (
    (10, 20),
    (30, 40),
    (50, 60)
)

print(numbers[-1])
```

**Output:**
```text
(50, 60)
```

**Exercise 3:** Nested Loop ব্যবহার করে সব element print করো।

```python
data = (
    ("A", "B"),
    ("C", "D")
)
```

**Solution:**
```python
data = (
    ("A", "B"),
    ("C", "D")
)

for row in data:
    for item in row:
        print(item)
```

**Output:**
```text
A
B
C
D
```

**Exercise 4:** Nested Tuple Unpacking ব্যবহার করে name এবং age আলাদা করো।

```python
student = ("Masum", (22, "CSE"))
```

**Solution:**
```python
student = ("Masum", (22, "CSE"))

name, (age, department) = student

print(name)
print(age)
```

**Output:**
```text
Masum
22
```

## 13. Chapter Summary

- Nested Tuple হলো একটি Tuple-এর ভিতরে অন্য Tuple।
- একাধিক Tuple একটি Tuple-এর মধ্যে রাখা যায়।
- Nested Tuple access করতে একাধিক index ব্যবহার করা হয়।
- Nested Loop দিয়ে সব element access করা যায়।
- `len()` দিয়ে Outer এবং Inner Tuple-এর length জানা যায়।
- Nested Tuple Unpacking দিয়ে value আলাদা করা যায়।

## 14. Self-Assessment Checklist

- [ ] Nested Tuple কী বুঝি।
- [ ] Nested Tuple তৈরি করতে পারি।
- [ ] Outer এবং Inner Tuple access করতে পারি।
- [ ] Multiple indexing ব্যবহার করতে পারি।
- [ ] Negative indexing ব্যবহার করতে পারি।
- [ ] Nested Loop ব্যবহার করতে পারি।
- [ ] Nested Tuple Unpacking করতে পারি।

## 15. Next Topic

**37. Tuple Methods: count() and index()**

পরবর্তী topic-এ Tuple-এর built-in `count()` এবং `index()` method সম্পর্কে শিখব।