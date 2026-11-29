# 41. Tuple vs List in Python

## 1. Introduction to Tuple and List

Python-এ **List** এবং **Tuple** হলো দুটি গুরুত্বপূর্ণ Built-in Data Structures।

দুটিই একটি variable-এর মধ্যে একাধিক value সংরক্ষণ করতে পারে। তবে তাদের মধ্যে কিছু গুরুত্বপূর্ণ পার্থক্য রয়েছে।

- **List:** Mutable, অর্থাৎ এর elements পরিবর্তন করা যায়।
- **Tuple:** Immutable, অর্থাৎ এর existing elements পরিবর্তন করা যায় না।

**Example:**

```python
# List
fruits = ["Apple", "Banana", "Mango"]

# Tuple
colors = ("Red", "Green", "Blue")

print(fruits)
print(colors)
```

**Output:**

```text
['Apple', 'Banana', 'Mango']
('Red', 'Green', 'Blue')
```

এখানে List এবং Tuple উভয়ই একাধিক value সংরক্ষণ করছে।

---

## 2. Difference in Syntax

List এবং Tuple তৈরির syntax আলাদা।

- List তৈরি করতে Square Brackets `[]` ব্যবহার করা হয়।
- Tuple তৈরি করতে Parentheses `()` ব্যবহার করা হয়।

**Example:**

```python
# List
numbers_list = [10, 20, 30]

# Tuple
numbers_tuple = (10, 20, 30)

print(type(numbers_list))
print(type(numbers_tuple))
```

**Output:**

```text
<class 'list'>
<class 'tuple'>
```

এখানে `type()` function দিয়ে দুটি data structure-এর type দেখা হয়েছে।

---

## 3. Mutability Difference

List এবং Tuple-এর সবচেয়ে গুরুত্বপূর্ণ পার্থক্য হলো Mutability।

### 3.1 List is Mutable

List-এর elements তৈরি করার পরেও পরিবর্তন করা যায়।

**Example:**

```python
numbers = [10, 20, 30]

numbers[1] = 99

print(numbers)
```

**Output:**

```text
[10, 99, 30]
```

এখানে List-এর দ্বিতীয় element `20` পরিবর্তন করে `99` করা হয়েছে।

### 3.2 Tuple is Immutable

Tuple-এর existing elements সরাসরি পরিবর্তন করা যায় না।

**Example:**

```python
numbers = (10, 20, 30)

numbers[1] = 99

print(numbers)
```

**Output:**

```text
TypeError: 'tuple' object does not support item assignment
```

এখানে Tuple-এর element পরিবর্তন করার চেষ্টা করায় `TypeError` হয়েছে।

---

## 4. Difference in Adding and Removing Elements

List এবং Tuple-এর মধ্যে element যোগ ও বাদ দেওয়ার ক্ষেত্রেও পার্থক্য রয়েছে।

### 4.1 Adding Elements to a List

List-এ `append()` method ব্যবহার করে নতুন element যোগ করা যায়।

**Example:**

```python
fruits = ["Apple", "Banana"]

fruits.append("Mango")

print(fruits)
```

**Output:**

```text
['Apple', 'Banana', 'Mango']
```

### 4.2 Adding Elements to a Tuple

Tuple Immutable হওয়ায় এতে সরাসরি নতুন element যোগ করা যায় না।

তবে নতুন Tuple তৈরি করে আগের Tuple-এর সাথে concatenate করা যায়।

**Example:**

```python
fruits = ("Apple", "Banana")

fruits = fruits + ("Mango",)

print(fruits)
```

**Output:**

```text
('Apple', 'Banana', 'Mango')
```

এখানে একটি নতুন Tuple তৈরি হয়েছে। Original Tuple সরাসরি পরিবর্তন হয়নি।

---

## 5. Difference in Built-in Methods

List এবং Tuple-এর built-in methods-এর সংখ্যায় পার্থক্য রয়েছে।

