# 62. Removing Dictionary Items in Python

## 1. Introduction

Python Dictionary থেকে প্রয়োজন অনুযায়ী যেকোনো Key-Value Pair Remove করা যায়।

Dictionary থেকে Item Remove করার জন্য কয়েকটি গুরুত্বপূর্ণ পদ্ধতি রয়েছে:

1. `pop()`
2. `popitem()`
3. `del` Keyword
4. `clear()`

এই Topic-এ আমরা প্রতিটি পদ্ধতি Example সহ শিখব।

---

## 2. Removing an Item Using pop()

`pop()` method ব্যবহার করে নির্দিষ্ট Key-এর Item Remove করা যায়।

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

এখানে `"age"` Key এবং এর Value `22` Dictionary থেকে Remove হয়েছে।

**Note:** `pop()` method Remove করা Value-টি Return করে।

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22
}

removed_value = student.pop("age")

print(removed_value)
print(student)
```

**Output:**

```text
22
{'name': 'Masum'}
```

---

## 3. Removing an Item Using pop() with a Default Value

Dictionary-তে কোনো Key না থাকলে সাধারণত `pop()` method `KeyError` তৈরি করে।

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

result = student.pop("department", "Key not found")

print(result)
print(student)
```

**Output:**

```text
Key not found
{'name': 'Masum', 'age': 22}
```

এখানে `"department"` Key Dictionary-তে ছিল না। তাই Default Value `"Key not found"` Return হয়েছে।

---

## 4. Removing the Last Inserted Item Using popitem()

`popitem()` method Dictionary-এর সর্বশেষ Insert করা Key-Value Pair Remove করে।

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

print(removed_item)
print(student)
```

**Output:**

```text
('department', 'CSE')
{'name': 'Masum', 'age': 22}
```

এখানে সর্বশেষ Insert করা Item `"department": "CSE"` Remove হয়েছে।

**Note:** `popitem()` Remove করা Key-Value Pair একটি Tuple আকারে Return করে।

Python 3.7+ এ Dictionary-এর insertion order guaranteed, তাই `popitem()` সর্বশেষ Insert করা Item Remove করে।

---

## 5. Removing an Item Using del Keyword

`del` Keyword ব্যবহার করে নির্দিষ্ট Key-এর Item Remove করা যায়।

**Syntax:**

```python
del dictionary_name[key]
```

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

del student["age"]

print(student)
```

**Output:**

```text
{'name': 'Masum', 'department': 'CSE'}
```

এখানে `"age"` Key এবং এর Value Remove হয়েছে।

**Important:** `del` Keyword কোনো Value Return করে না।

---

## 6. Removing the Entire Dictionary Using del

`del` Keyword দিয়ে সম্পূর্ণ Dictionary Variable-টিও Delete করা যায়।

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22
}

del student

print(student)
```

**Output:**

```text
NameError: name 'student' is not defined
```

এখানে `del student` দিয়ে Dictionary Variable-টি Delete করা হয়েছে। তাই পরে Access করতে গেলে `NameError` তৈরি হয়েছে।

---

## 7. Removing All Items Using clear()

`clear()` method ব্যবহার করে Dictionary-এর সব Key-Value Pair Remove করা যায়।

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

এখানে Dictionary-এর সব Item Remove হয়েছে। তবে Dictionary Variable-টি থেকে যায় এবং এটি Empty Dictionary হয়ে যায়।

---

## 8. Difference Between pop(), popitem(), del and clear()

| Method / Keyword | কাজ |
|---|---|
| `pop(key)` | নির্দিষ্ট Key-এর Item Remove করে |
| `popitem()` | সর্বশেষ Insert করা Item Remove করে |
| `del dictionary[key]` | নির্দিষ্ট Key-এর Item Delete করে |
| `del dictionary` | সম্পূর্ণ Dictionary Variable Delete করে |
| `clear()` | Dictionary-এর সব Item Remove করে |

---

## 9. Using Multiple Removal Methods Together

একই Dictionary-তে বিভিন্ন Removal Method ব্যবহার করা যায়।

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
del student["department"]

print(student)
```

**Output:**

```text
{'name': 'Masum'}
```

এখানে:

1. `pop("age")` দিয়ে `"age"` Remove হয়েছে।
2. `popitem()` দিয়ে সর্বশেষ Item `"university"` Remove হয়েছে।
3. `del student["department"]` দিয়ে `"department"` Remove হয়েছে।

শেষে শুধু `"name"` Item রয়েছে।

---

## 10. Important Points to Remember

