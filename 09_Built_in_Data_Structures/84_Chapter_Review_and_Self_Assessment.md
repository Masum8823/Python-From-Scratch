# 84. Chapter Review and Self-Assessment

## 1. Chapter Overview

এই Chapter-এ আমরা Python-এর চারটি প্রধান Built-in Data Structures শিখেছি।

1. **List:** Ordered, Mutable and Allows Duplicates.
2. **Tuple:** Ordered, Immutable and Allows Duplicates.
3. **Set:** Stores Unique Elements.
4. **Dictionary:** Stores Key-Value Pairs.

এই Chapter-এ আমরা Data Structures তৈরি, access, modify, delete, iterate এবং বিভিন্ন practical problems solve করা শিখেছি।

---

## 2. Comparison of Built-in Data Structures

| Feature | List | Tuple | Set | Dictionary |
|---|---|---|---|---|
| Syntax | `[]` | `()` | `{}` | `{key: value}` |
| Ordered | Yes | Yes | No fixed positional order | Yes |
| Mutable | Yes | No | Yes | Yes |
| Duplicates | Allowed | Allowed | Not allowed | Keys are unique |
| Indexing | Yes | Yes | No | By Key |
| Slicing | Yes | Yes | No | No |
| Elements | Any type | Any type | Hashable elements | Key-value pairs |

**Important:**

- List এবং Tuple-এর elements index দিয়ে access করা যায়।
- Set-এর elements index দিয়ে access করা যায় না।
- Dictionary-এর Values Key দিয়ে access করা হয়।
- Dictionary-এর Key অবশ্যই Hashable হতে হবে।

---

## 3. List Quick Revision

**List** হলো Ordered এবং Mutable Data Structure, যেখানে Duplicate Values রাখা যায়।

### Creating a List

```python
numbers = [10, 20, 30, 40]

print(numbers)
```

**Output:**

```text
[10, 20, 30, 40]
```

### Important List Methods

| Method | Purpose |
|---|---|
| append() | Add an element at the end |
| extend() | Add multiple elements |
| insert() | Insert an element at a position |
| remove() | Remove a specific value |
| pop() | Remove and return an element |
| clear() | Remove all elements |
| index() | Find the first index |
| count() | Count occurrences |
| sort() | Sort the original List |
| reverse() | Reverse the original List |
| copy() | Create a shallow copy |

### List Slicing

```python
numbers = [10, 20, 30, 40, 50]

print(numbers[1:4])
print(numbers[::-1])
```

**Output:**

```text
[20, 30, 40]
[50, 40, 30, 20, 10]
```

### List Comprehension

```python
numbers = [1, 2, 3, 4, 5]

squares = [x ** 2 for x in numbers]

print(squares)
```

**Output:**

```text
[1, 4, 9, 16, 25]
```

### Important List Points

- List Mutable, তাই element পরিবর্তন করা যায়।
- Indexing শুরু হয় 0 থেকে।
- Negative Indexing দিয়ে শেষের দিক থেকে access করা যায়।
- `append()` একটি element যোগ করে।
- `extend()` একটি Iterable-এর elements যোগ করে।
- `sort()` original List পরিবর্তন করে।
- `sorted()` নতুন Sorted List return করে।

---

## 4. Tuple Quick Revision

**Tuple** হলো Ordered এবং Immutable Data Structure, যেখানে Duplicate Values রাখা যায়।

### Creating a Tuple

```python
numbers = (10, 20, 30, 40)

print(numbers)
```

**Output:**

```text
(10, 20, 30, 40)
```

### Important Tuple Methods

| Method | Purpose |
|---|---|
| count() | Count occurrences |
| index() | Find the first index |

### Tuple Unpacking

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

### Single Element Tuple

```python
a = (10,)
print(type(a))
```

**Output:**

```text
<class 'tuple'>
```

### Important Tuple Points

- Tuple Immutable।
- Tuple-এর elements সরাসরি পরিবর্তন করা যায় না।
- Tuple Indexing এবং Slicing support করে।
- Single Element Tuple-এর শেষে comma দিতে হয়।
- Tuple-এর Methods মূলত `count()` এবং `index()`।

