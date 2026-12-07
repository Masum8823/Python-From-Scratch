# 78. Nested Data Structures in Real Programs

## 1. Introduction

Python-এ একটি data structure-এর ভিতরে অন্য data structure রাখাকে **Nested Data Structure** বলা হয়।

উদাহরণ:

- List-এর ভিতরে List
- List-এর ভিতরে Dictionary
- Dictionary-এর ভিতরে Dictionary
- Dictionary-এর ভিতরে List
- List-এর ভিতরে Tuple

বাস্তব প্রোগ্রামে অনেক ধরনের related data একসঙ্গে সংরক্ষণ করার জন্য Nested Data Structures ব্যবহার করা হয়।

## 2. Nested List in Real Programs

একটি List-এর ভিতরে একাধিক List রাখা যায়।

### Example: Student Marks

```python
students = [
    ["Masum", 85, 90, 95],
    ["Rahim", 80, 75, 88],
    ["Karim", 90, 85, 92]
]

print(students)
```

**Output:**
```text
[['Masum', 85, 90, 95], ['Rahim', 80, 75, 88], ['Karim', 90, 85, 92]]
```

**Explanation:**

- প্রতিটি inner List একজন Student-এর information রাখে।
- প্রথম element হলো Student-এর Name।
- বাকি elements হলো Marks।

### Accessing Nested List Elements

```python
print(students[0][0])
print(students[0][1])
print(students[1][0])
```

**Output:**
```text
Masum
85
Rahim
```

**Explanation:**

- `students[0]` → প্রথম Student-এর List।
- `students[0][0]` → প্রথম Student-এর Name।
- `students[0][1]` → প্রথম Student-এর প্রথম Mark।

## 3. List of Dictionaries

বাস্তব প্রোগ্রামে একাধিক Student বা Product-এর information সংরক্ষণ করতে List of Dictionaries ব্যবহার করা হয়।

### Example: Student Records

```python
students = [
    {
        "name": "Masum",
        "department": "CSE",
        "cgpa": 3.95
    },
    {
        "name": "Rahim",
        "department": "EEE",
        "cgpa": 3.75
    },
    {
        "name": "Karim",
        "department": "CSE",
        "cgpa": 3.60
    }
]

print(students)
```

**Output:**
```text
[{'name': 'Masum', 'department': 'CSE', 'cgpa': 3.95}, {'name': 'Rahim', 'department': 'EEE', 'cgpa': 3.75}, {'name': 'Karim', 'department': 'CSE', 'cgpa': 3.6}]
```

### Accessing Student Information

```python
print(students[0]["name"])
print(students[1]["department"])
print(students[2]["cgpa"])
```

**Output:**
```text
Masum
EEE
3.6
```

**Explanation:**

- `students[0]` → প্রথম Student-এর Dictionary।
- `["name"]` → Name-এর Value।
- `["department"]` → Department-এর Value।
- `["cgpa"]` → CGPA-এর Value।

## 4. Dictionary of Lists

একটি Dictionary-এর Values হিসেবে List রাখা যায়।

### Example: Subject-wise Student Marks

```python
marks = {
    "Python": [85, 90, 95],
    "Java": [80, 75, 88],
    "C++": [90, 85, 92]
}

print(marks)
```

**Output:**
```text
{'Python': [85, 90, 95], 'Java': [80, 75, 88], 'C++': [90, 85, 92]}
```

### Accessing Values

```python
print(marks["Python"])
print(marks["Java"][0])
print(marks["C++"][2])
```

**Output:**
```text
[85, 90, 95]
80
92
```

**Explanation:**

- `marks["Python"]` → Python-এর সব Marks।
- `marks["Java"][0]` → Java-এর প্রথম Mark।
- `marks["C++"][2]` → C++-এর তৃতীয় Mark।

## 5. Nested Dictionary

একটি Dictionary-এর ভিতরে অন্য Dictionary রাখাকে Nested Dictionary বলা হয়।

### Example: University Student Information

```python
students = {
    "student1": {
        "name": "Masum",
        "department": "CSE",
        "cgpa": 3.95
    },
    "student2": {
        "name": "Rahim",
        "department": "EEE",
        "cgpa": 3.75
    }
}

print(students["student1"]["name"])
print(students["student2"]["cgpa"])
```

**Output:**
```text
Masum
3.75
```

**Explanation:**

প্রথমে outer Dictionary থেকে Student ID access করতে হয়। এরপর inner Dictionary থেকে প্রয়োজনীয় information নেওয়া যায়।

## 6. Dictionary Containing Lists and Dictionaries

একটি Dictionary-এর ভিতরে List এবং Dictionary একসঙ্গে রাখা যায়।

### Example: Course Information

```python
course = {
    "course_name": "Python Programming",
    "teacher": "Ayesha Siddiqua",
    "students": [
        {
            "name": "Masum",
            "marks": [85, 90, 95]
        },
        {
            "name": "Rahim",
            "marks": [80, 75, 88]
        }
    ]
}

print(course["course_name"])
print(course["students"][0]["name"])
print(course["students"][0]["marks"][1])
```

