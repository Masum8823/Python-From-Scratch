# 68. Nested Dictionaries in Python

## 1. Introduction

Python-এ একটি Dictionary-এর ভিতরে আরেকটি Dictionary রাখাকে **Nested Dictionary** বলা হয়।

অর্থাৎ, যখন কোনো Dictionary-এর Value হিসেবে অন্য Dictionary ব্যবহার করা হয়, তখন সেটিকে Nested Dictionary বলে।

Nested Dictionary ব্যবহার করে একাধিক ব্যক্তি, Student বা Employee-এর তথ্য সুন্দরভাবে Organize করে রাখা যায়।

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

print(students)
```

**Output:**

```text
{'student1': {'name': 'Masum', 'age': 22}, 'student2': {'name': 'Rahim', 'age': 23}}
```

এখানে `students` Dictionary-এর মধ্যে দুটি Inner Dictionary রয়েছে।

---

## 2. Creating a Nested Dictionary

Nested Dictionary তৈরি করার জন্য একটি Dictionary-এর Value হিসেবে আরেকটি Dictionary লিখতে হয়।

**Syntax:**

```python
dictionary_name = {
    "key1": {
        "inner_key1": "value1",
        "inner_key2": "value2"
    },
    "key2": {
        "inner_key1": "value1",
        "inner_key2": "value2"
    }
}
```

**Example:**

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
        "cgpa": 3.80
    }
}

print(students)
```

**Output:**

```text
{'student1': {'name': 'Masum', 'department': 'CSE', 'cgpa': 3.95}, 'student2': {'name': 'Rahim', 'department': 'EEE', 'cgpa': 3.8}}
```

এখানে:

- `students` হলো Outer Dictionary।
- `student1` এবং `student2` হলো Outer Dictionary-এর Keys।
- প্রতিটি Student-এর তথ্য একটি Inner Dictionary-তে রাখা হয়েছে।

---

## 3. Nested Dictionary with Multiple Records

একটি Nested Dictionary-তে প্রয়োজন অনুযায়ী অনেকগুলো Record রাখা যায়।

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
    },
    "student3": {
        "name": "Karim",
        "age": 21
    }
}

print(len(students))
```

**Output:**

```text
3
```

এখানে Outer Dictionary-তে মোট তিনটি Student Record রয়েছে।

---

## 4. Nested Dictionary with More Details

প্রতিটি Inner Dictionary-তে একাধিক Key-Value Pair রাখা যায়।

**Example:**

```python
student = {
    "personal_info": {
        "name": "Masum",
        "age": 22,
        "city": "Dhaka"
    },
    "academic_info": {
        "department": "CSE",
        "university": "NUB",
        "cgpa": 3.95
    }
}

print(student)
```

**Output:**

```text
{'personal_info': {'name': 'Masum', 'age': 22, 'city': 'Dhaka'}, 'academic_info': {'department': 'CSE', 'university': 'NUB', 'cgpa': 3.95}}
```

এখানে Student-এর Personal এবং Academic Information আলাদা Inner Dictionary-তে রাখা হয়েছে।

---

## 5. Nested Dictionary Using dict() Constructor

`dict()` Constructor ব্যবহার করেও Nested Dictionary তৈরি করা যায়।

**Example:**

```python
student = dict(
    personal_info={
        "name": "Masum",
        "age": 22
    },
    academic_info={
        "department": "CSE",
        "cgpa": 3.95
    }
)

print(student)
```

**Output:**

```text
{'personal_info': {'name': 'Masum', 'age': 22}, 'academic_info': {'department': 'CSE', 'cgpa': 3.95}}
```

এখানে `dict()` Constructor-এর মাধ্যমে Outer Dictionary তৈরি করা হয়েছে এবং এর Values হিসেবে Inner Dictionaries ব্যবহার করা হয়েছে।

---

## 6. Nested Dictionary with Different Data Types

Nested Dictionary-এর ভিতরে বিভিন্ন Data Type-এর Value রাখা যায়।

যেমন:

- String
- Integer
- Float
- List
- Tuple
- Boolean
- Another Dictionary

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "cgpa": 3.95,
    "subjects": ["Python", "Java", "C++"],
    "is_active": True,
    "address": {
        "city": "Dhaka",
        "country": "Bangladesh"
    }
}

print(student)
```

**Output:**

