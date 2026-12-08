# 81. Data Structure Best Practices in Python

## 1. Introduction

Python-এ Data Structures সঠিকভাবে ব্যবহার করলে code সহজ, readable এবং efficient হয়।

**Best Practices** হলো programming করার সময় অনুসরণ করার মতো কিছু ভালো নিয়ম ও পদ্ধতি।

এই topic-এ আমরা List, Tuple, Set এবং Dictionary ব্যবহারের গুরুত্বপূর্ণ best practices শিখব।

---

## 2. Choose the Right Data Structure

কাজের ধরন অনুযায়ী সঠিক Data Structure নির্বাচন করা উচিত।

| Data Structure | Best Use |
|---|---|
| List | Ordered and changeable data |
| Tuple | Ordered and unchangeable data |
| Set | Unique values |
| Dictionary | Key-value pairs |

### Example:

```python
# List
subjects = ["Python", "Java", "C++"]

# Tuple
coordinates = (10, 20)

# Set
unique_numbers = {10, 20, 30}

# Dictionary
student = {
    "name": "Masum",
    "cgpa": 3.95
}

print(subjects)
print(coordinates)
print(unique_numbers)
print(student)
```

**Output:**

```text
['Python', 'Java', 'C++']
(10, 20)
{10, 20, 30}
{'name': 'Masum', 'cgpa': 3.95}
```

**Explanation:**

প্রতিটি Data Structure নির্দিষ্ট কাজের জন্য ব্যবহার করা হয়েছে।

---

## 3. Use Meaningful Variable Names

Variable-এর নাম এমন হওয়া উচিত, যাতে সহজেই বোঝা যায় এর মধ্যে কী ধরনের data রয়েছে।

### Bad Practice:

```python
x = ["Masum", "Rahim", "Karim"]
y = {"name": "Masum", "age": 22}
```

### Good Practice:

```python
students = ["Masum", "Rahim", "Karim"]

student_info = {
    "name": "Masum",
    "age": 22
}
```

**Explanation:**

`students` এবং `student_info` নাম দুটি তাদের কাজ সহজে বুঝতে সাহায্য করে।

---

## 4. Use List Comprehension When Appropriate

একটি List থেকে নতুন List তৈরি করার জন্য List Comprehension ব্যবহার করা যায়।

এটি অনেক ক্ষেত্রে সাধারণ Loop-এর তুলনায় ছোট ও readable code তৈরি করে।

### Example:

**Without List Comprehension:**

```python
numbers = [1, 2, 3, 4, 5]

squares = []

for number in numbers:
    squares.append(number ** 2)

print(squares)
```

**Output:**

```text
[1, 4, 9, 16, 25]
```

**With List Comprehension:**

```python
numbers = [1, 2, 3, 4, 5]

squares = [number ** 2 for number in numbers]

print(squares)
```

**Output:**

```text
[1, 4, 9, 16, 25]
```

**Explanation:**

দুটি code একই কাজ করে। List Comprehension ব্যবহার করলে code আরও সংক্ষিপ্ত হয়।

---

## 5. Use Sets to Remove Duplicates

কোনো collection থেকে duplicate values বাদ দিতে Set ব্যবহার করা যায়।

### Example:

```python
numbers = [10, 20, 10, 30, 20, 40]

unique_numbers = set(numbers)

print(unique_numbers)
```

**Output (order may vary):**

```text
{10, 20, 30, 40}
```

**Explanation:**

Set automatically duplicate values বাদ দিয়ে unique values রাখে।

---

## 6. Use Dictionary get() for Safe Access

Dictionary থেকে কোনো Key-এর Value access করার সময় Key না থাকলে KeyError হতে পারে।

তাই প্রয়োজন অনুযায়ী `get()` ব্যবহার করা ভালো।

### Example:

```python
student = {
    "name": "Masum",
    "age": 22
}

print(student.get("cgpa", "Not Found"))
```

**Output:**

```text
Not Found
```

**Explanation:**

`get()` method Key না পেলে দেওয়া default value return করে। এখানে `"Not Found"` return হয়েছে।