1. `pop()` নির্দিষ্ট Key-এর Item Remove করে।
2. `pop()` Remove করা Value Return করে।
3. Key না থাকলে `pop()` সাধারণত `KeyError` তৈরি করে।
4. Default Value দিলে Missing Key-এর ক্ষেত্রে Error এড়ানো যায়।
5. `popitem()` সর্বশেষ Insert করা Item Remove করে।
6. `popitem()` একটি Tuple Return করে।
7. `del` Keyword দিয়ে নির্দিষ্ট Item Delete করা যায়।
8. `del` Keyword দিয়ে সম্পূর্ণ Dictionary Variable Delete করা যায়।
9. `clear()` Dictionary-এর সব Item Remove করে।
10. `clear()` করার পরেও Dictionary Variable থাকে।
11. Python 3.7+ এ Dictionary insertion order maintain করে।

---

## 11. Common Beginner Mistakes

### Mistake 1: Removing a Non-existing Key Using pop()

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

এখানে Error তৈরি হবে না।

### Mistake 2: Confusing clear() and del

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

`clear()` Dictionary-এর Items Remove করে, কিন্তু Variable Delete করে না।

অন্যদিকে `del student` সম্পূর্ণ Variable Delete করে।

### Mistake 3: Thinking popitem() Removes the First Item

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

`popitem()` সর্বশেষ Insert করা Item Remove করে, প্রথম Item নয়।

### Mistake 4: Expecting del to Return a Value

```python
student = {
    "name": "Masum",
    "age": 22
}

result = del student["age"]
```

এটি Invalid Syntax।

কারণ `del` কোনো Value Return করে না।

Value-টি Remove করার পাশাপাশি সংরক্ষণ করতে চাইলে `pop()` ব্যবহার করতে হবে।

---

## 12. Practice Exercises

### Exercise 1

একটি Dictionary থেকে `"age"` Key-এর Item `pop()` ব্যবহার করে Remove করো।

**Solution:**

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

### Exercise 2

`popitem()` ব্যবহার করে সর্বশেষ Insert করা Item Remove করো।

**Solution:**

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

### Exercise 3

`del` Keyword ব্যবহার করে `"department"` Key Remove করো।

**Solution:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

del student["department"]

print(student)
```

**Output:**

```text
{'name': 'Masum', 'age': 22}
```

### Exercise 4

`clear()` ব্যবহার করে Dictionary-এর সব Item Remove করো।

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

removed = student.pop("age")
student["university"] = "NUB"
student.popitem()

print(removed)
print(student)
```

**Solution:**

```text
22
{'name': 'Masum', 'department': 'CSE'}
```

কারণ:

1. `pop("age")` দিয়ে `22` Remove হয়েছে।
2. `"university": "NUB"` নতুন Item হিসেবে যোগ হয়েছে।
3. `popitem()` সর্বশেষ Insert করা `"university"` Item Remove করেছে।

---

## 13. Chapter Summary

এই Topic-এ আমরা Python Dictionary থেকে Items Remove করার বিভিন্ন পদ্ধতি শিখেছি।

- `pop()` দিয়ে নির্দিষ্ট Key-এর Item Remove করা যায়।
- `popitem()` দিয়ে সর্বশেষ Insert করা Item Remove করা যায়।
- `del` দিয়ে নির্দিষ্ট Item বা সম্পূর্ণ Dictionary Variable Delete করা যায়।
- `clear()` দিয়ে Dictionary-এর সব Item Remove করা যায়।
- `pop()` এবং `popitem()` Remove করা Data Return করে।

---

## 14. Self-Assessment Checklist

নিজে যাচাই করো:

- [ ] `pop()` method ব্যবহার করতে পারি।
- [ ] `pop()` দিয়ে Removed Value গ্রহণ করতে পারি।
- [ ] Default Value সহ `pop()` ব্যবহার করতে পারি।
- [ ] `popitem()` method ব্যবহার করতে পারি।
- [ ] `del` Keyword দিয়ে Item Remove করতে পারি।
- [ ] সম্পূর্ণ Dictionary Variable Delete করতে পারি।
- [ ] `clear()` method ব্যবহার করতে পারি।
- [ ] `pop()`, `popitem()`, `del` এবং `clear()`-এর পার্থক্য বুঝতে পেরেছি।

---

## 15. Next Topic

**63. Dictionary Methods: get(), keys(), values() and items()**

পরবর্তী Topic-এ আমরা Dictionary-এর গুরুত্বপূর্ণ Methods সম্পর্কে আরও বিস্তারিত শিখব।