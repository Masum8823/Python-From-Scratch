# 64. Dictionary Methods: pop(), popitem() and clear()

## 1. Introduction

Python Dictionary-তে Data Remove করার জন্য কয়েকটি গুরুত্বপূর্ণ Built-in Method রয়েছে।

এর মধ্যে তিনটি গুরুত্বপূর্ণ Method হলো:

1. `pop()` – নির্দিষ্ট Key-এর Item Remove করে।
2. `popitem()` – সর্বশেষ Insert করা Item Remove করে।
3. `clear()` – Dictionary-এর সব Item Remove করে।

এই Methods ব্যবহার করে Dictionary থেকে প্রয়োজন অনুযায়ী Data Remove করা যায়।

---

## 2. Using pop() Method

`pop()` Method ব্যবহার করে Dictionary থেকে নির্দিষ্ট Key-এর Key-Value Pair Remove করা যায়।

**Syntax:**

```python
dictionary_name.pop(key)
```

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

student.pop("age")

print(student)
```

**Output:**

```text
{'name': 'Masum', 'department': 'CSE'}
```

এখানে `"age"` Key এবং এর Value `22` Remove হয়েছে।

### 2.1 Returning the Removed Value

`pop()` Method শুধু Item Remove করে না, বরং Remove করা Value-টিও Return করে।

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

removed_value = student.pop("age")

print("Removed Value:", removed_value)
print("Updated Dictionary:", student)
```

**Output:**

```text
Removed Value: 22
Updated Dictionary: {'name': 'Masum', 'department': 'CSE'}
```

এখানে Remove করা Value `removed_value` Variable-এ সংরক্ষণ করা হয়েছে।

---

## 3. Using pop() with a Default Value

Dictionary-তে কোনো Key না থাকলে `pop()` Method সাধারণত `KeyError` তৈরি করে।

তবে Default Value ব্যবহার করলে Error ছাড়াই কাজ করা যায়।

**Syntax:**

```python
dictionary_name.pop(key, default_value)
```

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22
}

result = student.pop("department", "Not Found")

print(result)
print(student)
```

**Output:**

```text
Not Found
{'name': 'Masum', 'age': 22}
```

এখানে `"department"` Key Dictionary-তে নেই। তাই `"Not Found"` Return হয়েছে।

**Important Points:**

- Key থাকলে Item Remove করে Value Return করে।
- Key না থাকলে Default Value Return করে।
- Default Value না দিলে Missing Key-এর ক্ষেত্রে `KeyError` হয়।

---

## 4. Using popitem() Method

`popitem()` Method Dictionary-এর সর্বশেষ Insert করা Key-Value Pair Remove করে।

**Syntax:**

```python
dictionary_name.popitem()
```

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

removed_item = student.popitem()

print("Removed Item:", removed_item)
print("Updated Dictionary:", student)
```

**Output:**

```text
Removed Item: ('department', 'CSE')
Updated Dictionary: {'name': 'Masum', 'age': 22}
```

এখানে সর্বশেষ Insert করা `"department": "CSE"` Item Remove হয়েছে।

### 4.1 Understanding the Return Value of popitem()

`popitem()` Method Remove করা Key-Value Pair একটি Tuple আকারে Return করে।

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22
}

key, value = student.popitem()

print("Key:", key)
print("Value:", value)
```

**Output:**

```text
Key: age
Value: 22
```

এখানে Tuple Unpacking ব্যবহার করে Key এবং Value আলাদা করা হয়েছে।

**Note:** Python 3.7+ এ `popitem()` সর্বশেষ Insert করা Item Remove করে।

---

## 5. Using popitem() on an Empty Dictionary

Empty Dictionary-এর উপর `popitem()` ব্যবহার করলে `KeyError` তৈরি হয়।

**Example:**

```python
student = {}

