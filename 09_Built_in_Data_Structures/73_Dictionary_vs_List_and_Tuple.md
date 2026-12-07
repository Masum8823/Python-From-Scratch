# 73. Dictionary vs List and Tuple in Python

## 1. Introduction

Python-এর List, Tuple এবং Dictionary হলো তিনটি গুরুত্বপূর্ণ Built-in Data Structures।

এগুলো ব্যবহার করে একাধিক Data একসঙ্গে Store এবং Manage করা যায়।

তবে এদের Structure, Data Access এবং Mutability-এর মধ্যে কিছু পার্থক্য রয়েছে।

- **List:** Ordered এবং Mutable Collection।
- **Tuple:** Ordered এবং Immutable Collection।
- **Dictionary:** Key-Value Pairs আকারে Data Store করে এবং Mutable।

---

## 2. Basic Structure of List, Tuple and Dictionary

তিনটি Data Structure-এর Syntax আলাদা।

**Example:**

```python
# List
students_list = ["Masum", "Rahim", "Karim"]

# Tuple
students_tuple = ("Masum", "Rahim", "Karim")

# Dictionary
students_dict = {
    1: "Masum",
    2: "Rahim",
    3: "Karim"
}

print(students_list)
print(students_tuple)
print(students_dict)
```

**Output:**

```text
['Masum', 'Rahim', 'Karim']
('Masum', 'Rahim', 'Karim')
{1: 'Masum', 2: 'Rahim', 3: 'Karim'}
```

এখানে:

- List তৈরি করতে Square Brackets `[]` ব্যবহার করা হয়েছে।
- Tuple তৈরি করতে Parentheses `()` ব্যবহার করা হয়েছে।
- Dictionary তৈরি করতে Curly Braces `{}` ব্যবহার করা হয়েছে।

---

## 3. Difference Between List, Tuple and Dictionary

| Feature | List | Tuple | Dictionary |
|---|---|---|---|
| Syntax | `[]` | `()` | `{}` |
| Data Storage | Items | Items | Key-Value Pairs |
| Ordered | Yes | Yes | Yes |
| Mutable | Yes | No | Yes |
| Duplicate Values | Allowed | Allowed | Allowed |
| Duplicate Keys | Not Applicable | Not Applicable | Not Allowed |
| Indexing | Supported | Supported | Direct Positional Indexing নেই |
| Data Access | Index | Index | Key |
| Adding Items | Supported | Not Directly Supported | Supported |
| Removing Items | Supported | Not Directly Supported | Supported |

**Note:** Python 3.7 থেকে Dictionary Insertion Order সংরক্ষণ করে।

---

## 4. Difference in Data Access

List এবং Tuple-এর Items Index ব্যবহার করে Access করা যায়।

অন্যদিকে Dictionary-এর Values Access করতে Key ব্যবহার করতে হয়।

**Example:**

```python
# List
students_list = ["Masum", "Rahim", "Karim"]
print(students_list[0])

# Tuple
students_tuple = ("Masum", "Rahim", "Karim")
print(students_tuple[0])

# Dictionary
students_dict = {
    "name": "Masum",
    "department": "CSE"
}

print(students_dict["name"])
```

**Output:**

```text
Masum
Masum
Masum
```

এখানে:

- List-এর প্রথম Item Access করতে Index `0` ব্যবহার হয়েছে।
- Tuple-এর প্রথম Item Access করতে Index `0` ব্যবহার হয়েছে।
- Dictionary-এর Value Access করতে `"name"` Key ব্যবহার হয়েছে।

---

## 5. Difference in Mutability

**Mutability** বলতে কোনো Data Structure তৈরি করার পর তার Items পরিবর্তন করা যায় কি না, তা বোঝায়।

- List Mutable।
- Tuple Immutable।
- Dictionary Mutable।

### List Example

```python
students = ["Masum", "Rahim"]

students[0] = "Karim"

print(students)
```

**Output:**

```text
['Karim', 'Rahim']
```

এখানে List-এর প্রথম Item পরিবর্তন হয়েছে।

### Tuple Example

```python
students = ("Masum", "Rahim")

students[0] = "Karim"
```

**Output:**

```text
TypeError: 'tuple' object does not support item assignment
```

এখানে Tuple-এর Item পরিবর্তন করা যায় না।

### Dictionary Example

