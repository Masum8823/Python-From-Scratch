# 79. Data Structure Performance Basics in Python

## 1. What Is Data Structure Performance?

**Data Structure Performance** বলতে বোঝায় কোনো Data Structure ব্যবহার করে একটি operation সম্পন্ন করতে কতটুকু সময় এবং memory প্রয়োজন হয়।

Programming-এ একই কাজ বিভিন্ন Data Structure ব্যবহার করে করা সম্ভব। কিন্তু সব Data Structure প্রতিটি operation-এর জন্য সমান efficient নয়।

যেমন:

- List থেকে কোনো element access করা দ্রুত।
- Set দিয়ে কোনো value খুঁজে বের করা সাধারণত দ্রুত।
- Dictionary দিয়ে Key ব্যবহার করে Value access করা সাধারণত দ্রুত।

তাই program তৈরি করার সময় সঠিক Data Structure নির্বাচন করা গুরুত্বপূর্ণ।

---

## 2. What Is Time Complexity?

**Time Complexity** হলো input-এর size বাড়ার সাথে সাথে কোনো operation সম্পন্ন করতে কতটুকু সময় প্রয়োজন হয় তার একটি পরিমাপ।

Time Complexity প্রকাশ করার জন্য সাধারণত **Big O Notation** ব্যবহার করা হয়।

কিছু গুরুত্বপূর্ণ Big O Notation:

| Big O | Name | Meaning |
|---|---|---|
| O(1) | Constant Time | Input size বাড়লেও operation-এর সময় প্রায় একই থাকে। |
| O(n) | Linear Time | Input size-এর সাথে সময় বাড়ে। |
| O(n log n) | Linearithmic Time | Sorting-এর মতো কিছু operation-এ দেখা যায়। |
| O(n²) | Quadratic Time | Input size বাড়লে operation-এর সংখ্যা দ্রুত বাড়ে। |

এখানে `n` হলো মোট elements-এর সংখ্যা।

---

## 3. List Performance

Python List হলো একটি Ordered এবং Mutable Data Structure।

List-এর বিভিন্ন operation-এর performance আলাদা।

### 3.1 Accessing an Element

Index ব্যবহার করে List-এর element access করার Time Complexity হলো O(1)।

```python
numbers = [10, 20, 30, 40, 50]

print(numbers[2])
```

**Output:**

```text
30
```

এখানে index ব্যবহার করে সরাসরি element access করা হয়েছে।

### 3.2 Searching an Element

List-এর মধ্যে কোনো value খুঁজতে সাধারণত O(n) সময় লাগে।

```python
numbers = [10, 20, 30, 40, 50]

print(40 in numbers)
```

**Output:**

```text
True
```

Python-কে element খুঁজতে একাধিক item পরীক্ষা করতে হতে পারে।

### 3.3 Adding an Element

List-এর শেষে `append()` ব্যবহার করে element যোগ করার average Time Complexity হলো O(1)।

```python
numbers = [10, 20, 30]

numbers.append(40)

print(numbers)
```

**Output:**

```text
[10, 20, 30, 40]
```

### 3.4 Inserting an Element

List-এর শুরুতে বা মাঝখানে `insert()` ব্যবহার করলে সাধারণত O(n) সময় লাগে।

```python
numbers = [10, 20, 30]

numbers.insert(0, 5)

print(numbers)
```

**Output:**

```text
[5, 10, 20, 30]
```

কারণ নতুন element-এর জন্য অন্য elements-গুলোর position পরিবর্তন করতে হতে পারে।

### 3.5 Removing an Element

List-এর শুরু বা মাঝখান থেকে element remove করলে সাধারণত O(n) সময় লাগে।

```python
numbers = [10, 20, 30, 40]

numbers.remove(20)

print(numbers)
```

**Output:**

```text
[10, 30, 40]
```

### List Performance Summary

| Operation | Average Time Complexity |
|---|---|
| Access by Index | O(1) |
| Update by Index | O(1) |
| Search | O(n) |
| `append()` | O(1) amortized |
| `insert()` | O(n) |
| `remove()` | O(n) |
| `pop()` from End | O(1) |
| `pop(0)` | O(n) |
| Sorting | O(n log n) |