```text
{'name': 'Masum', 'age': 22, 'cgpa': 3.95, 'subjects': ['Python', 'Java', 'C++'], 'is_active': True, 'address': {'city': 'Dhaka', 'country': 'Bangladesh'}}
```

এখানে একই Dictionary-এর মধ্যে List, Boolean এবং Nested Dictionary ব্যবহার করা হয়েছে।

---

## 7. Creating Deeply Nested Dictionaries

একটি Nested Dictionary-এর ভিতরে আরও একটি Dictionary রাখা যায়।

এভাবে একাধিক Level-এর Nested Dictionary তৈরি করা সম্ভব।

**Example:**

```python
university = {
    "department": {
        "CSE": {
            "student": {
                "name": "Masum",
                "cgpa": 3.95
            }
        }
    }
}

print(university)
```

**Output:**

```text
{'department': {'CSE': {'student': {'name': 'Masum', 'cgpa': 3.95}}}}
```

এখানে একাধিক Level-এর Dictionary রয়েছে:

1. `university`
2. `department`
3. `CSE`
4. `student`

---

## 8. Nested Dictionary Structure

Nested Dictionary-এর Structure বুঝতে নিচের উদাহরণটি দেখো।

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
```

**Structure:**

```text
students
│
├── student1
│   ├── name: Masum
│   └── age: 22
│
└── student2
    ├── name: Rahim
    └── age: 23
```

এখানে `students` হলো Main Dictionary এবং `student1`, `student2` হলো এর Inner Dictionary-এর Access Key।

---

## 9. Real-Life Uses of Nested Dictionaries

Nested Dictionary বিভিন্ন Real-Life Application-এ ব্যবহার করা হয়।

| Application | ব্যবহার |
|---|---|
| Student Management | Student-এর Personal ও Academic Information রাখা |
| Employee Management | Employee-এর Name, Salary ও Department রাখা |
| E-commerce | Product-এর Details ও Price রাখা |
| Library Management | Book-এর Name, Author ও Category রাখা |
| University Management | Department ও Student Information রাখা |

**Example:**

```python
employees = {
    "emp1": {
        "name": "Masum",
        "salary": 30000,
        "department": "IT"
    },
    "emp2": {
        "name": "Rahim",
        "salary": 35000,
        "department": "HR"
    }
}

print(employees)
```

**Output:**

```text
{'emp1': {'name': 'Masum', 'salary': 30000, 'department': 'IT'}, 'emp2': {'name': 'Rahim', 'salary': 35000, 'department': 'HR'}}
```

---

## 10. Important Points to Remember

1. একটি Dictionary-এর ভিতরে অন্য Dictionary থাকলে তাকে Nested Dictionary বলে।
2. Nested Dictionary-তে Outer এবং Inner Dictionary থাকে।
3. একটি Outer Dictionary-এর মধ্যে একাধিক Inner Dictionary রাখা যায়।
4. Inner Dictionary-তে প্রয়োজন অনুযায়ী একাধিক Key-Value Pair রাখা যায়।
5. Nested Dictionary-তে বিভিন্ন Data Type ব্যবহার করা যায়।
6. একাধিক Level-এর Nested Dictionary তৈরি করা সম্ভব।
7. Nested Dictionary Complex Data Organize করতে সাহায্য করে।
8. `dict()` Constructor দিয়েও Nested Dictionary তৈরি করা যায়।

---

## 11. Common Beginner Mistakes

### Mistake 1: Incorrect Dictionary Structure

Incorrect:

```python
student = {
    "student1":
        "name": "Masum",
        "age": 22
}
```

এখানে `"student1"`-এর Value হিসেবে Dictionary তৈরি করতে Curly Braces `{}` দেওয়া হয়নি।

**Correct Way:**

```python
student = {
    "student1": {
        "name": "Masum",
        "age": 22
    }
}

print(student)
```

**Output:**

```text
{'student1': {'name': 'Masum', 'age': 22}}
```

### Mistake 2: Missing Comma Between Items

Incorrect:

```python
student = {
    "student1": {
        "name": "Masum"
    }
    "student2": {
        "name": "Rahim"
    }
}
```

এখানে দুটি Inner Dictionary-এর মধ্যে Comma দেওয়া হয়নি।

**Correct Way:**

```python
student = {
    "student1": {
        "name": "Masum"
    },
    "student2": {
        "name": "Rahim"
    }
}
```

### Mistake 3: Confusing Outer and Inner Dictionaries

```python
students = {
    "student1": {
        "name": "Masum",
        "age": 22
    }
}

