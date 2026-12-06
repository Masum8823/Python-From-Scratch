# 65. Dictionary Methods: update(), setdefault() and copy()

## 1. Introduction

Python Dictionary-তে Data Manage করার জন্য বিভিন্ন Built-in Methods রয়েছে।

এর মধ্যে তিনটি গুরুত্বপূর্ণ Method হলো:

1. `update()` – Dictionary-তে নতুন Item যোগ বা Existing Item Update করে।
2. `setdefault()` – Key না থাকলে নতুন Item যোগ করে এবং Value Return করে।
3. `copy()` – Dictionary-এর একটি Shallow Copy তৈরি করে।

এই Topic-এ আমরা প্রতিটি Method-এর Syntax, কাজ এবং Practical Examples শিখব।

---

## 2. Using update() Method

`update()` Method ব্যবহার করে Dictionary-তে একসঙ্গে একাধিক Key-Value Pair যোগ বা Update করা যায়।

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

এখানে `update()` Method দিয়ে দুটি নতুন Item যোগ হয়েছে।

### 2.1 Updating Existing Items

`update()` Method ব্যবহার করে Existing Key-এর Value পরিবর্তন করা যায়।

**Example:**

```python
student = {
    "name": "Masum",
    "age": 21,
    "department": "EEE"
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

এখানে `"age"` এবং `"department"`-এর আগের Values Update হয়েছে।

### 2.2 Adding Items Using Keyword Arguments

`update()` Method-এ Keyword Arguments দিয়েও নতুন Item যোগ বা Update করা যায়।

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22
}

student.update(department="CSE", university="NUB")

print(student)
```

**Output:**

```text
{'name': 'Masum', 'age': 22, 'department': 'CSE', 'university': 'NUB'}
```

এখানে Keyword Arguments ব্যবহার করে দুটি নতুন Item যোগ হয়েছে।

**Note:** এই পদ্ধতিতে Key অবশ্যই Valid Python Keyword হতে হবে।

---

## 3. Using setdefault() Method

`setdefault()` Method ব্যবহার করে Dictionary-এর কোনো Key আগে থেকেই থাকলে তার বর্তমান Value Return করা হয়।

আর Key না থাকলে নতুন Key-Value Pair যোগ করা হয় এবং নতুন Value Return করা হয়।

**Syntax:**

```python
dictionary_name.setdefault(key, default_value)
```

**Example 1: Key Already Exists**

```python
student = {
    "name": "Masum",
    "age": 22
}

result = student.setdefault("name", "Abdulla")

print(result)
print(student)
```

**Output:**

```text
Masum
{'name': 'Masum', 'age': 22}
```

এখানে `"name"` Key আগে থেকেই রয়েছে। তাই তার বর্তমান Value `"Masum"` Return হয়েছে। Dictionary পরিবর্তন হয়নি।

**Example 2: Key Does Not Exist**

```python
student = {
    "name": "Masum",
    "age": 22
}

result = student.setdefault("department", "CSE")

print(result)
print(student)
```

**Output:**

```text
CSE
{'name': 'Masum', 'age': 22, 'department': 'CSE'}
```

এখানে `"department"` Key ছিল না। তাই নতুন Key-Value Pair যোগ হয়েছে এবং `"CSE"` Return হয়েছে।

---

## 4. Using setdefault() Without a Default Value

`setdefault()` Method-এ Default Value না দিলে Python স্বয়ংক্রিয়ভাবে `None` ব্যবহার করে।

**Example:**

```python
student = {
    "name": "Masum"
}

result = student.setdefault("age")

print(result)
print(student)
```

**Output:**

```text
None
{'name': 'Masum', 'age': None}
```

এখানে `"age"` Key ছিল না। তাই নতুন Key যোগ হয়েছে এবং এর Value হয়েছে `None`।

---

## 5. Understanding setdefault() with Existing Values

কোনো Key আগে থেকে থাকলে `setdefault()` তার Value পরিবর্তন করে না।

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22
}

student.setdefault("age", 25)

print(student)
```

**Output:**

```text
{'name': 'Masum', 'age': 22}
```

এখানে `"age"` Key আগে থেকেই রয়েছে। তাই নতুন Default Value `25` Assign হয়নি।

**Important:** `setdefault()` Existing Key-এর Value Update করার জন্য ব্যবহার করা হয় না।

---

## 6. Using copy() Method

`copy()` Method ব্যবহার করে একটি Dictionary-এর Shallow Copy তৈরি করা যায়।

**Syntax:**

```python
new_dictionary = original_dictionary.copy()
```

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

new_student = student.copy()

print("Original:", student)
print("Copied:", new_student)
```

**Output:**

```text
Original: {'name': 'Masum', 'age': 22, 'department': 'CSE'}
Copied: {'name': 'Masum', 'age': 22, 'department': 'CSE'}
```

এখানে `copy()` Method দিয়ে Original Dictionary-এর একটি নতুন Dictionary তৈরি হয়েছে।

