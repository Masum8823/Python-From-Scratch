# 61. Adding and Updating Dictionary Items in Python

## 1. Introduction

Python Dictionary-তে Key-Value Pair আকারে Data সংরক্ষণ করা হয়।

Dictionary তৈরি করার পরেও নতুন Item যোগ করা যায় এবং existing Item-এর Value পরিবর্তন করা যায়।

Dictionary-তে Item যোগ বা Update করার জন্য সাধারণত Assignment Operator (`=`) ব্যবহার করা হয়।

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22
}

student["department"] = "CSE"

print(student)
```

**Output:**

```text
{'name': 'Masum', 'age': 22, 'department': 'CSE'}
```

এখানে Dictionary-তে নতুন একটি Key-Value Pair যোগ হয়েছে।

---

## 2. Adding a New Item to a Dictionary

Dictionary-তে নতুন Key-Value Pair যোগ করতে নিচের Syntax ব্যবহার করা হয়।

**Syntax:**

```python
dictionary_name[new_key] = value
```

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22
}

student["department"] = "CSE"

print(student)
```

**Output:**

```text
{'name': 'Masum', 'age': 22, 'department': 'CSE'}
```

এখানে:

- `"department"` হলো নতুন Key।
- `"CSE"` হলো সেই Key-এর Value।

---

## 3. Adding Multiple Items to a Dictionary

একই Dictionary-তে একাধিক নতুন Item আলাদাভাবে যোগ করা যায়।

**Example:**

```python
student = {
    "name": "Masum"
}

student["age"] = 22
student["department"] = "CSE"
student["university"] = "NUB"

print(student)
```

**Output:**

```text
{'name': 'Masum', 'age': 22, 'department': 'CSE', 'university': 'NUB'}
```

এখানে তিনটি নতুন Key-Value Pair যোগ হয়েছে।

---

## 4. Updating an Existing Dictionary Item

Dictionary-তে কোনো Key আগে থেকেই থাকলে সেই Key ব্যবহার করে নতুন Value Assign করলে আগের Value পরিবর্তন হয়ে যায়।

**Syntax:**

```python
dictionary_name[existing_key] = new_value
```

**Example:**

```python
student = {
    "name": "Masum",
    "age": 21
}

student["age"] = 22

print(student)
```

**Output:**

```text
{'name': 'Masum', 'age': 22}
```

এখানে `"age"` Key-এর আগের Value ছিল `21`। নতুন Value `22` Assign করায় আগের Value পরিবর্তন হয়েছে।

---

## 5. Adding and Updating Items Together

একই Dictionary-তে নতুন Item যোগ এবং existing Item Update করা যায়।

**Example:**

```python
student = {
    "name": "Masum",
    "age": 21,
    "department": "EEE"
}

student["age"] = 22
student["department"] = "CSE"
student["university"] = "NUB"

print(student)
```

**Output:**

```text
{'name': 'Masum', 'age': 22, 'department': 'CSE', 'university': 'NUB'}
```

এখানে:

- `"age"` এর Value Update হয়েছে।
- `"department"` এর Value Update হয়েছে।
- `"university"` নতুন Item হিসেবে যোগ হয়েছে।

---

## 6. Adding Items to an Empty Dictionary

প্রথমে একটি Empty Dictionary তৈরি করে পরে তাতে Item যোগ করা যায়।

**Example:**

```python
student = {}

student["name"] = "Masum"
student["age"] = 22
student["department"] = "CSE"

print(student)
```

**Output:**

```text
{'name': 'Masum', 'age': 22, 'department': 'CSE'}
```

এখানে প্রথমে Empty Dictionary তৈরি হয়েছে। এরপর একে একে তিনটি Item যোগ করা হয়েছে।

**Note:** `{}` একটি Empty Dictionary তৈরি করে, Empty Set নয়।

---

## 7. Adding Items with Different Data Types

Dictionary-এর Value হিসেবে বিভিন্ন Data Type ব্যবহার করা যায়।

যেমন: String, Integer, List, Tuple এবং অন্য Dictionary।

**Example:**

```python
student = {
    "name": "Masum"
}

student["age"] = 22
student["subjects"] = ["Python", "Java", "C++"]
student["marks"] = (85, 90, 88)

print(student)
```

