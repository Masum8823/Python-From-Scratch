# 69. Accessing and Modifying Nested Dictionaries in Python

## 1. Introduction

আগের Topic-এ আমরা **Nested Dictionary** তৈরি করা শিখেছি।

এখন শিখব কীভাবে Nested Dictionary-এর ভিতরের Data Access, Add, Update এবং Delete করতে হয়।

Nested Dictionary-এর মধ্যে একাধিক Dictionary থাকায় Data Access করার জন্য একাধিক Key ব্যবহার করতে হয়।

**Example:**

```python
student = {
    "student1": {
        "name": "Masum",
        "age": 22,
        "department": "CSE"
    }
}

print(student["student1"]["name"])
```

**Output:**

```text
Masum
```

এখানে:

- `student["student1"]` দিয়ে Inner Dictionary Access করা হয়েছে।
- `["name"]` দিয়ে Inner Dictionary-এর Name Access করা হয়েছে।

---

## 2. Accessing Nested Dictionary Elements

Nested Dictionary-এর কোনো নির্দিষ্ট Value Access করতে প্রথমে Outer Dictionary-এর Key এবং পরে Inner Dictionary-এর Key ব্যবহার করতে হয়।

**Syntax:**

```python
dictionary_name["outer_key"]["inner_key"]
```

**Example:**

```python
student = {
    "student1": {
        "name": "Masum",
        "age": 22,
        "department": "CSE"
    }
}

print(student["student1"]["name"])
print(student["student1"]["age"])
print(student["student1"]["department"])
```

**Output:**

```text
Masum
22
CSE
```

এখানে প্রতিটি Value Access করার জন্য দুটি Key ব্যবহার করা হয়েছে।

---

## 3. Accessing Values from Multiple Nested Dictionaries

একটি Nested Dictionary-তে একাধিক Inner Dictionary থাকলে প্রতিটি Record থেকে আলাদাভাবে Data Access করা যায়।

**Example:**

```python
students = {
    "student1": {
        "name": "Masum",
        "cgpa": 3.95
    },
    "student2": {
        "name": "Rahim",
        "cgpa": 3.80
    }
}

print(students["student1"]["name"])
print(students["student2"]["name"])

print(students["student1"]["cgpa"])
print(students["student2"]["cgpa"])
```

**Output:**

```text
Masum
Rahim
3.95
3.8
```

এখানে `student1` এবং `student2`-এর Data আলাদাভাবে Access করা হয়েছে।

---

## 4. Accessing Nested Dictionary Using get()

Nested Dictionary-এর Value Safeভাবে Access করার জন্য `get()` Method ব্যবহার করা যায়।

`get()` Method ব্যবহার করলে কোনো Key না থাকলে সরাসরি `KeyError` হয় না। Default হিসেবে `None` Return করে।

**Syntax:**

```python
dictionary_name.get("outer_key", {}).get("inner_key")
```

**Example:**

```python
student = {
    "student1": {
        "name": "Masum",
        "age": 22
    }
}

print(student.get("student1", {}).get("name"))
print(student.get("student2", {}).get("name"))
```

**Output:**

```text
Masum
None
```

এখানে:

- প্রথম ক্ষেত্রে `"student1"` এবং `"name"` Key পাওয়া গেছে।
- দ্বিতীয় ক্ষেত্রে `"student2"` Key না থাকায় `None` Return করেছে।

---

## 5. Modifying Nested Dictionary Values

Nested Dictionary-এর কোনো Value পরিবর্তন করতে Outer এবং Inner Key ব্যবহার করতে হয়।

**Syntax:**

```python
dictionary_name["outer_key"]["inner_key"] = new_value
```

**Example:**

```python
student = {
    "student1": {
        "name": "Masum",
        "age": 22,
        "department": "CSE"
    }
}

student["student1"]["age"] = 23

print(student)
```

**Output:**

```text
{'student1': {'name': 'Masum', 'age': 23, 'department': 'CSE'}}
```