### 6.1 Modifying the Copied Dictionary

Copied Dictionary-তে নতুন Item যোগ বা Update করলে Original Dictionary পরিবর্তন হয় না।

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22
}

new_student = student.copy()

new_student["age"] = 23
new_student["department"] = "CSE"

print("Original:", student)
print("Copied:", new_student)
```

**Output:**

```text
Original: {'name': 'Masum', 'age': 22}
Copied: {'name': 'Masum', 'age': 23, 'department': 'CSE'}
```

এখানে Copied Dictionary পরিবর্তন হয়েছে, কিন্তু Original Dictionary অপরিবর্তিত রয়েছে।

---

## 7. Understanding Shallow Copy

`copy()` Method একটি Shallow Copy তৈরি করে।

এর অর্থ হলো:

- নতুন Dictionary তৈরি হয়।
- Outer Dictionary-এর Items আলাদা থাকে।
- কিন্তু Nested Mutable Objects-এর Reference Share হতে পারে।

**Example:**

```python
student = {
    "name": "Masum",
    "subjects": ["Python", "Java"]
}

new_student = student.copy()

new_student["name"] = "Abdulla"
new_student["subjects"].append("C++")

print("Original:", student)
print("Copied:", new_student)
```

**Output:**

```text
Original: {'name': 'Masum', 'subjects': ['Python', 'Java', 'C++']}
Copied: {'name': 'Abdulla', 'subjects': ['Python', 'Java', 'C++']}
```

এখানে:

- `"name"` পরিবর্তন করলে Original Dictionary পরিবর্তন হয়নি।
- `"subjects"` List পরিবর্তন করায় Original Dictionary-এর List-ও পরিবর্তিত হয়েছে।

কারণ দুইটি Dictionary একই Nested List Object-এর Reference Share করছে।

**Note:** Shallow Copy এবং Deep Copy-এর বিস্তারিত পার্থক্য পরবর্তী Advanced Topic-এ শেখা হবে।

---

## 8. Difference Between update(), setdefault() and copy()

| Method | কাজ | Return Value |
|---|---|---|
| `update()` | Item যোগ বা Update করে | `None` |
| `setdefault()` | Key না থাকলে Item যোগ করে | Key-এর Value |
| `copy()` | Shallow Copy তৈরি করে | নতুন Dictionary |

---

## 9. Using All Three Methods Together

একটি Dictionary-তে তিনটি Method একসঙ্গে ব্যবহার করা যায়।

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22
}

student.update({"department": "CSE"})

student.setdefault("university", "NUB")

new_student = student.copy()

new_student["age"] = 23

print("Original:", student)
print("Copied:", new_student)
```

**Output:**

```text
Original: {'name': 'Masum', 'age': 22, 'department': 'CSE', 'university': 'NUB'}
Copied: {'name': 'Masum', 'age': 23, 'department': 'CSE', 'university': 'NUB'}
```

এখানে:

1. `update()` দিয়ে `"department"` যোগ হয়েছে।
2. `setdefault()` দিয়ে `"university"` যোগ হয়েছে।
3. `copy()` দিয়ে নতুন Dictionary তৈরি হয়েছে।
4. Copied Dictionary-এর `"age"` Update হয়েছে।
5. Original Dictionary অপরিবর্তিত রয়েছে।

---

## 10. Important Points to Remember

1. `update()` দিয়ে একসঙ্গে একাধিক Item যোগ বা Update করা যায়।
2. `update()` Existing Key-এর Value পরিবর্তন করে।
3. `update()` কোনো Value Return করে না; এটি `None` Return করে।
4. `setdefault()` Key থাকলে বর্তমান Value Return করে।
5. `setdefault()` Key না থাকলে নতুন Item যোগ করে।
6. Default Value না দিলে `setdefault()`-এর Value হয় `None`।
7. `setdefault()` Existing Key-এর Value পরিবর্তন করে না।
8. `copy()` একটি Shallow Copy তৈরি করে।
9. Shallow Copy-তে Outer Dictionary আলাদা থাকে।
10. Nested Mutable Objects-এর Reference Share হতে পারে।
11. `copy()` Original Dictionary-কে সরাসরি পরিবর্তন করে না।

---

## 11. Common Beginner Mistakes

### Mistake 1: Thinking setdefault() Updates Existing Values

```python
student = {
    "name": "Masum",
    "age": 22
}

student.setdefault("age", 25)

print(student)
```

**Output:**

```text
{'name': 'Masum', 'age': 22}
```

`setdefault()` Existing Key-এর Value Update করে না।

Value Update করতে চাইলে:

```python
student["age"] = 25
```

### Mistake 2: Thinking update() Returns the Updated Dictionary

```python
student = {
    "name": "Masum"
}

result = student.update({"age": 22})

print(result)
```

**Output:**

```text
None
```