**Output:**
```text
Python Programming
Masum
90
```

**Explanation:**

- `course["course_name"]` → Course Name।
- `course["students"]` → Student List।
- `course["students"][0]` → প্রথম Student-এর Dictionary।
- `["marks"][1]` → প্রথম Student-এর দ্বিতীয় Mark।

## 7. Iterating Through Nested Data Structures

Nested Data Structures-এর information access করার জন্য Nested Loops ব্যবহার করা যায়।

### Example: Display All Student Records

```python
students = [
    {"name": "Masum", "cgpa": 3.95},
    {"name": "Rahim", "cgpa": 3.75},
    {"name": "Karim", "cgpa": 3.60}
]

for student in students:
    print("Name:", student["name"])
    print("CGPA:", student["cgpa"])
    print()
```

**Output:**
```text
Name: Masum
CGPA: 3.95

Name: Rahim
CGPA: 3.75

Name: Karim
CGPA: 3.6
```

**Explanation:**

- Loop প্রতিটি Student-এর Dictionary access করে।
- `student["name"]` দিয়ে Name পাওয়া যায়।
- `student["cgpa"]` দিয়ে CGPA পাওয়া যায়।

## 8. Modifying Nested Data Structures

Nested Data Structures-এর ভিতরের data প্রয়োজন অনুযায়ী পরিবর্তন করা যায়।

### Example 1: Updating a Value

```python
student = {
    "name": "Masum",
    "marks": [80, 85, 90]
}

student["marks"][0] = 95

print(student)
```

**Output:**
```text
{'name': 'Masum', 'marks': [95, 85, 90]}
```

### Example 2: Adding New Data

```python
student = {
    "name": "Masum",
    "marks": [80, 85, 90]
}

student["marks"].append(95)

print(student)
```

**Output:**
```text
{'name': 'Masum', 'marks': [80, 85, 90, 95]}
```

### Example 3: Adding a New Dictionary

```python
students = [
    {"name": "Masum", "cgpa": 3.95},
    {"name": "Rahim", "cgpa": 3.75}
]

students.append({
    "name": "Karim",
    "cgpa": 3.60
})

print(students)
```

**Output:**
```text
[{'name': 'Masum', 'cgpa': 3.95}, {'name': 'Rahim', 'cgpa': 3.75}, {'name': 'Karim', 'cgpa': 3.6}]
```

## 9. Real-World Example: Shopping Cart

একটি Shopping Cart-এ একাধিক Product-এর information সংরক্ষণ করতে Nested Data Structures ব্যবহার করা যায়।

### Example:

```python
cart = [
    {
        "product": "Keyboard",
        "price": 1200,
        "quantity": 2
    },
    {
        "product": "Mouse",
        "price": 600,
        "quantity": 1
    },
    {
        "product": "Monitor",
        "price": 12000,
        "quantity": 1
    }
]

total = 0

for item in cart:
    subtotal = item["price"] * item["quantity"]
    total += subtotal

print("Total Price:", total)
```

**Output:**
```text
Total Price: 15000
```

**Explanation:**

প্রতিটি Product-এর Price এবং Quantity ব্যবহার করে Subtotal বের করা হয়েছে। এরপর সব Subtotal যোগ করে Total Price বের করা হয়েছে।

## 10. Real-World Example: Student Management System

Nested Data Structures ব্যবহার করে একটি ছোট Student Management System তৈরি করা যায়।

### Example:

```python
students = [
    {
        "id": 101,
        "name": "Masum",
        "department": "CSE",
        "cgpa": 3.95
    },
    {
        "id": 102,
        "name": "Rahim",
        "department": "EEE",
        "cgpa": 3.75
    },
    {
        "id": 103,
        "name": "Karim",
        "department": "CSE",
        "cgpa": 3.60
    }
]

for student in students:
    if student["department"] == "CSE":
        print(student["name"], student["cgpa"])
```

**Output:**
```text
Masum 3.95
Karim 3.6
```

**Explanation:**

- প্রতিটি Student-এর information একটি Dictionary-তে রাখা হয়েছে।
- সব Dictionary একটি List-এর ভিতরে রাখা হয়েছে।
- Loop দিয়ে প্রতিটি Student-এর Department পরীক্ষা করা হয়েছে।
- শুধু CSE Department-এর Students-এর information print করা হয়েছে।

## 11. Important Points to Remember

1. Nested Data Structure হলো একটি data structure-এর ভিতরে অন্য data structure।
2. List-এর ভিতরে List রাখা যায়।
3. List-এর ভিতরে Dictionary রাখা যায়।
4. Dictionary-এর ভিতরে List রাখা যায়।
5. Dictionary-এর ভিতরে Dictionary রাখা যায়।
6. Nested data access করতে একাধিক index বা key ব্যবহার করতে হয়।
7. Nested Loops দিয়ে nested data iterate করা যায়।
8. Nested Data Structures-এর elements update এবং modify করা যায়।
9. Student Management System ও Shopping Cart-এর মতো প্রোগ্রামে এগুলো ব্যবহার করা হয়।
10. Data-এর structure বুঝে সঠিক index এবং key ব্যবহার করতে হয়।