**Output:**

```text
{'name': 'Masum', 'age': 22, 'subjects': ['Python', 'Java', 'C++'], 'marks': (85, 90, 88)}
```

এখানে বিভিন্ন Data Type-এর Value Dictionary-তে যোগ করা হয়েছে।

---

## 8. Updating a Value Using a Variable

Variable-এর Value ব্যবহার করেও Dictionary-এর নতুন Item যোগ বা existing Item Update করা যায়।

**Example:**

```python
student = {
    "name": "Masum",
    "age": 21
}

new_age = 22

student["age"] = new_age

print(student)
```

**Output:**

```text
{'name': 'Masum', 'age': 22}
```

এখানে `new_age` Variable-এর Value Dictionary-এর `"age"` Key-তে Assign করা হয়েছে।

---

## 9. Updating a Dictionary Using update()

`update()` method ব্যবহার করে Dictionary-তে একসঙ্গে একাধিক Item যোগ বা Update করা যায়।

**Syntax:**

```python
dictionary_name.update(other_dictionary)
```

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22
}

student.update({
    "department": "CSE",
    "university": "NUB"
})

print(student)
```

**Output:**

```text
{'name': 'Masum', 'age': 22, 'department': 'CSE', 'university': 'NUB'}
```

এখানে `update()` method দিয়ে একসঙ্গে দুটি নতুন Item যোগ হয়েছে।

**Existing Key Update করার Example:**

```python
student = {
    "name": "Masum",
    "age": 21
}

student.update({
    "age": 22,
    "department": "CSE"
})

print(student)
```

**Output:**

```text
{'name': 'Masum', 'age': 22, 'department': 'CSE'}
```

এখানে `"age"` এর Value Update হয়েছে এবং `"department"` নতুন Item হিসেবে যোগ হয়েছে।

---

## 10. Adding Items Using Dictionary Assignment vs update()

দুটি পদ্ধতিতেই Dictionary-তে নতুন Item যোগ এবং existing Item Update করা যায়।

| Assignment (`=`) | update() |
|---|---|
| সাধারণত একটি Item যোগ বা Update করে | একসঙ্গে একাধিক Item যোগ বা Update করতে পারে |
| Key-এর মাধ্যমে Value Assign করা হয় | অন্য Dictionary বা Key-Value Pairs দেওয়া যায় |
| `student["age"] = 22` | `student.update({"age": 22})` |

**Example:**

```python
student = {"name": "Masum"}

student["age"] = 22
student.update({"department": "CSE"})

print(student)
```

**Output:**

```text
{'name': 'Masum', 'age': 22, 'department': 'CSE'}
```

---

## 11. Important Points to Remember

1. Dictionary-তে নতুন Item যোগ করতে Assignment Operator (`=`) ব্যবহার করা যায়।
2. Existing Key-এর Value Assign করলে আগের Value Update হয়।
3. নতুন Key ব্যবহার করলে নতুন Key-Value Pair তৈরি হয়।
4. একই Key একাধিকবার Assign করলে সর্বশেষ Value থাকে।
5. Empty Dictionary-তেও নতুন Item যোগ করা যায়।
6. Dictionary-এর Value হিসেবে বিভিন্ন Data Type ব্যবহার করা যায়।
7. `update()` method দিয়ে একসঙ্গে একাধিক Item যোগ বা Update করা যায়।
8. Dictionary পরিবর্তন করলে তার Items, Keys এবং Values পরিবর্তিত হয়।
9. Dictionary-তে Key Duplicate রাখা যায় না।

---

## 12. Common Beginner Mistakes

### Mistake 1: Using the Wrong Key

```python
student = {
    "name": "Masum"
}

student["Name"] = "Abdulla"

print(student)
```

**Output:**

```text
{'name': 'Masum', 'Name': 'Abdulla'}
```

এখানে `"name"` এবং `"Name"` আলাদা Key, কারণ Dictionary-এর Key Case-Sensitive।

### Mistake 2: Thinking Assignment Always Adds a New Item

```python
student = {
    "name": "Masum",
    "age": 21
}

student["age"] = 22