```python
student = {
    "name": "Masum",
    "department": "CSE"
}

student["name"] = "Karim"

print(student)
```

**Output:**

```text
{'name': 'Karim', 'department': 'CSE'}
```

এখানে Dictionary-এর Value পরিবর্তন হয়েছে।

---

## 6. Difference in Adding New Items

List এবং Dictionary-তে নতুন Items যোগ করা যায়। কিন্তু Tuple-এ সরাসরি নতুন Item যোগ করা যায় না।

### List

```python
students = ["Masum", "Rahim"]

students.append("Karim")

print(students)
```

**Output:**

```text
['Masum', 'Rahim', 'Karim']
```

### Tuple

```python
students = ("Masum", "Rahim")

students = students + ("Karim",)

print(students)
```

**Output:**

```text
('Masum', 'Rahim', 'Karim')
```

এখানে নতুন Tuple তৈরি করে পুরোনো Variable-এ Assign করা হয়েছে। Original Tuple পরিবর্তন হয়নি।

### Dictionary

```python
student = {
    "name": "Masum"
}

student["department"] = "CSE"

print(student)
```

**Output:**

```text
{'name': 'Masum', 'department': 'CSE'}
```

এখানে নতুন Key-Value Pair যোগ হয়েছে।

---

## 7. Difference in Removing Items

List এবং Dictionary থেকে Items Remove করা যায়। Tuple থেকে সরাসরি কোনো Item Remove করা যায় না।

### List

```python
students = ["Masum", "Rahim", "Karim"]

students.remove("Rahim")

print(students)
```

**Output:**

```text
['Masum', 'Karim']
```

### Tuple

```python
students = ("Masum", "Rahim", "Karim")

students = students[:1] + students[2:]

print(students)
```

**Output:**

```text
('Masum', 'Karim')
```

এখানে নতুন Tuple তৈরি করা হয়েছে। Original Tuple পরিবর্তন হয়নি।

### Dictionary

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

del student["age"]

print(student)
```

**Output:**

```text
{'name': 'Masum', 'department': 'CSE'}
```

এখানে `"age"` Key-সহ তার Value Remove হয়েছে।

---

## 8. Difference in Duplicate Data

List এবং Tuple-এ Duplicate Values রাখা যায়। Dictionary-তে Duplicate Values রাখা গেলেও Duplicate Keys রাখা যায় না।

### List

```python
numbers = [10, 20, 10, 30]

print(numbers)
```

**Output:**

```text
[10, 20, 10, 30]
```

### Tuple

```python
numbers = (10, 20, 10, 30)

print(numbers)
```

**Output:**

```text
(10, 20, 10, 30)
```

### Dictionary

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE",
    "cgpa": 3.95
}

print(student)
```

**Output:**

```text
{'name': 'Masum', 'age': 22, 'department': 'CSE', 'cgpa': 3.95}
```

Dictionary-তে একই Key একাধিকবার দিলে সর্বশেষ Value কার্যকর হয়।

**Example:**

```python
student = {
    "name": "Masum",
    "name": "Rahim"
}

print(student)
```

**Output:**

```text
{'name': 'Rahim'}
```

এখানে `"name"` Key-এর সর্বশেষ Value `"Rahim"` রাখা হয়েছে।

---

## 9. When to Use List?

যখন একাধিক Data Store করতে হবে এবং পরে Data Add, Remove বা Modify করার প্রয়োজন হবে, তখন List ব্যবহার করা ভালো।

**Example:**

```python
subjects = ["Python", "Java", "C++"]

subjects.append("C")

print(subjects)
```

**Output:**

```text
['Python', 'Java', 'C++', 'C']
```

**List ব্যবহার করার ক্ষেত্র:**

1. Student Names Store করতে।
2. Shopping Items Store করতে।
3. Marks বা Scores Store করতে।
4. To-do Lists তৈরি করতে।
5. Data Add, Remove বা Update করতে।

---

## 10. When to Use Tuple?

যখন Data Store করার পর সেটি পরিবর্তন করার প্রয়োজন নেই, তখন Tuple ব্যবহার করা ভালো।

**Example:**

```python
coordinates = (10, 20)

print(coordinates)
```

**Output:**

```text
(10, 20)
```

**Tuple ব্যবহার করার ক্ষেত্র:**

