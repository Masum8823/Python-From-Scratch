# 76. Converting Between Data Structures in Python

## 1. Introduction

Python-এ প্রয়োজন অনুযায়ী একটি data structure থেকে অন্য data structure-এ data convert করা যায়।

এটিকে **Data Structure Conversion** বলা হয়।

Python-এ সাধারণত নিচের conversion-গুলো করা হয়:

- List to Tuple
- Tuple to List
- List to Set
- Set to List
- List to Dictionary
- Dictionary to List
- String to List
- List to String

এজন্য Python-এর built-in functions ব্যবহার করা হয়।

## 2. List to Tuple

`tuple()` function ব্যবহার করে List-কে Tuple-এ convert করা যায়।

**Syntax:**

```python
tuple(list_name)
```

### Example:

```python
numbers = [10, 20, 30, 40]

result = tuple(numbers)

print(result)
print(type(result))
```

**Output:**
```text
(10, 20, 30, 40)
<class 'tuple'>
```

**Explanation:**

- `tuple()` List-কে Tuple-এ convert করে।
- Tuple একটি immutable data structure।

## 3. Tuple to List

`list()` function ব্যবহার করে Tuple-কে List-এ convert করা যায়।

**Syntax:**

```python
list(tuple_name)
```

### Example:

```python
numbers = (10, 20, 30, 40)

result = list(numbers)

print(result)
print(type(result))
```

**Output:**
```text
[10, 20, 30, 40]
<class 'list'>
```

**Explanation:**

Tuple থেকে List তৈরি করলে data পরিবর্তন করার সুযোগ পাওয়া যায়।

## 4. List to Set

`set()` function ব্যবহার করে List-কে Set-এ convert করা যায়।

### Example:

```python
numbers = [10, 20, 20, 30, 40, 40]

result = set(numbers)

print(result)
print(type(result))
```

**Possible Output:**
```text
{40, 10, 20, 30}
<class 'set'>
```

**Explanation:**

- Set duplicate values রাখে না।
- তাই duplicate values automatically remove হয়ে যায়।
- Set-এর elements-এর নির্দিষ্ট order নেই।

**Note:** Set-এর output order পরিবর্তিত হতে পারে।

## 5. Set to List

`list()` function ব্যবহার করে Set-কে List-এ convert করা যায়।

### Example:

```python
numbers = {10, 20, 30, 40}

result = list(numbers)

print(result)
print(type(result))
```

**Possible Output:**
```text
[40, 10, 20, 30]
<class 'list'>
```

**Explanation:**

Set-এর elements List-এ চলে আসে। তবে Set-এর original order সংরক্ষিত থাকে না।

## 6. Tuple to Set

`set()` function ব্যবহার করে Tuple-কে Set-এ convert করা যায়।

### Example:

```python
numbers = (10, 20, 20, 30, 40)

result = set(numbers)

print(result)
```

**Possible Output:**
```text
{40, 10, 20, 30}
```

**Explanation:**

Duplicate values remove হয়ে যায় এবং Tuple-এর elements Set-এ চলে আসে।

## 7. Set to Tuple

`tuple()` function ব্যবহার করে Set-কে Tuple-এ convert করা যায়।

### Example:

```python
numbers = {10, 20, 30, 40}

result = tuple(numbers)

print(result)
print(type(result))
```

**Possible Output:**
```text
(40, 10, 20, 30)
<class 'tuple'>
```

**Explanation:**

Set-এর elements Tuple-এ চলে আসে। তবে Set-এর কোনো নির্দিষ্ট order নেই।

## 8. String to List

`list()` function ব্যবহার করে String-কে List-এ convert করা যায়।

এক্ষেত্রে String-এর প্রতিটি character List-এর আলাদা element হয়ে যায়।

### Example:

```python
name = "Masum"

result = list(name)

print(result)
```

**Output:**
```text
['M', 'a', 's', 'u', 'm']
```

**Explanation:**

String-এর প্রতিটি character আলাদা element হিসেবে List-এ সংরক্ষিত হয়।

## 9. List to String

List-এর elements যদি String হয়, তাহলে `join()` method ব্যবহার করে সেগুলোকে একটি String-এ convert করা যায়।

**Syntax:**

```python
separator.join(list_name)
```

### Example 1: Without Separator

