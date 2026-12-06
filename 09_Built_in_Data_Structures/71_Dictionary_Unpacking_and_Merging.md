# 71. Dictionary Unpacking and Merging in Python

## 1. Introduction to Dictionary Unpacking

**Dictionary Unpacking** হলো একটি Dictionary-এর Key-Value Pairs অন্য Dictionary বা Function-এর মধ্যে ব্যবহার করার পদ্ধতি।

Python-এ Dictionary Unpacking করার জন্য Double Asterisk (`**`) Operator ব্যবহার করা হয়।

**Example:**

```python
student = {
    "name": "Masum",
    "department": "CSE"
}

new_student = {
    **student
}

print(new_student)
```

**Output:**

```text
{'name': 'Masum', 'department': 'CSE'}
```

এখানে `**student` ব্যবহার করে `student` Dictionary-এর সব Key-Value Pairs নতুন Dictionary-তে Unpack করা হয়েছে।

---

## 2. Understanding the Double Asterisk (**) Operator

Dictionary Unpacking-এর জন্য `**` Operator ব্যবহার করা হয়।

এটি একটি Dictionary-এর Key-Value Pairs আলাদাভাবে অন্য Dictionary-এর মধ্যে ব্যবহার করতে সাহায্য করে।

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22
}

details = {
    **student,
    "department": "CSE",
    "university": "NUB"
}

print(details)
```

**Output:**

```text
{'name': 'Masum', 'age': 22, 'department': 'CSE', 'university': 'NUB'}
```

এখানে:

- `**student` দিয়ে আগের Dictionary-এর Items Unpack হয়েছে।
- নতুন Key-Value Pairs যোগ হয়েছে।
- সব Items নিয়ে একটি নতুন Dictionary তৈরি হয়েছে।

---

## 3. Merging Two Dictionaries Using ** Operator

একাধিক Dictionary একসঙ্গে Combine করাকে **Dictionary Merging** বলা হয়।

`**` Operator ব্যবহার করে দুটি বা তার বেশি Dictionary Merge করা যায়।

**Example:**

```python
student = {
    "name": "Masum",
    "department": "CSE"
}

academic = {
    "cgpa": 3.95,
    "university": "NUB"
}

result = {
    **student,
    **academic
}

print(result)
```

**Output:**

```text
{'name': 'Masum', 'department': 'CSE', 'cgpa': 3.95, 'university': 'NUB'}
```

এখানে দুটি Dictionary-এর সব Items একটি নতুন Dictionary-তে Merge হয়েছে।

---

## 4. Merging Multiple Dictionaries

`**` Operator ব্যবহার করে একাধিক Dictionary-ও Merge করা যায়।

**Example:**

```python
personal = {
    "name": "Masum",
    "age": 22
}

academic = {
    "department": "CSE",
    "cgpa": 3.95
}

contact = {
    "email": "masum@example.com"
}

student = {
    **personal,
    **academic,
    **contact
}

print(student)
```

**Output:**

```text
{'name': 'Masum', 'age': 22, 'department': 'CSE', 'cgpa': 3.95, 'email': 'masum@example.com'}
```

এখানে তিনটি Dictionary Merge করে একটি নতুন Dictionary তৈরি করা হয়েছে।

---

## 5. Handling Duplicate Keys While Merging

দুটি Dictionary-তে একই Key থাকলে Merge করার সময় পরের Dictionary-এর Value আগের Value-কে Replace করে।

**Example:**

```python
student1 = {
    "name": "Masum",
    "department": "CSE"
}

student2 = {
    "name": "Rahim",
    "age": 22
}

result = {
    **student1,
    **student2
}

print(result)
```

**Output:**

```text
{'name': 'Rahim', 'department': 'CSE', 'age': 22}
```

এখানে:

- উভয় Dictionary-তে `"name"` Key রয়েছে।
- `student2` পরে Unpack হয়েছে।
- তাই `"name"`-এর Value `"Rahim"` হয়েছে।

**Important:** Dictionary Merging-এর সময় একই Key থাকলে সর্বশেষ Value কার্যকর হয়।

---

## 6. Merging Dictionaries Using update() Method

`update()` Method ব্যবহার করেও দুটি Dictionary Merge করা যায়।

তবে এটি Original Dictionary পরিবর্তন করে।

**Example:**

```python
student = {
    "name": "Masum",
    "department": "CSE"
}

