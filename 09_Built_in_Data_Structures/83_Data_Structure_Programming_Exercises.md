# 83. Data Structure Programming Exercises in Python

## 1. Introduction

Programming Exercises হলো Python-এর বিভিন্ন concept ব্যবহার করে বাস্তব সমস্যার সমাধান করার practice।

এই topic-এ আমরা List, Tuple, Set এবং Dictionary ব্যবহার করে বিভিন্ন programming problems solve করব।

প্রতিটি problem-এর সঙ্গে থাকবে:
- Problem Description
- Python Code
- Output
- Explanation

---

## 2. List Programming Exercises

### Exercise 1: Find the Sum of List Elements

**Problem:** একটি List-এর সব Number-এর Sum বের করো।

**Code:**

```python
numbers = [10, 20, 30, 40, 50]

total = sum(numbers)

print("Total:", total)
```

**Output:**

```text
Total: 150
```

**Explanation:**

`sum()` function List-এর সব Number যোগ করে মোট Sum return করে।

### Exercise 2: Find the Largest and Smallest Number

**Problem:** একটি List থেকে সবচেয়ে বড় এবং ছোট Number বের করো।

**Code:**

```python
numbers = [25, 10, 45, 5, 30]

print("Largest:", max(numbers))
print("Smallest:", min(numbers))
```

**Output:**

```text
Largest: 45
Smallest: 5
```

**Explanation:**

- `max()` সবচেয়ে বড় value return করে।
- `min()` সবচেয়ে ছোট value return করে।

### Exercise 3: Count Even and Odd Numbers

**Problem:** একটি List-এ কতগুলো Even এবং Odd Number আছে তা বের করো।

**Code:**

```python
numbers = [1, 2, 3, 4, 5, 6, 7, 8]

even_count = 0
odd_count = 0

for number in numbers:
    if number % 2 == 0:
        even_count += 1
    else:
        odd_count += 1

print("Even:", even_count)
print("Odd:", odd_count)
```

**Output:**

```text
Even: 4
Odd: 4
```

**Explanation:**

- কোনো Number 2 দিয়ে ভাগ করলে ভাগশেষ 0 হলে সেটি Even।
- অন্যথায় সেটি Odd।

### Exercise 4: Reverse a List

**Problem:** একটি List-এর elements reverse করো।

**Code:**

```python
numbers = [10, 20, 30, 40, 50]

numbers.reverse()

print(numbers)
```

**Output:**

```text
[50, 40, 30, 20, 10]
```

**Explanation:**

`reverse()` method original List-এর order পরিবর্তন করে।

### Exercise 5: Remove Duplicate Values

**Problem:** একটি List থেকে duplicate values বাদ দাও।

**Code:**

```python
numbers = [10, 20, 10, 30, 20, 40]

result = list(dict.fromkeys(numbers))

print(result)
```

**Output:**

```text
[10, 20, 30, 40]
```

**Explanation:**

`dict.fromkeys()` প্রতিটি unique value-কে Dictionary-এর Key হিসেবে রাখে। এরপর `list()` দিয়ে আবার List তৈরি করা হয়েছে।

এভাবে original order বজায় রেখে duplicate বাদ দেওয়া যায়।

### Exercise 6: Find the Second Largest Number

**Problem:** একটি List থেকে দ্বিতীয় বৃহত্তম unique Number বের করো।

**Code:**

```python
numbers = [10, 40, 20, 50, 40, 30]

unique_numbers = sorted(set(numbers))

if len(unique_numbers) >= 2:
    print("Second Largest:", unique_numbers[-2])
else:
    print("Not Enough Unique Values")
```

**Output:**

```text
Second Largest: 40
```

**Explanation:**

1. `set()` duplicate values বাদ দেয়।
2. `sorted()` Number-গুলো ছোট থেকে বড় সাজায়।
3. `[-2]` দ্বিতীয় বৃহত্তম Number return করে।

### Exercise 7: Separate Positive and Negative Numbers

**Problem:** একটি List থেকে Positive এবং Negative Numbers আলাদা করো।

**Code:**

```python
numbers = [-5, 10, -3, 8, 0, -2, 15]

positive = []
negative = []

for number in numbers:
    if number > 0:
        positive.append(number)
    elif number < 0:
        negative.append(number)

print("Positive:", positive)
print("Negative:", negative)
```

**Output:**

```text
Positive: [10, 8, 15]
Negative: [-5, -3, -2]
```