---

## 4. Tuple Performance

Tuple হলো একটি Ordered এবং Immutable Data Structure।

Tuple-এর performance অনেক ক্ষেত্রে List-এর মতো।

### Example:

```python
numbers = (10, 20, 30, 40, 50)

print(numbers[2])
print(30 in numbers)
```

**Output:**

```text
30
True
```

### Tuple Performance Summary

| Operation | Time Complexity |
|---|---|
| Access by Index | O(1) |
| Search | O(n) |
| Membership Checking | O(n) |
| Iteration | O(n) |
| Length (`len()`) | O(1) |

**Important:**

- Tuple-এর element modify করা যায় না।
- তাই List-এর মতো element add, remove বা update করার operation নেই।
- Tuple ব্যবহার করলে fixed collection সংরক্ষণ করা যায়।

---

## 5. Set Performance

Set হলো এমন একটি Data Structure যেখানে Unique Elements সংরক্ষণ করা হয়।

Set-এর সবচেয়ে গুরুত্বপূর্ণ সুবিধা হলো Membership Checking সাধারণত খুব দ্রুত কাজ করে।

### 5.1 Membership Checking

```python
numbers = {10, 20, 30, 40, 50}

print(30 in numbers)
print(100 in numbers)
```

**Output:**

```text
True
False
```

Set-এ কোনো element আছে কি না পরীক্ষা করার average Time Complexity হলো O(1)।

### 5.2 Adding Elements

```python
numbers = {10, 20, 30}

numbers.add(40)

print(numbers)
```

**Output (order may vary):**

```text
{40, 10, 20, 30}
```

Set-এ element যোগ করার average Time Complexity হলো O(1)।

### 5.3 Removing Elements

```python
numbers = {10, 20, 30, 40}

numbers.remove(20)

print(numbers)
```

**Output (order may vary):**

```text
{40, 10, 30}
```

Set থেকে element remove করার average Time Complexity হলো O(1)।

### Set Performance Summary

| Operation | Average Time Complexity |
|---|---|
| Add | O(1) |
| Remove | O(1) |
| Search | O(1) |
| Membership Checking | O(1) |
| Iteration | O(n) |
| Union | O(n + m) |
| Intersection | O(min(n, m)) |

**Note:** Set-এর operation-গুলোর ক্ষেত্রে average Time Complexity দেওয়া হয়েছে। কিছু পরিস্থিতিতে performance আলাদা হতে পারে।

---

## 6. Dictionary Performance

Dictionary হলো Key-Value Pair ভিত্তিক Data Structure।

Dictionary-তে Key ব্যবহার করে Value access করা সাধারণত খুব দ্রুত।

### 6.1 Accessing a Value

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

Key ব্যবহার করে Value access করার average Time Complexity হলো O(1)।

### 6.2 Adding an Item

```python
student = {
    "name": "Masum",
    "age": 22
}

student["cgpa"] = 3.95

print(student)
```

**Output:**

```text
{'name': 'Masum', 'age': 22, 'cgpa': 3.95}
```

Dictionary-তে নতুন item যোগ করার average Time Complexity হলো O(1)।

### 6.3 Checking a Key

```python
student = {
    "name": "Masum",
    "age": 22
}

print("name" in student)
print("email" in student)
```

**Output:**

```text
True
False
```

Dictionary-তে Key আছে কি না পরীক্ষা করার average Time Complexity হলো O(1)।

### Dictionary Performance Summary

| Operation | Average Time Complexity |
|---|---|
| Access by Key | O(1) |
| Add Item | O(1) |
| Update Item | O(1) |
| Delete Item | O(1) |
| Search by Key | O(1) |
| Membership Checking | O(1) |
| Iteration | O(n) |

---

## 7. Comparison of Data Structure Performance

চারটি প্রধান Data Structure-এর performance তুলনা করলে:

| Operation | List | Tuple | Set | Dictionary |
|---|---|---|---|---|
| Access by Index | O(1) | O(1) | Not Supported | Not Used |
| Search | O(n) | O(n) | O(1)* | O(1)* |
| Add Element | O(1)* | Not Supported | O(1)* | O(1)* |
| Remove Element | O(n) | Not Supported | O(1)* | O(1)* |
| Iteration | O(n) | O(n) | O(n) | O(n) |

`*` Average Time Complexity।

**Important:** Dictionary-তে Key ব্যবহার করে access করা হয়। Set এবং Dictionary-এর search ও membership checking সাধারণত O(1), তবে worst case-এ O(n) হতে পারে।

---

## 8. What Is Space Complexity?

**Space Complexity** হলো কোনো program বা operation সম্পন্ন করতে কতটুকু additional memory প্রয়োজন হয় তার পরিমাপ।

উদাহরণ:

```python
numbers = [10, 20, 30, 40, 50]
```

এখানে List-এর elements সংরক্ষণ করার জন্য memory প্রয়োজন হয়।

সাধারণভাবে:

- O(1) → Constant additional space।
- O(n) → Input size-এর সাথে memory usage বাড়ে।

**Example:**

```python
numbers = [10, 20, 30, 40, 50]

squared = []

for number in numbers:
    squared.append(number ** 2)

print(squared)
```

**Output:**

```text
[100, 400, 900, 1600, 2500]
```

এখানে নতুন `squared` List তৈরি করা হয়েছে। তাই অতিরিক্ত memory প্রয়োজন হয়েছে, যা input size-এর সাথে বাড়ে।

---

## 9. Choosing the Right Data Structure

কোন Data Structure ব্যবহার করব, তা নির্ভর করে program-এর প্রয়োজনের ওপর।

| Requirement | Suitable Data Structure |
|---|---|
| Ordered and changeable collection | List |
| Fixed and ordered collection | Tuple |
| Unique values | Set |
| Fast membership checking | Set |
| Key-value data storage | Dictionary |
| Fast key-based lookup | Dictionary |
| Frequent index-based access | List or Tuple |

### Example 1: Using a List

```python
subjects = ["Python", "Java", "C++"]

print(subjects[0])
```

**Output:**

```text
Python
```

List ব্যবহার করা হয়েছে কারণ এখানে ordered collection এবং index-based access প্রয়োজন।

### Example 2: Using a Set

```python
student_ids = {101, 102, 103, 104}

print(103 in student_ids)
```

**Output:**

```text
True
```

Set ব্যবহার করা হয়েছে কারণ এখানে unique ID এবং দ্রুত membership checking প্রয়োজন।

### Example 3: Using a Dictionary

```python
student = {
    "name": "Masum",
    "cgpa": 3.95
}

print(student["cgpa"])
```

**Output:**

```text
3.95
```

Dictionary ব্যবহার করা হয়েছে কারণ এখানে Key দিয়ে Value access করতে হচ্ছে।

---

## 10. Important Points to Remember

1. Time Complexity দিয়ে operation-এর execution time-এর growth বোঝানো হয়।
2. Big O Notation ব্যবহার করে Time Complexity প্রকাশ করা হয়।
3. List এবং Tuple-এ index access সাধারণত O(1)।
4. List এবং Tuple-এ search সাধারণত O(n)।
5. List-এর `append()` operation amortized O(1)।
6. List-এর শুরুতে element insert বা remove করলে সাধারণত O(n) সময় লাগে।
7. Set-এর membership checking average O(1)।
8. Dictionary-এর Key-based lookup average O(1)।
9. Set এবং Dictionary Hash Table ব্যবহার করে।
10. Space Complexity memory usage-এর growth বোঝায়।
11. সঠিক Data Structure নির্বাচন করলে program আরও efficient হতে পারে।
12. Average এবং worst-case performance এক নয়।

---

## 11. Common Beginner Mistakes

### Mistake 1: Thinking Every List Operation Is O(1)

```python
numbers = [10, 20, 30, 40]

numbers.insert(0, 5)

print(numbers)
```

**Output:**

```text
[5, 10, 20, 30, 40]
```

`insert(0, 5)` operation-এর Time Complexity O(n), কারণ অন্য elements-গুলোর position পরিবর্তন করতে হতে পারে।

