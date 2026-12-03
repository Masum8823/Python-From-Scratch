# 63. Dictionary Methods: get(), keys(), values() and items()

## 1. Introduction

Python Dictionary-তে Data Access এবং Manage করার জন্য বিভিন্ন Built-in Methods রয়েছে।

এর মধ্যে চারটি গুরুত্বপূর্ণ Method হলো:

1. `get()` – নির্দিষ্ট Key-এর Value Access করে।
2. `keys()` – Dictionary-এর সব Keys Return করে।
3. `values()` – Dictionary-এর সব Values Return করে।
4. `items()` – সব Key-Value Pairs Return করে।

এই Methods ব্যবহার করে সহজেই Dictionary-এর Data Access করা যায়।

---

## 2. Using get() Method

`get()` Method ব্যবহার করে Dictionary থেকে নির্দিষ্ট Key-এর Value Access করা যায়।

**Syntax:**

```python
dictionary_name.get(key)
```

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

print(student.get("name"))
print(student.get("age"))
```

**Output:**

```text
Masum
22
```

এখানে `get()` Method নির্দিষ্ট Key-এর Value Return করেছে।

### Using get() with a Default Value

Dictionary-তে কোনো Key না থাকলে `get()` Method Default হিসেবে `None` Return করে।

তবে চাইলে নিজের মতো Default Value দেওয়া যায়।

**Syntax:**

```python
dictionary_name.get(key, default_value)
```

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22
}

print(student.get("department", "Not Found"))
```

**Output:**

```text
Not Found
```

এখানে `"department"` Key Dictionary-তে নেই। তাই Default Value `"Not Found"` Return হয়েছে।

---

## 3. Using keys() Method

`keys()` Method Dictionary-এর সব Keys Return করে।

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

print(student.keys())
```

**Output:**

```text
dict_keys(['name', 'age', 'department'])
```

এখানে Dictionary-এর সব Keys পাওয়া গেছে।

**Note:** `keys()` Method সরাসরি List Return করে না। এটি একটি `dict_keys` View Object Return করে।

---

## 4. Using values() Method

`values()` Method Dictionary-এর সব Values Return করে।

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

print(student.values())
```

**Output:**

```text
dict_values(['Masum', 22, 'CSE'])
```

এখানে Dictionary-এর সব Values পাওয়া গেছে।

**Note:** `values()` Method একটি `dict_values` View Object Return করে।

---

## 5. Using items() Method

`items()` Method Dictionary-এর সব Key-Value Pairs Return করে।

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

print(student.items())
```

**Output:**

```text
dict_items([('name', 'Masum'), ('age', 22), ('department', 'CSE')])
```

এখানে প্রতিটি Key-Value Pair একটি Tuple হিসেবে Return হয়েছে।

**Note:** `items()` Method একটি `dict_items` View Object Return করে।

---

## 6. Using All Four Methods Together

একই Dictionary-এর উপর চারটি Method ব্যবহার করা যায়।

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

print("Name:", student.get("name"))
print("Keys:", student.keys())
print("Values:", student.values())
print("Items:", student.items())
```

**Output:**

```text
Name: Masum
Keys: dict_keys(['name', 'age', 'department'])
Values: dict_values(['Masum', 22, 'CSE'])
Items: dict_items([('name', 'Masum'), ('age', 22), ('department', 'CSE')])
```

---

## 7. Using These Methods with for Loop

এই Methods-গুলো `for` Loop-এর সঙ্গে ব্যবহার করে Dictionary-এর Data একে একে Access করা যায়।

### Example 1: Using keys()

```python
student = {
    "name": "Masum",
    "age": 22
}

for key in student.keys():
    print(key)
```

**Output:**

```text
name
age
```

### Example 2: Using values()

```python
student = {
    "name": "Masum",
    "age": 22
}

for value in student.values():
    print(value)
```

**Output:**

```text
Masum
22
```

### Example 3: Using items()

```python
student = {
    "name": "Masum",
    "age": 22
}

for key, value in student.items():
    print(key, ":", value)
```

**Output:**

```text
name : Masum
age : 22
```

---

## 8. Difference Between get(), keys(), values() and items()

| Method | কাজ | Return Type |
|---|---|---|
| `get()` | নির্দিষ্ট Key-এর Value Access করে | Value বা `None` |
| `keys()` | সব Keys Return করে | `dict_keys` |
| `values()` | সব Values Return করে | `dict_values` |
| `items()` | সব Key-Value Pairs Return করে | `dict_items` |

---

