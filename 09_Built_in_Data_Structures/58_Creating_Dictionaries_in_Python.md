# 58. Creating Dictionaries in Python

## 1. Introduction

Python-এ Dictionary তৈরি করার বিভিন্ন পদ্ধতি রয়েছে।

Dictionary-তে data `Key-Value Pair` আকারে সংরক্ষণ করা হয়।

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

## 2. Creating a Dictionary Using Curly Braces {}

Dictionary তৈরি করার সবচেয়ে সাধারণ পদ্ধতি হলো Curly Braces `{}` ব্যবহার করা।

**Syntax:**

```python
dictionary_name = {
    key1: value1,
    key2: value2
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

## 3. Creating an Empty Dictionary

কোনো data ছাড়াই Empty Dictionary তৈরি করা যায়।

এক্ষেত্রে `{}` ব্যবহার করতে হয়।

**Example:**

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

এছাড়াও `dict()` ব্যবহার করে Empty Dictionary তৈরি করা যায়।

```python
student = dict()

print(student)
```

Output:

```text
{}
```

## 4. Creating a Dictionary Using dict()

Python-এর built-in `dict()` constructor ব্যবহার করেও Dictionary তৈরি করা যায়।

**Example:**

```python
student = dict(name="Masum", age=22, department="CSE")

print(student)
```

Output:

```text
{'name': 'Masum', 'age': 22, 'department': 'CSE'}
```

এখানে `dict()`-এর মধ্যে Key এবং Value দেওয়া হয়েছে।

**Note:** এই পদ্ধতিতে Key হিসেবে valid Python identifier ব্যবহার করতে হয়। যেমন: `name`, `age`।

## 5. Creating a Dictionary from a List of Tuples

একটি List-এর মধ্যে Tuple ব্যবহার করেও Dictionary তৈরি করা যায়।

প্রতিটি Tuple-এর প্রথম element হবে Key এবং দ্বিতীয় element হবে Value।

**Example:**

```python
students = [
    ("name", "Masum"),
    ("age", 22),
    ("department", "CSE")
]

student_dict = dict(students)

print(student_dict)
```

Output:

```text
{'name': 'Masum', 'age': 22, 'department': 'CSE'}
```

## 6. Creating a Dictionary from a List of Lists

একইভাবে List-এর মধ্যে ছোট ছোট List ব্যবহার করেও Dictionary তৈরি করা যায়।

**Example:**

```python
students = [
    ["name", "Masum"],
    ["age", 22],
    ["department", "CSE"]
]

student_dict = dict(students)

print(student_dict)
```

Output:

```text
{'name': 'Masum', 'age': 22, 'department': 'CSE'}
```

এখানে প্রতিটি Inner List-এর প্রথম element Key এবং দ্বিতীয় element Value হিসেবে ব্যবহৃত হয়েছে।

## 7. Creating a Dictionary Using dict.fromkeys()

`fromkeys()` method ব্যবহার করে একটি Iterable-এর elements-কে Dictionary-এর Keys হিসেবে ব্যবহার করা যায়।

সব Key-এর জন্য একই Value দেওয়া যায়।

**Syntax:**

```python
dict.fromkeys(iterable, value)
```

**Example 1:**

```python
keys = ["name", "age", "department"]

student = dict.fromkeys(keys)

print(student)
```

Output:

```text
{'name': None, 'age': None, 'department': None}
```

এখানে কোনো Value দেওয়া হয়নি, তাই প্রতিটি Key-এর Value `None` হয়েছে।

**Example 2:**

```python
keys = ["name", "age", "department"]

student = dict.fromkeys(keys, "Unknown")

print(student)
```

Output:

```text
{'name': 'Unknown', 'age': 'Unknown', 'department': 'Unknown'}
```

## 8. Creating a Dictionary with Different Data Types

Dictionary-তে বিভিন্ন Data Type-এর Key এবং Value ব্যবহার করা যায়।

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "cgpa": 3.95,
    "active": True,
    "courses": ["Python", "Java", "C++"]
}

print(student)
```

Output:

```text
{'name': 'Masum', 'age': 22, 'cgpa': 3.95, 'active': True, 'courses': ['Python', 'Java', 'C++']}
```

## 9. Creating a Dictionary with Integer Keys

Dictionary-তে String ছাড়াও Integer Key ব্যবহার করা যায়।

**Example:**

```python
student_marks = {
    101: 85,
    102: 90,
    103: 78
}

print(student_marks)
```

Output:

```text
{101: 85, 102: 90, 103: 78}
```

এখানে Student ID-গুলো Key এবং Marks-গুলো Value।

## 10. Creating a Dictionary with Tuple Keys

Hashable Tuple-কে Dictionary Key হিসেবে ব্যবহার করা যায়।

**Example:**

```python
locations = {
    (10, 20): "Dhaka",
    (30, 40): "Chittagong"
}

print(locations)
```

Output:

```text
{(10, 20): 'Dhaka', (30, 40): 'Chittagong'}
```

তবে Tuple-এর মধ্যে List বা Set-এর মতো Unhashable element থাকলে সেটি Key হিসেবে ব্যবহার করা যাবে না।

## 11. Creating a Dictionary Using zip()

`zip()` function ব্যবহার করে দুটি Iterable-এর elements একসঙ্গে নিয়ে Dictionary তৈরি করা যায়।

একটি Iterable-এর elements Key এবং অন্যটির elements Value হয়।

**Example:**

```python
keys = ["name", "age", "department"]
values = ["Masum", 22, "CSE"]

student = dict(zip(keys, values))

print(student)
```

Output:

```text
{'name': 'Masum', 'age': 22, 'department': 'CSE'}
```

**Important:** দুটি Iterable-এর length আলাদা হলে `zip()` ছোট Iterable শেষ হওয়া পর্যন্ত Pair তৈরি করে।

**Example:**

```python
keys = ["name", "age", "department"]
values = ["Masum", 22]

student = dict(zip(keys, values))

print(student)
```

Output:

```text
{'name': 'Masum', 'age': 22}
```

## 12. Creating a Dictionary Using Dictionary Comprehension

Dictionary Comprehension ব্যবহার করেও Dictionary তৈরি করা যায়।

**Syntax:**

```python
{key: value for item in iterable}
```

**Example:**

```python
numbers = [1, 2, 3, 4]

squares = {num: num ** 2 for num in numbers}

print(squares)
```

Output:

```text
{1: 1, 2: 4, 3: 9, 4: 16}
```

এখানে প্রতিটি Number-এর জন্য তার Square Value তৈরি করা হয়েছে।

## 13. Important Points to Remember

- Dictionary তৈরি করতে `{}` ব্যবহার করা হয়।
- Empty Dictionary তৈরি করতে `{}` অথবা `dict()` ব্যবহার করা যায়।
- `dict()` constructor দিয়ে Dictionary তৈরি করা যায়।
- `dict.fromkeys()` দিয়ে একই Value-সহ একাধিক Key তৈরি করা যায়।
- List of Tuples বা List of Lists থেকে Dictionary তৈরি করা যায়।
- `zip()` দিয়ে দুটি Iterable থেকে Key-Value Pair তৈরি করা যায়।
- Dictionary Comprehension দিয়েও Dictionary তৈরি করা যায়।
- Dictionary-এর Key অবশ্যই Hashable হতে হবে।
- Dictionary-তে Duplicate Key রাখা যায় না।
- Duplicate Key থাকলে সর্বশেষ Value কার্যকর হয়।

## 14. Common Beginner Mistakes

**Mistake 1: Using Incorrect Syntax**

Incorrect:

```python
# student = {
#     "name" = "Masum"
# }
```

Correct:

```python
student = {
    "name": "Masum"
}

print(student)
```

Output:

```text
{'name': 'Masum'}
```

Dictionary-তে Key এবং Value-এর মাঝে `:` ব্যবহার করতে হয়, `=` নয়।

**Mistake 2: Using List as a Key**

Incorrect:

```python
# student = {
#     [1, 2]: "Numbers"
# }
```

List Unhashable হওয়ায় Dictionary Key হিসেবে ব্যবহার করা যায় না।

**Mistake 3: Different Lengths in zip()**

```python
keys = ["name", "age", "department"]
values = ["Masum", 22]

student = dict(zip(keys, values))

print(student)
```

Output:

```text
{'name': 'Masum', 'age': 22}
```

`zip()` অতিরিক্ত Key-এর জন্য কোনো Value তৈরি করে না।

## 15. Practice Exercises

**Exercise 1:** Curly Braces ব্যবহার করে একটি Student Dictionary তৈরি করো।

**Solution:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

print(student)
```

**Exercise 2:** `dict()` ব্যবহার করে একটি Dictionary তৈরি করো।

**Solution:**

```python
student = dict(name="Rahim", age=21, cgpa=3.85)

print(student)
```

**Exercise 3:** `fromkeys()` ব্যবহার করে তিনটি Key-এর জন্য একই Value সেট করো।

**Solution:**

```python
keys = ["name", "age", "department"]

student = dict.fromkeys(keys, "Unknown")

print(student)
```

**Exercise 4:** `zip()` ব্যবহার করে দুটি List থেকে Dictionary তৈরি করো।

**Solution:**

```python
keys = ["name", "age", "department"]
values = ["Masum", 22, "CSE"]

student = dict(zip(keys, values))

print(student)
```

**Exercise 5:** Dictionary Comprehension ব্যবহার করে 1 থেকে 5 পর্যন্ত সংখ্যার Square তৈরি করো।

**Solution:**

```python
squares = {
    num: num ** 2 for num in range(1, 6)
}

print(squares)
```

Output:

```text
{1: 1, 2: 4, 3: 9, 4: 16, 5: 25}
```

## 16. Chapter Summary

- Curly Braces `{}` দিয়ে Dictionary তৈরি করা যায়।
- `dict()` constructor দিয়েও Dictionary তৈরি করা যায়।
- `fromkeys()` একই Value-সহ একাধিক Key তৈরি করে।
- List of Tuples এবং List of Lists থেকে Dictionary তৈরি করা যায়।
- `zip()` দিয়ে দুটি Iterable থেকে Dictionary তৈরি করা যায়।
- Dictionary Comprehension একটি সহজ ও সংক্ষিপ্ত পদ্ধতি।

## 17. Self-Assessment Checklist

- [ ] Curly Braces দিয়ে Dictionary তৈরি করতে পারি।
- [ ] Empty Dictionary তৈরি করতে পারি।
- [ ] `dict()` ব্যবহার করতে পারি।
- [ ] `dict.fromkeys()` বুঝতে পেরেছি।
- [ ] List of Tuples থেকে Dictionary তৈরি করতে পারি।
- [ ] `zip()` ব্যবহার করে Dictionary তৈরি করতে পারি।
- [ ] Dictionary Comprehension ব্যবহার করতে পারি।
- [ ] Dictionary তৈরির সাধারণ ভুলগুলো বুঝতে পেরেছি।

## 18. Next Topic

**Next: 59. Accessing Dictionary Values in Python**