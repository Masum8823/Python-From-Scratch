# 82. Data Structure Output Prediction Exercises in Python

## 1. Introduction

Output Prediction হলো কোনো Python code execute করার আগেই তার output কী হবে তা নির্ধারণ করা।

এটি Python-এর Data Structures ভালোভাবে বোঝার এবং logical thinking বাড়ানোর জন্য গুরুত্বপূর্ণ।

এই topic-এ আমরা List, Tuple, Set এবং Dictionary নিয়ে বিভিন্ন output prediction problem সমাধান করব।

---

## 2. List Output Prediction

### Question 1: Basic List Access

```python
numbers = [10, 20, 30, 40]

print(numbers[0])
print(numbers[2])
print(numbers[-1])
```

**Output:**

```text
10
30
40
```

**Explanation:**

- `numbers[0]` প্রথম element।
- `numbers[2]` তৃতীয় element।
- `numbers[-1]` শেষ element।

### Question 2: List Slicing

```python
numbers = [10, 20, 30, 40, 50]

print(numbers[1:4])
print(numbers[:3])
print(numbers[::2])
```

**Output:**

```text
[20, 30, 40]
[10, 20, 30]
[10, 30, 50]
```

**Explanation:**

- `[1:4]` index 1 থেকে 3 পর্যন্ত।
- `[:3]` প্রথম তিনটি element।
- `[::2]` প্রতি দুই ধাপ পর একটি element।

### Question 3: List Modification

```python
numbers = [10, 20, 30]

numbers.append(40)
numbers.insert(1, 15)
numbers.remove(30)

print(numbers)
```

**Output:**

```text
[10, 15, 20, 40]
```

**Explanation:**

- `append(40)` শেষে 40 যোগ করে।
- `insert(1, 15)` index 1-এ 15 যোগ করে।
- `remove(30)` 30 মুছে দেয়।

### Question 4: List Assignment

```python
numbers = [10, 20, 30]

numbers[1] = 100

print(numbers)
```

**Output:**

```text
[10, 100, 30]
```

**Explanation:**

Index 1-এর value পরিবর্তন করে 100 করা হয়েছে।

### Question 5: List Comprehension

```python
numbers = [1, 2, 3, 4, 5]

result = [x * 2 for x in numbers if x % 2 == 0]

print(result)
```

**Output:**

```text
[4, 8]
```

**Explanation:**

শুধু Even Numbers নেওয়া হয়েছে এবং প্রতিটি সংখ্যাকে 2 দিয়ে গুণ করা হয়েছে।

### Question 6: List Copy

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

`copy()` একটি আলাদা Shallow Copy তৈরি করেছে। তাই নতুন List-এ element যোগ করলেও original List পরিবর্তন হয়নি।

### Question 7: Nested List

```python
students = [
    ["Masum", 22],
    ["Rahim", 23]
]

print(students[0][0])
print(students[1][1])
```

**Output:**

```text
Masum
23
```

**Explanation:**

- `students[0][0]` প্রথম Student-এর Name।
- `students[1][1]` দ্বিতীয় Student-এর Age।

---

## 3. Tuple Output Prediction

### Question 8: Basic Tuple Access

```python
numbers = (10, 20, 30, 40)

print(numbers[0])
print(numbers[-1])
print(numbers[1:3])
```

**Output:**

```text
10
40
(20, 30)
```

**Explanation:**

Tuple-এর indexing এবং slicing List-এর মতোই কাজ করে।

### Question 9: Tuple Concatenation

```python
a = (10, 20)
b = (30, 40)

result = a + b

print(result)
```

**Output:**

```text
(10, 20, 30, 40)
```

**Explanation:**

`+` operator দুটি Tuple একসাথে যুক্ত করে নতুন Tuple তৈরি করেছে।

### Question 10: Tuple Repetition

```python
numbers = (1, 2)

result = numbers * 3

print(result)
```

**Output:**

```text
(1, 2, 1, 2, 1, 2)
```

**Explanation:**

`* 3` ব্যবহার করে Tuple-এর elements তিনবার repeat করা হয়েছে।

### Question 11: Tuple Unpacking

```python
student = ("Masum", 22, "CSE")

name, age, department = student

print(name)
print(age)
print(department)
```

**Output:**

```text
Masum
22
CSE
```

**Explanation:**

Tuple-এর প্রতিটি value আলাদা variable-এ assign করা হয়েছে।

### Question 12: Tuple Count and Index

```python
numbers = (10, 20, 10, 30, 10)

print(numbers.count(10))
print(numbers.index(30))
```

**Output:**

```text
3
3
```

**Explanation:**