print(students["name"])
```

**Output:**

```text
KeyError: 'name'
```

কারণ `"name"` Outer Dictionary-এর Key নয়। এটি Inner Dictionary-এর Key।

Inner Dictionary-এর Value Access করতে সঠিক Key ব্যবহার করতে হবে।

**Correct Way:**

```python
print(students["student1"]["name"])
```

**Output:**

```text
Masum
```

এটি পরবর্তী Topic-এ বিস্তারিত শিখব।

---

## 12. Practice Exercises

### Exercise 1

দুটি Student-এর Information দিয়ে একটি Nested Dictionary তৈরি করো।

**Solution:**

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

print(students)
```

**Output:**

```text
{'student1': {'name': 'Masum', 'age': 22}, 'student2': {'name': 'Rahim', 'age': 23}}
```

### Exercise 2

একটি Nested Dictionary তৈরি করো যেখানে Student-এর Name, Department এবং CGPA থাকবে।

**Solution:**

```python
student = {
    "student1": {
        "name": "Masum",
        "department": "CSE",
        "cgpa": 3.95
    }
}

print(student)
```

**Output:**

```text
{'student1': {'name': 'Masum', 'department': 'CSE', 'cgpa': 3.95}}
```

### Exercise 3

Personal এবং Academic Information আলাদা Dictionary-তে Store করো।

**Solution:**

```python
student = {
    "personal_info": {
        "name": "Masum",
        "age": 22
    },
    "academic_info": {
        "department": "CSE",
        "cgpa": 3.95
    }
}

print(student)
```

**Output:**

```text
{'personal_info': {'name': 'Masum', 'age': 22}, 'academic_info': {'department': 'CSE', 'cgpa': 3.95}}
```

### Exercise 4

নিচের Dictionary-তে মোট কতজন Student আছে তা বের করো।

**Solution:**

```python
students = {
    "student1": {"name": "Masum"},
    "student2": {"name": "Rahim"},
    "student3": {"name": "Karim"}
}

print(len(students))
```

**Output:**

```text
3
```

### Exercise 5

নিচের Code-এর Output Predict করো।

```python
university = {
    "department": {
        "CSE": {
            "name": "Computer Science"
        }
    }
}

print(len(university))
print(len(university["department"]))
```

**Solution:**

```text
1
1
```

কারণ Outer Dictionary-তে একটি Key এবং তার Inner Dictionary-তে একটি Key রয়েছে।

---

## 13. Chapter Summary

এই Topic-এ আমরা Nested Dictionary সম্পর্কে শিখেছি।

- একটি Dictionary-এর ভিতরে অন্য Dictionary থাকলে তাকে Nested Dictionary বলে।
- Nested Dictionary তৈরি করতে Inner Dictionary ব্যবহার করা হয়।
- একটি Dictionary-এর মধ্যে একাধিক Inner Dictionary রাখা যায়।
- Nested Dictionary-তে বিভিন্ন Data Type ব্যবহার করা যায়।
- Multiple Levels-এর Nested Dictionary তৈরি করা সম্ভব।
- Student, Employee এবং Product Management-এর মতো Application-এ এটি ব্যবহার করা হয়।

---

## 14. Self-Assessment Checklist

নিজে যাচাই করো:

- [ ] Nested Dictionary কী বুঝতে পেরেছি।
- [ ] Nested Dictionary তৈরি করতে পারি।
- [ ] একাধিক Inner Dictionary তৈরি করতে পারি।
- [ ] `dict()` Constructor দিয়ে Nested Dictionary তৈরি করতে পারি।
- [ ] Nested Dictionary-এর Structure বুঝতে পারি।
- [ ] Different Data Types ব্যবহার করতে পারি।
- [ ] Real-Life Example দিয়ে Nested Dictionary তৈরি করতে পারি।

---

## 15. Next Topic

**69. Accessing and Modifying Nested Dictionaries in Python**

পরবর্তী Topic-এ আমরা Nested Dictionary-এর ভিতরের Data কীভাবে Access, Add, Update এবং Delete করতে হয় তা বিস্তারিত শিখব।