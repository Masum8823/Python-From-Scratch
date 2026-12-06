# 66. Checking Dictionary Membership in Python

## 1. Introduction

Python Dictionary-তে কোনো নির্দিষ্ট Key আছে কি না Check করার জন্য Membership Operators ব্যবহার করা হয়।

Python-এ দুটি Membership Operator রয়েছে:

1. `in` – কোনো Key Dictionary-তে থাকলে `True` Return করে।
2. `not in` – কোনো Key Dictionary-তে না থাকলে `True` Return করে।

এই Operators ব্যবহার করে সহজেই Dictionary-এর মধ্যে কোনো Key আছে কি না Check করা যায়।

---

## 2. Using in Operator

`in` Operator ব্যবহার করে Check করা যায় কোনো Key Dictionary-তে আছে কি না।

**Syntax:**

```python
key in dictionary_name
```

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

print("name" in student)
print("age" in student)
print("university" in student)
```

**Output:**

```text
True
True
False
```

এখানে:

- `"name"` Dictionary-তে আছে, তাই `True`।
- `"age"` Dictionary-তে আছে, তাই `True`।
- `"university"` Dictionary-তে নেই, তাই `False`।

---

## 3. Using not in Operator

`not in` Operator ব্যবহার করে Check করা যায় কোনো Key Dictionary-তে নেই কি না।

**Syntax:**

```python
key not in dictionary_name
```

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

print("university" not in student)
print("name" not in student)
```

**Output:**

```text
True
False
```

এখানে:

- `"university"` Dictionary-তে নেই, তাই `True`।
- `"name"` Dictionary-তে আছে, তাই `False`।

---

## 4. Checking Dictionary Keys

Dictionary-এর ক্ষেত্রে `in` এবং `not in` Operators সরাসরি Keys Check করে।

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22
}

print("name" in student)
print(22 in student)
```

**Output:**

```text
True
False
```

এখানে:

- `"name"` একটি Key, তাই `True`।
- `22` একটি Value, Key নয়। তাই `False`।

**Important:** Dictionary-তে Membership Check করলে Default হিসেবে Keys Check করা হয়, Values নয়।

---

## 5. Checking Dictionary Values Using values()

Dictionary-এর মধ্যে কোনো নির্দিষ্ট Value আছে কি না Check করতে `values()` Method-এর সঙ্গে `in` বা `not in` ব্যবহার করতে হয়।

**Syntax:**

```python
value in dictionary_name.values()
```

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

print("Masum" in student.values())
print(22 in student.values())
print("NUB" in student.values())
```

**Output:**

```text
True
True
False
```

এখানে Dictionary-এর Values-এর মধ্যে `"Masum"` এবং `22` রয়েছে, কিন্তু `"NUB"` নেই।

---

## 6. Checking Both Keys and Values

একই Dictionary-তে Keys এবং Values আলাদাভাবে Check করা যায়।

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

key_exists = "name" in student
value_exists = "Masum" in student.values()

print("Key Exists:", key_exists)
print("Value Exists:", value_exists)
```

**Output:**

```text
Key Exists: True
Value Exists: True
```

এখানে:

- `in student` দিয়ে Key Check করা হয়েছে।
- `in student.values()` দিয়ে Value Check করা হয়েছে।

---

## 7. Using Membership Operators with if-else

`in` এবং `not in` Operators-এর সঙ্গে `if-else` ব্যবহার করে Condition অনুযায়ী কাজ করা যায়।

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22
}

if "name" in student:
    print("Name Key Found")
else:
    print("Name Key Not Found")
```

**Output:**

```text
Name Key Found
```

এখানে `"name"` Key Dictionary-তে থাকায় `if` Block Execute হয়েছে।

### Checking a Missing Key

```python
student = {
    "name": "Masum",
    "age": 22
}

if "department" not in student:
    print("Department Key Not Found")
```

**Output:**

```text
Department Key Not Found
```

---

## 8. Checking Keys in an Empty Dictionary

Empty Dictionary-তে কোনো Key থাকে না।

তাই যেকোনো Key Check করলে `in` Operator `False` এবং `not in` Operator `True` Return করে।

**Example:**

```python
student = {}

print("name" in student)
print("name" not in student)
```

**Output:**

```text
False
True
```

---

## 9. Case-Sensitive Membership Checking

Dictionary-এর Keys Case-Sensitive।

অর্থাৎ Uppercase এবং Lowercase Letters আলাদা হিসেবে বিবেচিত হয়।

**Example:**

```python
student = {
    "Name": "Masum",
    "Age": 22
}

print("Name" in student)
print("name" in student)
```

**Output:**

```text
True
False
```

এখানে `"Name"` এবং `"name"` আলাদা Key।

---

## 10. Using Membership Operators with Different Data Types

Dictionary-এর Keys বিভিন্ন Hashable Data Type হতে পারে।

তাই String, Integer, Tuple ইত্যাদি Key Check করা যায়।

**Example:**

```python
data = {
    "name": "Masum",
    101: "Student ID",
    (1, 2): "Coordinates"
}

print("name" in data)
print(101 in data)
print((1, 2) in data)
```

**Output:**

```text
True
True
True
```