```python
letters = ['P', 'y', 't', 'h', 'o', 'n']

result = "".join(letters)

print(result)
```

**Output:**
```text
Python
```

### Example 2: With Separator

```python
words = ["I", "Love", "Python"]

result = " ".join(words)

print(result)
```

**Output:**
```text
I Love Python
```

**Explanation:**

- `"".join()` elements-এর মাঝে কোনো space ছাড়াই যুক্ত করে।
- `" ".join()` elements-এর মাঝে space যুক্ত করে।
- `"-".join()` ব্যবহার করলে elements-এর মাঝে hyphen যুক্ত হয়।

**Important:** `join()` ব্যবহার করার সময় List-এর সব elements অবশ্যই String হতে হবে।

## 10. Dictionary to List

Dictionary থেকে `list()` function ব্যবহার করে Keys-এর List তৈরি করা যায়।

### Example 1: Dictionary Keys to List

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

result = list(student)

print(result)
```

**Output:**
```text
['name', 'age', 'department']
```

### Example 2: Dictionary Values to List

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

result = list(student.values())

print(result)
```

**Output:**
```text
['Masum', 22, 'CSE']
```

### Example 3: Dictionary Items to List

```python
student = {
    "name": "Masum",
    "age": 22
}

result = list(student.items())

print(result)
```

**Output:**
```text
[('name', 'Masum'), ('age', 22)]
```

**Explanation:**

- `list(dictionary)` → Keys-এর List তৈরি করে।
- `list(dictionary.values())` → Values-এর List তৈরি করে।
- `list(dictionary.items())` → Key-value pairs-এর Tuple-সহ List তৈরি করে।

## 11. List of Tuples to Dictionary

`dict()` function ব্যবহার করে Key-value pairs থাকা Tuple-এর List-কে Dictionary-তে convert করা যায়।

### Example:

```python
student = [
    ("name", "Masum"),
    ("age", 22),
    ("department", "CSE")
]

result = dict(student)

print(result)
```

**Output:**
```text
{'name': 'Masum', 'age': 22, 'department': 'CSE'}
```

**Explanation:**

প্রতিটি Tuple-এর প্রথম element Key এবং দ্বিতীয় element Value হিসেবে ব্যবহৃত হয়।

## 12. List to Dictionary Using zip()

দুটি List-এর data একসঙ্গে ব্যবহার করে Dictionary তৈরি করতে `zip()` function ব্যবহার করা যায়।

### Example:

```python
keys = ["name", "age", "department"]
values = ["Masum", 22, "CSE"]

result = dict(zip(keys, values))

print(result)
```

**Output:**
```text
{'name': 'Masum', 'age': 22, 'department': 'CSE'}
```

**Explanation:**

- `zip()` দুটি List-এর corresponding elements একসঙ্গে যুক্ত করে।
- `dict()` সেই pairs থেকে Dictionary তৈরি করে।
- দুটি List-এর length আলাদা হলে `zip()` ছোট List শেষ হওয়া পর্যন্ত pairs তৈরি করে।

## 13. Dictionary to Tuple

`tuple()` function ব্যবহার করে Dictionary-এর Keys-কে Tuple-এ convert করা যায়।

### Example:

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

result = tuple(student)

print(result)
```

**Output:**
```text
('name', 'age', 'department')
```

Values-কে Tuple-এ নিতে:

```python
result = tuple(student.values())

print(result)
```

**Output:**
```text
('Masum', 22, 'CSE')
```

## 14. Data Structure Conversion Summary

| Conversion | Function or Method |
|---|---|
| List to Tuple | `tuple()` |
| Tuple to List | `list()` |
| List to Set | `set()` |
| Set to List | `list()` |
| Tuple to Set | `set()` |
| Set to Tuple | `tuple()` |
| String to List | `list()` |
| List to String | `join()` |
| Dictionary to List | `list()` |
| List of Pairs to Dictionary | `dict()` |
| Two Lists to Dictionary | `dict(zip())` |
| Dictionary Values to List | `list(dict.values())` |

## 15. Important Points to Remember

1. `list()` যেকোনো iterable object থেকে List তৈরি করতে পারে।
2. `tuple()` ব্যবহার করে Tuple তৈরি করা যায়।
3. `set()` duplicate values remove করে।
4. Set-এর elements-এর নির্দিষ্ট order নেই।
5. `dict()` Key-value pairs থেকে Dictionary তৈরি করে।
6. `join()` String elements-কে একটি String-এ যুক্ত করে।
7. `list(dictionary)` Dictionary-এর Keys return করে।
8. `dictionary.values()` শুধু Values দেয়।
9. `dictionary.items()` Key-value pairs return করে।
10. `zip()` একাধিক iterable-এর corresponding elements একসঙ্গে যুক্ত করে।

## 16. Common Beginner Mistakes

### Mistake 1: Forgetting That Set Removes Duplicates

```python
numbers = [10, 20, 20, 30]