---

## 7. Avoid Unnecessary Data Conversion

প্রয়োজন ছাড়া একটি Data Structure থেকে অন্য Data Structure-এ convert করা উচিত নয়।

### Bad Practice:

```python
numbers = [10, 20, 30]

numbers = tuple(numbers)
numbers = list(numbers)

print(numbers)
```

**Output:**

```text
[10, 20, 30]
```

### Better Practice:

```python
numbers = [10, 20, 30]

print(numbers)
```

**Output:**

```text
[10, 20, 30]
```

**Explanation:**

কোনো প্রয়োজন ছাড়া বারবার conversion করলে code অপ্রয়োজনীয়ভাবে জটিল হয়।

---

## 8. Use copy() to Avoid Unwanted Changes

একটি List বা Dictionary-এর copy তৈরি করতে `copy()` method ব্যবহার করা যায়।

এতে নতুন collection তৈরি হয়, তাই নতুন collection-এর top-level changes original collection-কে পরিবর্তন করে না।

### Example:

```python
numbers = [10, 20, 30]

new_numbers = numbers.copy()

new_numbers.append(40)

print(numbers)
print(new_numbers)
```

**Output:**

```text
[10, 20, 30]
[10, 20, 30, 40]
```

**Explanation:**

`copy()` একটি Shallow Copy তৈরি করে। Nested mutable objects থাকলে সেগুলো shared থাকতে পারে।

---

## 9. Use Tuples for Fixed Data

যে data পরিবর্তন করার প্রয়োজন নেই, তার জন্য Tuple ব্যবহার করা ভালো।

### Example:

```python
days = ("Saturday", "Sunday", "Monday")

print(days)
```

**Output:**

```text
('Saturday', 'Sunday', 'Monday')
```

**Explanation:**

Tuple Immutable হওয়ায় এর elements সরাসরি পরিবর্তন করা যায় না।

তাই fixed data সংরক্ষণের জন্য Tuple উপযুক্ত।

---

## 10. Avoid Modifying a List During Iteration

Loop চলার সময় একই List থেকে element remove বা add করা এড়িয়ে চলা উচিত।

এতে unexpected result হতে পারে।

### Bad Practice:

```python
numbers = [10, 20, 30, 40, 50]

for number in numbers:
    if number % 2 == 0:
        numbers.remove(number)

print(numbers)
```

**Output:**

```text
[20, 40]
```

**Better Practice:**

```python
numbers = [10, 20, 30, 40, 50]

numbers = [number for number in numbers if number % 2 != 0]

print(numbers)
```

**Output:**

```text
[10, 30, 50]
```

**Explanation:**

নতুন List তৈরি করলে iteration-এর সময় original List পরিবর্তন করার প্রয়োজন হয় না।

---

## 11. Use Membership Operators

কোনো List, Tuple, Set বা Dictionary-তে কোনো element বা Key আছে কি না পরীক্ষা করতে `in` ব্যবহার করা যায়।

### Example 1: List

```python
subjects = ["Python", "Java", "C++"]

print("Python" in subjects)
```

**Output:**

```text
True
```

### Example 2: Set

```python
numbers = {10, 20, 30}

print(20 in numbers)
```

**Output:**

```text
True
```

### Example 3: Dictionary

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

**Explanation:**

Dictionary-তে `in` ব্যবহার করলে সাধারণত Key পরীক্ষা করা হয়, Value নয়।

---

## 12. Keep Nested Data Structures Organized

Nested List বা Dictionary ব্যবহার করার সময় structure সহজ ও পরিষ্কার রাখা উচিত।

### Bad Practice:

```python
student = {
    "name": "Masum",
    "details": {
        "department": "CSE",
        "result": {
            "cgpa": 3.95
        }
    }
}

print(student["details"]["result"]["cgpa"])
```

### Better Practice:

```python
student = {
    "name": "Masum",
    "department": "CSE",
    "cgpa": 3.95
}

print(student["cgpa"])
```

**Output:**

