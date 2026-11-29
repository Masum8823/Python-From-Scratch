# 39. Nested Tuples in Python

## 1. What Are Nested Tuples?

Python-এ **Nested Tuple** হলো এমন একটি Tuple, যার ভিতরে এক বা একাধিক Tuple রাখা হয়।

অর্থাৎ, একটি Tuple-এর মধ্যে অন্য Tuple থাকলে তাকে Nested Tuple বলা হয়।

Nested Tuple ব্যবহার করে related data একসাথে organize করে রাখা যায়।

**Example:**

```python
# Nested Tuple

students = (
    ("Masum", 22),
    ("Rahim", 23),
    ("Karim", 21)
)

print(students)
```

**Output:**

```text
(('Masum', 22), ('Rahim', 23), ('Karim', 21))
```

এখানে `students` একটি Tuple এবং এর ভিতরে তিনটি আলাদা Tuple রয়েছে।

প্রতিটি inner Tuple একজন শিক্ষার্থীর name এবং age সংরক্ষণ করছে।

---

## 2. Creating Nested Tuples

Nested Tuple তৈরি করতে একটি Tuple-এর ভিতরে এক বা একাধিক Tuple লিখতে হয়।

**Syntax:**

```python
nested_tuple = (
    (value1, value2),
    (value3, value4)
)
```

**Example 1:**

```python
numbers = (
    (10, 20, 30),
    (40, 50, 60)
)

print(numbers)
```

**Output:**

```text
((10, 20, 30), (40, 50, 60))
```

**Example 2:**

```python
colors = (
    ("Red", "Green"),
    ("Blue", "Yellow")
)

print(colors)
```

**Output:**

```text
(('Red', 'Green'), ('Blue', 'Yellow'))
```

এখানে প্রতিটি inner Tuple-এর মধ্যে দুটি করে color রাখা হয়েছে।

---

## 3. Accessing Elements from Nested Tuples

Nested Tuple-এর element access করতে একাধিক index ব্যবহার করা যায়।

- প্রথম index দিয়ে outer Tuple-এর inner Tuple নির্বাচন করা হয়।
- দ্বিতীয় index দিয়ে inner Tuple-এর element নির্বাচন করা হয়।

**Syntax:**

```python
nested_tuple[outer_index][inner_index]
```

**Example:**

```python
students = (
    ("Masum", 22),
    ("Rahim", 23),
    ("Karim", 21)
)

print(students[0])
print(students[1])
print(students[2])
```

**Output:**

```text
('Masum', 22)
('Rahim', 23)
('Karim', 21)
```

এখানে:

- `students[0]` প্রথম inner Tuple return করে।
- `students[1]` দ্বিতীয় inner Tuple return করে।
- `students[2]` তৃতীয় inner Tuple return করে।

### Accessing Individual Elements

```python
students = (
    ("Masum", 22),
    ("Rahim", 23),
    ("Karim", 21)
)

print(students[0][0])
print(students[0][1])

print(students[1][0])
print(students[1][1])
```

**Output:**

```text
Masum
22
Rahim
23
```

এখানে:

- `students[0][0]` → Masum
- `students[0][1]` → 22
- `students[1][0]` → Rahim
- `students[1][1]` → 23

---

## 4. Accessing Elements Using Negative Indexing

Nested Tuple-এর ক্ষেত্রেও Negative Indexing ব্যবহার করা যায়।

Negative Indexing দিয়ে Tuple-এর শেষ দিক থেকে element access করা যায়।

**Example:**

```python
numbers = (
    (10, 20, 30),
    (40, 50, 60)
)

print(numbers[-1])
print(numbers[-1][-1])
print(numbers[-2][0])
```

**Output:**

```text
(40, 50, 60)
60
10
```

এখানে:

- `numbers[-1]` শেষ inner Tuple return করে।
- `numbers[-1][-1]` শেষ inner Tuple-এর শেষ element return করে।
- `numbers[-2][0]` প্রথম inner Tuple-এর প্রথম element return করে।

---

## 5. Iterating Through Nested Tuples

Nested Tuple-এর প্রতিটি element access করার জন্য Nested `for` Loop ব্যবহার করা যায়।

**Example:**

```python
students = (
    ("Masum", 22),
    ("Rahim", 23),
    ("Karim", 21)
)

for student in students:
    for item in student:
        print(item)
```

**Output:**

```text
Masum
22
Rahim
23
Karim
21
```

এখানে:

- Outer `for` loop প্রতিটি inner Tuple access করে।
- Inner `for` loop সেই Tuple-এর প্রতিটি element access করে।

### Printing Each Inner Tuple Separately

```python
students = (
    ("Masum", 22),
    ("Rahim", 23),
    ("Karim", 21)
)

for student in students:
    print(student)
```