### List Methods

List-এর কিছু গুরুত্বপূর্ণ methods:

| Method | কাজ |
|---|---|
| `append()` | নতুন element যোগ করে |
| `insert()` | নির্দিষ্ট position-এ element যোগ করে |
| `extend()` | একাধিক element যোগ করে |
| `remove()` | নির্দিষ্ট value remove করে |
| `pop()` | element remove করে এবং return করে |
| `clear()` | সব element remove করে |
| `sort()` | List sort করে |
| `reverse()` | List reverse করে |
| `count()` | কোনো value কতবার আছে তা গণনা করে |
| `index()` | কোনো value-এর index return করে |
| `copy()` | Shallow copy তৈরি করে |

### Tuple Methods

Tuple-এর প্রধান দুটি built-in methods:

| Method | কাজ |
|---|---|
| `count()` | কোনো value কতবার আছে তা গণনা করে |
| `index()` | কোনো value-এর index return করে |

**Example:**

```python
# List
numbers_list = [10, 20, 30]

numbers_list.append(40)

print(numbers_list)

# Tuple
numbers_tuple = (10, 20, 30)

print(numbers_tuple.count(20))
print(numbers_tuple.index(30))
```

**Output:**

```text
[10, 20, 30, 40]
1
2
```

---

## 6. Similarities Between List and Tuple

List এবং Tuple-এর কিছু মিলও রয়েছে।

1. উভয়ই একাধিক value সংরক্ষণ করতে পারে।
2. উভয়ই Ordered।
3. উভয়ই Duplicate elements রাখতে পারে।
4. উভয়ই Indexing support করে।
5. উভয়ই Slicing support করে।
6. উভয়ের মধ্যে বিভিন্ন data type রাখা যায়।
7. উভয়ই Nested structure support করে।
8. উভয়ের elements-এর উপর Loop চালানো যায়।

**Example:**

```python
# List
numbers_list = [10, 20, 30, 20]

# Tuple
numbers_tuple = (10, 20, 30, 20)

print(numbers_list[0])
print(numbers_tuple[0])

print(numbers_list[1:3])
print(numbers_tuple[1:3])
```

**Output:**

```text
10
10
[20, 30]
(20, 30)
```

---

## 7. Performance Difference Between List and Tuple

Tuple সাধারণত List-এর তুলনায় কিছুটা কম memory ব্যবহার করে এবং তৈরি করতেও কিছুটা দ্রুত হতে পারে।

কারণ Tuple Immutable হওয়ায় এর structure পরিবর্তনের প্রয়োজন হয় না।

**Example:**

```python
import sys

numbers_list = [10, 20, 30, 40, 50]

numbers_tuple = (10, 20, 30, 40, 50)

print(sys.getsizeof(numbers_list))
print(sys.getsizeof(numbers_tuple))
```

**Output:**

```text
Size of list: Depends on Python version
Size of tuple: Depends on Python version
```

Actual memory size Python version এবং system অনুযায়ী পরিবর্তিত হতে পারে।

**Note:** ছোট উদাহরণে performance difference সাধারণত খুব বেশি গুরুত্বপূর্ণ নয়। কোনটি ব্যবহার করব, তা মূলত data পরিবর্তনের প্রয়োজনের উপর নির্ভর করে।

---

## 8. When Should We Use List?

যখন কোনো collection-এর elements পরিবর্তন, যোগ বা বাদ দেওয়ার প্রয়োজন হয়, তখন List ব্যবহার করা ভালো।

**Common Uses:**

- Student names সংরক্ষণ করা।
- Shopping cart-এর products রাখা।
- User input সংরক্ষণ করা।
- Marks বা scores manage করা।
- এমন data রাখা যা frequently update হয়।

**Example:**

```python
subjects = ["Python", "Java", "C++"]

subjects.append("JavaScript")

subjects[0] = "Advanced Python"

print(subjects)
```