এখানে `"student1"`-এর `"age"` Value `22` থেকে `23` করা হয়েছে।

---

## 6. Adding New Items to a Nested Dictionary

Nested Dictionary-এর মধ্যে নতুন Key-Value Pair যোগ করা যায়।

নতুন Item যোগ করার জন্য Outer এবং Inner Key ব্যবহার করতে হয়।

**Syntax:**

```python
dictionary_name["outer_key"]["new_key"] = value
```

**Example:**

```python
student = {
    "student1": {
        "name": "Masum",
        "age": 22
    }
}

student["student1"]["department"] = "CSE"

print(student)
```

**Output:**

```text
{'student1': {'name': 'Masum', 'age': 22, 'department': 'CSE'}}
```

এখানে `"student1"`-এর Inner Dictionary-তে নতুন `"department"` Key যোগ করা হয়েছে।

---

## 7. Adding a New Nested Dictionary

একটি Outer Dictionary-এর মধ্যে সম্পূর্ণ নতুন Inner Dictionary যোগ করা যায়।

**Example:**

```python
students = {
    "student1": {
        "name": "Masum",
        "age": 22
    }
}

students["student2"] = {
    "name": "Rahim",
    "age": 23
}

print(students)
```

**Output:**

```text
{'student1': {'name': 'Masum', 'age': 22}, 'student2': {'name': 'Rahim', 'age': 23}}
```

এখানে `"student2"` নামে একটি নতুন Inner Dictionary যোগ করা হয়েছে।

---

## 8. Updating Nested Dictionary Using update()

Nested Dictionary-এর কোনো Inner Dictionary-তে একাধিক Item একসঙ্গে যোগ বা Update করতে `update()` Method ব্যবহার করা যায়।

**Example:**

```python
student = {
    "student1": {
        "name": "Masum",
        "age": 22
    }
}

student["student1"].update({
    "age": 23,
    "department": "CSE"
})

print(student)
```

**Output:**

```text
{'student1': {'name': 'Masum', 'age': 23, 'department': 'CSE'}}
```

এখানে:

- `"age"`-এর Value `22` থেকে `23` হয়েছে।
- নতুন `"department"` Key যোগ হয়েছে।

---

## 9. Removing Items from a Nested Dictionary

Nested Dictionary থেকে কোনো Item Delete করতে `del` Statement ব্যবহার করা যায়।

**Syntax:**

```python
del dictionary_name["outer_key"]["inner_key"]
```

**Example:**

```python
student = {
    "student1": {
        "name": "Masum",
        "age": 22,
        "department": "CSE"
    }
}

del student["student1"]["age"]

print(student)
```

**Output:**

```text
{'student1': {'name': 'Masum', 'department': 'CSE'}}
```

এখানে `"student1"`-এর Inner Dictionary থেকে `"age"` Key এবং তার Value Delete করা হয়েছে।

---

## 10. Removing an Entire Nested Dictionary

Outer Dictionary থেকে কোনো সম্পূর্ণ Inner Dictionary Delete করতে Outer Key ব্যবহার করতে হয়।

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

del students["student2"]

print(students)
```

**Output:**

```text
{'student1': {'name': 'Masum', 'age': 22}}
```

এখানে সম্পূর্ণ `"student2"` Dictionary Delete করা হয়েছে।

---

## 11. Removing Nested Items Using pop()

`pop()` Method ব্যবহার করেও Nested Dictionary থেকে Item Remove করা যায়।

এটি Remove করা Value Return করে।

**Example:**

```python
student = {
    "student1": {
        "name": "Masum",
        "age": 22
    }
}

removed_value = student["student1"].pop("age")

print("Removed Value:", removed_value)
print(student)
```

**Output:**

```text
Removed Value: 22
{'student1': {'name': 'Masum'}}
```

এখানে `"age"` Key এবং এর Value Remove করা হয়েছে।

---

## 12. Accessing Multiple Levels of Nested Dictionaries

Nested Dictionary-এর ভিতরে আরও Dictionary থাকলে একাধিক Key ব্যবহার করে নির্দিষ্ট Value Access করতে হয়।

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

print(university["department"]["CSE"]["student"]["name"])
print(university["department"]["CSE"]["student"]["cgpa"])
```