---

## 5. Set Quick Revision

**Set** হলো Unique Elements-এর Collection, যেখানে Duplicate Values রাখা যায় না।

### Creating a Set

```python
numbers = {10, 20, 30, 40}

print(numbers)
```

**Output (order may vary):**

```text
{10, 20, 30, 40}
```

### Important Set Methods

| Method | Purpose |
|---|---|
| add() | Add one element |
| update() | Add multiple elements |
| remove() | Remove an element |
| discard() | Remove without error if missing |
| pop() | Remove and return an arbitrary element |
| clear() | Remove all elements |
| union() | Combine unique elements |
| intersection() | Find common elements |
| difference() | Find elements in the first Set only |
| symmetric_difference() | Find elements in either Set, but not both |
| issubset() | Check subset |
| issuperset() | Check superset |
| isdisjoint() | Check whether Sets have no common elements |

### Set Operations

```python
a = {1, 2, 3}
b = {3, 4, 5}

print(a | b)
print(a & b)
print(a - b)
print(a ^ b)
```

**Output (order may vary):**

```text
{1, 2, 3, 4, 5}
{3}
{1, 2}
{1, 2, 4, 5}
```

### Important Set Points

- Set Duplicate Values রাখে না।
- Set-এর elements-এর fixed positional order নেই।
- Set Indexing এবং Slicing support করে না।
- Set-এর elements অবশ্যই Hashable হতে হবে।
- `add()` দিয়ে একটি element যোগ করা যায়।
- `update()` দিয়ে একাধিক element যোগ করা যায়।

---

## 6. Dictionary Quick Revision

**Dictionary** হলো Key-Value Pair ভিত্তিক Mutable Data Structure।

### Creating a Dictionary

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

### Important Dictionary Methods

| Method | Purpose |
|---|---|
| get() | Safely access a value |
| keys() | Return all keys |
| values() | Return all values |
| items() | Return key-value pairs |
| update() | Add or update items |
| setdefault() | Get a value or insert a default |
| pop() | Remove an item by key |
| popitem() | Remove the last inserted pair |
| clear() | Remove all items |
| copy() | Create a shallow copy |

### Accessing Dictionary Values

```python
student = {
    "name": "Masum",
    "age": 22
}

print(student["name"])
print(student.get("age"))
```

**Output:**

```text
Masum
22
```

### Dictionary Comprehension

```python
numbers = [1, 2, 3, 4]

squares = {x: x ** 2 for x in numbers}

print(squares)
```

**Output:**

```text
{1: 1, 2: 4, 3: 9, 4: 16}
```

### Important Dictionary Points

- Dictionary Key Unique হতে হয়।
- Dictionary Values Duplicate হতে পারে।
- Dictionary Mutable।
- Python 3.7+ এ Dictionary Insertion Order বজায় রাখে।
- `in` operator Dictionary-এর Key পরীক্ষা করে।
- `get()` দিয়ে missing Key-এর জন্য default value দেওয়া যায়।

---

## 7. Important Concepts Review

### 7.1 Mutable vs Immutable

**Mutable:** যেসব Data Structure তৈরি করার পর পরিবর্তন করা যায়।

Examples: List, Set, Dictionary.

**Immutable:** যেসব Object তৈরি করার পর পরিবর্তন করা যায় না।

Examples: Tuple, String, Integer.

### 7.2 Shallow Copy vs Deep Copy

| Shallow Copy | Deep Copy |
|---|---|
| Creates a new outer object | Creates a new object recursively |
| Nested objects may be shared | Nested objects are also copied |
| Uses copy() for common List/Dictionary cases | Uses deepcopy() |

**Example:**

```python
import copy

original = [[10, 20], [30, 40]]

shallow = copy.copy(original)
deep = copy.deepcopy(original)

original[0][0] = 100

print(shallow)
print(deep)
```

**Output:**

```text
[[100, 20], [30, 40]]
[[10, 20], [30, 40]]
```

### 7.3 Data Structure Conversion

