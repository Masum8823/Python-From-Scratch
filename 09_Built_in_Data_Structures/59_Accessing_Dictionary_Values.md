# 59. Accessing Dictionary Values in Python

## 1. What is Accessing Dictionary Values?

Python Dictionary-তে data `Key-Value Pair` আকারে সংরক্ষণ করা হয়।

Dictionary থেকে কোনো নির্দিষ্ট Value পাওয়ার জন্য তার Key ব্যবহার করতে হয়।

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

print(student["name"])
```

**Output:**

```text
Masum
```

এখানে `"name"` Key ব্যবহার করে `"Masum"` Value পাওয়া গেছে।

---

## 2. Accessing Values Using Square Brackets []

Dictionary-এর Value access করার সবচেয়ে সাধারণ পদ্ধতি হলো Square Brackets `[]` ব্যবহার করা।

**Syntax:**

```python
dictionary_name[key]
```

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "cgpa": 3.95
}

print(student["name"])
print(student["age"])
print(student["cgpa"])
```

**Output:**

```text
Masum
22
3.95
```

এখানে প্রতিটি Key ব্যবহার করে তার Value access করা হয়েছে।

---

## 3. Accessing String Values

Dictionary-এর String Value access করতে String Key ব্যবহার করা যায়।

**Example:**

```python
student = {
    "name": "Masum",
    "department": "CSE",
    "university": "NUB"
}

print(student["name"])
print(student["department"])
print(student["university"])
```

**Output:**

```text
Masum
CSE
NUB
```

---

## 4. Accessing Numeric Values

Dictionary-এর মধ্যে Integer বা Float Value থাকলেও Key ব্যবহার করে সেগুলো access করা যায়।

**Example:**

```python
student = {
    "id": 12345,
    "age": 22,
    "cgpa": 3.95
}

print(student["id"])
print(student["age"])
print(student["cgpa"])
```

**Output:**

```text
12345
22
3.95
```

---

## 5. Accessing Boolean Values

Dictionary-তে Boolean Value থাকলেও Key ব্যবহার করে access করা যায়।

**Example:**

```python
student = {
    "name": "Masum",
    "is_active": True,
    "is_graduated": False
}

print(student["is_active"])
print(student["is_graduated"])
```

**Output:**

```text
True
False
```

---

## 6. Accessing Values Using the get() Method

Dictionary-এর Value access করার আরেকটি পদ্ধতি হলো `get()` method।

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

এখানে `get()` method ব্যবহার করে Dictionary-এর Value access করা হয়েছে।

---

## 7. Difference Between [] and get()

Dictionary থেকে Value access করার জন্য `[]` এবং `get()` দুটোই ব্যবহার করা যায়।

তবে কোনো Key Dictionary-তে না থাকলে এদের আচরণ আলাদা।

### Using Square Brackets []

যদি কোনো Key Dictionary-তে না থাকে, তাহলে `KeyError` তৈরি হয়।

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22
}

# print(student["cgpa"])
```

এখানে `"cgpa"` Key নেই। তাই এই code চালালে `KeyError` হবে।

### Using get()

যদি কোনো Key Dictionary-তে না থাকে, তাহলে `get()` default হিসেবে `None` return করে।

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22
}

print(student.get("cgpa"))
```

**Output:**

```text
None
```

এখানে `"cgpa"` Key না থাকায় `None` return হয়েছে।

### Quick Comparison

| Feature | `[]` | `get()` |
|---|---|---|
| Access Value | Yes | Yes |
| Key Exists | Returns Value | Returns Value |
| Key Missing | Raises `KeyError` | Returns `None` |
| Default Value | Not Supported | Supported |

---

## 8. Using get() with a Default Value

`get()` method-এর মাধ্যমে Key না থাকলে নিজের পছন্দমতো Default Value দেওয়া যায়।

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

print(student.get("name", "Unknown"))
print(student.get("cgpa", "Not Available"))
```

**Output:**

```text
Masum
Not Available
```

এখানে:

- `"name"` Key থাকায় `"Masum"` return হয়েছে।
- `"cgpa"` Key না থাকায় `"Not Available"` return হয়েছে।

---

## 9. Accessing Values from Different Data Types

Dictionary-এর Value হিসেবে List, Tuple, Set এবং অন্য Dictionary-ও রাখা যায়।

সঠিক Key ব্যবহার করে এসব Value access করা যায়।

### Example 1: Accessing a List

```python
student = {
    "name": "Masum",
    "subjects": ["Python", "Java", "C++"]
}

print(student["subjects"])
```

**Output:**

```text
['Python', 'Java', 'C++']
```

### Example 2: Accessing a Tuple

```python
student = {
    "name": "Masum",
    "coordinates": (10, 20)
}

print(student["coordinates"])
```

**Output:**

```text
(10, 20)
```

### Example 3: Accessing a Dictionary

```python
student = {
    "name": "Masum",
    "address": {
        "city": "Dhaka",
        "country": "Bangladesh"
    }
}

print(student["address"])
```

**Output:**

```text
{'city': 'Dhaka', 'country': 'Bangladesh'}
```

এখানে `"address"` Key-এর Value একটি Nested Dictionary।

---

## 10. Accessing Multiple Dictionary Values

একাধিক Key ব্যবহার করে Dictionary থেকে একাধিক Value access করা যায়।

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE",
    "cgpa": 3.95
}

name = student["name"]
age = student["age"]
cgpa = student["cgpa"]

print("Name:", name)
print("Age:", age)
print("CGPA:", cgpa)
```

**Output:**

```text
Name: Masum
Age: 22
CGPA: 3.95
```

এখানে Dictionary-এর তিনটি Value আলাদা Variable-এ সংরক্ষণ করা হয়েছে।

---

## 11. Important Points to Remember