**Explanation:**

Loop ব্যবহার করে প্রতিটি Number পরীক্ষা করে আলাদা List-এ রাখা হয়েছে। এখানে 0 কোনো Positive বা Negative Number নয়।

### Exercise 8: Find Common Elements Between Two Lists

**Problem:** দুটি List-এর মধ্যে common elements বের করো।

**Code:**

```python
a = [10, 20, 30, 40]
b = [30, 40, 50, 60]

common = list(set(a) & set(b))

print(common)
```

**Output (order may vary):**

```text
[40, 30]
```

**Explanation:**

`&` operator Set-এর Intersection বের করে। অর্থাৎ দুটি List-এর common values পাওয়া যায়।

### Exercise 9: Sort a List Without Changing the Original

**Problem:** Original List পরিবর্তন না করে নতুন sorted List তৈরি করো।

**Code:**

```python
numbers = [40, 10, 30, 20]

sorted_numbers = sorted(numbers)

print("Original:", numbers)
print("Sorted:", sorted_numbers)
```

**Output:**

```text
Original: [40, 10, 30, 20]
Sorted: [10, 20, 30, 40]
```

**Explanation:**

`sorted()` নতুন sorted List return করে। Original List অপরিবর্তিত থাকে।

### Exercise 10: Find the Frequency of Each Element

**Problem:** একটি List-এর প্রতিটি element কতবার এসেছে তা বের করো।

**Code:**

```python
numbers = [10, 20, 10, 30, 20, 10]

for number in set(numbers):
    print(number, ":", numbers.count(number))
```

**Possible Output:**

```text
10 : 3
20 : 2
30 : 1
```

**Explanation:**

- `set()` unique values দেয়।
- `count()` প্রতিটি value কতবার এসেছে তা গণনা করে।

---

## 3. Tuple Programming Exercises

### Exercise 11: Find the Sum of Tuple Elements

**Problem:** একটি Tuple-এর সব Number-এর Sum বের করো।

**Code:**

```python
numbers = (10, 20, 30, 40)

print("Sum:", sum(numbers))
```

**Output:**

```text
Sum: 100
```

**Explanation:**

`sum()` Tuple-এর সব Number যোগ করে।

### Exercise 12: Find the Maximum and Minimum

**Problem:** একটি Tuple-এর সবচেয়ে বড় এবং ছোট Number বের করো।

**Code:**

```python
numbers = (25, 10, 45, 5, 30)

print("Maximum:", max(numbers))
print("Minimum:", min(numbers))
```

**Output:**

```text
Maximum: 45
Minimum: 5
```

### Exercise 13: Count an Element in a Tuple

**Problem:** একটি Tuple-এ নির্দিষ্ট Number কতবার এসেছে তা বের করো।

**Code:**

```python
numbers = (10, 20, 10, 30, 10, 40)

print("Count:", numbers.count(10))
```

**Output:**

```text
Count: 3
```

**Explanation:**

`count()` method নির্দিষ্ট element-এর occurrence count করে।

### Exercise 14: Convert Tuple into List

**Problem:** একটি Tuple-কে List-এ convert করো।

**Code:**

```python
numbers = (10, 20, 30)

result = list(numbers)

print(result)
```

**Output:**

```text
[10, 20, 30]
```

### Exercise 15: Swap Two Variables Using Tuple

**Problem:** Tuple Unpacking ব্যবহার করে দুটি variable-এর value swap করো।

**Code:**

```python
a = 10
b = 20

a, b = b, a

print("a:", a)
print("b:", b)
```

**Output:**

```text
a: 20
b: 10
```

**Explanation:**

Python-এ Tuple Unpacking ব্যবহার করে সহজেই দুটি variable-এর value exchange করা যায়।

---

## 4. Set Programming Exercises

### Exercise 16: Remove Duplicates from a List

**Problem:** একটি List থেকে duplicate values বাদ দিয়ে Set তৈরি করো।

**Code:**

```python
numbers = [10, 20, 10, 30, 20, 40]

unique_numbers = set(numbers)

print(unique_numbers)
```

**Output (order may vary):**

```text
{10, 20, 30, 40}
```

### Exercise 17: Find Union of Two Sets

**Problem:** দুটি Set-এর সব unique elements বের করো।

**Code:**

```python
a = {1, 2, 3}
b = {3, 4, 5}

result = a.union(b)

print(result)
```

**Output (order may vary):**

```text
{1, 2, 3, 4, 5}
```