## 12. Common Beginner Mistakes

### Mistake 1: Using the Wrong Index

```python
students = [
    {"name": "Masum", "cgpa": 3.95},
    {"name": "Rahim", "cgpa": 3.75}
]

print(students[1]["name"])
```

**Output:**
```text
Rahim
```

**Explanation:**

- `students[1]` দ্বিতীয় Dictionary access করে।
- `["name"]` তার Name access করে।

### Mistake 2: Accessing a Wrong Key

```python
student = {
    "name": "Masum",
    "cgpa": 3.95
}

print(student["department"])
```

**Output:**
```text
KeyError: 'department'
```

**Reason:** Dictionary-তে `department` নামে কোনো Key নেই।

**Correct Way:**

```python
print(student.get("department", "Not Found"))
```

**Output:**
```text
Not Found
```

### Mistake 3: Forgetting Nested Structure

```python
student = {
    "name": "Masum",
    "marks": [80, 90, 95]
}

print(student["marks"][1])
```

**Output:**
```text
90
```

**Explanation:**

প্রথমে Dictionary থেকে `marks` List access করতে হয়। এরপর `[1]` দিয়ে List-এর দ্বিতীয় element পাওয়া যায়।

### Mistake 4: Using a Key Instead of an Index

```python
students = [
    {"name": "Masum"},
    {"name": "Rahim"}
]

print(students["name"])
```

**Output:**
```text
TypeError
```

**Reason:** `students` একটি List। তাই প্রথমে index দিয়ে Dictionary access করতে হবে।

**Correct Way:**

```python
print(students[0]["name"])
```

**Output:**
```text
Masum
```

## 13. Practice Exercises with Solutions

### Exercise 1: Access Nested List

দ্বিতীয় List-এর প্রথম element print করো।

```python
numbers = [
    [10, 20],
    [30, 40],
    [50, 60]
]

print(numbers[1][0])
```

**Output:**
```text
30
```

### Exercise 2: Access Student Information

Masum-এর CGPA print করো।

```python
student = {
    "name": "Masum",
    "details": {
        "department": "CSE",
        "cgpa": 3.95
    }
}

print(student["details"]["cgpa"])
```

**Output:**
```text
3.95
```

### Exercise 3: Calculate Total Marks

একজন Student-এর সব Marks-এর যোগফল বের করো।

```python
student = {
    "name": "Masum",
    "marks": [80, 90, 95]
}

total = 0

for mark in student["marks"]:
    total += mark

print("Total Marks:", total)
```

**Output:**
```text
Total Marks: 265
```

### Exercise 4: Display All Product Names

```python
products = [
    {"name": "Keyboard", "price": 1200},
    {"name": "Mouse", "price": 600},
    {"name": "Monitor", "price": 12000}
]

for product in products:
    print(product["name"])
```

**Output:**
```text
Keyboard
Mouse
Monitor
```

### Exercise 5: Find Students with High CGPA

যেসব Student-এর CGPA 3.80 বা তার বেশি, তাদের Name print করো।

```python
students = [
    {"name": "Masum", "cgpa": 3.95},
    {"name": "Rahim", "cgpa": 3.75},
    {"name": "Karim", "cgpa": 3.90}
]

for student in students:
    if student["cgpa"] >= 3.80:
        print(student["name"])
```

**Output:**
```text
Masum
Karim
```

## 14. Chapter Summary

এই topic-এ আমরা শিখেছি:

- Nested Data Structures কী।
- Nested List এবং Nested Dictionary।
- List of Dictionaries।
- Dictionary of Lists।
- Nested data access এবং modification।
- Nested Loops ব্যবহার।
- Student Management System তৈরি।
- Shopping Cart-এর Total Price calculation।
- Real-world programming-এ Nested Data Structures-এর ব্যবহার।

## 15. Self-Assessment Checklist

নিজেকে যাচাই করো:

- [ ] Nested Data Structure কী বুঝতে পারি।
- [ ] Nested List তৈরি করতে পারি।
- [ ] List of Dictionaries তৈরি করতে পারি।
- [ ] Dictionary of Lists তৈরি করতে পারি।
- [ ] Nested Dictionary access করতে পারি।
- [ ] Nested data update করতে পারি।
- [ ] Nested Loops ব্যবহার করতে পারি।
- [ ] Student Records manage করতে পারি।
- [ ] Shopping Cart-এর Total Price calculate করতে পারি।
- [ ] Nested Data Structures-এর output predict করতে পারি।

## 16. Next Topic

**Topic 79: Data Structure Performance Basics**

পরবর্তী topic-এ আমরা শিখব List, Tuple, Set এবং Dictionary-এর basic performance ও কোন operation তুলনামূলকভাবে দ্রুত কাজ করে।