## 9. Important Points to Remember

1. `get()` Method নির্দিষ্ট Key-এর Value Access করে।
2. Key না থাকলে `get()` সাধারণত `None` Return করে।
3. `get()`-এ Default Value দেওয়া যায়।
4. `keys()` সব Keys Return করে।
5. `values()` সব Values Return করে।
6. `items()` সব Key-Value Pairs Return করে।
7. `items()` প্রতিটি Pair-কে Tuple হিসেবে Return করে।
8. `keys()`, `values()` এবং `items()` View Objects Return করে।
9. View Objects সরাসরি List নয়।
10. এই Methods-গুলো `for` Loop-এর সঙ্গে ব্যবহার করা যায়।

---

## 10. Common Beginner Mistakes

### Mistake 1: Confusing get() with Square Bracket Access

```python
student = {
    "name": "Masum"
}

print(student.get("age"))
```

**Output:**

```text
None
```

কিন্তু:

```python
print(student["age"])
```

**Output:**

```text
KeyError: 'age'
```

`get()` Missing Key-এর ক্ষেত্রে `None` Return করে। কিন্তু Square Bracket দিয়ে Missing Key Access করলে `KeyError` হয়।

### Mistake 2: Thinking keys() Returns a List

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

`keys()` সরাসরি List Return করে না।

### Mistake 3: Confusing keys() and values()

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

`keys()` Key Return করে এবং `values()` Value Return করে।

### Mistake 4: Forgetting Parentheses

Incorrect:

```python
student = {"name": "Masum"}

print(student.keys)
```

এখানে Method Call করা হয়নি; Method Object দেখানো হয়েছে।

Correct:

```python
print(student.keys())
```

**Output:**

```text
dict_keys(['name'])
```

Method Execute করতে Parentheses `()` ব্যবহার করতে হয়।

---

## 11. Practice Exercises

### Exercise 1

`get()` Method ব্যবহার করে Student-এর Name Access করো।

**Solution:**

```python
student = {
    "name": "Masum",
    "age": 22
}

print(student.get("name"))
```

**Output:**

```text
Masum
```

### Exercise 2

Dictionary-এর সব Keys Print করো।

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

### Exercise 3

Dictionary-এর সব Values Print করো।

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

### Exercise 4

`items()` Method ব্যবহার করে সব Key এবং Value Print করো।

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

### Exercise 5

নিচের Code-এর Output Predict করো।

```python
student = {
    "name": "Masum",
    "age": 22
}

print(student.get("department", "Unknown"))
print(len(student.keys()))
print(len(student.values()))
```

**Solution:**

```text
Unknown
2
2
```

কারণ:

- `"department"` Key নেই, তাই `"Unknown"` Return হয়েছে।
- Dictionary-তে দুটি Key রয়েছে।
- Dictionary-তে দুটি Value রয়েছে।

---

## 12. Chapter Summary

এই Topic-এ আমরা Dictionary-এর চারটি গুরুত্বপূর্ণ Method শিখেছি।

- `get()` দিয়ে নির্দিষ্ট Key-এর Value Access করা যায়।
- `keys()` দিয়ে সব Keys পাওয়া যায়।
- `values()` দিয়ে সব Values পাওয়া যায়।
- `items()` দিয়ে সব Key-Value Pairs পাওয়া যায়।
- `get()` Missing Key-এর ক্ষেত্রে Default Value Return করতে পারে।
- বাকি তিনটি Method Dictionary View Objects Return করে।

---

## 13. Self-Assessment Checklist

নিজে যাচাই করো:

- [ ] `get()` Method ব্যবহার করতে পারি।
- [ ] Default Value সহ `get()` ব্যবহার করতে পারি।
- [ ] `keys()` Method ব্যবহার করতে পারি।
- [ ] `values()` Method ব্যবহার করতে পারি।
- [ ] `items()` Method ব্যবহার করতে পারি।
- [ ] চারটি Method-এর কাজ ও পার্থক্য বুঝতে পেরেছি।
- [ ] `for` Loop-এর সঙ্গে Methods ব্যবহার করতে পারি।
- [ ] Missing Key-এর ক্ষেত্রে `get()` এবং `[]`-এর পার্থক্য বুঝতে পেরেছি।

---

## 14. Next Topic

**64. Dictionary Methods: pop(), popitem() and clear()**

পরবর্তী Topic-এ আমরা Dictionary-এর Items Remove করার এই তিনটি গুরুত্বপূর্ণ Method আরও বিস্তারিত শিখব।