# 40. Using Tuples as Dictionary Keys in Python

## 1. Can We Use Tuples as Dictionary Keys?

Python-এ **Tuple-কে Dictionary-এর Key হিসেবে ব্যবহার করা যায়।**

Dictionary-তে সাধারণত String, Integer এবং অন্যান্য Hashable objects Key হিসেবে ব্যবহার করা হয়।

Tuple Immutable হওয়ায় নির্দিষ্ট শর্ত পূরণ করলে এটিও Dictionary Key হিসেবে ব্যবহার করা যায়।

**Example:**

```python
# Using Tuple as a Dictionary Key

student = {
    ("Masum", 9): "CSE",
    ("Rahim", 8): "EEE"
}

print(student)
```

**Output:**

```text
{('Masum', 9): 'CSE', ('Rahim', 8): 'EEE'}
```

এখানে:

- `("Masum", 9)` একটি Tuple এবং এটি Dictionary Key।
- `("Rahim", 8)` আরেকটি Tuple এবং এটিও Dictionary Key।
- `"CSE"` এবং `"EEE"` হলো তাদের respective Values।

---

## 2. Why Can Tuples Be Used as Dictionary Keys?

Python Dictionary-এর Key অবশ্যই **Hashable** হতে হয়।

Tuple সাধারণত Immutable হওয়ায় এর Hash Value স্থির থাকে। তাই Tuple Dictionary Key হিসেবে ব্যবহার করা যায়।

তবে একটি গুরুত্বপূর্ণ শর্ত রয়েছে:

Tuple-এর ভিতরে থাকা সব elements-ও Hashable হতে হবে।

**Example:**

```python
# Valid Dictionary Keys

data = {
    (10, 20): "First",
    ("Python", "Java"): "Second",
    (1, 2, 3): "Third"
}

print(data)
```

**Output:**

```text
{(10, 20): 'First', ('Python', 'Java'): 'Second', (1, 2, 3): 'Third'}
```

এখানে সব Tuple-এর elements Hashable হওয়ায় এগুলো Dictionary Key হিসেবে কাজ করছে।

---

## 3. Accessing Values Using Tuple Keys

Dictionary থেকে Tuple Key ব্যবহার করে Value access করা যায়।

**Syntax:**

```python
dictionary[tuple_key]
```

**Example:**

```python
student = {
    ("Masum", 9): "CSE",
    ("Rahim", 8): "EEE",
    ("Karim", 7): "BBA"
}

print(student[("Masum", 9)])
print(student[("Rahim", 8)])
```

**Output:**

```text
CSE
EEE
```

এখানে সম্পূর্ণ Tuple ব্যবহার করে Dictionary-এর Value access করা হয়েছে।

**Important:** Key হিসেবে ব্যবহৃত Tuple-এর elements এবং order একই হতে হবে।

---

## 4. Adding Items Using Tuple Keys

Tuple Key ব্যবহার করে Dictionary-তে নতুন Item যোগ করা যায়।

**Example:**

```python
students = {}

students[("Masum", 9)] = "CSE"
students[("Rahim", 8)] = "EEE"

print(students)
```

**Output:**

```text
{('Masum', 9): 'CSE', ('Rahim', 8): 'EEE'}
```

এখানে:

- প্রথম Tuple Key-এর Value হলো `"CSE"`।
- দ্বিতীয় Tuple Key-এর Value হলো `"EEE"`।

---

## 5. Updating Values Using Tuple Keys

Tuple Key ব্যবহার করে Dictionary-এর existing Value update করা যায়।

**Example:**

```python
student = {
    ("Masum", 9): "CSE",
    ("Rahim", 8): "EEE"
}

student[("Masum", 9)] = "Computer Science"

print(student)
```

**Output:**

```text
{('Masum', 9): 'Computer Science', ('Rahim', 8): 'EEE'}
```

এখানে `"Masum"`-এর corresponding Value `"CSE"` থেকে `"Computer Science"` করা হয়েছে।

---

## 6. Using Tuples with Multiple Values as Keys

একটি Tuple-এর মধ্যে একাধিক Value রেখে সেগুলোকে একটি Dictionary Key হিসেবে ব্যবহার করা যায়।

**Example:**

```python
marks = {
    ("CSE", "Python"): 85,
    ("CSE", "Java"): 90,
    ("EEE", "Circuit"): 80
}

print(marks[("CSE", "Python")])
print(marks[("CSE", "Java")])
```

**Output:**

```text
85
90
```