print(student)
```

**Output:**

```text
{'name': 'Masum', 'age': 22}
```

এখানে নতুন Item যোগ হয়নি। Existing Item-এর Value Update হয়েছে।

### Mistake 3: Using Incorrect Syntax

Incorrect:

```python
student = {
    "name": "Masum"
}

student["age", 22]

print(student)
```

এখানে নতুন Item যোগ হবে না। কারণ সঠিক Assignment করা হয়নি।

Correct:

```python
student["age"] = 22

print(student)
```

**Output:**

```text
{'name': 'Masum', 'age': 22}
```

### Mistake 4: Forgetting Curly Braces in update()

Correct:

```python
student = {
    "name": "Masum"
}

student.update({"age": 22})

print(student)
```

**Output:**

```text
{'name': 'Masum', 'age': 22}
```

`update()` method-এ Dictionary হিসেবে একাধিক Key-Value Pair দিতে Curly Braces ব্যবহার করা যায়।

---

## 13. Practice Exercises

### Exercise 1

একটি Student Dictionary তৈরি করে তাতে `"department": "CSE"` যোগ করো।

**Solution:**

```python
student = {
    "name": "Masum",
    "age": 22
}

student["department"] = "CSE"

print(student)
```

**Output:**

```text
{'name': 'Masum', 'age': 22, 'department': 'CSE'}
```

### Exercise 2

একটি Dictionary-এর `"age"` এর Value `21` থেকে `22` Update করো।

**Solution:**

```python
student = {
    "name": "Masum",
    "age": 21
}

student["age"] = 22

print(student)
```

**Output:**

```text
{'name': 'Masum', 'age': 22}
```

### Exercise 3

Empty Dictionary তৈরি করে তিনটি Item যোগ করো।

**Solution:**

```python
student = {}

student["name"] = "Masum"
student["age"] = 22
student["department"] = "CSE"

print(student)
```

**Output:**

```text
{'name': 'Masum', 'age': 22, 'department': 'CSE'}
```

### Exercise 4

`update()` method ব্যবহার করে দুটি নতুন Item যোগ করো।

**Solution:**

```python
student = {
    "name": "Masum"
}

student.update({
    "age": 22,
    "department": "CSE"
})

print(student)
```

**Output:**

```text
{'name': 'Masum', 'age': 22, 'department': 'CSE'}
```

### Exercise 5

নিচের Code-এর Output Predict করো।

```python
student = {
    "name": "Masum",
    "age": 21
}

student["age"] = 22
student["age"] = 23
student["department"] = "CSE"

print(student)
```

**Solution:**

```text
{'name': 'Masum', 'age': 23, 'department': 'CSE'}
```

কারণ `"age"` Key-এর Value দুইবার Update হয়েছে। সর্বশেষ Value `23` Dictionary-তে থাকবে।

---

## 14. Chapter Summary

এই Topic-এ আমরা Python Dictionary-তে নতুন Item যোগ করা এবং Existing Item Update করা শিখেছি।

- Assignment Operator (`=`) দিয়ে নতুন Item যোগ করা যায়।
- Existing Key ব্যবহার করলে তার Value Update হয়।
- Empty Dictionary-তে Item যোগ করা যায়।
- Variable-এর Value ব্যবহার করেও Item যোগ বা Update করা যায়।
- `update()` method দিয়ে একসঙ্গে একাধিক Item যোগ বা Update করা যায়।

---

## 15. Self-Assessment Checklist

নিজে যাচাই করো:

- [ ] Dictionary-তে নতুন Item যোগ করতে পারি।
- [ ] Existing Item-এর Value Update করতে পারি।
- [ ] Empty Dictionary-তে Item যোগ করতে পারি।
- [ ] একসঙ্গে একাধিক Item যোগ করতে পারি।
- [ ] Variable ব্যবহার করে Dictionary Update করতে পারি।
- [ ] `update()` method ব্যবহার করতে পারি।
- [ ] Assignment এবং `update()`-এর পার্থক্য বুঝতে পেরেছি।

---

## 16. Next Topic

**62. Removing Dictionary Items in Python**

পরবর্তী Topic-এ আমরা Dictionary থেকে Item Remove করার বিভিন্ন পদ্ধতি শিখব।