student.popitem()
```

**Output:**

```text
KeyError: 'popitem(): dictionary is empty'
```

কারণ Empty Dictionary-তে Remove করার মতো কোনো Item নেই।

---

## 6. Using clear() Method

`clear()` Method ব্যবহার করে Dictionary-এর সব Key-Value Pair Remove করা যায়।

**Syntax:**

```python
dictionary_name.clear()
```

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

student.clear()

print(student)
```

**Output:**

```text
{}
```

এখানে Dictionary-এর সব Item Remove হয়েছে।

তবে Dictionary Variable-টি Delete হয়নি। এটি একটি Empty Dictionary হিসেবে থেকে গেছে।

### 6.1 Checking Dictionary After clear()

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22
}

student.clear()

print(len(student))
print(type(student))
print(student)
```

**Output:**

```text
0
<class 'dict'>
{}
```

এখানে:

- `len(student)` Return করেছে `0`।
- Dictionary-এর Type এখনও `dict`।
- Dictionary এখন Empty।

---

## 7. Using Multiple Removal Methods Together

একই Dictionary-তে `pop()`, `popitem()` এবং `clear()` ব্যবহার করা যায়।

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE",
    "university": "NUB"
}

student.pop("age")

student.popitem()

print(student)

student.clear()

print(student)
```

**Output:**

```text
{'name': 'Masum', 'department': 'CSE'}
{}
```

এখানে:

1. `pop("age")` দিয়ে `"age"` Remove হয়েছে।
2. `popitem()` দিয়ে সর্বশেষ Item `"university"` Remove হয়েছে।
3. প্রথম `print()`-এ Updated Dictionary দেখা গেছে।
4. `clear()` দিয়ে বাকি সব Item Remove হয়েছে।

---

## 8. Difference Between pop(), popitem() and clear()

| Method | কাজ | Return Value |
|---|---|---|
| `pop(key)` | নির্দিষ্ট Key-এর Item Remove করে | Removed Value |
| `popitem()` | সর্বশেষ Insert করা Item Remove করে | Key-Value Tuple |
| `clear()` | সব Item Remove করে | `None` |

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

print(student.pop("age"))
print(student.popitem())
print(student.clear())
print(student)
```

**Output:**

```text
22
('department', 'CSE')
None
{}
```

---

## 9. Important Points to Remember

1. `pop()` নির্দিষ্ট Key-এর Item Remove করে।
2. `pop()` Removed Value Return করে।
3. `pop()`-এ Default Value দেওয়া যায়।
4. Missing Key-এর ক্ষেত্রে Default Value না থাকলে `KeyError` হয়।
5. `popitem()` সর্বশেষ Insert করা Item Remove করে।
6. `popitem()` Removed Item একটি Tuple হিসেবে Return করে।
7. Empty Dictionary-তে `popitem()` ব্যবহার করলে `KeyError` হয়।
8. `clear()` Dictionary-এর সব Item Remove করে।
9. `clear()` Dictionary Variable Delete করে না।
10. `clear()` Method `None` Return করে।
11. Python 3.7+ এ Dictionary Insertion Order Maintain করে।

---

## 10. Common Beginner Mistakes

### Mistake 1: Using pop() Without Checking the Key

```python
student = {
    "name": "Masum",
    "age": 22
}

student.pop("department")
```

**Output:**

```text
KeyError: 'department'
```

কারণ `"department"` Key Dictionary-তে নেই।

**Correct Way:**

```python
student.pop("department", "Not Found")
```

### Mistake 2: Thinking popitem() Removes the First Item

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

student.popitem()

print(student)
```

**Output:**

```text
{'name': 'Masum', 'age': 22}
```

`popitem()` সর্বশেষ Insert করা Item Remove করে।

### Mistake 3: Thinking clear() Deletes the Dictionary Variable

```python
student = {
    "name": "Masum",
    "age": 22
}

student.clear()

print(student)
```

**Output:**

```text
{}
```

`clear()` শুধু Dictionary-এর Items Remove করে। Variable Delete করে না।