### Mistake 2: Using a List for Frequent Membership Checking

```python
numbers = [10, 20, 30, 40, 50]

print(40 in numbers)
```

**Output:**

```text
True
```

List-এ Membership Checking সাধারণত O(n)।

যদি বারবার membership checking করতে হয় এবং uniqueness প্রয়োজন হয়, তাহলে Set ব্যবহার করা ভালো হতে পারে।

```python
numbers = {10, 20, 30, 40, 50}

print(40 in numbers)
```

**Output:**

```text
True
```

Set-এ average Membership Checking O(1)।

### Mistake 3: Assuming Dictionary Always Takes O(1)

Dictionary-এর Key-based lookup average O(1), কিন্তু worst case-এ O(n) হতে পারে।

তাই O(1) performance-কে guaranteed worst-case performance মনে করা উচিত নয়।

---

## 12. Practice Exercises

### Exercise 1

কোন Data Structure-এ Index ব্যবহার করে element access করার Time Complexity O(1)?

**Solution:**

```text
List and Tuple
```

### Exercise 2

কোন Data Structure-এ Membership Checking সাধারণত O(1)?

**Solution:**

```text
Set and Dictionary (for keys)
```

### Exercise 3

নিচের কোন operation-এর average Time Complexity O(1)?

```python
numbers = [10, 20, 30]
numbers.append(40)
```

**Solution:**

```text
append()
```

### Exercise 4

একটি List-এ 1000টি element আছে। List-এর মধ্যে কোনো value খুঁজতে worst-case কত Time Complexity লাগতে পারে?

**Solution:**

```text
O(n)
```

### Exercise 5

Student ID দিয়ে দ্রুত student information খুঁজে বের করার জন্য কোন Data Structure ব্যবহার করা উপযুক্ত?

**Solution:**

```text
Dictionary
```

### Exercise 6

নিচের code-এর output কী হবে?

```python
student = {
    "name": "Masum",
    "cgpa": 3.95
}

print("name" in student)
```

**Solution:**

```text
True
```

কারণ Dictionary-এর membership checking সরাসরি Key পরীক্ষা করে।

---

## 13. Chapter Summary

এই topic-এ আমরা Data Structure Performance-এর basic ধারণা শিখেছি।

- Data Structure Performance দিয়ে operation-এর time এবং memory usage বোঝা যায়।
- Time Complexity operation-এর execution time-এর growth প্রকাশ করে।
- Big O Notation ব্যবহার করে Time Complexity প্রকাশ করা হয়।
- List এবং Tuple index access-এর জন্য efficient।
- Set membership checking-এর জন্য efficient।
- Dictionary Key-based lookup-এর জন্য efficient।
- Space Complexity memory usage-এর growth বোঝায়।
- প্রয়োজন অনুযায়ী সঠিক Data Structure নির্বাচন করা গুরুত্বপূর্ণ।

---

## 14. Self-Assessment Checklist

নিজে যাচাই করো:

- [ ] Data Structure Performance কী বুঝতে পেরেছি।
- [ ] Time Complexity কী বুঝতে পেরেছি।
- [ ] Big O Notation-এর basic ধারণা বুঝতে পেরেছি।
- [ ] O(1), O(n) এবং O(n log n) চিনতে পারি।
- [ ] List-এর basic operation-এর complexity জানি।
- [ ] Tuple-এর basic operation-এর complexity জানি।
- [ ] Set-এর membership checking-এর performance বুঝি।
- [ ] Dictionary-এর Key-based lookup-এর performance বুঝি।
- [ ] Space Complexity কী বুঝতে পেরেছি।
- [ ] প্রয়োজন অনুযায়ী সঠিক Data Structure নির্বাচন করতে পারি।

---

## 15. Next Topic

**80. Common Data Structure Errors and Debugging in Python**

পরবর্তী topic-এ আমরা List, Tuple, Set এবং Dictionary ব্যবহার করার সময় সাধারণত যেসব error হয়, সেগুলো কীভাবে identify এবং debug করতে হয় তা শিখব।