কারণ `update()` Dictionary পরিবর্তন করে, কিন্তু Dictionary Return করে না।

### Mistake 3: Confusing Original and Copied Dictionary

```python
student = {
    "name": "Masum"
}

new_student = student.copy()

new_student["age"] = 22

print(student)
print(new_student)
```

**Output:**

```text
{'name': 'Masum'}
{'name': 'Masum', 'age': 22}
```

`copy()` ব্যবহার করলে আলাদা Outer Dictionary তৈরি হয়।

### Mistake 4: Forgetting Shallow Copy Behavior

```python
student = {
    "subjects": ["Python", "Java"]
}

new_student = student.copy()

new_student["subjects"].append("C++")

print(student)
```

**Output:**

```text
{'subjects': ['Python', 'Java', 'C++']}
```

Nested List-এর Reference Share হওয়ার কারণে Original Dictionary-এর List-ও পরিবর্তিত হয়েছে।

---

## 12. Practice Exercises

### Exercise 1

`update()` Method ব্যবহার করে Dictionary-তে দুটি নতুন Item যোগ করো।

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

### Exercise 2

`setdefault()` ব্যবহার করে Dictionary-তে `"university": "NUB"` যোগ করো।

**Solution:**

```python
student = {
    "name": "Masum"
}

student.setdefault("university", "NUB")

print(student)
```

**Output:**

```text
{'name': 'Masum', 'university': 'NUB'}
```

### Exercise 3

Existing Key-এর Value `setdefault()` দিয়ে পরিবর্তন হয় কি না পরীক্ষা করো।

**Solution:**

```python
student = {
    "name": "Masum",
    "age": 22
}

result = student.setdefault("age", 25)

print(result)
print(student)
```

**Output:**

```text
22
{'name': 'Masum', 'age': 22}
```

### Exercise 4

`copy()` Method ব্যবহার করে Dictionary-এর একটি Copy তৈরি করো এবং Copy-তে নতুন Item যোগ করো।

**Solution:**

```python
student = {
    "name": "Masum",
    "age": 22
}

new_student = student.copy()

new_student["department"] = "CSE"

print("Original:", student)
print("Copied:", new_student)
```

**Output:**

```text
Original: {'name': 'Masum', 'age': 22}
Copied: {'name': 'Masum', 'age': 22, 'department': 'CSE'}
```

### Exercise 5

নিচের Code-এর Output Predict করো।

```python
student = {
    "name": "Masum",
    "age": 22
}

student.update({"age": 23})

student.setdefault("age", 25)

student.setdefault("department", "CSE")

new_student = student.copy()

new_student["age"] = 24

print(student)
print(new_student)
```

**Solution:**

```text
{'name': 'Masum', 'age': 23, 'department': 'CSE'}
{'name': 'Masum', 'age': 24, 'department': 'CSE'}
```

কারণ:

1. `update()` দিয়ে `"age"`-এর Value `23` হয়েছে।
2. `setdefault()` Existing `"age"` পরিবর্তন করেনি।
3. `setdefault()` নতুন `"department"` যোগ করেছে।
4. `copy()` দিয়ে নতুন Dictionary তৈরি হয়েছে।
5. Copied Dictionary-এর `"age"` পরিবর্তন হলেও Original Dictionary অপরিবর্তিত রয়েছে।

---

## 13. Chapter Summary

এই Topic-এ আমরা Dictionary-এর তিনটি গুরুত্বপূর্ণ Method শিখেছি।

- `update()` দিয়ে নতুন Item যোগ এবং Existing Item Update করা যায়।
- `setdefault()` Key না থাকলে নতুন Item যোগ করে।
- `setdefault()` Key থাকলে তার বর্তমান Value Return করে।
- `copy()` দিয়ে Dictionary-এর Shallow Copy তৈরি করা যায়।
- Shallow Copy-তে Nested Mutable Objects-এর Reference Share হতে পারে।

---

## 14. Self-Assessment Checklist

নিজে যাচাই করো:

- [ ] `update()` Method ব্যবহার করতে পারি।
- [ ] `update()` দিয়ে একাধিক Item যোগ করতে পারি।
- [ ] `update()` দিয়ে Existing Value পরিবর্তন করতে পারি।
- [ ] `setdefault()` Method ব্যবহার করতে পারি।
- [ ] Existing এবং Missing Key-এর ক্ষেত্রে `setdefault()`-এর কাজ বুঝতে পেরেছি।
- [ ] `copy()` Method ব্যবহার করতে পারি।
- [ ] Original এবং Copied Dictionary-এর পার্থক্য বুঝতে পেরেছি।
- [ ] Shallow Copy-এর Basic ধারণা বুঝতে পেরেছি।

---

## 15. Next Topic

**66. Checking Dictionary Membership in Python**

পরবর্তী Topic-এ আমরা `in` এবং `not in` Operators ব্যবহার করে Dictionary-এর মধ্যে কোনো Key আছে কি না তা Check করা শিখব।