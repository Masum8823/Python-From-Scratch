# 67. Dictionary Iteration with Loops in Python

## 1. Introduction

Python Dictionary-এর প্রতিটি Item একে একে Access করার পদ্ধতিকে **Dictionary Iteration** বলা হয়।

Dictionary-এর Items Loop করার জন্য সাধারণত `for` Loop ব্যবহার করা হয়।

আমরা `for` Loop দিয়ে Dictionary-এর:

1. Keys
2. Values
3. Key-Value Pairs

আলাদাভাবে Access করতে পারি।

---

## 2. Iterating Through Dictionary Keys

Dictionary-এর মধ্যে সরাসরি `for` Loop ব্যবহার করলে Default হিসেবে Keys পাওয়া যায়।

**Syntax:**

```python
for key in dictionary_name:
    print(key)
```

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

for key in student:
    print(key)
```

**Output:**

```text
name
age
department
```

এখানে `for` Loop Dictionary-এর প্রতিটি Key একে একে Access করেছে।

### Using keys() Method

Keys Access করার জন্য `keys()` Method-ও ব্যবহার করা যায়।

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

for key in student.keys():
    print(key)
```

**Output:**

```text
name
age
department
```

দুই ক্ষেত্রেই একই Output পাওয়া যায়।

---

## 3. Iterating Through Dictionary Values

Dictionary-এর সব Values Access করার জন্য `values()` Method ব্যবহার করা হয়।

**Syntax:**

```python
for value in dictionary_name.values():
    print(value)
```

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

for value in student.values():
    print(value)
```

**Output:**

```text
Masum
22
CSE
```

এখানে `values()` Method Dictionary-এর প্রতিটি Value Return করেছে।

---

## 4. Iterating Through Key-Value Pairs

Dictionary-এর প্রতিটি Key এবং তার সংশ্লিষ্ট Value একসঙ্গে Access করার জন্য `items()` Method ব্যবহার করা হয়।

**Syntax:**

```python
for key, value in dictionary_name.items():
    print(key, value)
```

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

for key, value in student.items():
    print(key, ":", value)
```

**Output:**

```text
name : Masum
age : 22
department : CSE
```

এখানে:

- `key` প্রতিটি Key Store করে।
- `value` সংশ্লিষ্ট Value Store করে।
- `items()` প্রতিটি Key-Value Pair Return করে।

---

## 5. Accessing Values Using Keys in a Loop

Dictionary-এর Keys Loop করে প্রতিটি Key-এর Value Access করা যায়।

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

for key in student:
    print(student[key])
```

**Output:**

```text
Masum
22
CSE
```

এখানে:

- `for key in student` প্রতিটি Key Access করে।
- `student[key]` ব্যবহার করে সেই Key-এর Value পাওয়া যায়।

---

## 6. Using if Statement Inside Dictionary Loop

Dictionary Loop করার সময় `if` Statement ব্যবহার করে নির্দিষ্ট Condition অনুযায়ী কাজ করা যায়।

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

for key, value in student.items():
    if key == "age":
        print("Age:", value)
```

**Output:**

```text
Age: 22
```

এখানে শুধু `"age"` Key-এর Value Print করা হয়েছে।

### Checking Values

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

for key, value in student.items():
    if value == "CSE":
        print(key, ":", value)
```

**Output:**

```text
department : CSE
```

এখানে Value `"CSE"` হলে সংশ্লিষ্ট Key এবং Value Print করা হয়েছে।

---

## 7. Updating Dictionary Values During Iteration

Loop ব্যবহার করে Dictionary-এর Values Update করা যায়।

তবে Dictionary-এর Items সরাসরি Add বা Remove করার সময় Iteration-এর মধ্যে সমস্যা হতে পারে। তাই এখানে শুধু Existing Values Update করব।

**Example:**

```python
marks = {
    "Python": 80,
    "Java": 75,
    "C++": 85
}

for subject in marks:
    marks[subject] += 5

