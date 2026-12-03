# 60. Accessing Keys and Values in Python Dictionary

## 1. Introduction

Python Dictionary-তে data `Key-Value Pair` আকারে সংরক্ষণ করা হয়।

Dictionary থেকে শুধু Keys, শুধু Values অথবা Key এবং Value একসঙ্গে access করা যায়।

এক্ষেত্রে Python-এর তিনটি গুরুত্বপূর্ণ method ব্যবহার করা হয়:

1. `keys()`
2. `values()`
3. `items()`

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

print(student.keys())
print(student.values())
print(student.items())
```

**Output:**

```text
dict_keys(['name', 'age', 'department'])
dict_values(['Masum', 22, 'CSE'])
dict_items([('name', 'Masum'), ('age', 22), ('department', 'CSE')])
```

---

## 2. Accessing All Keys Using keys()

Dictionary-এর সব Key access করতে `keys()` method ব্যবহার করা হয়।

**Syntax:**

```python
dictionary_name.keys()
```

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

all_keys = student.keys()

print(all_keys)
```

**Output:**

```text
dict_keys(['name', 'age', 'department'])
```

এখানে `keys()` method Dictionary-এর সব Key return করেছে।

---

## 3. Accessing All Values Using values()

Dictionary-এর সব Value access করতে `values()` method ব্যবহার করা হয়।

**Syntax:**

```python
dictionary_name.values()
```

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

all_values = student.values()

print(all_values)
```

**Output:**

```text
dict_values(['Masum', 22, 'CSE'])
```

এখানে `values()` method Dictionary-এর সব Value return করেছে।

---

## 4. Accessing Keys and Values Together Using items()

Dictionary-এর প্রতিটি Key এবং Value একসঙ্গে access করতে `items()` method ব্যবহার করা হয়।

**Syntax:**

```python
dictionary_name.items()
```

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

all_items = student.items()

print(all_items)
```

**Output:**

```text
dict_items([('name', 'Masum'), ('age', 22), ('department', 'CSE')])
```

এখানে প্রতিটি item একটি Tuple আকারে return হয়েছে।

প্রতিটি Tuple-এর:

- প্রথম element হলো Key।
- দ্বিতীয় element হলো Value।

---

## 5. Understanding Dictionary View Objects

`keys()`, `values()` এবং `items()` সরাসরি List return করে না।

এগুলো Dictionary View Object return করে।

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22
}

print(type(student.keys()))
print(type(student.values()))
print(type(student.items()))
```

**Output:**

```text
<class 'dict_keys'>
<class 'dict_values'>
<class 'dict_items'>
```

এই View Objects-এর মাধ্যমে Dictionary-এর Keys, Values এবং Items দেখা যায়।

এগুলো Dictionary-এর সঙ্গে connected থাকে। অর্থাৎ Dictionary পরিবর্তন হলে View Object-এও সেই পরিবর্তন দেখা যায়।

---

## 6. Accessing Dictionary Keys with a for Loop

`keys()` method-এর সঙ্গে `for` loop ব্যবহার করে Dictionary-এর প্রতিটি Key access করা যায়।

**Example:**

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

এখানে `for` loop প্রতিবার একটি করে Key access করেছে।

**Note:** `for key in student:` লিখলেও একইভাবে Dictionary-এর সব Key পাওয়া যায়।

---

## 7. Accessing Dictionary Values with a for Loop

`values()` method-এর সঙ্গে `for` loop ব্যবহার করে প্রতিটি Value access করা যায়।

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

এখানে `for` loop প্রতিবার একটি করে Value access করেছে।

---

## 8. Accessing Keys and Values with a for Loop

`items()` method ব্যবহার করে একই সঙ্গে প্রতিটি Key এবং Value access করা যায়।

এক্ষেত্রে Tuple Unpacking ব্যবহার করা হয়।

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

- `key` প্রতিটি Key গ্রহণ করে।
- `value` প্রতিটি Value গ্রহণ করে।

---

## 9. Converting Dictionary Keys into a List

`keys()` method-এর সঙ্গে `list()` ব্যবহার করে Dictionary-এর সব Key একটি List-এ নেওয়া যায়।

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

keys_list = list(student.keys())

print(keys_list)
```

**Output:**

```text
['name', 'age', 'department']
```

এখানে Dictionary-এর Keys একটি List-এ convert হয়েছে।

---

## 10. Converting Dictionary Values into a List

`values()` method-এর সঙ্গে `list()` ব্যবহার করে Dictionary-এর সব Value একটি List-এ নেওয়া যায়।

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

values_list = list(student.values())

print(values_list)
```

**Output:**

```text
['Masum', 22, 'CSE']
```

---

## 11. Converting Dictionary Items into a List

`items()` method-এর সঙ্গে `list()` ব্যবহার করে Dictionary-এর সব Key-Value Pair একটি List-এ নেওয়া যায়।

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

items_list = list(student.items())

print(items_list)
```

**Output:**

```text
[('name', 'Masum'), ('age', 22), ('department', 'CSE')]
```

এখানে প্রতিটি Key-Value Pair একটি Tuple হিসেবে List-এর মধ্যে রয়েছে।

---

## 12. Understanding Dictionary View Objects are Dynamic

Dictionary View Objects মূল Dictionary-এর সঙ্গে connected থাকে।

তাই Dictionary-তে নতুন Key-Value Pair যোগ করলে আগের View Object-এও নতুন data দেখা যায়।

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22
}

all_keys = student.keys()

print(all_keys)

student["department"] = "CSE"