| Conversion | Syntax |
|---|---|
| List to Tuple | `tuple(my_list)` |
| Tuple to List | `list(my_tuple)` |
| List to Set | `set(my_list)` |
| Set to List | `list(my_set)` |
| List to Dictionary | `dict(my_list_of_pairs)` |
| Dictionary to List | `list(my_dict)` |
| Dictionary to Tuple | `tuple(my_dict)` |

**Example:**

```python
numbers = [10, 20, 30]

print(tuple(numbers))
print(set(numbers))
```

**Output:**

```text
(10, 20, 30)
{10, 20, 30}
```

### 7.4 Nested Data Structures

একটি Data Structure-এর মধ্যে অন্য Data Structure রাখা হলে তাকে Nested Data Structure বলা হয়।

**Example:**

```python
students = [
    {
        "name": "Masum",
        "marks": [80, 85, 90]
    },
    {
        "name": "Rahim",
        "marks": [75, 80, 85]
    }
]

print(students[0]["name"])
print(students[1]["marks"][2])
```

**Output:**

```text
Masum
85
```

---

## 8. Data Structure Performance Review

সাধারণ ক্ষেত্রে গুরুত্বপূর্ণ Average Time Complexity:

| Operation | List | Tuple | Set | Dictionary |
|---|---|---|---|---|
| Index Access | O(1) | O(1) | Not Supported | Not Applicable |
| Search | O(n) | O(n) | O(1) | O(1) by Key |
| Add at End | O(1)* | Not Supported | O(1)* | O(1)* |
| Membership | O(n) | O(n) | O(1)* | O(1)* |

`*` = Average or amortized complexity; কিছু ক্ষেত্রে worst-case performance ভিন্ন হতে পারে।

**Remember:**

- O(1) = Constant Time
- O(n) = Linear Time
- O(n log n) = Linearithmic Time
- O(n²) = Quadratic Time

---

## 9. Common Errors Review

| Error | Reason | Solution |
|---|---|---|
| IndexError | Invalid index | Check the index |
| KeyError | Missing Dictionary key | Use get() |
| TypeError | Unsupported operation | Check data types |
| ValueError | Invalid value | Validate the value |
| AttributeError | Wrong method | Use the correct method |
| Unhashable Type Error | Using unhashable object as a key or Set element | Use hashable objects |

### Example: IndexError

```python
numbers = [10, 20, 30]

print(numbers[5])
```

**Output:**

```text
IndexError: list index out of range
```

### Example: KeyError

```python
student = {"name": "Masum"}

print(student.get("age", "Not Found"))
```

**Output:**

```text
Not Found
```

---

## 10. Quick Revision: Important Differences

### append() vs extend()

| append() | extend() |
|---|---|
| Adds one element | Adds multiple elements from an iterable |
| Can add a List as one element | Adds the elements of the List individually |

```python
a = [1, 2]
a.append([3, 4])

b = [1, 2]
b.extend([3, 4])

print(a)
print(b)
```

**Output:**

```text
[1, 2, [3, 4]]
[1, 2, 3, 4]
```

### sort() vs sorted()

| sort() | sorted() |
|---|---|
| Changes the original List | Returns a new sorted List |
| Returns None | Returns a sorted List |

### remove() vs pop()

| remove() | pop() |
|---|---|
| Removes a specified value | Removes an element by index |
| Returns None | Returns the removed element |

### remove() vs discard() in Set

| remove() | discard() |
|---|---|
| Removes a specified element | Removes a specified element |
| Raises KeyError if missing | Does not raise an error if missing |

### List vs Tuple

| List | Tuple |
|---|---|
| Mutable | Immutable |
| Uses [] | Uses () |
| More modification methods | Only count() and index() methods |

---

## 11. Final Output Prediction Test

প্রতিটি প্রশ্নের code ভালোভাবে দেখে নিজে Output বের করার চেষ্টা করো।

### Question 1: List Slicing

```python
numbers = [10, 20, 30, 40, 50]

print(numbers[1:4])
print(numbers[::-1])
```

**Answer:**

```text
[20, 30, 40]
[50, 40, 30, 20, 10]
```