result = set(numbers)

print(result)
```

**Output:**
```text
{10, 20, 30}
```

**Reason:** Set duplicate values রাখে না।

### Mistake 2: Using join() with Integer Values

```python
numbers = [10, 20, 30]

result = "-".join(numbers)

print(result)
```

**Output:**
```text
TypeError
```

**Reason:** `join()` শুধু String elements-এর উপর কাজ করে।

**Correct Way:**

```python
numbers = [10, 20, 30]

result = "-".join(map(str, numbers))

print(result)
```

**Output:**
```text
10-20-30
```

এখানে `map(str, numbers)` প্রতিটি integer-কে String-এ convert করে।

### Mistake 3: Expecting Dictionary Values from list()

```python
student = {
    "name": "Masum",
    "age": 22
}

print(list(student))
```

**Output:**
```text
['name', 'age']
```

**Reason:** `list(dictionary)` শুধু Keys return করে।

**Correct Way:**

```python
print(list(student.values()))
```

**Output:**
```text
['Masum', 22]
```

## 17. Practice Exercises with Solutions

### Exercise 1: List to Tuple

একটি List-কে Tuple-এ convert করো।

```python
numbers = [5, 10, 15, 20]

result = tuple(numbers)

print(result)
```

**Output:**
```text
(5, 10, 15, 20)
```

### Exercise 2: Remove Duplicates

একটি List থেকে duplicate values remove করে List হিসেবে output দেখাও।

```python
numbers = [10, 20, 10, 30, 20]

result = list(set(numbers))

print(result)
```

**Possible Output:**
```text
[10, 20, 30]
```

**Note:** Set-এর কারণে order পরিবর্তিত হতে পারে।

### Exercise 3: String to List

```python
name = "Python"

result = list(name)

print(result)
```

**Output:**
```text
['P', 'y', 't', 'h', 'o', 'n']
```

### Exercise 4: List to String

```python
words = ["Python", "is", "easy"]

result = " ".join(words)

print(result)
```

**Output:**
```text
Python is easy
```

### Exercise 5: Two Lists to Dictionary

```python
keys = ["name", "age"]
values = ["Masum", 22]

result = dict(zip(keys, values))

print(result)
```

**Output:**
```text
{'name': 'Masum', 'age': 22}
```

## 18. Chapter Summary

এই topic-এ আমরা শিখেছি:

- Data Structure Conversion কী।
- List, Tuple এবং Set-এর মধ্যে conversion।
- String to List এবং List to String।
- Dictionary থেকে Keys, Values এবং Items নেওয়া।
- List of Tuples থেকে Dictionary তৈরি।
- `zip()` ব্যবহার করে Dictionary তৈরি।
- Conversion-এর সময় common mistakes।

## 19. Self-Assessment Checklist

নিজেকে যাচাই করো:

- [ ] List-কে Tuple-এ convert করতে পারি।
- [ ] Tuple-কে List-এ convert করতে পারি।
- [ ] List থেকে duplicate values remove করতে পারি।
- [ ] String-কে List-এ convert করতে পারি।
- [ ] `join()` ব্যবহার করে List থেকে String তৈরি করতে পারি।
- [ ] Dictionary থেকে Keys ও Values নিতে পারি।
- [ ] List of Tuples থেকে Dictionary তৈরি করতে পারি।
- [ ] `zip()` ব্যবহার করে Dictionary তৈরি করতে পারি।

## 20. Next Topic

**Topic 77: Iterating Through Different Data Structures in Python**

পরবর্তী topic-এ আমরা শিখব কীভাবে Loop ব্যবহার করে List, Tuple, Set এবং Dictionary-এর elements access ও process করতে হয়।