**Output:**

```text
Masum
3.95
```

এখানে চারটি Level-এর Dictionary থেকে Data Access করা হয়েছে।

---

## 13. Important Points to Remember

1. Nested Dictionary-এর Data Access করতে একাধিক Key ব্যবহার করতে হয়।
2. Outer Key দিয়ে প্রথমে Inner Dictionary Access করতে হয়।
3. Inner Key দিয়ে নির্দিষ্ট Value Access করা যায়।
4. Nested Dictionary-এর Value পরিবর্তন করতে Assignment Operator `=` ব্যবহার করা যায়।
5. নতুন Item যোগ করতে নতুন Key-এর সঙ্গে Value Assign করতে হয়।
6. `update()` Method দিয়ে একাধিক Item একসঙ্গে Add বা Update করা যায়।
7. `del` Statement দিয়ে Nested Dictionary-এর Item Delete করা যায়।
8. `pop()` Method দিয়ে Item Remove করে Value Return পাওয়া যায়।
9. সম্পূর্ণ Inner Dictionary Delete করতে Outer Key ব্যবহার করতে হয়।
10. Missing Key Access করলে সাধারণত `KeyError` হয়।
11. `get()` Method ব্যবহার করে Safeভাবে Value Access করা যায়।

---

## 14. Common Beginner Mistakes

### Mistake 1: Using the Wrong Key

Incorrect:

```python
student = {
    "student1": {
        "name": "Masum",
        "age": 22
    }
}

print(student["name"])
```

**Output:**

```text
KeyError: 'name'
```

কারণ `"name"` Outer Dictionary-এর Key নয়।

**Correct Way:**

```python
print(student["student1"]["name"])
```

**Output:**

```text
Masum
```

### Mistake 2: Forgetting an Inner Key

Incorrect:

```python
student = {
    "student1": {
        "name": "Masum"
    }
}

student["student1"]["age"]
```

**Output:**

```text
KeyError: 'age'
```

কারণ Inner Dictionary-তে `"age"` Key নেই।

**Correct Way:**

```python
print(student["student1"].get("age"))
```

**Output:**

```text
None
```

### Mistake 3: Updating the Wrong Level

```python
student = {
    "student1": {
        "name": "Masum",
        "age": 22
    }
}

student["department"] = "CSE"

print(student)
```

**Output:**

```text
{'student1': {'name': 'Masum', 'age': 22}, 'department': 'CSE'}
```

এখানে `"department"` Outer Dictionary-তে যোগ হয়েছে, Inner Dictionary-তে নয়।

**Correct Way:**

```python
student["student1"]["department"] = "CSE"

print(student)
```

**Output:**

```text
{'student1': {'name': 'Masum', 'age': 22, 'department': 'CSE'}}
```

### Mistake 4: Deleting the Wrong Level

```python
students = {
    "student1": {
        "name": "Masum",
        "age": 22
    }
}

del students["student1"]

print(students)
```

**Output:**

```text
{}
```

এখানে সম্পূর্ণ `"student1"` Dictionary Delete হয়েছে, শুধু `"name"` বা `"age"` নয়।

Inner Dictionary থেকে নির্দিষ্ট Item Delete করতে:

```python
del students["student1"]["age"]
```

---

## 15. Practice Exercises

### Exercise 1

নিচের Nested Dictionary থেকে Student-এর Name এবং CGPA Print করো।

**Solution:**

```python
student = {
    "student1": {
        "name": "Masum",
        "cgpa": 3.95
    }
}

print(student["student1"]["name"])
print(student["student1"]["cgpa"])
```

**Output:**

```text
Masum
3.95
```

### Exercise 2

Student-এর Age `22` থেকে `23` করো।

**Solution:**

```python
student = {
    "student1": {
        "name": "Masum",
        "age": 22
    }
}

student["student1"]["age"] = 23

print(student)
```