academic = {
    "cgpa": 3.95,
    "university": "NUB"
}

student.update(academic)

print(student)
```

**Output:**

```text
{'name': 'Masum', 'department': 'CSE', 'cgpa': 3.95, 'university': 'NUB'}
```

এখানে `academic` Dictionary-এর Items `student` Dictionary-তে যোগ হয়েছে।

**Important:** `update()` নতুন Dictionary Return করে না। এটি Original Dictionary পরিবর্তন করে এবং `None` Return করে।

---

## 7. Merging Dictionaries Using the | Operator

Python 3.9 থেকে Dictionary Merge করার জন্য Pipe (`|`) Operator ব্যবহার করা যায়।

এটি দুটি Dictionary Merge করে একটি নতুন Dictionary তৈরি করে।

**Syntax:**

```python
new_dictionary = dictionary1 | dictionary2
```

**Example:**

```python
student = {
    "name": "Masum",
    "department": "CSE"
}

academic = {
    "cgpa": 3.95,
    "university": "NUB"
}

result = student | academic

print(result)
```

**Output:**

```text
{'name': 'Masum', 'department': 'CSE', 'cgpa': 3.95, 'university': 'NUB'}
```

এখানে `|` Operator ব্যবহার করে দুটি Dictionary Merge করা হয়েছে।

**Note:** `|` Operator ব্যবহার করতে Python 3.9 বা তার পরের Version প্রয়োজন।

---

## 8. Handling Duplicate Keys with the | Operator

`|` Operator ব্যবহার করেও Dictionary Merge করার সময় Duplicate Key-এর ক্ষেত্রে পরের Dictionary-এর Value কার্যকর হয়।

**Example:**

```python
student1 = {
    "name": "Masum",
    "cgpa": 3.95
}

student2 = {
    "name": "Rahim",
    "department": "CSE"
}

result = student1 | student2

print(result)
```

**Output:**

```text
{'name': 'Rahim', 'cgpa': 3.95, 'department': 'CSE'}
```

এখানে `"name"` Key উভয় Dictionary-তে রয়েছে। তাই দ্বিতীয় Dictionary-এর Value `"Rahim"` রাখা হয়েছে।

---

## 9. Updating a Dictionary Using the |= Operator

Python 3.9 থেকে `|=` Operator ব্যবহার করে একটি Dictionary-কে অন্য Dictionary-এর Items দিয়ে Update করা যায়।

**Example:**

```python
student = {
    "name": "Masum",
    "department": "CSE"
}

academic = {
    "cgpa": 3.95,
    "university": "NUB"
}

student |= academic

print(student)
```

**Output:**

```text
{'name': 'Masum', 'department': 'CSE', 'cgpa': 3.95, 'university': 'NUB'}
```

এখানে `|=` Operator সরাসরি Original Dictionary Update করেছে।

**Important:** `|` নতুন Dictionary তৈরি করে, কিন্তু `|=` Original Dictionary Update করে।

---

## 10. Difference Between **, |, update() and |=

| Method | Purpose | Original Dictionary |
|---|---|---|
| `**` | Unpacking and merging | পরিবর্তন করে না |
| `|` | Merge two dictionaries | পরিবর্তন করে না |
| `update()` | Add or update items | পরিবর্তন করে |
| `|=` | Merge and update | পরিবর্তন করে |

**Example:**

```python
first = {"a": 10}
second = {"b": 20}

# Using **
result1 = {**first, **second}

# Using |
result2 = first | second

# Using update()
first.update(second)

# Using |=
third = {"c": 30}
first |= third