### Question 2: List Modification

```python
numbers = [1, 2, 3]

numbers.append(4)
numbers.insert(1, 10)
numbers.pop()

print(numbers)
```

**Answer:**

```text
[1, 10, 2, 3]
```

### Question 3: Tuple Unpacking

```python
student = ("Masum", 22, "CSE")

name, age, department = student

print(name, department)
```

**Answer:**

```text
Masum CSE
```

### Question 4: Set Operations

```python
a = {1, 2, 3}
b = {2, 3, 4}

print(a & b)
print(a | b)
```

**Answer (order may vary):**

```text
{2, 3}
{1, 2, 3, 4}
```

### Question 5: Dictionary Update

```python
student = {"name": "Masum", "age": 22}

student["age"] = 23
student["cgpa"] = 3.95

print(student)
```

**Answer:**

```text
{'name': 'Masum', 'age': 23, 'cgpa': 3.95}
```

### Question 6: List Comprehension

```python
numbers = [1, 2, 3, 4, 5]

result = [x ** 2 for x in numbers if x % 2 != 0]

print(result)
```

**Answer:**

```text
[1, 9, 25]
```

### Question 7: Dictionary Comprehension

```python
numbers = [1, 2, 3]

result = {x: x * 10 for x in numbers}

print(result)
```

**Answer:**

```text
{1: 10, 2: 20, 3: 30}
```

### Question 8: Nested Dictionary

```python
student = {
    "name": "Masum",
    "result": {
        "AI": 90,
        "MIS": 85
    }
}

print(student["result"]["MIS"])
```

**Answer:**

```text
85
```

### Question 9: List Copy

```python
a = [10, 20, 30]
b = a.copy()

b.append(40)

print(a)
print(b)
```

**Answer:**

```text
[10, 20, 30]
[10, 20, 30, 40]
```

### Question 10: Dictionary Membership

```python
student = {"name": "Masum", "age": 22}

print("name" in student)
print("Masum" in student)
```

**Answer:**

```text
True
False
```

---

## 12. Final Programming Assessment

নিচের Problems-গুলো নিজে solve করার চেষ্টা করো। প্রতিটি Problem-এর solution দেওয়া হয়েছে।

### Problem 1: Find the Second Largest Unique Number

**Task:** একটি List থেকে দ্বিতীয় বৃহত্তম unique Number বের করো।

**Solution:**

```python
numbers = [10, 40, 20, 50, 40, 30]

unique_numbers = sorted(set(numbers))

if len(unique_numbers) >= 2:
    print(unique_numbers[-2])
else:
    print("Not Enough Values")
```

**Output:**

```text
40
```

### Problem 2: Count Word Frequency

**Task:** একটি Sentence-এর প্রতিটি Word কতবার এসেছে তা গণনা করো।

**Solution:**

```python
sentence = "python is easy and python is useful"

words = sentence.split()

frequency = {}

for word in words:
    frequency[word] = frequency.get(word, 0) + 1

print(frequency)
```

**Output:**

```text
{'python': 2, 'is': 2, 'easy': 1, 'and': 1, 'useful': 1}
```

### Problem 3: Find Common Elements

**Task:** দুটি List-এর Common Unique Elements বের করো।

**Solution:**

```python
a = [10, 20, 30, 40]
b = [30, 40, 50, 60]

common = set(a) & set(b)

print(common)
```

**Output (order may vary):**

```text
{40, 30}
```

### Problem 4: Calculate Student Average

**Task:** Dictionary ব্যবহার করে Student-এর Average Marks বের করো।

**Solution:**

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

print("Average:", average)
```

**Output:**

```text
Average: 85.0
```

### Problem 5: Separate Even and Odd Numbers

**Task:** একটি List থেকে Even এবং Odd Numbers আলাদা করো।

**Solution:**

```python
numbers = [1, 2, 3, 4, 5, 6, 7, 8]

even = []
odd = []

for number in numbers:
    if number % 2 == 0:
        even.append(number)
    else:
        odd.append(number)

