# 72. Dictionary Sorting and Filtering in Python

## 1. Introduction to Dictionary Sorting and Filtering

Python Dictionary-তে Data সংরক্ষণ করার পাশাপাশি প্রয়োজন অনুযায়ী Data Sort এবং Filter করা যায়।

**Dictionary Sorting:** Dictionary-এর Items নির্দিষ্ট Order অনুযায়ী সাজানো।

**Dictionary Filtering:** নির্দিষ্ট Condition অনুযায়ী Dictionary থেকে কিছু Items নির্বাচন করা।

Python-এ Dictionary Sorting এবং Filtering করার জন্য সাধারণত নিচের Functions ও Methods ব্যবহার করা হয়:

- `sorted()`
- `items()`
- `keys()`
- `values()`
- Dictionary Comprehension

---

## 2. Sorting Dictionary by Keys

Dictionary-এর Keys অনুযায়ী Items Sort করতে `sorted()` Function ব্যবহার করা যায়।

**Example:**

```python
students = {
    "Rahim": 85,
    "Karim": 90,
    "Masum": 95
}

sorted_students = {
    key: students[key]
    for key in sorted(students)
}

print(sorted_students)
```

**Output:**

```text
{'Karim': 90, 'Masum': 95, 'Rahim': 85}
```

এখানে:

- `sorted(students)` Dictionary-এর Keys Alphabetical Order-এ সাজিয়েছে।
- Dictionary Comprehension দিয়ে Sorted Keys অনুযায়ী নতুন Dictionary তৈরি হয়েছে।

---

## 3. Sorting Dictionary Keys in Descending Order

Dictionary-এর Keys Reverse Alphabetical Order-এ Sort করতে `reverse=True` ব্যবহার করা যায়।

**Example:**

```python
students = {
    "Rahim": 85,
    "Karim": 90,
    "Masum": 95
}

sorted_students = {
    key: students[key]
    for key in sorted(students, reverse=True)
}

print(sorted_students)
```

**Output:**

```text
{'Rahim': 85, 'Masum': 95, 'Karim': 90}
```

এখানে Keys Z থেকে A অনুযায়ী সাজানো হয়েছে।

---

## 4. Sorting Dictionary by Values

Dictionary-এর Values অনুযায়ী Sorting করতে `items()` এবং `sorted()` ব্যবহার করা যায়।

**Example:**

```python
marks = {
    "Masum": 85,
    "Rahim": 70,
    "Karim": 95
}

sorted_marks = dict(
    sorted(marks.items(), key=lambda item: item[1])
)

print(sorted_marks)
```

**Output:**

```text
{'Rahim': 70, 'Masum': 85, 'Karim': 95}
```

এখানে:

- `items()` Key এবং Value-এর Pair Return করে।
- `key=lambda item: item[1]` দিয়ে Value অনুযায়ী Sorting করা হয়েছে।
- `dict()` Sorted Items থেকে নতুন Dictionary তৈরি করেছে।

**Important:** `item[0]` হলো Key এবং `item[1]` হলো Value।

---

## 5. Sorting Dictionary Values in Descending Order

Values বড় থেকে ছোট সাজাতে `reverse=True` ব্যবহার করতে হয়।

**Example:**

```python
marks = {
    "Masum": 85,
    "Rahim": 70,
    "Karim": 95
}

sorted_marks = dict(
    sorted(
        marks.items(),
        key=lambda item: item[1],
        reverse=True
    )
)

print(sorted_marks)
```

**Output:**

```text
{'Karim': 95, 'Masum': 85, 'Rahim': 70}
```

এখানে Marks বড় থেকে ছোট অনুযায়ী সাজানো হয়েছে।

---

## 6. Sorting Dictionary Using sorted() Function

`sorted()` Function Dictionary-এর Keys Sort করে একটি List Return করে।

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "cgpa": 3.95
}

result = sorted(student)