print(marks)
```

**Output:**

```text
{'Python': 85, 'Java': 80, 'C++': 90}
```

এখানে প্রতিটি Subject-এর Marks 5 করে বাড়ানো হয়েছে।

---

## 8. Iterating Through an Empty Dictionary

Empty Dictionary-এর মধ্যে কোনো Item থাকে না।

তাই Empty Dictionary Loop করলে কোনো Output পাওয়া যায় না।

**Example:**

```python
student = {}

for key, value in student.items():
    print(key, value)

print("Loop Finished")
```

**Output:**

```text
Loop Finished
```

এখানে Dictionary Empty হওয়ায় Loop-এর ভিতরের `print()` Execute হয়নি।

---

## 9. Using Nested Loops with Nested Dictionaries

একটি Dictionary-এর মধ্যে অন্য Dictionary থাকলে তাকে Nested Dictionary বলে।

Nested Dictionary-এর Items Access করতে Nested Loop ব্যবহার করা যায়।

**Example:**

```python
students = {
    "student1": {
        "name": "Masum",
        "age": 22
    },
    "student2": {
        "name": "Rahim",
        "age": 23
    }
}

for student_id, details in students.items():
    print(student_id)

    for key, value in details.items():
        print(key, ":", value)
```

**Output:**

```text
student1
name : Masum
age : 22
student2
name : Rahim
age : 23
```

এখানে:

- Outer Loop প্রতিটি Student Access করে।
- Inner Loop প্রতিটি Student-এর Details Access করে।

---

## 10. Difference Between keys(), values() and items() in Loops

| Method | কী Access করে | Example |
|---|---|---|
| `keys()` | শুধু Keys | `student.keys()` |
| `values()` | শুধু Values | `student.values()` |
| `items()` | Keys এবং Values | `student.items()` |

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22
}

for key in student.keys():
    print(key)

for value in student.values():
    print(value)

for key, value in student.items():
    print(key, value)
```

**Output:**

```text
name
age
Masum
22
name Masum
age 22
```

---

## 11. Important Points to Remember

1. Dictionary Loop করার জন্য সাধারণত `for` Loop ব্যবহার করা হয়।
2. সরাসরি Dictionary Loop করলে শুধু Keys পাওয়া যায়।
3. `keys()` Method দিয়ে Keys Access করা যায়।
4. `values()` Method দিয়ে Values Access করা যায়।
5. `items()` Method দিয়ে Key-Value Pairs Access করা যায়।
6. `student[key]` ব্যবহার করে Key-এর Value Access করা যায়।
7. Loop-এর মধ্যে `if` Statement ব্যবহার করা যায়।
8. Existing Values Loop-এর মধ্যে Update করা যায়।
9. Iteration চলাকালীন Dictionary-এর Items Add বা Remove করা থেকে বিরত থাকা উচিত।
10. Nested Dictionary Access করার জন্য Nested Loop ব্যবহার করা যায়।

---

## 12. Common Beginner Mistakes

### Mistake 1: Expecting Values from a Direct Loop

Incorrect:

```python
student = {
    "name": "Masum",
    "age": 22
}

for value in student:
    print(value)
```

**Output:**

```text
name
age
```

এখানে Values নয়, Keys পাওয়া যাবে।

**Correct Way:**

```python
for value in student.values():
    print(value)
```

**Output:**

```text
Masum
22
```

### Mistake 2: Forgetting items() When Using Two Variables

Incorrect:

```python
student = {
    "name": "Masum",
    "age": 22
}

for key, value in student:
    print(key, value)
```

এখানে প্রতিটি Dictionary Key-কে দুইটি Variable-এ Unpack করার চেষ্টা করা হচ্ছে। Key-এর সংখ্যা দুইটি Character না হলে `ValueError` হতে পারে।

**Correct Way:**

```python
for key, value in student.items():
    print(key, value)
```

**Output:**

```text
name Masum
age 22
```

### Mistake 3: Modifying Dictionary Size During Iteration