**Output:**

```text
['Advanced Python', 'Java', 'C++', 'JavaScript']
```

এখানে List ব্যবহার করা হয়েছে কারণ elements যোগ এবং পরিবর্তন করতে হচ্ছে।

---

## 9. When Should We Use Tuple?

যখন কোনো collection-এর elements পরিবর্তনের প্রয়োজন নেই, তখন Tuple ব্যবহার করা ভালো।

**Common Uses:**

- Fixed coordinates সংরক্ষণ করা।
- Date এবং time-এর কিছু fixed values রাখা।
- RGB color values সংরক্ষণ করা।
- Function থেকে একাধিক value return করা।
- Dictionary Key হিসেবে ব্যবহার করা, যদি সব elements Hashable হয়।

**Example:**

```python
coordinates = (10, 20)

rgb_color = (255, 0, 0)

print(coordinates)
print(rgb_color)
```

**Output:**

```text
(10, 20)
(255, 0, 0)
```

এখানে coordinates এবং RGB values Tuple-এ সংরক্ষণ করা হয়েছে।

---

## 10. Complete Comparison Between List and Tuple

| Feature | List | Tuple |
|---|---|---|
| Syntax | `[]` | `()` |
| Ordered | Yes | Yes |
| Mutable | Yes | No |
| Duplicate Values | Yes | Yes |
| Indexing | Yes | Yes |
| Slicing | Yes | Yes |
| Nested Structure | Yes | Yes |
| Built-in Methods | Many | Two main methods |
| Memory Usage | Generally Higher | Generally Lower |
| Performance | Generally Slightly Slower | Generally Slightly Faster |
| Dictionary Key | No | Yes, if all elements are Hashable |
| Main Use | Changeable Data | Fixed Data |

---

## 11. Important Points to Remember

1. List এবং Tuple উভয়ই একাধিক value সংরক্ষণ করতে পারে।
2. List তৈরি করতে `[]` ব্যবহার করা হয়।
3. Tuple তৈরি করতে `()` ব্যবহার করা হয়।
4. List Mutable, কিন্তু Tuple Immutable।
5. উভয়ই Ordered এবং Duplicate values support করে।
6. উভয়ই Indexing এবং Slicing support করে।
7. List-এর built-in methods বেশি।
8. Tuple-এর প্রধান দুটি methods হলো `count()` এবং `index()`।
9. Tuple সাধারণত List-এর তুলনায় কম memory ব্যবহার করে।
10. পরিবর্তনযোগ্য data-এর জন্য List ব্যবহার করা ভালো।
11. Fixed data-এর জন্য Tuple ব্যবহার করা ভালো।
12. উপযুক্ত Tuple Dictionary Key হিসেবে ব্যবহার করা যায়।

---

## 12. Common Beginner Mistakes

### Mistake 1: Using Parentheses Instead of Square Brackets for a List

```python
numbers = (10, 20, 30)

print(type(numbers))
```

**Output:**

```text
<class 'tuple'>
```

এখানে Parentheses ব্যবহার করায় এটি Tuple হয়েছে, List নয়।

### Mistake 2: Trying to Modify a Tuple

```python
numbers = (10, 20, 30)

numbers[0] = 100
```

**Output:**

```text
TypeError: 'tuple' object does not support item assignment
```

Tuple Immutable হওয়ায় এর existing element পরিবর্তন করা যায় না।

### Mistake 3: Forgetting the Comma in a Single-Element Tuple

```python
numbers = (10)

print(type(numbers))
```

**Output:**

```text
<class 'int'>
```

এখানে এটি Tuple নয়, Integer।

**Correct Example:**

```python
numbers = (10,)

print(type(numbers))
```

**Output:**

```text
<class 'tuple'>
```

Single-element Tuple তৈরি করতে comma `,` ব্যবহার করতে হয়।

---