- `count(10)` মোট তিনবার 10 পেয়েছে।
- `index(30)` 30-এর প্রথম index return করেছে।

### Question 13: Single Element Tuple

```python
a = (10)
b = (10,)

print(type(a))
print(type(b))
```

**Output:**

```text
<class 'int'>
<class 'tuple'>
```

**Explanation:**

একটি Single Element Tuple তৈরি করতে শেষে comma দিতে হয়।

---

## 4. Set Output Prediction

**Note:** Set-এর output order পরিবর্তিত হতে পারে। নিচের output-এ সম্ভাব্য একটি order দেখানো হয়েছে।

### Question 14: Duplicate Values

```python
numbers = {10, 20, 10, 30, 20}

print(numbers)
```

**Output (order may vary):**

```text
{10, 20, 30}
```

**Explanation:**

Set duplicate values রাখে না।

### Question 15: Adding Elements

```python
numbers = {10, 20, 30}

numbers.add(40)
numbers.add(20)

print(numbers)
```

**Output (order may vary):**

```text
{10, 20, 30, 40}
```

**Explanation:**

40 যোগ হয়েছে, কিন্তু 20 আগে থেকেই থাকায় duplicate তৈরি হয়নি।

### Question 16: Removing Elements

```python
numbers = {10, 20, 30, 40}

numbers.remove(20)
numbers.discard(50)

print(numbers)
```

**Output (order may vary):**

```text
{10, 30, 40}
```

**Explanation:**

- `remove(20)` 20 মুছে দিয়েছে।
- `discard(50)` কোনো error ছাড়াই কাজ করেছে, কারণ 50 Set-এ ছিল না।

### Question 17: Set Union

```python
a = {1, 2, 3}
b = {3, 4, 5}

print(a | b)
```

**Output (order may vary):**

```text
{1, 2, 3, 4, 5}
```

**Explanation:**

Union দুটি Set-এর সব unique elements একত্র করে।

### Question 18: Set Intersection

```python
a = {1, 2, 3}
b = {2, 3, 4}

print(a & b)
```

**Output (order may vary):**

```text
{2, 3}
```

**Explanation:**

Intersection দুটি Set-এর common elements return করে।

### Question 19: Set Difference

```python
a = {1, 2, 3, 4}
b = {3, 4, 5}

print(a - b)
```

**Output (order may vary):**

```text
{1, 2}
```

**Explanation:**

Difference প্রথম Set-এর এমন elements return করে, যেগুলো দ্বিতীয় Set-এ নেই।

### Question 20: Set Membership

```python
numbers = {10, 20, 30}

print(20 in numbers)
print(50 in numbers)
```

**Output:**

```text
True
False
```

**Explanation:**

- 20 Set-এ আছে, তাই `True`।
- 50 Set-এ নেই, তাই `False`।

---

## 5. Dictionary Output Prediction

### Question 21: Accessing Dictionary Values

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

print(student["name"])
print(student["age"])
```

**Output:**

```text
Masum
22
```

**Explanation:**

Dictionary-এর Key ব্যবহার করে Value access করা হয়েছে।

### Question 22: Adding and Updating Items

```python
student = {
    "name": "Masum",
    "age": 22
}

student["cgpa"] = 3.95
student["age"] = 23

print(student)
```

**Output:**

```text
{'name': 'Masum', 'age': 23, 'cgpa': 3.95}
```

**Explanation:**

- নতুন `"cgpa"` Key যোগ হয়েছে।
- `"age"`-এর Value 22 থেকে 23 হয়েছে।

### Question 23: Removing Dictionary Items

```python
student = {
    "name": "Masum",
    "age": 22,
    "cgpa": 3.95
}

student.pop("age")

print(student)
```

**Output:**

```text
{'name': 'Masum', 'cgpa': 3.95}
```

**Explanation:**

`pop("age")` Dictionary থেকে age Key এবং তার Value সরিয়ে দিয়েছে।

### Question 24: Dictionary get()

```python
student = {
    "name": "Masum",
    "age": 22
}

print(student.get("name"))
print(student.get("cgpa", 0))
```

**Output:**

```text
Masum
0
```

**Explanation:**

- `"name"` পাওয়া গেছে, তাই `"Masum"` return হয়েছে।
- `"cgpa"` পাওয়া যায়নি, তাই default value `0` return হয়েছে।

### Question 25: Dictionary Membership

```python
student = {
    "name": "Masum",
    "age": 22
}

print("name" in student)
print("Masum" in student)
```

**Output:**

```text
True
False
```

**Explanation:**

Dictionary-তে `in` operator Key পরীক্ষা করে, Value নয়।

### Question 26: Dictionary Iteration

```python
student = {
    "name": "Masum",
    "age": 22
}