print(all_keys)
```

**Output:**

```text
dict_keys(['name', 'age'])
dict_keys(['name', 'age', 'department'])
```

এখানে `all_keys` আগে তৈরি করা হলেও Dictionary পরিবর্তনের পর নতুন Key দেখা যাচ্ছে।

---

## 13. Difference Between keys(), values() and items()

| Method | Returns | Purpose |
|---|---|---|
| `keys()` | `dict_keys` | সব Keys access করে |
| `values()` | `dict_values` | সব Values access করে |
| `items()` | `dict_items` | Key-Value Pairs access করে |

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22
}

print(student.keys())
print(student.values())
print(student.items())
```

**Output:**

```text
dict_keys(['name', 'age'])
dict_values(['Masum', 22])
dict_items([('name', 'Masum'), ('age', 22)])
```

---

## 14. Important Points to Remember

1. `keys()` method Dictionary-এর সব Key return করে।
2. `values()` method Dictionary-এর সব Value return করে।
3. `items()` method Key-Value Pair return করে।
4. `items()` প্রতিটি Pair-কে Tuple আকারে দেয়।
5. এই তিনটি method Dictionary View Object return করে।
6. View Objects সরাসরি List নয়।
7. `list()` ব্যবহার করে View Object-কে List-এ convert করা যায়।
8. `for` loop ব্যবহার করে Keys, Values এবং Items iterate করা যায়।
9. Dictionary পরিবর্তন হলে View Objects-এও সেই পরিবর্তন দেখা যায়।
10. Dictionary-এর insertion order অনুযায়ী Keys, Values এবং Items পাওয়া যায়।

---

## 15. Common Beginner Mistakes

### Mistake 1: Thinking keys() Returns a List

```python
student = {
    "name": "Masum",
    "age": 22
}

print(type(student.keys()))
```

**Output:**

```text
<class 'dict_keys'>
```

`keys()` সরাসরি List return করে না।

### Mistake 2: Confusing keys() and values()

```python
student = {
    "name": "Masum",
    "age": 22
}

print(student.keys())
print(student.values())
```

**Output:**

```text
dict_keys(['name', 'age'])
dict_values(['Masum', 22])
```

`keys()` Key return করে, আর `values()` Value return করে।

### Mistake 3: Forgetting Tuple Unpacking with items()

Incorrect:

```python
student = {
    "name": "Masum",
    "age": 22
}

for item in student.items():
    print(item)
```

**Output:**

```text
('name', 'Masum')
('age', 22)
```

এখানে প্রতিটি Key-Value Pair একটি Tuple হিসেবে পাওয়া যাচ্ছে।

যদি আলাদা Key এবং Value প্রয়োজন হয়, তাহলে:

```python
for key, value in student.items():
    print(key, value)
```

**Output:**

```text
name Masum
age 22
```

### Mistake 4: Expecting View Objects to Be Normal Lists

```python
student = {
    "name": "Masum",
    "age": 22
}

keys = student.keys()

print(keys)
print(type(keys))
```

**Output:**

```text
dict_keys(['name', 'age'])
<class 'dict_keys'>
```

Normal List প্রয়োজন হলে `list(student.keys())` ব্যবহার করতে হবে।

---

## 16. Practice Exercises

### Exercise 1

একটি Dictionary তৈরি করে তার সব Keys print করো।

**Solution:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

print(student.keys())
```

**Output:**

```text
dict_keys(['name', 'age', 'department'])
```

### Exercise 2

একটি Dictionary-এর সব Values `values()` method দিয়ে print করো।

**Solution:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

print(student.values())
```

**Output:**

```text
dict_values(['Masum', 22, 'CSE'])
```

### Exercise 3

`items()` ব্যবহার করে প্রতিটি Key এবং Value আলাদাভাবে print করো।

**Solution:**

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

### Exercise 4

Dictionary-এর সব Keys একটি List-এ convert করো।

**Solution:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

keys_list = list(student.keys())

print(keys_list)
```

**Output:**

```text
['name', 'age', 'department']
```

### Exercise 5

নিচের code-এর output predict করো।

```python
student = {
    "name": "Masum",
    "age": 22
}

all_values = student.values()

student["department"] = "CSE"

print(all_values)
```

**Solution:**

```text
dict_values(['Masum', 22, 'CSE'])
```

কারণ `values()` একটি Dynamic View Object return করে।

---

## 17. Chapter Summary

এই topic-এ আমরা Dictionary-এর Keys, Values এবং Items access করার বিভিন্ন পদ্ধতি শিখেছি।

- `keys()` দিয়ে সব Keys পাওয়া যায়।
- `values()` দিয়ে সব Values পাওয়া যায়।
- `items()` দিয়ে Key-Value Pairs পাওয়া যায়।
- `for` loop দিয়ে Dictionary iterate করা যায়।
- `list()` ব্যবহার করে View Objects-কে List-এ convert করা যায়।
- Dictionary পরিবর্তন হলে Dynamic View Objects-এও পরিবর্তন দেখা যায়।

---

## 18. Self-Assessment Checklist

নিজে যাচাই করো:

- [ ] `keys()` method ব্যবহার করতে পারি।
- [ ] `values()` method ব্যবহার করতে পারি।
- [ ] `items()` method ব্যবহার করতে পারি।
- [ ] Dictionary View Objects কী বুঝতে পেরেছি।
- [ ] View Object এবং List-এর পার্থক্য বুঝতে পেরেছি।
- [ ] `for` loop দিয়ে Keys access করতে পারি।
- [ ] `for` loop দিয়ে Values access করতে পারি।
- [ ] `items()` দিয়ে Key এবং Value একসঙ্গে access করতে পারি।
- [ ] View Objects-কে List-এ convert করতে পারি।

---

## 19. Next Topic

**61. Adding and Updating Dictionary Items in Python**

পরবর্তী topic-এ আমরা Dictionary-তে নতুন Key-Value Pair যোগ করা এবং আগের Value পরিবর্তন করা শিখব।