print(result)
```

**Output:**

```text
['age', 'cgpa', 'name']
```

এখানে শুধু Dictionary-এর Keys Sort হয়ে List হিসেবে Return হয়েছে।

**Note:** `sorted()` সরাসরি Dictionary Return করে না। নতুন Dictionary তৈরি করতে চাইলে Sorted Items-কে `dict()` দিয়ে Convert করতে হবে অথবা Dictionary Comprehension ব্যবহার করতে হবে।

---

## 7. Filtering Dictionary Using Dictionary Comprehension

Dictionary থেকে নির্দিষ্ট Condition অনুযায়ী Items নির্বাচন করতে Dictionary Comprehension ব্যবহার করা যায়।

**Example:**

```python
marks = {
    "Masum": 85,
    "Rahim": 70,
    "Karim": 95,
    "Rafi": 60
}

passed_students = {
    name: mark
    for name, mark in marks.items()
    if mark >= 80
}

print(passed_students)
```

**Output:**

```text
{'Masum': 85, 'Karim': 95}
```

এখানে শুধু যাদের Marks 80 বা তার বেশি, তাদের রাখা হয়েছে।

---

## 8. Filtering Dictionary by Keys

Dictionary-এর নির্দিষ্ট Keys নির্বাচন করেও নতুন Dictionary তৈরি করা যায়।

**Example:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE",
    "cgpa": 3.95
}

selected = {
    key: student[key]
    for key in student
    if key in ["name", "cgpa"]
}

print(selected)
```

**Output:**

```text
{'name': 'Masum', 'cgpa': 3.95}
```

এখানে শুধু `"name"` এবং `"cgpa"` Keys-এর Items নির্বাচন করা হয়েছে।

---

## 9. Filtering Dictionary by Values

Dictionary-এর Values অনুযায়ী নির্দিষ্ট Items নির্বাচন করা যায়।

**Example:**

```python
prices = {
    "Book": 200,
    "Pen": 20,
    "Bag": 800,
    "Pencil": 10
}

expensive_items = {
    item: price
    for item, price in prices.items()
    if price >= 100
}

print(expensive_items)
```

**Output:**

```text
{'Book': 200, 'Bag': 800}
```

এখানে যেসব Items-এর Price 100 বা তার বেশি, সেগুলো নির্বাচন করা হয়েছে।

---

## 10. Sorting and Filtering Together

একই সঙ্গে Dictionary Filtering এবং Sorting করা যায়।

প্রথমে নির্দিষ্ট Condition অনুযায়ী Items নির্বাচন করতে হবে। এরপর `sorted()` দিয়ে সেগুলো Sort করা যায়।

**Example:**

```python
marks = {
    "Masum": 85,
    "Rahim": 70,
    "Karim": 95,
    "Rafi": 60
}

result = dict(
    sorted(
        (
            (name, mark)
            for name, mark in marks.items()
            if mark >= 80
        ),
        key=lambda item: item[1]
    )
)

print(result)
```

**Output:**

```text
{'Masum': 85, 'Karim': 95}
```

এখানে:

1. প্রথমে 80 বা তার বেশি Marks পাওয়া Students নির্বাচন করা হয়েছে।
2. এরপর Marks অনুযায়ী Ascending Order-এ Sort করা হয়েছে।
3. `dict()` ব্যবহার করে নতুন Dictionary তৈরি হয়েছে।

---

## 11. Sorting Dictionary by Key Length

Dictionary-এর Keys-এর Length অনুযায়ীও Sorting করা যায়।

এর জন্য `key=len` ব্যবহার করা হয়।

**Example:**

```python
students = {
    "Masum": 85,
    "Rahim": 90,
    "Abdulla": 95,
    "Ali": 80
}

sorted_students = dict(
    sorted(students.items(), key=lambda item: len(item[0]))
)

print(sorted_students)
```

**Output:**

```text
{'Ali': 80, 'Masum': 85, 'Rahim': 90, 'Abdulla': 95}
```

এখানে Key-এর Character সংখ্যা অনুযায়ী Sorting করা হয়েছে।

---

## 12. Sorting Dictionary by Values and Keys

যদি Values একই হয়, তাহলে দ্বিতীয় Sorting Rule হিসেবে Keys ব্যবহার করা যায়।

**Example:**

```python
marks = {
    "Rahim": 85,
    "Masum": 85,
    "Karim": 90
}

result = dict(
    sorted(
        marks.items(),
        key=lambda item: (item[1], item[0])
    )
)

print(result)
```

**Output:**