### Exercise 18: Find Common Elements

**Problem:** দুটি Set-এর common elements বের করো।

**Code:**

```python
a = {10, 20, 30, 40}
b = {30, 40, 50, 60}

result = a.intersection(b)

print(result)
```

**Output (order may vary):**

```text
{30, 40}
```

### Exercise 19: Find Difference Between Two Sets

**Problem:** প্রথম Set-এ আছে কিন্তু দ্বিতীয় Set-এ নেই এমন elements বের করো।

**Code:**

```python
a = {1, 2, 3, 4}
b = {3, 4, 5}

result = a.difference(b)

print(result)
```

**Output (order may vary):**

```text
{1, 2}
```

### Exercise 20: Find Symmetric Difference

**Problem:** দুটি Set-এর এমন elements বের করো, যেগুলো শুধু একটি Set-এ আছে।

**Code:**

```python
a = {1, 2, 3, 4}
b = {3, 4, 5, 6}

result = a.symmetric_difference(b)

print(result)
```

**Output (order may vary):**

```text
{1, 2, 5, 6}
```

**Explanation:**

Symmetric Difference common elements বাদ দিয়ে বাকি unique elements return করে।

### Exercise 21: Check Subset

**Problem:** একটি Set অন্য Set-এর Subset কি না পরীক্ষা করো।

**Code:**

```python
a = {1, 2}
b = {1, 2, 3, 4}

print(a.issubset(b))
```

**Output:**

```text
True
```

**Explanation:**

Set `a`-এর সব elements Set `b`-তে রয়েছে। তাই `True` return হয়েছে।

### Exercise 22: Find Unique Vowels in a Word

**Problem:** একটি Word-এ কোন কোন unique vowel আছে তা বের করো।

**Code:**

```python
word = "programming"

vowels = set("aeiou")

result = set(word) & vowels

print(result)
```

**Output (order may vary):**

```text
{'a', 'i', 'o'}
```

**Explanation:**

1. `set(word)` Word-এর unique characters তৈরি করে।
2. `set("aeiou")` Vowels-এর Set তৈরি করে।
3. Intersection দিয়ে common vowels বের করা হয়েছে।

---

## 5. Dictionary Programming Exercises

### Exercise 23: Create a Student Dictionary

**Problem:** একজন Student-এর Name, Age এবং Department সংরক্ষণ করে Dictionary তৈরি করো।

**Code:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

print(student)
```

**Output:**

```text
{'name': 'Masum', 'age': 22, 'department': 'CSE'}
```

### Exercise 24: Update Dictionary Values

**Problem:** Dictionary-এর Age এবং CGPA update করো।

**Code:**

```python
student = {
    "name": "Masum",
    "age": 22,
    "cgpa": 3.80
}

student["age"] = 23
student["cgpa"] = 3.95

print(student)
```

**Output:**

```text
{'name': 'Masum', 'age': 23, 'cgpa': 3.95}
```

### Exercise 25: Find the Sum of Dictionary Values

**Problem:** একটি Dictionary-এর সব Numeric Values-এর Sum বের করো।

**Code:**

```python
marks = {
    "AI": 85,
    "MIS": 90,
    "VLSI": 80
}

total = sum(marks.values())

print("Total Marks:", total)
```

**Output:**

```text
Total Marks: 255
```

**Explanation:**

`values()` Dictionary-এর সব Values return করে। এরপর `sum()` সেগুলোর যোগফল বের করে।

### Exercise 26: Find the Highest Mark

**Problem:** Dictionary থেকে সবচেয়ে বেশি Marks পাওয়া Subject এবং Mark বের করো।

**Code:**

```python
marks = {
    "AI": 85,
    "MIS": 90,
    "VLSI": 80
}

top_subject = max(marks, key=marks.get)

print("Subject:", top_subject)
print("Marks:", marks[top_subject])
```

**Output:**

```text
Subject: MIS
Marks: 90
```

**Explanation:**

`max()`-এর `key=marks.get` ব্যবহার করে Values অনুযায়ী সর্বোচ্চ Key বের করা হয়েছে।

### Exercise 27: Count Character Frequency

**Problem:** একটি String-এর প্রতিটি Character কতবার এসেছে তা Dictionary-তে সংরক্ষণ করো।

**Code:**

```python
text = "banana"

frequency = {}

for char in text:
    frequency[char] = frequency.get(char, 0) + 1