**Output:**

```text
{'student1': {'name': 'Masum', 'age': 23}}
```

### Exercise 3

Student-এর Inner Dictionary-তে নতুন `"department"` Key যোগ করো।

**Solution:**

```python
student = {
    "student1": {
        "name": "Masum",
        "age": 22
    }
}

student["student1"]["department"] = "CSE"

print(student)
```

**Output:**

```text
{'student1': {'name': 'Masum', 'age': 22, 'department': 'CSE'}}
```

### Exercise 4

`update()` Method ব্যবহার করে Student-এর Age এবং CGPA Update করো।

**Solution:**

```python
student = {
    "student1": {
        "name": "Masum",
        "age": 22,
        "cgpa": 3.80
    }
}

student["student1"].update({
    "age": 23,
    "cgpa": 3.95
})

print(student)
```

**Output:**

```text
{'student1': {'name': 'Masum', 'age': 23, 'cgpa': 3.95}}
```

### Exercise 5

Nested Dictionary থেকে `"age"` Key Delete করো।

**Solution:**

```python
student = {
    "student1": {
        "name": "Masum",
        "age": 22
    }
}

del student["student1"]["age"]

print(student)
```

**Output:**

```text
{'student1': {'name': 'Masum'}}
```

### Exercise 6

একটি নতুন Student Record যোগ করো।

**Solution:**

```python
students = {
    "student1": {
        "name": "Masum",
        "age": 22
    }
}

students["student2"] = {
    "name": "Rahim",
    "age": 23
}

print(students)
```

**Output:**

```text
{'student1': {'name': 'Masum', 'age': 22}, 'student2': {'name': 'Rahim', 'age': 23}}
```

### Exercise 7

নিচের Code-এর Output Predict করো।

```python
student = {
    "student1": {
        "name": "Masum",
        "age": 22,
        "department": "CSE"
    }
}

student["student1"]["age"] = 23
student["student1"]["cgpa"] = 3.95

del student["student1"]["department"]

print(student)
```

**Solution:**

```text
{'student1': {'name': 'Masum', 'age': 23, 'cgpa': 3.95}}
```

---

## 16. Chapter Summary

এই Topic-এ আমরা Nested Dictionary-এর Data Access এবং Modify করা শিখেছি।

- একাধিক Key ব্যবহার করে Nested Dictionary-এর Value Access করা যায়।
- `get()` Method দিয়ে Safeভাবে Data Access করা যায়।
- Assignment Operator `=` দিয়ে Value Update করা যায়।
- নতুন Key-Value Pair যোগ করা যায়।
- `update()` Method দিয়ে একাধিক Item Update করা যায়।
- `del` এবং `pop()` দিয়ে Item Remove করা যায়।
- Outer Key ব্যবহার করে সম্পূর্ণ Inner Dictionary Delete করা যায়।

---

## 17. Self-Assessment Checklist

নিজে যাচাই করো:

- [ ] Nested Dictionary থেকে Value Access করতে পারি।
- [ ] Multiple Inner Dictionary থেকে Data Access করতে পারি।
- [ ] `get()` Method ব্যবহার করতে পারি।
- [ ] Nested Dictionary-এর Value Modify করতে পারি।
- [ ] নতুন Item Add করতে পারি।
- [ ] নতুন Inner Dictionary Add করতে পারি।
- [ ] `update()` Method ব্যবহার করতে পারি।
- [ ] `del` Statement দিয়ে Item Delete করতে পারি।
- [ ] `pop()` Method দিয়ে Item Remove করতে পারি।
- [ ] Multiple Levels-এর Nested Dictionary থেকে Data Access করতে পারি।

---

## 18. Next Topic

**70. Dictionary Comprehension in Python**

পরবর্তী Topic-এ আমরা Dictionary Comprehension শিখব। এর মাধ্যমে একটি ছোট এবং সহজ Syntax ব্যবহার করে নতুন Dictionary তৈরি করা যায়।