print("Even:", even)
print("Odd:", odd)
```

**Output:**

```text
Even: [2, 4, 6, 8]
Odd: [1, 3, 5, 7]
```

---

## 13. Final Self-Assessment

নিজের learning progress যাচাই করার জন্য নিচের checklist অনুসরণ করো।

### List

- [ ] List তৈরি এবং element access করতে পারি।
- [ ] Indexing এবং Slicing বুঝি।
- [ ] List-এর elements add, update এবং remove করতে পারি।
- [ ] List-এর গুরুত্বপূর্ণ methods ব্যবহার করতে পারি।
- [ ] List Comprehension লিখতে পারি।
- [ ] List Sorting এবং Filtering করতে পারি।
- [ ] Nested List ব্যবহার করতে পারি।

### Tuple

- [ ] Tuple তৈরি এবং access করতে পারি।
- [ ] Tuple Indexing এবং Slicing বুঝি।
- [ ] Tuple-এর `count()` এবং `index()` ব্যবহার করতে পারি।
- [ ] Tuple Unpacking করতে পারি।
- [ ] Tuple Immutable কেন বুঝি।
- [ ] Nested Tuple ব্যবহার করতে পারি।

### Set

- [ ] Set তৈরি এবং elements add/remove করতে পারি।
- [ ] Duplicate Values remove করতে পারি।
- [ ] Set Union করতে পারি।
- [ ] Set Intersection করতে পারি।
- [ ] Set Difference করতে পারি।
- [ ] Symmetric Difference বুঝি।
- [ ] Subset এবং Superset পরীক্ষা করতে পারি।

### Dictionary

- [ ] Dictionary তৈরি করতে পারি।
- [ ] Key দিয়ে Value access করতে পারি।
- [ ] Dictionary-এর elements add, update এবং remove করতে পারি।
- [ ] Dictionary-এর গুরুত্বপূর্ণ methods ব্যবহার করতে পারি।
- [ ] Dictionary Comprehension লিখতে পারি।
- [ ] Dictionary Sorting এবং Filtering করতে পারি।
- [ ] Nested Dictionary ব্যবহার করতে পারি।

### Advanced Concepts

- [ ] Mutable এবং Immutable বুঝি।
- [ ] Shallow Copy এবং Deep Copy বুঝি।
- [ ] Data Structures-এর মধ্যে Conversion করতে পারি।
- [ ] Nested Data Structures ব্যবহার করতে পারি।
- [ ] Data Structure Performance সম্পর্কে ধারণা আছে।
- [ ] Common Errors identify এবং fix করতে পারি।
- [ ] Output Prediction করতে পারি।
- [ ] Practical Programming Problems solve করতে পারি।

---

## 14. Final Chapter Summary

এই Chapter-এ আমরা Python-এর চারটি গুরুত্বপূর্ণ Built-in Data Structures সম্পর্কে Basic থেকে Advanced পর্যন্ত শিখেছি।

| Topic | What We Learned |
|---|---|
| List | Creating, Indexing, Slicing, Methods, Sorting |
| Tuple | Creating, Accessing, Unpacking, Immutability |
| Set | Unique Values, Methods, Set Operations |
| Dictionary | Key-Value Pairs, Methods, Comprehension |
| Nested Structures | Combining Different Data Structures |
| Copying | Shallow Copy and Deep Copy |
| Conversion | Converting Between Data Structures |
| Performance | Time and Space Complexity |
| Debugging | Identifying and Fixing Errors |
| Best Practices | Writing Clean and Efficient Code |

**Congratulations!**

তুমি সফলভাবে Python-এর **Chapter 09: Built-in Data Structures** সম্পন্ন করেছ।

এখন তুমি List, Tuple, Set এবং Dictionary ব্যবহার করে বিভিন্ন ধরনের data store, access, modify এবং process করতে পারবে।

---

## 15. Chapter Completion

**Chapter 09: Built-in Data Structures in Python — Completed**

পরবর্তী Chapter-এ আমরা Python-এর আরেকটি গুরুত্বপূর্ণ topic শিখব।

**Keep Practicing and Keep Learning!**