print(frequency)
```

**Output:**

```text
{'b': 1, 'a': 3, 'n': 2}
```

**Explanation:**

- `get(char, 0)` Character-এর আগের count বের করে।
- এরপর 1 যোগ করে Dictionary-তে update করা হয়েছে।

### Exercise 28: Merge Two Dictionaries

**Problem:** দুটি Dictionary merge করে একটি Dictionary তৈরি করো।

**Code:**

```python
a = {"name": "Masum", "age": 22}
b = {"department": "CSE", "cgpa": 3.95}

result = a | b

print(result)
```

**Output:**

```text
{'name': 'Masum', 'age': 22, 'department': 'CSE', 'cgpa': 3.95}
```

**Explanation:**

Python 3.9+ এ `|` operator দিয়ে দুটি Dictionary merge করা যায়।

### Exercise 29: Filter Dictionary Values

**Problem:** শুধু 80 বা তার বেশি Marks পাওয়া Subjects বের করো।

**Code:**

```python
marks = {
    "AI": 85,
    "MIS": 70,
    "VLSI": 90,
    "Math": 75
}

result = {
    subject: mark
    for subject, mark in marks.items()
    if mark >= 80
}

print(result)
```

**Output:**

```text
{'AI': 85, 'VLSI': 90}
```

### Exercise 30: Sort Dictionary by Values

**Problem:** Marks অনুযায়ী Dictionary-এর items ছোট থেকে বড় সাজাও।

**Code:**

```python
marks = {
    "AI": 85,
    "MIS": 90,
    "VLSI": 80
}

result = dict(
    sorted(marks.items(), key=lambda item: item[1])
)

print(result)
```

**Output:**

```text
{'VLSI': 80, 'AI': 85, 'MIS': 90}
```

**Explanation:**

1. `items()` Key-Value Pairs দেয়।
2. `sorted()` Value অনুযায়ী সাজায়।
3. `dict()` আবার Dictionary তৈরি করে।

---

## 6. Mixed Data Structure Programming Exercises

### Exercise 31: Calculate Student Average Marks

**Problem:** Nested Dictionary ব্যবহার করে একজন Student-এর Average Marks বের করো।

**Code:**

```python
student = {
    "name": "Masum",
    "marks": {
        "AI": 85,
        "MIS": 90,
        "VLSI": 80
    }
}

marks = student["marks"].values()

average = sum(marks) / len(marks)

print("Name:", student["name"])
print("Average:", average)
```

**Output:**

```text
Name: Masum
Average: 85.0
```

**Explanation:**

Nested Dictionary থেকে Marks নেওয়া হয়েছে। এরপর Sum-কে মোট Subject সংখ্যা দিয়ে ভাগ করে Average বের করা হয়েছে।

### Exercise 32: Find Students with Passing Marks

**Problem:** Nested Dictionary থেকে যেসব Student 40 বা তার বেশি Marks পেয়েছে তাদের Name বের করো।

**Code:**

```python
students = {
    "Masum": 85,
    "Rahim": 35,
    "Karim": 60,
    "Hasan": 30
}

passed = []

for name, mark in students.items():
    if mark >= 40:
        passed.append(name)

print(passed)
```

**Output:**

```text
['Masum', 'Karim']
```

### Exercise 33: Create a Word Frequency Counter

**Problem:** একটি Sentence-এর প্রতিটি Word কতবার এসেছে তা Dictionary-তে সংরক্ষণ করো।

**Code:**

```python
sentence = "python is easy and python is powerful"

words = sentence.split()

frequency = {}

for word in words:
    frequency[word] = frequency.get(word, 0) + 1

print(frequency)
```

**Output:**

```text
{'python': 2, 'is': 2, 'easy': 1, 'and': 1, 'powerful': 1}
```

### Exercise 34: Find Common Students in Two Classes

**Problem:** দুটি Class-এর মধ্যে Common Students বের করো।

**Code:**

```python
class_a = {"Masum", "Rahim", "Karim"}
class_b = {"Rahim", "Karim", "Hasan"}

common_students = class_a & class_b

print(common_students)
```

**Output (order may vary):**

```text
{'Rahim', 'Karim'}
```

### Exercise 35: Store Multiple Students' Information

**Problem:** List এবং Dictionary ব্যবহার করে একাধিক Student-এর Information সংরক্ষণ করো।

**Code:**

```python
students = [
    {"name": "Masum", "cgpa": 3.95},
    {"name": "Rahim", "cgpa": 3.80},
    {"name": "Karim", "cgpa": 3.70}
]