**Output:**

```text
('Masum', 22)
('Rahim', 23)
('Karim', 21)
```

---

## 6. Using Nested Tuples with Unpacking

Nested Tuple-এর element আলাদা variable-এ রাখার জন্য Tuple Unpacking ব্যবহার করা যায়।

**Example:**

```python
students = (
    ("Masum", 22),
    ("Rahim", 23)
)

for name, age in students:
    print("Name:", name)
    print("Age:", age)
```

**Output:**

```text
Name: Masum
Age: 22
Name: Rahim
Age: 23
```

এখানে প্রতিটি inner Tuple থেকে:

- `name` variable-এ শিক্ষার্থীর নাম রাখা হচ্ছে।
- `age` variable-এ শিক্ষার্থীর বয়স রাখা হচ্ছে।

---

## 7. Nested Tuple with Different Data Types

Nested Tuple-এর মধ্যে বিভিন্ন ধরনের data রাখা যায়।

যেমন: String, Integer, Float এবং Boolean।

**Example:**

```python
student = (
    ("Masum", 22),
    ("CGPA", 3.95),
    ("CSE", True)
)

print(student)
```

**Output:**

```text
(('Masum', 22), ('CGPA', 3.95), ('CSE', True))
```

এখানে Nested Tuple-এর মধ্যে String, Integer, Float এবং Boolean data রাখা হয়েছে।

---

## 8. Nested Tuple Immutability

Tuple Immutable হওয়ায় এর existing elements সরাসরি পরিবর্তন করা যায় না।

Nested Tuple-এর ক্ষেত্রেও একই নিয়ম প্রযোজ্য।

**Example:**

```python
students = (
    ("Masum", 22),
    ("Rahim", 23)
)

students[0][1] = 25
```

**Output:**

```text
TypeError: 'tuple' object does not support item assignment
```

এখানে inner Tuple-এর element পরিবর্তন করার চেষ্টা করায় `TypeError` হয়েছে।

**Important Note:**

যদি একটি Tuple-এর ভিতরে List থাকে, তাহলে সেই List-এর elements পরিবর্তন করা সম্ভব। কারণ List Mutable হলেও Tuple Immutable।

**Example:**

```python
data = (
    [10, 20, 30],
    [40, 50, 60]
)

data[0][1] = 99

print(data)
```

**Output:**

```text
([10, 99, 30], [40, 50, 60])
```

এখানে Tuple-এর structure পরিবর্তন হয়নি। শুধু এর ভিতরে থাকা Mutable List-এর element পরিবর্তন হয়েছে।

---

## 9. Real-Life Example of Nested Tuples

Nested Tuple ব্যবহার করে একাধিক শিক্ষার্থীর তথ্য একসাথে সংরক্ষণ করা যায়।

**Example:**

```python
students = (
    ("Masum", "CSE", 3.95),
    ("Rahim", "EEE", 3.75),
    ("Karim", "BBA", 3.60)
)

for name, department, cgpa in students:
    print("Name:", name)
    print("Department:", department)
    print("CGPA:", cgpa)
    print()
```

**Output:**

```text
Name: Masum
Department: CSE
CGPA: 3.95

Name: Rahim
Department: EEE
CGPA: 3.75

Name: Karim
Department: BBA
CGPA: 3.6
```

এখানে প্রতিটি inner Tuple একজন শিক্ষার্থীর Name, Department এবং CGPA সংরক্ষণ করছে।

---

## 10. Important Points to Remember

1. একটি Tuple-এর ভিতরে অন্য Tuple থাকলে তাকে Nested Tuple বলে।
2. Nested Tuple তৈরি করতে একাধিক Tuple ব্যবহার করা হয়।
3. Nested Tuple-এর element access করতে multiple indexing ব্যবহার করা যায়।
4. প্রথম index outer Tuple-এর element নির্বাচন করে।
5. দ্বিতীয় index inner Tuple-এর element নির্বাচন করে।
6. Nested Tuple-এর ক্ষেত্রে Negative Indexing ব্যবহার করা যায়।
7. Nested `for` Loop দিয়ে Nested Tuple-এর elements iterate করা যায়।
8. Tuple Unpacking দিয়ে inner Tuple-এর elements আলাদা variable-এ রাখা যায়।
9. Tuple Immutable, তাই এর existing elements সরাসরি পরিবর্তন করা যায় না।
10. Tuple-এর ভিতরে Mutable object থাকলে সেই object পরিবর্তন করা সম্ভব।

---

## 11. Common Beginner Mistakes

### Mistake 1: Incorrect Indexing

```python
students = (
    ("Masum", 22),
    ("Rahim", 23)
)

print(students[0][2])
```