```text
{'Masum': 85, 'Rahim': 85, 'Karim': 90}
```

এখানে:

- প্রথমে Marks অনুযায়ী Sorting হয়েছে।
- Marks একই হলে Name অনুযায়ী Alphabetical Sorting হয়েছে।

---

## 13. Important Points to Remember

1. Dictionary Sorting করার জন্য `sorted()` Function ব্যবহার করা হয়।
2. `sorted()` Dictionary-এর Keys Sort করে List Return করে।
3. `items()` ব্যবহার করে Key-Value Pairs পাওয়া যায়।
4. `key=lambda item: item[1]` দিয়ে Values অনুযায়ী Sorting করা যায়।
5. `reverse=True` দিয়ে Descending Order-এ Sort করা যায়।
6. `dict()` দিয়ে Sorted Items থেকে নতুন Dictionary তৈরি করা যায়।
7. Dictionary Comprehension দিয়ে Items Filter করা যায়।
8. `if` Condition ব্যবহার করে নির্দিষ্ট Items নির্বাচন করা যায়।
9. Keys এবং Values উভয়ের ভিত্তিতেই Filtering করা যায়।
10. Sorting এবং Filtering একসঙ্গেও করা সম্ভব।
11. `sorted()` Original Dictionary পরিবর্তন করে না।

---

## 14. Common Beginner Mistakes

### Mistake 1: Thinking sorted() Returns a Dictionary

```python
marks = {
    "Masum": 85,
    "Rahim": 70
}

result = sorted(marks)

print(result)
```

**Output:**

```text
['Masum', 'Rahim']
```

এখানে `sorted()` শুধু Keys-এর একটি List Return করেছে।

**Correct Way:**

```python
result = dict(
    sorted(marks.items(), key=lambda item: item[1])
)

print(result)
```

**Output:**

```text
{'Rahim': 70, 'Masum': 85}
```

### Mistake 2: Using the Wrong Index in lambda

```python
marks = {
    "Masum": 85,
    "Rahim": 70,
    "Karim": 95
}

result = sorted(
    marks.items(),
    key=lambda item: item[0]
)

print(result)
```

**Output:**

```text
[('Karim', 95), ('Masum', 85), ('Rahim', 70)]
```

এখানে `item[0]` ব্যবহার করায় Key অনুযায়ী Sorting হয়েছে।

Value অনুযায়ী Sorting করতে `item[1]` ব্যবহার করতে হবে।

### Mistake 3: Forgetting the Condition in Filtering

```python
marks = {
    "Masum": 85,
    "Rahim": 70,
    "Karim": 95
}

result = {
    name: mark
    for name, mark in marks.items()
    if mark >= 80
}

print(result)
```

**Output:**

```text
{'Masum': 85, 'Karim': 95}
```

এখানে `if mark >= 80` Condition-এর কারণে Rahim বাদ পড়েছে।

### Mistake 4: Confusing Ascending and Descending Order

```python
numbers = {
    "A": 30,
    "B": 10,
    "C": 20
}

result = dict(
    sorted(numbers.items(), key=lambda item: item[1], reverse=True)
)

print(result)
```

**Output:**

```text
{'A': 30, 'C': 20, 'B': 10}
```

এখানে `reverse=True` ব্যবহার করায় বড় থেকে ছোট Order-এ সাজানো হয়েছে।

---

## 15. Practice Exercises

### Exercise 1

একটি Dictionary-এর Keys Alphabetical Order-এ Sort করো।

**Solution:**

```python
students = {
    "Rahim": 80,
    "Karim": 90,
    "Masum": 95
}

result = {
    key: students[key]
    for key in sorted(students)
}

print(result)
```

**Output:**

```text
{'Karim': 90, 'Masum': 95, 'Rahim': 80}
```

### Exercise 2

একটি Dictionary-এর Values Ascending Order-এ Sort করো।

**Solution:**

```python
marks = {
    "Masum": 85,
    "Rahim": 70,
    "Karim": 95
}

result = dict(
    sorted(marks.items(), key=lambda item: item[1])
)

print(result)
```

**Output:**

```text
{'Rahim': 70, 'Masum': 85, 'Karim': 95}
```

### Exercise 3