for student in students:
    print(student["name"], student["cgpa"])
```

**Output:**

```text
Masum 3.95
Rahim 3.8
Karim 3.7
```

### Exercise 36: Simple Shopping Cart

**Problem:** Dictionary ব্যবহার করে একটি Shopping Cart তৈরি করো এবং Total Price বের করো।

**Code:**

```python
cart = {
    "Pen": 10,
    "Book": 100,
    "Bag": 500
}

total = sum(cart.values())

print("Shopping Cart:", cart)
print("Total Price:", total)
```

**Output:**

```text
Shopping Cart: {'Pen': 10, 'Book': 100, 'Bag': 500}
Total Price: 610
```

**Explanation:**

Dictionary-এর প্রতিটি Value হলো একটি Product-এর Price। `sum()` ব্যবহার করে Total Price বের করা হয়েছে।

---

## 7. Important Points to Remember

1. `sum()` দিয়ে Numeric Collection-এর যোগফল বের করা যায়।
2. `max()` এবং `min()` দিয়ে সর্বোচ্চ ও সর্বনিম্ন Value পাওয়া যায়।
3. `count()` দিয়ে কোনো Element-এর Frequency বের করা যায়।
4. `sorted()` নতুন Sorted List return করে।
5. `reverse()` original List-এর order পরিবর্তন করে।
6. `set()` দিয়ে Duplicate Values বাদ দেওয়া যায়।
7. Set-এর `union()` দিয়ে দুটি Set একত্র করা যায়।
8. `intersection()` দিয়ে Common Elements পাওয়া যায়।
9. `difference()` দিয়ে প্রথম Set-এর non-common Elements পাওয়া যায়।
10. `symmetric_difference()` দিয়ে দুই Set-এর আলাদা Elements পাওয়া যায়।
11. Dictionary-এর `values()` দিয়ে সব Values পাওয়া যায়।
12. `items()` দিয়ে Key-Value Pairs পাওয়া যায়।
13. Dictionary Comprehension দিয়ে নতুন Dictionary তৈরি করা যায়।
14. Nested Data Structures দিয়ে Complex Data সংরক্ষণ করা যায়।
15. Problem অনুযায়ী সঠিক Data Structure নির্বাচন করা গুরুত্বপূর্ণ।

---

## 8. Common Beginner Mistakes

### Mistake 1: Using sort() Instead of sorted()

```python
numbers = [30, 10, 20]

result = numbers.sort()

print(result)
```

**Output:**

```text
None
```

**Explanation:**

`sort()` original List পরিবর্তন করে এবং `None` return করে।

**Correct Way:**

```python
numbers = [30, 10, 20]

numbers.sort()

print(numbers)
```

**Output:**

```text
[10, 20, 30]
```

### Mistake 2: Forgetting Dictionary Values

```python
marks = {"AI": 85, "MIS": 90}

print(sum(marks))
```

**Output:**

```text
TypeError
```

**Explanation:**

Dictionary সরাসরি iterate করলে Key পাওয়া যায়। এখানে String Keys যোগ করার চেষ্টা হচ্ছে।

**Correct Way:**

```python
print(sum(marks.values()))
```

**Output:**

```text
175
```

### Mistake 3: Confusing List append() and extend()

```python
numbers = [1, 2]

numbers.append([3, 4])

print(numbers)
```

**Output:**

```text
[1, 2, [3, 4]]
```

**Explanation:**

`append()` পুরো List-কে একটি Element হিসেবে যোগ করে।

### Mistake 4: Assuming Set Order

```python
numbers = {30, 10, 20}

print(numbers)
```

**Explanation:**

Set-এর elements-এর নির্দিষ্ট positional order নেই। তাই নির্দিষ্ট output order ধরে নেওয়া উচিত নয়।

---

## 9. Additional Practice Problems

নিচের Problems-গুলো নিজে solve করার চেষ্টা করো।

### Problem 1: Find All Numbers Greater Than 50

```python
numbers = [20, 60, 40, 80, 30, 90]

# Create a new list containing numbers greater than 50.
```

**Solution:**

```python
numbers = [20, 60, 40, 80, 30, 90]

result = [x for x in numbers if x > 50]

print(result)
```

**Output:**

```text
[60, 80, 90]
```

### Problem 2: Find the Average of a Tuple

```python
numbers = (10, 20, 30, 40, 50)

