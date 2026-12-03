# 57. Introduction to Dictionaries in Python

## 1. What is a Dictionary?

**Dictionary** হলো Python-এর একটি Built-in Data Structure, যেখানে data `key-value` pair আকারে সংরক্ষণ করা হয়।

প্রতিটি Key-এর বিপরীতে একটি Value থাকে।

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

print(student)
```

Output:

```text
{'name': 'Masum', 'age': 22, 'department': 'CSE'}
```

এখানে:
- `"name"`, `"age"` এবং `"department"` হলো Keys।
- `"Masum"`, `22` এবং `"CSE"` হলো Values।

## 2. Dictionary Syntax

Dictionary তৈরি করতে Curly Braces `{}` ব্যবহার করা হয়।

সাধারণ Syntax:

```python
dictionary_name = {
    key1: value1,
    key2: value2,
    key3: value3
}
```

**Example:**

```python
student = {
    "name": "Rahim",
    "age": 21,
    "cgpa": 3.85
}

print(student)
```

Output:

```text
{'name': 'Rahim', 'age': 21, 'cgpa': 3.85}
```

## 3. Main Features of Dictionary

Python Dictionary-এর প্রধান বৈশিষ্ট্যগুলো হলো:

- **Key-Value Pair:** Data Key এবং Value আকারে সংরক্ষণ করে।
- **Ordered:** Insertion order বজায় রাখে।
- **Mutable:** Dictionary-এর data পরিবর্তন করা যায়।
- **Unique Keys:** একই Key একাধিকবার থাকতে পারে না।
- **Duplicate Values:** একই Value একাধিক Key-তে থাকতে পারে।
- **Dynamic:** প্রয়োজন অনুযায়ী data add বা remove করা যায়।

## 4. Dictionary Keys and Values

Dictionary-তে প্রতিটি Key-এর সঙ্গে একটি Value যুক্ত থাকে।

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

print(student["name"])
print(student["age"])
print(student["department"])
```

Output:

```text
Masum
22
CSE
```

এখানে প্রতিটি Key ব্যবহার করে তার Value পাওয়া যাচ্ছে।

## 5. Dictionary Keys Must Be Unique

Dictionary-তে Duplicate Key রাখা যায় না।

একই Key একাধিকবার ব্যবহার করলে সর্বশেষ Value আগের Value-কে Replace করে।

**Example:**

```python
student = {
    "name": "Rahim",
    "age": 20,
    "age": 22
}

print(student)
```

Output:

```text
{'name': 'Rahim', 'age': 22}
```

এখানে `"age"` Key-এর সর্বশেষ Value `22` রাখা হয়েছে।

## 6. Dictionary Can Have Duplicate Values

Dictionary-তে একাধিক Key-এর Value একই হতে পারে।

**Example:**

```python
students = {
    "student1": "Masum",
    "student2": "Rahim",
    "student3": "Masum"
}

print(students)
```

Output:

```text
{'student1': 'Masum', 'student2': 'Rahim', 'student3': 'Masum'}
```

এখানে `"Masum"` Value দুইবার রয়েছে।

## 7. Dictionary Keys Must Be Hashable

Dictionary-এর Key অবশ্যই Hashable হতে হবে।

সাধারণত নিচের Data Types Key হিসেবে ব্যবহার করা যায়:

- String
- Integer
- Float
- Boolean
- Tuple (যদি এর elements-গুলোও Hashable হয়)

**Example:**

```python
student = {
    "name": "Masum",
    101: "Student ID",
    3.95: "CGPA",
    (1, 2): "Tuple Key"
}

print(student)
```

Output:

```text
{'name': 'Masum', 101: 'Student ID', 3.95: 'CGPA', (1, 2): 'Tuple Key'}
```

List, Set এবং Dictionary-এর মতো Unhashable objects Key হিসেবে ব্যবহার করা যায় না।

**Incorrect Example:**

```python
# my_dict = {
#     [1, 2]: "Numbers"
# }
```

এটি ব্যবহার করলে `TypeError` হবে।

## 8. Dictionary Can Store Different Data Types

একটি Dictionary-তে বিভিন্ন ধরনের Data Type-এর Value রাখা যায়।

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "cgpa": 3.95,
    "is_active": True,
    "courses": ["Python", "Java", "C++"]
}

print(student)
```

Output:

```text
{'name': 'Masum', 'age': 22, 'cgpa': 3.95, 'is_active': True, 'courses': ['Python', 'Java', 'C++']}
```

এখানে String, Integer, Float, Boolean এবং List ব্যবহার করা হয়েছে।

## 9. Dictionary vs Other Data Structures

| Feature | List | Tuple | Set | Dictionary |
|---|---|---|---|---|
| Syntax | `[]` | `()` | `{}` | `{key: value}` |
| Data Storage | Elements | Elements | Unique Elements | Key-Value Pairs |
| Ordered | Yes | Yes | No | Yes |
| Mutable | Yes | No | Yes | Yes |
| Duplicates | Allowed | Allowed | Not Allowed | Keys: No, Values: Yes |
| Indexing | Yes | Yes | No | Access by Key |

## 10. Real-Life Examples of Dictionary

Dictionary বাস্তব জীবনের বিভিন্ন তথ্য সংরক্ষণে ব্যবহার করা হয়।

**Example 1: Student Information**

```python
student = {
    "name": "Masum",
    "id": 12345,
    "department": "CSE",
    "cgpa": 3.95
}

