# 56. Set vs List and Tuple in Python

## 1. Introduction

Python-এর List, Tuple এবং Set হলো তিনটি গুরুত্বপূর্ণ Built-in Data Structure।

এগুলো ব্যবহার করে একাধিক data একসঙ্গে সংরক্ষণ করা যায়। তবে এদের বৈশিষ্ট্য ও ব্যবহারের মধ্যে কিছু পার্থক্য রয়েছে।

- **List:** Ordered, Mutable এবং Duplicate values রাখতে পারে।
- **Tuple:** Ordered, Immutable এবং Duplicate values রাখতে পারে।
- **Set:** Unordered, Mutable এবং Duplicate values রাখতে পারে না।

## 2. Basic Syntax

তিনটি Data Structure তৈরির syntax:

**List:**

```python
numbers = [10, 20, 30, 40]

print(numbers)
```

Output:

```text
[10, 20, 30, 40]
```

**Tuple:**

```python
numbers = (10, 20, 30, 40)

print(numbers)
```

Output:

```text
(10, 20, 30, 40)
```

**Set:**

```python
numbers = {10, 20, 30, 40}

print(numbers)
```

Possible Output (order may vary):

```text
{10, 20, 30, 40}
```

## 3. Main Differences Between List, Tuple and Set

| Feature | List | Tuple | Set |
|---|---|---|---|
| Syntax | `[]` | `()` | `{}` |
| Ordered | Yes | Yes | No |
| Mutable | Yes | No | Yes |
| Duplicates | Allowed | Allowed | Not Allowed |
| Indexing | Yes | Yes | No |
| Slicing | Yes | Yes | No |
| Elements | Any type | Any type | Hashable elements |
| Access | Index | Index | Iteration / Membership |
| Main Use | Changeable data | Fixed data | Unique data |

## 4. Ordered vs Unordered

**List and Tuple:** Elements-এর order বজায় থাকে।

```python
my_list = [10, 20, 30]
my_tuple = (10, 20, 30)

print(my_list[0])
print(my_tuple[0])
```

Output:

```text
10
10
```

**Set:** Set-এর elements-এর নির্দিষ্ট order থাকে না। তাই indexing ব্যবহার করা যায় না।

```python
my_set = {10, 20, 30}

print(my_set)
```

Possible Output (order may vary):

```text
{10, 20, 30}
```

## 5. Mutable vs Immutable

**List:** List-এর elements পরিবর্তন করা যায়।

```python
numbers = [10, 20, 30]

numbers[0] = 100

print(numbers)
```

Output:

```text
[100, 20, 30]
```

**Tuple:** Tuple-এর elements পরিবর্তন করা যায় না।

```python
numbers = (10, 20, 30)

# numbers[0] = 100

print(numbers)
```

Output:

```text
(10, 20, 30)
```

**Set:** Set-এর elements add বা remove করা যায়।

```python
numbers = {10, 20, 30}

numbers.add(40)

print(numbers)
```

Possible Output (order may vary):

```text
{10, 20, 30, 40}
```

## 6. Duplicate Values

**List:** Duplicate values রাখতে পারে।

```python
numbers = [10, 20, 20, 30]

print(numbers)
```

Output:

```text
[10, 20, 20, 30]
```

**Tuple:** Duplicate values রাখতে পারে।

```python
numbers = (10, 20, 20, 30)

print(numbers)
```

Output:

```text
(10, 20, 20, 30)
```

**Set:** Duplicate values automatically বাদ দেয়।

```python
numbers = {10, 20, 20, 30}

print(numbers)
```

Possible Output (order may vary):

```text
{10, 20, 30}
```

## 7. Indexing and Slicing

List এবং Tuple-এ Indexing ও Slicing ব্যবহার করা যায়।

**List Example:**

```python
numbers = [10, 20, 30, 40]

print(numbers[0])
print(numbers[1:3])
```

Output:

```text
10
[20, 30]
```

**Tuple Example:**

```python
numbers = (10, 20, 30, 40)

print(numbers[0])
print(numbers[1:3])
```

Output:

```text
10
(20, 30)
```

**Set Example:**

```python
numbers = {10, 20, 30, 40}

# print(numbers[0])
```

এটি ব্যবহার করলে `TypeError` হবে, কারণ Set indexing support করে না।

## 8. Adding and Removing Elements

তিনটি Data Structure-এ elements যোগ ও বাদ দেওয়ার পদ্ধতি আলাদা।

**List:**

```python
numbers = [10, 20, 30]

numbers.append(40)
numbers.remove(20)

print(numbers)
```

Output:

```text
[10, 30, 40]
```

**Tuple:**

Tuple Immutable হওয়ায় সরাসরি element add বা remove করা যায় না।

**Set:**

```python
numbers = {10, 20, 30}

numbers.add(40)
numbers.remove(20)

print(numbers)
```

Possible Output (order may vary):

```text
{10, 30, 40}
```

## 9. When to Use List, Tuple and Set?

| Data Structure | When to Use |
|---|---|
| List | যখন data পরিবর্তন করতে হবে এবং order গুরুত্বপূর্ণ |
| Tuple | যখন data fixed থাকবে এবং order গুরুত্বপূর্ণ |
| Set | যখন শুধু unique values প্রয়োজন এবং membership checking বা set operations করতে হবে |

**Examples:**

- List: Student names, shopping items, marks.
- Tuple: Coordinates, fixed configuration values.
- Set: Unique student IDs, unique course codes.