```text
3.95
```

**Explanation:**

যতটুকু nesting প্রয়োজন, ততটুকুই ব্যবহার করা উচিত। অপ্রয়োজনীয় nesting code বোঝা কঠিন করে তোলে।

তবে বাস্তব project-এ প্রয়োজন অনুযায়ী Nested Structure ব্যবহার করা যায়।

---

## 13. Use Appropriate Dictionary Methods

Dictionary-এর কাজ অনুযায়ী সঠিক method ব্যবহার করা উচিত।

| Method | Purpose |
|---|---|
| get() | Safely access a value |
| keys() | Get all keys |
| values() | Get all values |
| items() | Get key-value pairs |
| update() | Add or update items |
| pop() | Remove an item by key |
| clear() | Remove all items |

### Example:

```python
student = {
    "name": "Masum",
    "age": 22
}

print(student.get("name"))

student.update({"cgpa": 3.95})

print(student)
```

**Output:**

```text
Masum
{'name': 'Masum', 'age': 22, 'cgpa': 3.95}
```

**Explanation:**

সঠিক method ব্যবহার করলে Dictionary-এর operations সহজ হয়।

---

## 14. Avoid Unnecessary Duplicate Data

একই data বারবার সংরক্ষণ না করে উপযুক্ত Data Structure ব্যবহার করা উচিত।

### Example:

**Bad Practice:**

```python
student1 = "Masum"
student2 = "Masum"
student3 = "Masum"

print(student1, student2, student3)
```

**Better Practice:**

```python
students = ["Masum", "Rahim", "Karim"]

print(students)
```

**Output:**

```text
['Masum', 'Rahim', 'Karim']
```

**Explanation:**

একাধিক related values একসাথে সংরক্ষণ করতে List ব্যবহার করলে code সহজ হয়।

---

## 15. Important Points to Remember

1. কাজ অনুযায়ী সঠিক Data Structure নির্বাচন করতে হবে।
2. Meaningful variable names ব্যবহার করতে হবে।
3. প্রয়োজন অনুযায়ী List Comprehension ব্যবহার করা উচিত।
4. Duplicate values বাদ দিতে Set ব্যবহার করা যায়।
5. Dictionary থেকে safe access-এর জন্য `get()` ব্যবহার করা যায়।
6. অপ্রয়োজনীয় data conversion এড়িয়ে চলতে হবে।
7. Copy তৈরি করতে `copy()` ব্যবহার করা যায়।
8. Fixed data-এর জন্য Tuple উপযুক্ত।
9. Loop চলার সময় একই List modify করা এড়িয়ে চলতে হবে।
10. Membership checking-এর জন্য `in` ব্যবহার করতে হবে।
11. Nested Structure সহজ ও organized রাখা উচিত।
12. Dictionary-এর কাজ অনুযায়ী সঠিক method ব্যবহার করতে হবে।

---

## 16. Common Beginner Mistakes

### Mistake 1: Using List Instead of Set for Unique Values

**Wrong Approach:**

```python
numbers = [10, 20, 10, 30, 20]

print(numbers)
```

**Output:**

```text
[10, 20, 10, 30, 20]
```

**Better Approach:**

```python
numbers = {10, 20, 10, 30, 20}

print(numbers)
```

**Output (order may vary):**

```text
{10, 20, 30}
```

### Mistake 2: Using [] Without Checking a Missing Key

**Wrong Approach:**

```python
student = {"name": "Masum"}

print(student["age"])
```

**Output:**

```text
KeyError: 'age'
```

**Better Approach:**

```python
print(student.get("age", "Not Found"))
```

**Output:**

```text
Not Found
```

### Mistake 3: Using Tuple for Frequently Changing Data

যে data বারবার পরিবর্তন করতে হবে, তার জন্য Tuple ব্যবহার করলে অসুবিধা হতে পারে।

**Better Approach:** পরিবর্তনযোগ্য data-এর জন্য List ব্যবহার করা।

### Mistake 4: Making Unnecessary Nested Structures