for key, value in student.items():
    print(key, value)
```

**Output:**

```text
name Masum
age 22
```

**Explanation:**

`items()` প্রতিটি Key-Value Pair দেয়। এখানে Dictionary-এর insertion order অনুযায়ী output এসেছে।

### Question 27: Dictionary Comprehension

```python
numbers = [1, 2, 3, 4]

squares = {x: x ** 2 for x in numbers}

print(squares)
```

**Output:**

```text
{1: 1, 2: 4, 3: 9, 4: 16}
```

**Explanation:**

প্রতিটি Number Key হিসেবে এবং তার Square Value হিসেবে Dictionary-তে সংরক্ষিত হয়েছে।

---

## 6. Mixed Data Structure Output Prediction

### Question 28: List Inside Dictionary

```python
student = {
    "name": "Masum",
    "marks": [80, 85, 90]
}

print(student["marks"][0])
print(student["marks"][2])
```

**Output:**

```text
80
90
```

**Explanation:**

Dictionary-এর `"marks"` Key থেকে List পাওয়া গেছে। এরপর List-এর index ব্যবহার করে marks access করা হয়েছে।

### Question 29: Dictionary Inside List

```python
students = [
    {"name": "Masum", "cgpa": 3.95},
    {"name": "Rahim", "cgpa": 3.80}
]

print(students[0]["name"])
print(students[1]["cgpa"])
```

**Output:**

```text
Masum
3.8
```

**Explanation:**

প্রথমে List-এর index দিয়ে Dictionary নেওয়া হয়েছে। এরপর Dictionary-এর Key দিয়ে Value access করা হয়েছে।

### Question 30: Nested List Modification

```python
numbers = [[10, 20], [30, 40]]

numbers[0][1] = 100

print(numbers)
```

**Output:**

```text
[[10, 100], [30, 40]]
```

**Explanation:**

প্রথম Nested List-এর index 1-এর value পরিবর্তন করে 100 করা হয়েছে।

### Question 31: Dictionary Update with a List

```python
student = {
    "name": "Masum",
    "marks": [80, 85]
}

student["marks"].append(90)

print(student)
```

**Output:**

```text
{'name': 'Masum', 'marks': [80, 85, 90]}
```

**Explanation:**

Dictionary-এর `"marks"` Key-এর List-এ `append()` ব্যবহার করে নতুন mark যোগ করা হয়েছে।

### Question 32: Multiple Data Structures

```python
numbers = [1, 2, 3, 2, 1]

unique_numbers = set(numbers)

result = tuple(sorted(unique_numbers))

print(result)
```

**Output:**

```text
(1, 2, 3)
```

**Explanation:**

1. List থেকে Set তৈরি করে duplicate বাদ দেওয়া হয়েছে।
2. `sorted()` দিয়ে values সাজানো হয়েছে।
3. `tuple()` দিয়ে Tuple তৈরি করা হয়েছে।

---

## 7. Important Points to Remember

1. List indexing শুরু হয় 0 থেকে।
2. Negative indexing দিয়ে শেষের দিক থেকে element access করা যায়।
3. Slicing-এর Stop Index অন্তর্ভুক্ত হয় না।
4. List Mutable, তাই element পরিবর্তন করা যায়।
5. Tuple Immutable, তাই element পরিবর্তন করা যায় না।
6. Single Element Tuple-এর শেষে comma দিতে হয়।
7. Set duplicate values রাখে না।
8. Set-এর output order নির্দিষ্ট নয়।
9. Union unique elements একত্র করে।
10. Intersection common elements return করে।
11. Difference প্রথম Set-এর non-common elements return করে।
12. Dictionary-তে Key ব্যবহার করে Value access করা হয়।
13. Dictionary-তে `in` operator Key পরীক্ষা করে।
14. `get()` missing Key-এর জন্য default value দিতে পারে।
15. Nested Data Structure access করতে একাধিক index বা key ব্যবহার করা যায়।

---

## 8. Common Beginner Mistakes

### Mistake 1: Forgetting Zero-Based Indexing

```python
numbers = [10, 20, 30]

print(numbers[1])
```

**Output:**

```text
20
```

Index 1 হলো দ্বিতীয় element, প্রথম নয়।

### Mistake 2: Forgetting the Tuple Comma

```python
number = (10)

print(type(number))
```

**Output:**

```text
<class 'int'>
```

**Correct Way:**

```python
number = (10,)

print(type(number))
```

**Output:**

```text
<class 'tuple'>
```

### Mistake 3: Expecting Duplicate Values in a Set

```python
numbers = {10, 10, 20}