এখানে Department এবং Subject একসাথে Tuple Key হিসেবে ব্যবহার করা হয়েছে।

---

## 7. Why Lists Cannot Be Used as Dictionary Keys

List Mutable হওয়ায় List-কে সরাসরি Dictionary Key হিসেবে ব্যবহার করা যায় না।

অন্যদিকে, উপযুক্ত elements থাকলে Tuple Dictionary Key হিসেবে ব্যবহার করা যায়।

**Example 1: Using a List as a Key**

```python
data = {
    [10, 20]: "Numbers"
}

print(data)
```

**Output:**

```text
TypeError: unhashable type: 'list'
```

এখানে List-কে Dictionary Key হিসেবে ব্যবহার করায় `TypeError` হয়েছে।

**Example 2: Using a Tuple as a Key**

```python
data = {
    (10, 20): "Numbers"
}

print(data)
```

**Output:**

```text
{(10, 20): 'Numbers'}
```

এখানে Tuple Key হিসেবে সফলভাবে কাজ করছে।

---

## 8. Important: Tuples Containing Mutable Elements

Tuple-এর ভিতরে List, Dictionary বা Set-এর মতো Unhashable elements থাকলে সেই Tuple Dictionary Key হিসেবে ব্যবহার করা যায় না।

**Example:**

```python
data = {
    ([10, 20], 30): "Numbers"
}
```

**Output:**

```text
TypeError: unhashable type: 'list'
```

এখানে Tuple-এর ভিতরে একটি List রয়েছে। তাই পুরো Tuple-টি Hashable নয়।

**Correct Example:**

```python
data = {
    ((10, 20), 30): "Numbers"
}

print(data)
```

**Output:**

```text
{((10, 20), 30): 'Numbers'}
```

এখানে inner Tuple-এর elements Hashable হওয়ায় পুরো Tuple-টি Dictionary Key হিসেবে ব্যবহার করা যাচ্ছে।

---

## 9. Real-Life Example

ধরো, একটি University-তে বিভিন্ন Department-এর শিক্ষার্থীদের Subject অনুযায়ী Marks সংরক্ষণ করতে হবে।

এক্ষেত্রে Department এবং Student ID একসাথে Tuple Key হিসেবে ব্যবহার করা যায়।

**Example:**

```python
student_marks = {
    ("CSE", 101): 85,
    ("CSE", 102): 90,
    ("EEE", 201): 88
}

print("Student 101:", student_marks[("CSE", 101)])
print("Student 102:", student_marks[("CSE", 102)])
print("Student 201:", student_marks[("EEE", 201)])
```

**Output:**

```text
Student 101: 85
Student 102: 90
Student 201: 88
```

এখানে:

- `"CSE"` এবং `101` মিলে প্রথম Tuple Key তৈরি হয়েছে।
- `"CSE"` এবং `102` মিলে দ্বিতীয় Tuple Key তৈরি হয়েছে।
- `"EEE"` এবং `201` মিলে তৃতীয় Tuple Key তৈরি হয়েছে।

এভাবে একাধিক তথ্য ব্যবহার করে Dictionary Key তৈরি করা যায়।

---

## 10. Important Points to Remember

1. Tuple-কে Dictionary Key হিসেবে ব্যবহার করা যায়।
2. Dictionary Key অবশ্যই Hashable হতে হয়।
3. Tuple Immutable হওয়ায় এটি সাধারণত Hashable।
4. Tuple-এর সব elements Hashable হতে হবে।
5. Tuple-এর ভিতরে List থাকলে সেটি Dictionary Key হিসেবে ব্যবহার করা যায় না।
6. Tuple Key ব্যবহার করে Dictionary Value access করা যায়।
7. Tuple Key ব্যবহার করে নতুন Item যোগ এবং existing Value update করা যায়।
8. List Mutable হওয়ায় List-কে Dictionary Key হিসেবে ব্যবহার করা যায় না।
9. Tuple Key-এর ক্ষেত্রে elements এবং তাদের order গুরুত্বপূর্ণ।
10. Dictionary-তে একই Key পুনরায় ব্যবহার করলে আগের Value update হয়।

---

## 11. Common Beginner Mistakes

### Mistake 1: Using a List as a Dictionary Key

```python
data = {
    [1, 2]: "Python"
}
```

**Output:**

```text
TypeError: unhashable type: 'list'
```

List Mutable হওয়ায় এটিকে Dictionary Key হিসেবে ব্যবহার করা যায় না।