Values Descending Order-এ Sort করো।

**Solution:**

```python
marks = {
    "Masum": 85,
    "Rahim": 70,
    "Karim": 95
}

result = dict(
    sorted(
        marks.items(),
        key=lambda item: item[1],
        reverse=True
    )
)

print(result)
```

**Output:**

```text
{'Karim': 95, 'Masum': 85, 'Rahim': 70}
```

### Exercise 4

একটি Dictionary থেকে শুধু 50 বা তার বেশি Price-এর Items নির্বাচন করো।

**Solution:**

```python
prices = {
    "Book": 200,
    "Pen": 20,
    "Bag": 800,
    "Pencil": 10
}

result = {
    item: price
    for item, price in prices.items()
    if price >= 50
}

print(result)
```

**Output:**

```text
{'Book': 200, 'Bag': 800}
```

### Exercise 5

একটি Dictionary থেকে শুধু `"name"` এবং `"department"` Keys নির্বাচন করো।

**Solution:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE",
    "cgpa": 3.95
}

result = {
    key: student[key]
    for key in student
    if key in ["name", "department"]
}

print(result)
```

**Output:**

```text
{'name': 'Masum', 'department': 'CSE'}
```

### Exercise 6

শুধু 80 বা তার বেশি Marks পাওয়া Students নির্বাচন করে Marks অনুযায়ী Descending Order-এ Sort করো।

**Solution:**

```python
marks = {
    "Masum": 85,
    "Rahim": 70,
    "Karim": 95,
    "Rafi": 60
}

filtered = {
    name: mark
    for name, mark in marks.items()
    if mark >= 80
}

result = dict(
    sorted(
        filtered.items(),
        key=lambda item: item[1],
        reverse=True
    )
)

print(result)
```

**Output:**

```text
{'Karim': 95, 'Masum': 85}
```

### Exercise 7

নিচের Code-এর Output Predict করো।

```python
numbers = {
    "A": 40,
    "B": 20,
    "C": 60,
    "D": 10
}

result = dict(
    sorted(
        numbers.items(),
        key=lambda item: item[1]
    )
)

print(result)
```

**Solution:**

```text
{'D': 10, 'B': 20, 'A': 40, 'C': 60}
```

---

## 16. Chapter Summary

এই Topic-এ আমরা Dictionary Sorting এবং Filtering শিখেছি।

- `sorted()` দিয়ে Dictionary Sort করা যায়।
- Keys এবং Values অনুযায়ী Sorting করা যায়।
- `reverse=True` দিয়ে Descending Order-এ Sort করা যায়।
- `items()` দিয়ে Key-Value Pairs Access করা যায়।
- `lambda` দিয়ে Sorting-এর Rule নির্ধারণ করা যায়।
- `dict()` দিয়ে Sorted Items থেকে নতুন Dictionary তৈরি করা যায়।
- Dictionary Comprehension দিয়ে Items Filter করা যায়।
- Sorting এবং Filtering একসঙ্গে ব্যবহার করা যায়।

---

## 17. Self-Assessment Checklist

নিজে যাচাই করো:

- [ ] Dictionary Sorting কী বুঝতে পেরেছি।
- [ ] `sorted()` Function ব্যবহার করতে পারি।
- [ ] Keys অনুযায়ী Sorting করতে পারি।
- [ ] Values অনুযায়ী Sorting করতে পারি।
- [ ] Ascending এবং Descending Order বুঝতে পেরেছি।
- [ ] `lambda` Function ব্যবহার করতে পারি।
- [ ] `dict()` দিয়ে নতুন Dictionary তৈরি করতে পারি।
- [ ] Dictionary Comprehension দিয়ে Filtering করতে পারি।
- [ ] Keys এবং Values অনুযায়ী Filtering করতে পারি।
- [ ] Sorting এবং Filtering একসঙ্গে করতে পারি।

---

## 18. Next Topic

**73. Dictionary vs List and Tuple in Python**

পরবর্তী Topic-এ আমরা Dictionary, List এবং Tuple-এর মধ্যে পার্থক্য, বৈশিষ্ট্য, ব্যবহার এবং কোন পরিস্থিতিতে কোন Data Structure ব্যবহার করা উচিত তা শিখব।