## 10. Converting Between List, Tuple and Set

Python-এ `list()`, `tuple()` এবং `set()` ব্যবহার করে এক Data Structure থেকে অন্য Data Structure-এ convert করা যায়।

**List to Tuple:**

```python
numbers = [10, 20, 30]

result = tuple(numbers)

print(result)
```

Output:

```text
(10, 20, 30)
```

**Tuple to Set:**

```python
numbers = (10, 20, 20, 30)

result = set(numbers)

print(result)
```

Possible Output (order may vary):

```text
{10, 20, 30}
```

**Set to List:**

```python
numbers = {10, 20, 30}

result = list(numbers)

print(result)
```

Possible Output:

```text
[10, 20, 30]
```

মনে রাখতে হবে, Set থেকে List বা Tuple-এ convert করলে কোনো নির্দিষ্ট order ধরে নেওয়া যাবে না।

## 11. Checking Data Structure Types

`type()` function ব্যবহার করে কোনো variable-এর Data Structure জানা যায়।

```python
my_list = [10, 20, 30]
my_tuple = (10, 20, 30)
my_set = {10, 20, 30}

print(type(my_list))
print(type(my_tuple))
print(type(my_set))
```

Output:

```text
<class 'list'>
<class 'tuple'>
<class 'set'>
```

## 12. Important Points to Remember

- List, Tuple এবং Set একাধিক data সংরক্ষণ করতে পারে।
- List এবং Tuple হলো Ordered Data Structure।
- Set হলো Unordered Data Structure।
- List এবং Set Mutable।
- Tuple Immutable।
- List এবং Tuple-এ duplicate values রাখা যায়।
- Set-এ duplicate values রাখা যায় না।
- List এবং Tuple indexing ও slicing support করে।
- Set indexing ও slicing support করে না।
- `list()`, `tuple()` এবং `set()` দিয়ে conversion করা যায়।
- Empty Set তৈরি করতে `set()` ব্যবহার করতে হয়।

## 13. Common Beginner Mistakes

**Mistake 1: Using `{}` for an Empty Set**

Incorrect:

```python
my_set = {}

print(type(my_set))
```

Output:

```text
<class 'dict'>
```

Correct:

```python
my_set = set()

print(type(my_set))
```

Output:

```text
<class 'set'>
```

**Mistake 2: Changing Tuple Elements**

Incorrect:

```python
numbers = (10, 20, 30)

# numbers[0] = 100
```

Tuple Immutable হওয়ায় element পরিবর্তন করা যায় না।

**Mistake 3: Using Indexing with Set**

Incorrect:

```python
numbers = {10, 20, 30}

# print(numbers[0])
```

Set indexing support করে না।

**Mistake 4: Expecting Duplicate Values in Set**

```python
numbers = {10, 10, 20, 20, 30}

print(numbers)
```

Possible Output:

```text
{10, 20, 30}
```

Duplicate values automatically বাদ পড়ে।

## 14. Practice Exercises

**Exercise 1:** একটি List, Tuple এবং Set তৈরি করে তাদের type print করো।

**Solution:**

```python
my_list = [10, 20, 30]
my_tuple = (10, 20, 30)
my_set = {10, 20, 30}

print(type(my_list))
print(type(my_tuple))
print(type(my_set))
```

**Exercise 2:** একটি List থেকে duplicate values বাদ দিয়ে Set তৈরি করো।

**Solution:**

```python
numbers = [1, 2, 2, 3, 3, 4, 5]

unique_numbers = set(numbers)

print(unique_numbers)
```

Possible Output:

```text
{1, 2, 3, 4, 5}
```

**Exercise 3:** একটি Tuple-কে List-এ convert করো।

**Solution:**

```python
numbers = (10, 20, 30, 40)

result = list(numbers)

print(result)
```

Output:

```text
[10, 20, 30, 40]
```

**Exercise 4:** একটি List-এ নতুন element যোগ করো এবং একটি element remove করো।

**Solution:**

```python
numbers = [10, 20, 30]

numbers.append(40)
numbers.remove(20)

print(numbers)
```

Output:

```text
[10, 30, 40]
```

## 15. Chapter Summary

- List হলো Ordered, Mutable এবং Duplicate values support করে।
- Tuple হলো Ordered, Immutable এবং Duplicate values support করে।
- Set হলো Unordered, Mutable এবং Unique values রাখে।
- List ও Tuple indexing এবং slicing support করে।
- Set indexing এবং slicing support করে না।
- প্রয়োজন অনুযায়ী সঠিক Data Structure নির্বাচন করতে হয়।

## 16. Self-Assessment Checklist

- [ ] List, Tuple এবং Set-এর basic ধারণা বুঝতে পেরেছি।
- [ ] তিনটির syntax লিখতে পারি।
- [ ] Ordered এবং Unordered বুঝতে পেরেছি।
- [ ] Mutable এবং Immutable বুঝতে পেরেছি।
- [ ] Duplicate values-এর পার্থক্য বুঝতে পেরেছি।
- [ ] Indexing ও Slicing-এর পার্থক্য বুঝতে পেরেছি।
- [ ] তিনটি Data Structure-এর মধ্যে conversion করতে পারি।
- [ ] প্রয়োজন অনুযায়ী সঠিক Data Structure নির্বাচন করতে পারি।

## 17. Next Topic

**Next: 57. Introduction to Dictionaries in Python**