### Mistake 2: Using a Tuple Containing a List

```python
data = {
    (1, [2, 3]): "Python"
}
```

**Output:**

```text
TypeError: unhashable type: 'list'
```

Tuple-এর ভিতরে List থাকায় পুরো Tuple-টি Unhashable হয়েছে।

### Mistake 3: Using the Wrong Tuple Key

```python
student = {
    ("Masum", 101): "CSE"
}

print(student[("Masum", 102)])
```

**Output:**

```text
KeyError: ('Masum', 102)
```

এখানে Dictionary-তে `("Masum", 102)` Key নেই।

তাই `KeyError` হয়েছে।

---

## 12. Practice Exercises

### Exercise 1

Tuple Key ব্যবহার করে একটি Dictionary তৈরি করো।

**Solution:**

```python
data = {
    (10, 20): "Python",
    (30, 40): "Java"
}

print(data)
```

**Output:**

```text
{(10, 20): 'Python', (30, 40): 'Java'}
```

### Exercise 2

নিচের Dictionary থেকে `"CSE"` print করো।

```python
student = {
    ("Masum", 101): "CSE",
    ("Rahim", 102): "EEE"
}
```

**Solution:**

```python
print(student[("Masum", 101)])
```

**Output:**

```text
CSE
```

### Exercise 3

Tuple Key ব্যবহার করে নতুন Item যোগ করো।

```python
students = {
    ("Masum", 101): "CSE"
}
```

**Solution:**

```python
students[("Rahim", 102)] = "EEE"

print(students)
```

**Output:**

```text
{('Masum', 101): 'CSE', ('Rahim', 102): 'EEE'}
```

### Exercise 4

নিচের code-এ Error হবে কি না?

```python
data = {
    (10, 20): "Numbers"
}

print(data[(10, 20)])
```

**Solution:**

```text
Numbers
```

কোনো Error হবে না। কারণ Tuple-টি Hashable।

### Exercise 5

নিচের code-এ Error হওয়ার কারণ কী?

```python
data = {
    ([10, 20], 30): "Numbers"
}
```

**Solution:**

```text
TypeError: unhashable type: 'list'
```

Tuple-এর ভিতরে List থাকায় পুরো Tuple-টি Hashable নয়।

### Exercise 6

নিচের code-এর Output কী হবে?

```python
data = {
    ("Python", 1): "Basic"
}

data[("Python", 1)] = "Advanced"

print(data)
```

**Solution:**

```text
{('Python', 1): 'Advanced'}
```

এখানে একই Tuple Key ব্যবহার করে Value update করা হয়েছে।

---

## 13. Chapter Summary

এই topic-এ আমরা Python-এ Tuple-কে Dictionary Key হিসেবে ব্যবহার করা শিখেছি।

- Tuple Dictionary Key হিসেবে ব্যবহার করা যায়।
- Dictionary Key অবশ্যই Hashable হতে হয়।
- Tuple-এর সব elements Hashable হতে হবে।
- Tuple Key দিয়ে Dictionary Value access করা যায়।
- Tuple Key দিয়ে নতুন Item যোগ এবং Value update করা যায়।
- List সরাসরি Dictionary Key হিসেবে ব্যবহার করা যায় না।

Tuple Key ব্যবহার করে একাধিক তথ্যকে একসাথে একটি Dictionary Key হিসেবে সংরক্ষণ করা যায়।

---

## 14. Self-Assessment Checklist

নিজে যাচাই করো:

- [ ] Tuple-কে Dictionary Key হিসেবে ব্যবহার করতে পারি।
- [ ] Hashable কী তা বুঝতে পেরেছি।
- [ ] Tuple Key দিয়ে Value access করতে পারি।
- [ ] Tuple Key দিয়ে নতুন Item যোগ করতে পারি।
- [ ] Tuple Key দিয়ে Value update করতে পারি।
- [ ] কেন List Dictionary Key হতে পারে না তা বুঝতে পেরেছি।
- [ ] Tuple-এর ভিতরে List থাকলে কেন Error হয় তা বুঝতে পেরেছি।
- [ ] Tuple Key ব্যবহার করে ছোট Program লিখতে পারি।

---

## 15. Next Topic

**41. Tuple vs List in Python**

পরবর্তী topic-এ আমরা Tuple এবং List-এর মধ্যে পার্থক্য, তাদের বৈশিষ্ট্য, সুবিধা এবং কখন কোনটি ব্যবহার করা উচিত তা বিস্তারিত শিখব।