## 13. Practice Exercises

### Exercise 1

একটি List এবং একটি Tuple তৈরি করো।

**Solution:**

```python
numbers_list = [10, 20, 30]

numbers_tuple = (10, 20, 30)

print(numbers_list)
print(numbers_tuple)
```

**Output:**

```text
[10, 20, 30]
(10, 20, 30)
```

### Exercise 2

List-এর দ্বিতীয় element পরিবর্তন করো।

```python
numbers = [10, 20, 30]
```

**Solution:**

```python
numbers[1] = 99

print(numbers)
```

**Output:**

```text
[10, 99, 30]
```

### Exercise 3

Tuple-এর element পরিবর্তন করার চেষ্টা করলে কী হবে?

```python
numbers = (10, 20, 30)

numbers[1] = 99
```

**Solution:**

```text
TypeError: 'tuple' object does not support item assignment
```

### Exercise 4

List-এর শেষে `40` যোগ করো।

```python
numbers = [10, 20, 30]
```

**Solution:**

```python
numbers.append(40)

print(numbers)
```

**Output:**

```text
[10, 20, 30, 40]
```

### Exercise 5

একটি Tuple-এ `10` কতবার আছে তা বের করো।

```python
numbers = (10, 20, 10, 30, 10)
```

**Solution:**

```python
print(numbers.count(10))
```

**Output:**

```text
3
```

### Exercise 6

নিচের কোনটি Mutable এবং কোনটি Immutable?

```python
a = [10, 20, 30]

b = (10, 20, 30)
```

**Solution:**

```text
List (a): Mutable

Tuple (b): Immutable
```

### Exercise 7

নিচের code-এর Output কী হবে?

```python
numbers = (10, 20, 30)

print(numbers[1])
print(numbers[1:])
```

**Solution:**

```text
20
(20, 30)
```

---

## 14. Chapter Summary

এই topic-এ আমরা Python-এর List এবং Tuple-এর মধ্যে পার্থক্য ও মিল সম্পর্কে শিখেছি।

- List এবং Tuple উভয়ই একাধিক value সংরক্ষণ করে।
- List Mutable এবং Tuple Immutable।
- List-এ elements যোগ, পরিবর্তন এবং remove করা যায়।
- Tuple-এর existing elements সরাসরি পরিবর্তন করা যায় না।
- List-এর built-in methods বেশি, Tuple-এর প্রধান দুটি methods হলো `count()` এবং `index()`।
- Tuple সাধারণত কম memory ব্যবহার করে।
- পরিবর্তনযোগ্য data-এর জন্য List এবং fixed data-এর জন্য Tuple ব্যবহার করা ভালো।

---

## 15. Self-Assessment Checklist

নিজে যাচাই করো:

- [ ] List এবং Tuple কী তা বুঝতে পেরেছি।
- [ ] List এবং Tuple তৈরি করতে পারি।
- [ ] Mutable এবং Immutable-এর পার্থক্য বুঝতে পেরেছি।
- [ ] List এবং Tuple-এর elements access করতে পারি।
- [ ] List-এর elements modify করতে পারি।
- [ ] Tuple-এর elements সরাসরি modify করা যায় না তা বুঝেছি।
- [ ] List এবং Tuple-এর methods সম্পর্কে জানি।
- [ ] List এবং Tuple-এর similarities বুঝতে পেরেছি।
- [ ] কখন List এবং কখন Tuple ব্যবহার করতে হয় তা বুঝতে পেরেছি।

---

## 16. Next Topic

**42. Introduction to Sets in Python**

পরবর্তী topic-এ আমরা Python-এর Set সম্পর্কে প্রাথমিক ধারণা, এর বৈশিষ্ট্য, ব্যবহার এবং List ও Tuple থেকে এর পার্থক্য শিখব।

এর মাধ্যমে আমরা Python-এর Built-in Data Structures-এর Set section শুরু করব।