1. Fixed Coordinates Store করতে।
2. Days বা Months-এর Fixed Data Store করতে।
3. Constant Configuration Data Store করতে।
4. Function থেকে একাধিক Value Return করতে।
5. পরিবর্তন করা যাবে না এমন Related Data Store করতে।

---

## 11. When to Use Dictionary?

যখন Data Key-Value Pair আকারে Store করতে হবে এবং Key ব্যবহার করে দ্রুত Access করতে হবে, তখন Dictionary ব্যবহার করা ভালো।

**Example:**

```python
student = {
    "name": "Masum",
    "department": "CSE",
    "cgpa": 3.95
}

print(student["name"])
print(student["cgpa"])
```

**Output:**

```text
Masum
3.95
```

**Dictionary ব্যবহার করার ক্ষেত্র:**

1. Student Information Store করতে।
2. Product Details Store করতে।
3. Employee Records Manage করতে।
4. User Profile তৈরি করতে।
5. Key দিয়ে Data Access করতে।

---

## 12. Comparing List, Tuple and Dictionary in a Real Example

ধরো, একজন Student-এর Name, Department এবং CGPA Store করতে হবে।

তিনটি Data Structure ব্যবহার করে একই Information Store করা যায়।

### Using List

```python
student = ["Masum", "CSE", 3.95]

print(student[0])
print(student[1])
print(student[2])
```

**Output:**

```text
Masum
CSE
3.95
```

### Using Tuple

```python
student = ("Masum", "CSE", 3.95)

print(student[0])
print(student[1])
print(student[2])
```

**Output:**

```text
Masum
CSE
3.95
```

### Using Dictionary

```python
student = {
    "name": "Masum",
    "department": "CSE",
    "cgpa": 3.95
}

print(student["name"])
print(student["department"])
print(student["cgpa"])
```

**Output:**

```text
Masum
CSE
3.95
```

Dictionary ব্যবহার করলে প্রতিটি Data-এর অর্থ বোঝা সহজ হয়, কারণ প্রতিটি Value-এর সঙ্গে একটি নির্দিষ্ট Key থাকে।

---

## 13. Important Points to Remember

1. List, Tuple এবং Dictionary হলো Python-এর Built-in Data Structures।
2. List তৈরি করতে `[]` ব্যবহার করা হয়।
3. Tuple তৈরি করতে `()` ব্যবহার করা হয়।
4. Dictionary তৈরি করতে `{}` ব্যবহার করা হয়।
5. List এবং Tuple-এ Index ব্যবহার করে Data Access করা যায়।
6. Dictionary-তে Key ব্যবহার করে Value Access করা হয়।
7. List এবং Dictionary Mutable।
8. Tuple Immutable।
9. List এবং Tuple-এ Duplicate Values রাখা যায়।
10. Dictionary-তে Duplicate Values রাখা যায়, কিন্তু Duplicate Keys রাখা যায় না।
11. Dictionary Key-Value Pair আকারে Data Store করে।
12. প্রয়োজন অনুযায়ী সঠিক Data Structure নির্বাচন করা উচিত।

---

## 14. Common Beginner Mistakes

### Mistake 1: Confusing List and Tuple

```python
numbers = [10, 20, 30]

numbers[0] = 100

print(numbers)
```

**Output:**

```text
[100, 20, 30]
```

List Mutable হওয়ায় Item পরিবর্তন করা যায়।

কিন্তু Tuple-এর ক্ষেত্রে:

```python
numbers = (10, 20, 30)

numbers[0] = 100
```

**Output:**

```text
TypeError: 'tuple' object does not support item assignment
```

### Mistake 2: Accessing Dictionary Using an Index

Incorrect:

```python
student = {
    "name": "Masum",
    "department": "CSE"
}

print(student[0])
```

এখানে `0` নামে কোনো Key নেই। তাই `KeyError` হবে।

**Correct Way:**

```python
print(student["name"])
```

**Output:**

```text
Masum
```

### Mistake 3: Forgetting the Comma in a Single-Item Tuple

Incorrect:

```python
student = ("Masum")

print(type(student))
```

**Output:**

```text
<class 'str'>
```

এটি Tuple নয়, String।

**Correct Way:**

```python
student = ("Masum",)

print(type(student))
```

**Output:**

```text
<class 'tuple'>
```

Single-item Tuple তৈরি করতে Comma ব্যবহার করতে হয়।