**Output:**

```text
IndexError: tuple index out of range
```

প্রথম inner Tuple-এ মাত্র দুটি element রয়েছে। তাই index `2` ব্যবহার করলে error হবে।

### Mistake 2: Using Only One Index

```python
students = (
    ("Masum", 22),
    ("Rahim", 23)
)

print(students[0])
```

**Output:**

```text
('Masum', 22)
```

এখানে শুধু একটি index ব্যবহার করায় সম্পূর্ণ inner Tuple পাওয়া যাচ্ছে।

একটি নির্দিষ্ট element পেতে দুটি index ব্যবহার করতে হবে।

```python
print(students[0][0])
```

**Output:**

```text
Masum
```

### Mistake 3: Trying to Modify a Tuple

```python
numbers = (
    (10, 20),
    (30, 40)
)

numbers[0][0] = 100
```

**Output:**

```text
TypeError: 'tuple' object does not support item assignment
```

Tuple Immutable হওয়ায় এর existing element সরাসরি পরিবর্তন করা যায় না।

---

## 12. Practice Exercises

### Exercise 1

নিচের Nested Tuple তৈরি করো:

- First Tuple: 10, 20, 30
- Second Tuple: 40, 50, 60

**Solution:**

```python
numbers = (
    (10, 20, 30),
    (40, 50, 60)
)

print(numbers)
```

**Output:**

```text
((10, 20, 30), (40, 50, 60))
```

### Exercise 2

নিচের Tuple থেকে `Rahim` print করো।

```python
students = (
    ("Masum", 22),
    ("Rahim", 23),
    ("Karim", 21)
)
```

**Solution:**

```python
print(students[1][0])
```

**Output:**

```text
Rahim
```

### Exercise 3

নিচের Tuple থেকে শেষ inner Tuple-এর শেষ element print করো।

```python
numbers = (
    (10, 20),
    (30, 40),
    (50, 60)
)
```

**Solution:**

```python
print(numbers[-1][-1])
```

**Output:**

```text
60
```

### Exercise 4

Nested `for` Loop ব্যবহার করে নিচের Tuple-এর সব elements print করো।

```python
numbers = (
    (10, 20),
    (30, 40)
)
```

**Solution:**

```python
for row in numbers:
    for number in row:
        print(number)
```

**Output:**

```text
10
20
30
40
```

### Exercise 5

Tuple Unpacking ব্যবহার করে প্রতিটি শিক্ষার্থীর নাম এবং বয়স print করো।

```python
students = (
    ("Masum", 22),
    ("Rahim", 23)
)
```

**Solution:**

```python
for name, age in students:
    print(name, age)
```

**Output:**

```text
Masum 22
Rahim 23
```

### Exercise 6

নিচের code-এর output কী হবে?

```python
data = (
    (10, 20),
    (30, 40)
)

print(data[1][0])
```

**Solution:**

```text
30
```

---

## 13. Chapter Summary

এই topic-এ আমরা Python-এর Nested Tuples সম্পর্কে শিখেছি।

- Nested Tuple হলো একটি Tuple-এর ভিতরে অন্য Tuple।
- Nested Tuple তৈরি করতে একাধিক Tuple ব্যবহার করা হয়।
- Multiple Indexing দিয়ে nested elements access করা যায়।
- Nested `for` Loop দিয়ে elements iterate করা যায়।
- Tuple Unpacking দিয়ে elements আলাদা variable-এ রাখা যায়।
- Nested Tuple Immutable, তবে এর ভিতরে থাকা Mutable objects পরিবর্তন করা সম্ভব।

Nested Tuple ব্যবহার করে related data একসাথে organize করে রাখা যায়।

---

## 14. Self-Assessment Checklist

নিজে যাচাই করো:

- [ ] Nested Tuple কী তা বুঝতে পেরেছি।
- [ ] Nested Tuple তৈরি করতে পারি।
- [ ] Multiple Indexing ব্যবহার করে elements access করতে পারি।
- [ ] Negative Indexing ব্যবহার করতে পারি।
- [ ] Nested `for` Loop ব্যবহার করতে পারি।
- [ ] Nested Tuple Unpacking করতে পারি।
- [ ] Nested Tuple-এর Immutability বুঝতে পেরেছি।
- [ ] Nested Tuple-এর code দেখে output বলতে পারি।

---

## 15. Next Topic

**40. Using Tuples as Dictionary Keys in Python**

পরবর্তী topic-এ আমরা শিখব কীভাবে Tuple-কে Dictionary-এর Key হিসেবে ব্যবহার করা যায় এবং কেন Tuple Dictionary Key হিসেবে ব্যবহার করা সম্ভব।