print(result1)
print(result2)
print(first)
```

**Output:**

```text
{'a': 10, 'b': 20}
{'a': 10, 'b': 20}
{'a': 10, 'b': 20, 'c': 30}
```

---

## 11. Using Dictionary Unpacking in Function Calls

Dictionary Unpacking শুধু Dictionary Merge করার জন্য নয়, Function Call-এর সময়ও ব্যবহার করা যায়।

`**` Operator ব্যবহার করে Dictionary-এর Key-Value Pairs Function-এর Keyword Arguments হিসেবে পাঠানো যায়।

**Example:**

```python
def student_info(name, department):
    print("Name:", name)
    print("Department:", department)


student = {
    "name": "Masum",
    "department": "CSE"
}

student_info(**student)
```

**Output:**

```text
Name: Masum
Department: CSE
```

এখানে:

- Dictionary-এর `"name"` Key `name` Parameter-এর সঙ্গে Match করেছে।
- `"department"` Key `department` Parameter-এর সঙ্গে Match করেছে।
- `**student` দিয়ে Arguments পাঠানো হয়েছে।

**Note:** Dictionary-এর Keys অবশ্যই Function-এর Parameter Names-এর সঙ্গে Match করতে হবে, যদি না Function `**kwargs` গ্রহণ করে।

---

## 12. Important Points to Remember

1. Dictionary Unpacking-এর জন্য `**` Operator ব্যবহার করা হয়।
2. `**` দিয়ে একটি Dictionary-এর Items অন্য Dictionary-তে ব্যবহার করা যায়।
3. একাধিক Dictionary একসঙ্গে Merge করা যায়।
4. Duplicate Key থাকলে পরের Dictionary-এর Value কার্যকর হয়।
5. `update()` Method Original Dictionary পরিবর্তন করে।
6. `|` Operator দুটি Dictionary Merge করে নতুন Dictionary তৈরি করে।
7. `|=` Operator Original Dictionary Update করে।
8. `|` এবং `|=` Operator Python 3.9 থেকে Available।
9. Function Call-এর সময় `**` দিয়ে Dictionary-এর Items Keyword Arguments হিসেবে পাঠানো যায়।
10. `update()` Method কোনো নতুন Dictionary Return করে না।

---

## 13. Common Beginner Mistakes

### Mistake 1: Using * Instead of **

Incorrect:

```python
student = {"name": "Masum"}

result = {*student}
print(result)
```

**Output:**

```text
{'name'}
```

এখানে Single Asterisk (`*`) Dictionary-এর Keys Unpack করেছে। এটি Key-Value Pairs Unpack করেনি।

**Correct Way:**

```python
student = {"name": "Masum"}

result = {**student}

print(result)
```

**Output:**

```text
{'name': 'Masum'}
```

### Mistake 2: Expecting update() to Return a New Dictionary

Incorrect:

```python
first = {"a": 10}
second = {"b": 20}

result = first.update(second)

print(result)
```

**Output:**

```text
None
```

কারণ `update()` কোনো নতুন Dictionary Return করে না।

**Correct Way:**

```python
first = {"a": 10}
second = {"b": 20}

first.update(second)

print(first)
```

**Output:**

```text
{'a': 10, 'b': 20}
```

### Mistake 3: Forgetting Duplicate Key Overwriting

```python
first = {"name": "Masum"}
second = {"name": "Rahim"}

result = {**first, **second}

print(result)
```

**Output:**

```text
{'name': 'Rahim'}
```

এখানে দ্বিতীয় Dictionary-এর `"name"` Value প্রথমটির Value Replace করেছে।

### Mistake 4: Using | with an Older Python Version

```python
result = first | second
```

এই Syntax Python 3.9 বা তার পরের Version-এ কাজ করে।

পুরোনো Version ব্যবহার করলে Dictionary Unpacking দিয়ে Merge করা যায়:

```python
result = {**first, **second}
```

---

## 14. Practice Exercises

### Exercise 1

দুটি Dictionary Merge করে নতুন Dictionary তৈরি করো।

**Solution:**

```python
personal = {
    "name": "Masum",
    "age": 22
}