print(len(numbers))
```

**Output:**

```text
2
```

কারণ Set duplicate values রাখে না।

### Mistake 4: Checking Dictionary Values with in

```python
student = {"name": "Masum"}

print("Masum" in student)
```

**Output:**

```text
False
```

কারণ `in` Dictionary-এর Key পরীক্ষা করে।

### Mistake 5: Confusing append() and extend()

```python
numbers = [10, 20]

numbers.append([30, 40])

print(numbers)
```

**Output:**

```text
[10, 20, [30, 40]]
```

`append()` পুরো List-কে একটি element হিসেবে যোগ করেছে।

---

## 9. Additional Practice Questions

নিচের প্রশ্নগুলো নিজে solve করার চেষ্টা করো। উত্তরগুলো দেওয়া আছে, তবে প্রথমে নিজে output predict করবে।

### Question 1

```python
numbers = [5, 10, 15, 20, 25]

print(numbers[-3:])
print(numbers[::-1])
```

**Answer:**

```text
[15, 20, 25]
[25, 20, 15, 10, 5]
```

### Question 2

```python
numbers = [1, 2, 3]

numbers.extend([4, 5])

print(numbers)
```

**Answer:**

```text
[1, 2, 3, 4, 5]
```

### Question 3

```python
a = (1, 2, 3)
b = (4, 5)

print(a + b)
print(len(a + b))
```

**Answer:**

```text
(1, 2, 3, 4, 5)
5
```

### Question 4

```python
numbers = {1, 2, 3}

numbers.update([3, 4, 5])

print(len(numbers))
```

**Answer:**

```text
5
```

### Question 5

```python
a = {1, 2, 3}
b = {3, 4, 5}

print(a ^ b)
```

**Answer (order may vary):**

```text
{1, 2, 4, 5}
```

### Question 6

```python
student = {
    "name": "Masum",
    "age": 22
}

student.setdefault("cgpa", 3.95)

print(student)
```

**Answer:**

```text
{'name': 'Masum', 'age': 22, 'cgpa': 3.95}
```

### Question 7

```python
numbers = [10, 20, 30]

a = numbers
b = numbers.copy()

a.append(40)
b.append(50)

print(numbers)
print(b)
```

**Answer:**

```text
[10, 20, 30, 40]
[10, 20, 30, 50]
```

### Question 8

```python
student = {
    "name": "Masum",
    "marks": {
        "AI": 90,
        "MIS": 85
    }
}

print(student["marks"]["AI"])
```

**Answer:**

```text
90
```

### Question 9

```python
numbers = [1, 2, 3, 4, 5]

result = [x for x in numbers if x > 2]

print(result)
```

**Answer:**

```text
[3, 4, 5]
```

### Question 10

```python
data = {"a": 10, "b": 20, "c": 30}

print(list(data.keys()))
print(list(data.values()))
```

**Answer:**

```text
['a', 'b', 'c']
[10, 20, 30]
```

---

## 10. Chapter Summary

এই topic-এ আমরা বিভিন্ন Data Structure-এর উপর 32টি Output Prediction Example এবং 10টি Additional Practice Question সমাধান করেছি।

আমরা শিখেছি:

- List indexing, slicing এবং modification।
- List Comprehension ও copying।
- Tuple access, concatenation এবং unpacking।
- Set operations এবং membership checking।
- Dictionary access, update এবং iteration।
- Dictionary Comprehension।
- Nested Data Structure access ও modification।
- Mixed Data Structure operations।
- Common beginner mistakes।

---

## 11. Self-Assessment Checklist

নিজে যাচাই করো:

- [ ] List-এর indexing ও slicing-এর output predict করতে পারি।
- [ ] List methods-এর output বুঝতে পারি।
- [ ] List Comprehension-এর output predict করতে পারি।
- [ ] Tuple indexing ও unpacking বুঝি।
- [ ] Single Element Tuple চিনতে পারি।
- [ ] Set-এর duplicate removal বুঝি।
- [ ] Union, Intersection ও Difference-এর output predict করতে পারি।
- [ ] Dictionary-এর methods-এর output predict করতে পারি।
- [ ] Dictionary Comprehension বুঝি।
- [ ] Nested Data Structure-এর output বের করতে পারি।
- [ ] একাধিক Data Structure একসাথে ব্যবহার করা code বুঝতে পারি।

---

## 12. Next Topic

**83. Data Structure Programming Exercises in Python**

পরবর্তী topic-এ আমরা List, Tuple, Set এবং Dictionary ব্যবহার করে বিভিন্ন practical programming problem solve করব।