### Mistake 4: Using Duplicate Dictionary Keys

```python
student = {
    "name": "Masum",
    "name": "Karim"
}

print(student)
```

**Output:**

```text
{'name': 'Karim'}
```

Dictionary-তে Duplicate Key রাখা যায় না। সর্বশেষ Value কার্যকর হয়।

---

## 15. Practice Exercises

### Exercise 1

List, Tuple এবং Dictionary তৈরি করে Print করো।

**Solution:**

```python
my_list = [10, 20, 30]
my_tuple = (10, 20, 30)
my_dict = {"a": 10, "b": 20, "c": 30}

print(my_list)
print(my_tuple)
print(my_dict)
```

**Output:**

```text
[10, 20, 30]
(10, 20, 30)
{'a': 10, 'b': 20, 'c': 30}
```

### Exercise 2

একটি List-এর প্রথম Item পরিবর্তন করো।

**Solution:**

```python
numbers = [10, 20, 30]

numbers[0] = 100

print(numbers)
```

**Output:**

```text
[100, 20, 30]
```

### Exercise 3

একটি Dictionary-এর Value পরিবর্তন করো।

**Solution:**

```python
student = {
    "name": "Masum",
    "cgpa": 3.80
}

student["cgpa"] = 3.95

print(student)
```

**Output:**

```text
{'name': 'Masum', 'cgpa': 3.95}
```

### Exercise 4

একটি Tuple-এর দ্বিতীয় Item Access করো।

**Solution:**

```python
subjects = ("Python", "Java", "C++")

print(subjects[1])
```

**Output:**

```text
Java
```

### Exercise 5

একটি Dictionary থেকে Student-এর Name এবং Department Print করো।

**Solution:**

```python
student = {
    "name": "Masum",
    "department": "CSE",
    "cgpa": 3.95
}

print(student["name"])
print(student["department"])
```

**Output:**

```text
Masum
CSE
```

### Exercise 6

নিচের Code-এর Output Predict করো।

```python
numbers = [10, 20, 10, 30]

numbers[1] = 50

print(numbers)
```

**Solution:**

```text
[10, 50, 10, 30]
```

### Exercise 7

নিচের Dictionary-এর Output Predict করো।

```python
student = {
    "name": "Masum",
    "cgpa": 3.80,
    "name": "Rahim"
}

print(student)
```

**Solution:**

```text
{'name': 'Rahim', 'cgpa': 3.8}
```

কারণ Duplicate Key থাকলে সর্বশেষ Value কার্যকর হয়।

---

## 16. Chapter Summary

এই Topic-এ আমরা List, Tuple এবং Dictionary-এর মধ্যে পার্থক্য শিখেছি।

- List হলো Ordered এবং Mutable Collection।
- Tuple হলো Ordered এবং Immutable Collection।
- Dictionary Key-Value Pairs আকারে Data Store করে।
- List এবং Tuple-এ Index ব্যবহার করে Data Access করা যায়।
- Dictionary-তে Key ব্যবহার করে Data Access করা হয়।
- List এবং Dictionary পরিবর্তন করা যায়।
- Tuple সরাসরি পরিবর্তন করা যায় না।
- প্রয়োজন অনুযায়ী সঠিক Data Structure নির্বাচন করা উচিত।

---

## 17. Self-Assessment Checklist

নিজে যাচাই করো:

- [ ] List, Tuple এবং Dictionary-এর Structure বুঝতে পেরেছি।
- [ ] তিনটির মধ্যে পার্থক্য বলতে পারি।
- [ ] Mutable এবং Immutable বুঝতে পেরেছি।
- [ ] Index এবং Key দিয়ে Data Access করতে পারি।
- [ ] তিনটি Data Structure-এ Data Add ও Remove করার নিয়ম বুঝেছি।
- [ ] Duplicate Values এবং Duplicate Keys-এর পার্থক্য বুঝেছি।
- [ ] কখন List ব্যবহার করতে হয় জানি।
- [ ] কখন Tuple ব্যবহার করতে হয় জানি।
- [ ] কখন Dictionary ব্যবহার করতে হয় জানি।

---

## 18. Next Topic

**74. Mutable vs Immutable Data Structures in Python**

পরবর্তী Topic-এ আমরা Mutable এবং Immutable Data Structures সম্পর্কে বিস্তারিত শিখব।