# Calculate the average.
```

**Solution:**

```python
numbers = (10, 20, 30, 40, 50)

average = sum(numbers) / len(numbers)

print(average)
```

**Output:**

```text
30.0
```

### Problem 3: Find Unique Characters

```python
text = "programming"

# Find all unique characters.
```

**Solution:**

```python
text = "programming"

result = set(text)

print(result)
```

**Output (order may vary):**

```text
{'p', 'r', 'o', 'g', 'a', 'm', 'i', 'n'}
```

### Problem 4: Find the Student with Highest CGPA

```python
students = {
    "Masum": 3.95,
    "Rahim": 3.80,
    "Karim": 3.90
}

# Find the student with the highest CGPA.
```

**Solution:**

```python
top_student = max(students, key=students.get)

print(top_student)
print(students[top_student])
```

**Output:**

```text
Masum
3.95
```

### Problem 5: Count Even Numbers

```python
numbers = [10, 15, 20, 25, 30, 35]

# Count the even numbers.
```

**Solution:**

```python
numbers = [10, 15, 20, 25, 30, 35]

count = sum(1 for x in numbers if x % 2 == 0)

print(count)
```

**Output:**

```text
3
```

### Problem 6: Merge Two Lists Without Duplicates

```python
a = [1, 2, 3]
b = [3, 4, 5]

# Merge the lists and remove duplicates.
```

**Solution:**

```python
a = [1, 2, 3]
b = [3, 4, 5]

result = list(dict.fromkeys(a + b))

print(result)
```

**Output:**

```text
[1, 2, 3, 4, 5]
```

### Problem 7: Find the Total Marks of Each Student

```python
students = {
    "Masum": [80, 85, 90],
    "Rahim": [70, 75, 80]
}

# Calculate the total marks of each student.
```

**Solution:**

```python
for name, marks in students.items():
    print(name, ":", sum(marks))
```

**Output:**

```text
Masum : 255
Rahim : 225
```

### Problem 8: Create a Dictionary from Two Lists

```python
names = ["Masum", "Rahim", "Karim"]
marks = [85, 90, 80]

# Create a dictionary using these lists.
```

**Solution:**

```python
result = dict(zip(names, marks))

print(result)
```

**Output:**

```text
{'Masum': 85, 'Rahim': 90, 'Karim': 80}
```

---

## 10. Chapter Summary

এই topic-এ আমরা Python-এর চারটি Built-in Data Structures ব্যবহার করে মোট 36টি programming exercises এবং 8টি additional practice problems solve করেছি।

আমরা শিখেছি:

- List-এর Sum, Maximum, Minimum এবং Sorting।
- Even ও Odd Number আলাদা করা।
- Duplicate Removal এবং Frequency Counting।
- Tuple-এর বিভিন্ন Operations।
- Tuple Unpacking দিয়ে Variable Swap।
- Set Union, Intersection, Difference এবং Subset।
- Dictionary Update, Merge এবং Filtering।
- Character ও Word Frequency Counting।
- Nested Data Structure ব্যবহার।
- Student Information এবং Shopping Cart-এর মতো practical problems।

---

## 11. Self-Assessment Checklist

নিজে যাচাই করো:

- [ ] List-এর Sum, Maximum এবং Minimum বের করতে পারি।
- [ ] Even ও Odd Numbers আলাদা করতে পারি।
- [ ] Duplicate Values remove করতে পারি।
- [ ] Second Largest Number বের করতে পারি।
- [ ] Tuple-এর বিভিন্ন operations করতে পারি।
- [ ] Tuple Unpacking ব্যবহার করে variable swap করতে পারি।
- [ ] Set-এর Union, Intersection ও Difference করতে পারি।
- [ ] Dictionary-এর Values থেকে Sum বের করতে পারি।
- [ ] Dictionary দিয়ে Frequency Counter তৈরি করতে পারি।
- [ ] Dictionary Sorting ও Filtering করতে পারি।
- [ ] Nested Data Structures ব্যবহার করে problem solve করতে পারি।
- [ ] বাস্তব সমস্যায় সঠিক Data Structure নির্বাচন করতে পারি।

---

## 12. Next Topic

**84. Chapter Review and Self-Assessment**

পরবর্তী topic-এ Chapter 09-এর List, Tuple, Set এবং Dictionary-এর সব গুরুত্বপূর্ণ concepts একসাথে review করব। পাশাপাশি নিজের learning progress যাচাই করার জন্য final self-assessment থাকবে।