print(student)
```

**Example 2: Product Information**

```python
product = {
    "name": "Laptop",
    "price": 55000,
    "brand": "HP",
    "stock": 10
}

print(product)
```

**Example 3: Contact Information**

```python
contact = {
    "name": "Rahim",
    "phone": "01712345678",
    "email": "rahim@example.com"
}

print(contact)
```

## 11. Empty Dictionary

একটি Empty Dictionary তৈরি করতে `{}` অথবা `dict()` ব্যবহার করা যায়।

**Example 1:**

```python
student = {}

print(student)
print(type(student))
```

Output:

```text
{}
<class 'dict'>
```

**Example 2:**

```python
student = dict()

print(student)
print(type(student))
```

Output:

```text
{}
<class 'dict'>
```

## 12. Important Points to Remember

- Dictionary হলো একটি Built-in Data Structure।
- Dictionary data `Key-Value Pair` আকারে সংরক্ষণ করে।
- Dictionary তৈরি করতে `{}` ব্যবহার করা হয়।
- Dictionary Ordered এবং Mutable।
- Dictionary-তে Duplicate Key রাখা যায় না।
- Dictionary-তে Duplicate Values রাখা যায়।
- Dictionary Key অবশ্যই Hashable হতে হবে।
- Dictionary-তে বিভিন্ন Data Type-এর Value রাখা যায়।
- Dictionary-এর data Key ব্যবহার করে access করা হয়।
- Empty Dictionary তৈরি করতে `{}` অথবা `dict()` ব্যবহার করা হয়।

## 13. Common Beginner Mistakes

**Mistake 1: Using Duplicate Keys**

```python
student = {
    "name": "Rahim",
    "name": "Masum"
}

print(student)
```

Output:

```text
{'name': 'Masum'}
```

একই Key ব্যবহার করলে সর্বশেষ Value রাখা হয়।

**Mistake 2: Using List as a Dictionary Key**

```python
# student = {
#     [1, 2]: "Numbers"
# }
```

List Unhashable হওয়ায় Dictionary Key হিসেবে ব্যবহার করা যায় না।

**Mistake 3: Confusing Empty Set and Empty Dictionary**

```python
my_data = {}

print(type(my_data))
```

Output:

```text
<class 'dict'>
```

মনে রাখবে, `{}` একটি Empty Dictionary তৈরি করে, Empty Set নয়।

## 14. Practice Exercises

**Exercise 1:** নিজের নাম, বয়স এবং Department দিয়ে একটি Student Dictionary তৈরি করো।

**Solution:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

print(student)
```

**Exercise 2:** একটি Dictionary-তে একই Value দুইটি আলাদা Key-তে রাখো।

**Solution:**

```python
students = {
    "student1": "Masum",
    "student2": "Rahim",
    "student3": "Masum"
}

print(students)
```

**Exercise 3:** একটি Empty Dictionary তৈরি করে তার type print করো।

**Solution:**

```python
my_dict = {}

print(type(my_dict))
```

Output:

```text
<class 'dict'>
```

**Exercise 4:** বিভিন্ন Data Type ব্যবহার করে একটি Dictionary তৈরি করো।

**Solution:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "cgpa": 3.95,
    "active": True
}

print(student)
```

## 15. Chapter Summary

- Dictionary হলো Key-Value Pair ভিত্তিক Data Structure।
- Dictionary Ordered এবং Mutable।
- প্রতিটি Key Unique হতে হয়।
- একই Value একাধিক Key-তে থাকতে পারে।
- Dictionary Key অবশ্যই Hashable হতে হবে।
- Dictionary-তে বিভিন্ন Data Type-এর Value রাখা যায়।
- `{}` অথবা `dict()` দিয়ে Empty Dictionary তৈরি করা যায়।

## 16. Self-Assessment Checklist

- [ ] Dictionary কী বুঝতে পেরেছি।
- [ ] Dictionary-এর Syntax লিখতে পারি।
- [ ] Key এবং Value-এর পার্থক্য বুঝতে পেরেছি।
- [ ] Dictionary-এর প্রধান বৈশিষ্ট্যগুলো জানি।
- [ ] Duplicate Key এবং Duplicate Value-এর পার্থক্য বুঝতে পেরেছি।
- [ ] Hashable Key কী বুঝতে পেরেছি।
- [ ] Different Data Types দিয়ে Dictionary তৈরি করতে পারি।
- [ ] Empty Dictionary তৈরি করতে পারি।

## 17. Next Topic

**Next: 58. Creating Dictionaries in Python**