এখানে তিন ধরনের Key-ই Dictionary-তে রয়েছে।

---

## 11. Difference Between in and not in

| Operator | কাজ | Example |
|---|---|---|
| `in` | Key থাকলে `True` | `"name" in student` |
| `not in` | Key না থাকলে `True` | `"age" not in student` |

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22
}

print("name" in student)
print("department" not in student)
```

**Output:**

```text
True
True
```

---

## 12. Important Points to Remember

1. `in` Operator Dictionary-এর মধ্যে Key Check করে।
2. `not in` Operator Key না থাকলে `True` Return করে।
3. Dictionary-তে Membership Check করলে Default হিসেবে Keys Check হয়।
4. Values Check করতে `values()` Method ব্যবহার করতে হয়।
5. `in` এবং `not in` Boolean Value Return করে।
6. Dictionary-এর Keys Case-Sensitive।
7. Empty Dictionary-তে কোনো Key থাকে না।
8. String, Integer এবং Tuple-এর মতো Hashable Data Type Key হিসেবে Check করা যায়।
9. Dictionary-এর Membership Checking সাধারণত খুব দ্রুত কাজ করে।

---

## 13. Common Beginner Mistakes

### Mistake 1: Checking a Value Directly in a Dictionary

```python
student = {
    "name": "Masum",
    "age": 22
}

print("Masum" in student)
```

**Output:**

```text
False
```

কারণ `in student` সরাসরি Dictionary-এর Keys Check করে, Values নয়।

**Correct Way:**

```python
print("Masum" in student.values())
```

**Output:**

```text
True
```

### Mistake 2: Confusing in and not in

```python
student = {
    "name": "Masum"
}

print("name" not in student)
```

**Output:**

```text
False
```

কারণ `"name"` Dictionary-তে রয়েছে।

### Mistake 3: Forgetting Parentheses in values()

Incorrect:

```python
print("Masum" in student.values)
```

এখানে `values` Method Call করা হয়নি।

Correct:

```python
print("Masum" in student.values())
```

### Mistake 4: Ignoring Case Sensitivity

```python
student = {
    "Name": "Masum"
}

print("name" in student)
```

**Output:**

```text
False
```

কারণ `"Name"` এবং `"name"` আলাদা Key।

---

## 14. Practice Exercises

### Exercise 1

Check করো Dictionary-তে `"name"` Key আছে কি না।

**Solution:**

```python
student = {
    "name": "Masum",
    "age": 22
}

print("name" in student)
```

**Output:**

```text
True
```

### Exercise 2

Check করো `"department"` Key Dictionary-তে নেই কি না।

**Solution:**

```python
student = {
    "name": "Masum",
    "age": 22
}

print("department" not in student)
```

**Output:**

```text
True
```

### Exercise 3

Dictionary-এর Values-এর মধ্যে `"CSE"` আছে কি না Check করো।

**Solution:**

```python
student = {
    "name": "Masum",
    "department": "CSE"
}

print("CSE" in student.values())
```

**Output:**

```text
True
```

### Exercise 4

`if-else` ব্যবহার করে `"age"` Key আছে কি না Check করো।

**Solution:**

```python
student = {
    "name": "Masum",
    "age": 22
}

if "age" in student:
    print("Age Found")
else:
    print("Age Not Found")
```

**Output:**

```text
Age Found
```

### Exercise 5

নিচের Code-এর Output Predict করো।

```python
student = {
    "Name": "Masum",
    "age": 22,
    "department": "CSE"
}

print("name" in student)
print("Masum" in student)
print("Masum" in student.values())
print("university" not in student)
```

**Solution:**

```text
False
False
True
True
```

কারণ:

1. `"name"` এবং `"Name"` আলাদা Key।
2. `"Masum"` একটি Value, Key নয়।
3. `"Masum"` Dictionary-এর Values-এর মধ্যে রয়েছে।
4. `"university"` Key Dictionary-তে নেই।

---

## 15. Chapter Summary

এই Topic-এ আমরা Dictionary Membership Checking শিখেছি।

- `in` দিয়ে Dictionary-এর মধ্যে Key আছে কি না Check করা যায়।
- `not in` দিয়ে Key নেই কি না Check করা যায়।
- `in student` সরাসরি Keys Check করে।
- `in student.values()` Values Check করে।
- Membership Operators `True` অথবা `False` Return করে।
- Dictionary-এর Keys Case-Sensitive।

---

## 16. Self-Assessment Checklist

নিজে যাচাই করো:

- [ ] `in` Operator ব্যবহার করতে পারি।
- [ ] `not in` Operator ব্যবহার করতে পারি।
- [ ] Dictionary-এর Key Check করতে পারি।
- [ ] Dictionary-এর Value Check করতে পারি।
- [ ] `if-else` দিয়ে Membership Check করতে পারি।
- [ ] Empty Dictionary-এর Membership বুঝতে পেরেছি।
- [ ] Case-Sensitive Key Checking বুঝতে পেরেছি।

---

## 17. Next Topic

**67. Dictionary Iteration with Loops in Python**

পরবর্তী Topic-এ আমরা `for` Loop ব্যবহার করে Dictionary-এর Keys, Values এবং Key-Value Pairs Iterate করা বিস্তারিত শিখব।