অপ্রয়োজনীয়ভাবে অনেকগুলো List বা Dictionary একটির মধ্যে আরেকটি রাখা উচিত নয়।

**Better Approach:** প্রয়োজন অনুযায়ী সহজ ও পরিষ্কার structure তৈরি করা।

---

## 17. Practice Exercises

### Exercise 1: Choose the Right Data Structure

নিচের প্রতিটি কাজের জন্য কোন Data Structure উপযুক্ত?

1. Student-এর নামের List সংরক্ষণ।
2. জন্মদিনের তারিখ সংরক্ষণ, যা পরিবর্তন হবে না।
3. Unique Student ID সংরক্ষণ।
4. Student-এর Name এবং CGPA সংরক্ষণ।

**Solution:**

1. List
2. Tuple
3. Set
4. Dictionary

### Exercise 2: Remove Duplicate Values

```python
numbers = [10, 20, 10, 30, 20, 40]

# Write your code here
```

**Solution:**

```python
numbers = [10, 20, 10, 30, 20, 40]

unique_numbers = set(numbers)

print(unique_numbers)
```

**Output (order may vary):**

```text
{10, 20, 30, 40}
```

### Exercise 3: Use Dictionary get()

```python
student = {
    "name": "Masum",
    "age": 22
}

# Safely access the CGPA
```

**Solution:**

```python
print(student.get("cgpa", "Not Found"))
```

**Output:**

```text
Not Found
```

### Exercise 4: Use List Comprehension

```python
numbers = [1, 2, 3, 4, 5]

# Create a list of even numbers
```

**Solution:**

```python
numbers = [1, 2, 3, 4, 5]

even_numbers = [number for number in numbers if number % 2 == 0]

print(even_numbers)
```

**Output:**

```text
[2, 4]
```

### Exercise 5: Create a Copy

```python
subjects = ["Python", "Java", "C++"]

# Create a copy and add "C"
```

**Solution:**

```python
subjects = ["Python", "Java", "C++"]

new_subjects = subjects.copy()

new_subjects.append("C")

print(subjects)
print(new_subjects)
```

**Output:**

```text
['Python', 'Java', 'C++']
['Python', 'Java', 'C++', 'C']
```

---

## 18. Chapter Summary

এই topic-এ আমরা Python Data Structures ব্যবহারের গুরুত্বপূর্ণ best practices শিখেছি।

- সঠিক Data Structure নির্বাচন।
- Meaningful Variable Names ব্যবহার।
- List Comprehension।
- Set দিয়ে Duplicate Removal।
- Dictionary-এর Safe Access।
- Unnecessary Conversion এড়িয়ে চলা।
- Copy তৈরি করা।
- Fixed Data-এর জন্য Tuple ব্যবহার।
- List Modification-এর সমস্যা এড়িয়ে চলা।
- Membership Operators ব্যবহার।
- Nested Structure Organized রাখা।
- Dictionary Methods-এর সঠিক ব্যবহার।

---

## 19. Self-Assessment Checklist

নিজে যাচাই করো:

- [ ] List, Tuple, Set এবং Dictionary-এর সঠিক ব্যবহার বুঝতে পেরেছি।
- [ ] Meaningful Variable Names ব্যবহার করতে পারি।
- [ ] List Comprehension লিখতে পারি।
- [ ] Set দিয়ে Duplicate Values remove করতে পারি।
- [ ] Dictionary-এর `get()` method ব্যবহার করতে পারি।
- [ ] `copy()` method-এর ব্যবহার বুঝি।
- [ ] Loop চলার সময় List modification এড়িয়ে চলতে পারি।
- [ ] Membership Operators ব্যবহার করতে পারি।
- [ ] Nested Data Structure organize করতে পারি।
- [ ] Clean এবং readable code লিখতে পারি।

---

## 20. Next Topic

**82. Data Structure Output Prediction Exercises in Python**

পরবর্তী topic-এ আমরা List, Tuple, Set এবং Dictionary-এর উপর বিভিন্ন output prediction problem সমাধান করব।