academic = {
    "department": "CSE",
    "cgpa": 3.95
}

result = {
    **personal,
    **academic
}

print(result)
```

**Output:**

```text
{'name': 'Masum', 'age': 22, 'department': 'CSE', 'cgpa': 3.95}
```

### Exercise 2

তিনটি Dictionary Merge করো।

**Solution:**

```python
first = {"a": 10}
second = {"b": 20}
third = {"c": 30}

result = {
    **first,
    **second,
    **third
}

print(result)
```

**Output:**

```text
{'a': 10, 'b': 20, 'c': 30}
```

### Exercise 3

`|` Operator ব্যবহার করে দুটি Dictionary Merge করো।

**Solution:**

```python
first = {"name": "Masum"}
second = {"department": "CSE"}

result = first | second

print(result)
```

**Output:**

```text
{'name': 'Masum', 'department': 'CSE'}
```

### Exercise 4

Duplicate Key থাকলে কোন Value থাকবে তা দেখাও।

**Solution:**

```python
first = {"name": "Masum", "age": 22}
second = {"name": "Rahim", "cgpa": 3.80}

result = first | second

print(result)
```

**Output:**

```text
{'name': 'Rahim', 'age': 22, 'cgpa': 3.8}
```

### Exercise 5

`update()` Method ব্যবহার করে একটি Dictionary Update করো।

**Solution:**

```python
student = {
    "name": "Masum",
    "department": "CSE"
}

student.update({
    "cgpa": 3.95,
    "university": "NUB"
})

print(student)
```

**Output:**

```text
{'name': 'Masum', 'department': 'CSE', 'cgpa': 3.95, 'university': 'NUB'}
```

### Exercise 6

Dictionary Unpacking ব্যবহার করে Function Call করো।

**Solution:**

```python
def show_student(name, cgpa):
    print(name)
    print(cgpa)


student = {
    "name": "Masum",
    "cgpa": 3.95
}

show_student(**student)
```

**Output:**

```text
Masum
3.95
```

### Exercise 7

নিচের Code-এর Output Predict করো।

```python
first = {"a": 1, "b": 2}
second = {"b": 5, "c": 3}

result = {**first, **second}

print(result)
```

**Solution:**

```text
{'a': 1, 'b': 5, 'c': 3}
```

কারণ দ্বিতীয় Dictionary-এর `"b"` Key-এর Value প্রথম Dictionary-এর Value Replace করেছে।

---

## 15. Chapter Summary

এই Topic-এ আমরা Dictionary Unpacking এবং Merging শিখেছি।

- `**` Operator দিয়ে Dictionary Unpack করা যায়।
- একাধিক Dictionary Merge করে নতুন Dictionary তৈরি করা যায়।
- Duplicate Key থাকলে পরের Value কার্যকর হয়।
- `update()` Method দিয়ে Original Dictionary Update করা যায়।
- `|` Operator দিয়ে Dictionary Merge করা যায়।
- `|=` Operator দিয়ে Original Dictionary Update করা যায়।
- Function Call-এর সময় `**` দিয়ে Keyword Arguments পাঠানো যায়।

---

## 16. Self-Assessment Checklist

নিজে যাচাই করো:

- [ ] Dictionary Unpacking কী বুঝতে পেরেছি।
- [ ] `**` Operator ব্যবহার করতে পারি।
- [ ] দুটি Dictionary Merge করতে পারি।
- [ ] একাধিক Dictionary Merge করতে পারি।
- [ ] Duplicate Key-এর Behaviour বুঝতে পেরেছি।
- [ ] `update()` Method ব্যবহার করতে পারি।
- [ ] `|` Operator ব্যবহার করতে পারি।
- [ ] `|=` Operator ব্যবহার করতে পারি।
- [ ] Dictionary Unpacking দিয়ে Function Call করতে পারি।

---

## 17. Next Topic

**72. Dictionary Sorting and Filtering in Python**

পরবর্তী Topic-এ আমরা Dictionary-এর Keys এবং Values অনুযায়ী Sorting ও Filtering করা শিখব।