Incorrect:

```python
student = {
    "name": "Masum",
    "age": 22
}

for key in student:
    student["department"] = "CSE"
```

Dictionary-এর Iteration চলাকালীন নতুন Item Add করলে `RuntimeError` হতে পারে।

**Correct Way:**

প্রথমে Loop শেষ করে তারপর নতুন Item Add করো।

```python
student = {
    "name": "Masum",
    "age": 22
}

for key in student:
    print(key)

student["department"] = "CSE"

print(student)
```

**Output:**

```text
name
age
{'name': 'Masum', 'age': 22, 'department': 'CSE'}
```

---

## 13. Practice Exercises

### Exercise 1

একটি Dictionary থেকে সব Keys Print করো।

**Solution:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

for key in student:
    print(key)
```

**Output:**

```text
name
age
department
```

### Exercise 2

একটি Dictionary থেকে সব Values Print করো।

**Solution:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

for value in student.values():
    print(value)
```

**Output:**

```text
Masum
22
CSE
```

### Exercise 3

Dictionary-এর সব Key এবং Value একসঙ্গে Print করো।

**Solution:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

for key, value in student.items():
    print(key, "=", value)
```

**Output:**

```text
name = Masum
age = 22
department = CSE
```

### Exercise 4

নিচের Dictionary থেকে শুধু 80 বা তার বেশি Marks পাওয়া Students-এর নাম Print করো।

**Solution:**

```python
marks = {
    "Masum": 85,
    "Rahim": 70,
    "Karim": 90
}

for name, mark in marks.items():
    if mark >= 80:
        print(name)
```

**Output:**

```text
Masum
Karim
```

### Exercise 5

Loop ব্যবহার করে প্রতিটি Subject-এর Marks 10 করে বাড়াও।

**Solution:**

```python
marks = {
    "Python": 70,
    "Java": 75,
    "C++": 80
}

for subject in marks:
    marks[subject] += 10

print(marks)
```

**Output:**

```text
{'Python': 80, 'Java': 85, 'C++': 90}
```

### Exercise 6

নিচের Code-এর Output Predict করো।

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

for key, value in student.items():
    print(value)
```

**Solution:**

```text
Masum
22
CSE
```

---

## 14. Chapter Summary

এই Topic-এ আমরা Dictionary Iteration শিখেছি।

- `for` Loop দিয়ে Dictionary-এর Items Access করা যায়।
- সরাসরি Dictionary Loop করলে Keys পাওয়া যায়।
- `keys()` দিয়ে Keys Access করা যায়।
- `values()` দিয়ে Values Access করা যায়।
- `items()` দিয়ে Key-Value Pairs Access করা যায়।
- Nested Dictionary-এর জন্য Nested Loop ব্যবহার করা যায়।
- Iteration চলাকালীন Dictionary-এর Size পরিবর্তন করা উচিত নয়।

---

## 15. Self-Assessment Checklist

নিজে যাচাই করো:

- [ ] `for` Loop দিয়ে Dictionary Iterate করতে পারি।
- [ ] Dictionary-এর সব Keys Print করতে পারি।
- [ ] Dictionary-এর সব Values Print করতে পারি।
- [ ] `items()` দিয়ে Key-Value Pairs Access করতে পারি।
- [ ] Loop-এর মধ্যে `if` Statement ব্যবহার করতে পারি।
- [ ] Loop ব্যবহার করে Dictionary Values Update করতে পারি।
- [ ] Nested Dictionary Iterate করতে পারি।
- [ ] Dictionary Iteration-এর Common Mistakes বুঝতে পেরেছি।

---

## 16. Next Topic

**68. Nested Dictionaries in Python**

পরবর্তী Topic-এ আমরা Nested Dictionary কী, কীভাবে তৈরি করতে হয় এবং কীভাবে একটি Dictionary-এর মধ্যে আরেকটি Dictionary রাখা যায় তা বিস্তারিত শিখব।