1. Dictionary-তে Key ব্যবহার করে Value access করা হয়।
2. Square Brackets `[]` দিয়ে Value access করা যায়।
3. `get()` method দিয়েও Value access করা যায়।
4. কোনো Key না থাকলে `[]` ব্যবহার করলে `KeyError` হয়।
5. কোনো Key না থাকলে `get()` default হিসেবে `None` return করে।
6. `get()` method-এ Custom Default Value দেওয়া যায়।
7. Dictionary-এর Value হিসেবে List, Tuple এবং অন্য Dictionary রাখা যায়।
8. Dictionary-এর Key সঠিকভাবে লিখতে হবে।
9. Key-এর ক্ষেত্রে case-sensitive আচরণ মনে রাখতে হবে। যেমন, `"name"` এবং `"Name"` আলাদা Key।

---

## 12. Common Beginner Mistakes

### Mistake 1: Using an Incorrect Key

```python
student = {
    "name": "Masum",
    "age": 22
}

# print(student["Name"])
```

এখানে `"Name"` এবং `"name"` আলাদা Key।

তাই `"Name"` ব্যবহার করলে `KeyError` হবে।

### Mistake 2: Using an Index Instead of a Key

```python
student = {
    "name": "Masum",
    "age": 22
}

# print(student[0])
```

Dictionary-এর Value সাধারণত Key দিয়ে access করতে হয়। List-এর মতো Integer Index ব্যবহার করা যায় না, যদি না `0` নিজেই একটি Key হয়।

### Mistake 3: Accessing a Missing Key with []

```python
student = {
    "name": "Masum"
}

# print(student["age"])
```

এখানে `"age"` Key নেই। তাই `KeyError` হবে।

Missing Key-এর ক্ষেত্রে `get()` ব্যবহার করা যেতে পারে।

```python
print(student.get("age", "Not Found"))
```

**Output:**

```text
Not Found
```

### Mistake 4: Forgetting Quotation Marks Around String Keys

Incorrect:

```python
# student = {
#     name: "Masum"
# }
```

এখানে `name` একটি Variable হিসেবে বিবেচিত হবে।

Correct:

```python
student = {
    "name": "Masum"
}

print(student["name"])
```

**Output:**

```text
Masum
```

---

## 13. Practice Exercises

### Exercise 1

নিচের Dictionary থেকে Student-এর Name এবং Age access করো।

```python
student = {
    "name": "Rahim",
    "age": 21,
    "department": "CSE"
}
```

**Solution:**

```python
student = {
    "name": "Rahim",
    "age": 21,
    "department": "CSE"
}

print(student["name"])
print(student["age"])
```

**Output:**

```text
Rahim
21
```

### Exercise 2

`get()` method ব্যবহার করে Student-এর CGPA access করো। Key না থাকলে `"Not Available"` দেখাও।

**Solution:**

```python
student = {
    "name": "Masum",
    "age": 22
}

print(student.get("cgpa", "Not Available"))
```

**Output:**

```text
Not Available
```

### Exercise 3

একটি Dictionary থেকে List এবং Tuple Value access করো।

**Solution:**

```python
student = {
    "subjects": ["Python", "Java", "C++"],
    "marks": (85, 90, 88)
}

print(student["subjects"])
print(student["marks"])
```

**Output:**

```text
['Python', 'Java', 'C++']
(85, 90, 88)
```

### Exercise 4

নিচের code-এর output predict করো।

```python
student = {
    "name": "Masum",
    "age": 22,
    "cgpa": 3.95
}

print(student.get("name"))
print(student.get("department", "CSE"))
```

**Solution:**

```text
Masum
CSE
```

### Exercise 5

নিচের Dictionary থেকে Student-এর Name এবং City print করো।

```python
student = {
    "name": "Masum",
    "address": {
        "city": "Dhaka",
        "country": "Bangladesh"
    }
}
```

**Solution:**

```python
student = {
    "name": "Masum",
    "address": {
        "city": "Dhaka",
        "country": "Bangladesh"
    }
}

print(student["name"])
print(student["address"]["city"])
```

**Output:**

```text
Masum
Dhaka
```

---

## 14. Chapter Summary

এই topic-এ আমরা Python Dictionary থেকে Value access করার বিভিন্ন পদ্ধতি শিখেছি।

- `[]` ব্যবহার করে Key-এর মাধ্যমে Value access করা যায়।
- `get()` method দিয়েও Value পাওয়া যায়।
- Missing Key-এর ক্ষেত্রে `[]` ব্যবহার করলে `KeyError` হয়।
- `get()` Missing Key-এর ক্ষেত্রে `None` return করে।
- `get()` method-এ Custom Default Value দেওয়া যায়।
- Dictionary-এর মধ্যে থাকা List, Tuple এবং Nested Dictionary access করা যায়।

---

## 15. Self-Assessment Checklist

নিজে যাচাই করো:

- [ ] Dictionary থেকে Key ব্যবহার করে Value access করতে পারি।
- [ ] Square Brackets `[]` ব্যবহার করতে পারি।
- [ ] `get()` method ব্যবহার করতে পারি।
- [ ] `[]` এবং `get()`-এর পার্থক্য বুঝতে পেরেছি।
- [ ] Missing Key-এর ক্ষেত্রে কী ঘটে তা বুঝতে পেরেছি।
- [ ] Custom Default Value ব্যবহার করতে পারি।
- [ ] Dictionary থেকে List এবং Tuple access করতে পারি।
- [ ] Nested Dictionary-এর Value access করতে পারি।

---

## 16. Next Topic

**60. Accessing Keys and Values in Python Dictionary**

পরবর্তী topic-এ আমরা Dictionary-এর সব Keys এবং Values কীভাবে access করতে হয়, তা বিস্তারিত শিখব।