### Mistake 4: Expecting clear() to Return an Empty Dictionary

```python
student = {
    "name": "Masum",
    "age": 22
}

result = student.clear()

print(result)
```

**Output:**

```text
None
```

কারণ `clear()` Method Dictionary পরিবর্তন করে, কিন্তু কোনো Dictionary Return করে না।

---

## 11. Practice Exercises

### Exercise 1

`pop()` Method ব্যবহার করে Dictionary থেকে `"age"` Remove করো এবং Removed Value Print করো।

**Solution:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

removed = student.pop("age")

print("Removed:", removed)
print(student)
```

**Output:**

```text
Removed: 22
{'name': 'Masum', 'department': 'CSE'}
```

### Exercise 2

`pop()` Method ব্যবহার করে Missing Key-এর জন্য Default Value `"Unknown"` Return করো।

**Solution:**

```python
student = {
    "name": "Masum",
    "age": 22
}

result = student.pop("department", "Unknown")

print(result)
print(student)
```

**Output:**

```text
Unknown
{'name': 'Masum', 'age': 22}
```

### Exercise 3

`popitem()` Method ব্যবহার করে সর্বশেষ Insert করা Item Remove করো।

**Solution:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

removed = student.popitem()

print(removed)
print(student)
```

**Output:**

```text
('department', 'CSE')
{'name': 'Masum', 'age': 22}
```

### Exercise 4

`clear()` Method ব্যবহার করে Dictionary-এর সব Item Remove করো।

**Solution:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

student.clear()

print(student)
```

**Output:**

```text
{}
```

### Exercise 5

নিচের Code-এর Output Predict করো।

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

a = student.pop("age")
b = student.popitem()

print(a)
print(b)
print(student)
```

**Solution:**

```text
22
('department', 'CSE')
{'name': 'Masum'}
```

কারণ:

1. `pop("age")` দিয়ে `22` Remove হয়েছে।
2. `popitem()` দিয়ে সর্বশেষ Item Remove হয়েছে।
3. Dictionary-তে শুধু `"name"` Item বাকি রয়েছে।

---

## 12. Chapter Summary

এই Topic-এ আমরা Dictionary-এর তিনটি গুরুত্বপূর্ণ Removal Method শিখেছি।

- `pop()` দিয়ে নির্দিষ্ট Key-এর Item Remove করা যায়।
- `pop()` Removed Value Return করে।
- `popitem()` সর্বশেষ Insert করা Item Remove করে।
- `popitem()` একটি Tuple Return করে।
- `clear()` Dictionary-এর সব Item Remove করে।
- `clear()` Dictionary Variable Delete করে না এবং `None` Return করে।

---

## 13. Self-Assessment Checklist

নিজে যাচাই করো:

- [ ] `pop()` Method ব্যবহার করতে পারি।
- [ ] `pop()` দিয়ে Removed Value গ্রহণ করতে পারি।
- [ ] Default Value সহ `pop()` ব্যবহার করতে পারি।
- [ ] `popitem()` Method ব্যবহার করতে পারি।
- [ ] `popitem()`-এর Return Value বুঝতে পেরেছি।
- [ ] Empty Dictionary-তে `popitem()` ব্যবহার করলে কী হয় জানি।
- [ ] `clear()` Method ব্যবহার করতে পারি।
- [ ] তিনটি Method-এর পার্থক্য বুঝতে পেরেছি।

---

## 14. Next Topic

**65. Dictionary Methods: update(), setdefault() and copy()**

পরবর্তী Topic-এ আমরা Dictionary-এর আরও তিনটি গুরুত্বপূর্ণ Method শিখব:

- `update()` – Dictionary-তে Item যোগ বা Update করে।
- `setdefault()` – Key না থাকলে নতুন Item যোগ করে।
- `copy()` – Dictionary-এর একটি Shallow Copy তৈরি করে।