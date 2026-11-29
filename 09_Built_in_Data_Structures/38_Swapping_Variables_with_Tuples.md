# **38. Tuple Operations in Python**

## 1. Introduction

Python-এ Tuple-এর উপর বিভিন্ন ধরনের operation perform করা যায়। এসব operation ব্যবহার করে Tuple যুক্ত করা, repeat করা, element খোঁজা এবং তুলনা করা যায়।

গুরুত্বপূর্ণ Tuple Operations:

1. Concatenation (`+`)
2. Repetition (`*`)
3. Membership (`in`, `not in`)
4. Comparison (`==`, `!=`, `>`, `<`)
5. Length (`len()`)
6. Iteration (`for` loop)

## 2. Tuple Concatenation (+)

দুই বা তার বেশি Tuple একসঙ্গে যুক্ত করাকে **Tuple Concatenation** বলে।

এক্ষেত্রে `+` operator ব্যবহার করা হয়।

**Example:**

```python
tuple1 = (10, 20, 30)
tuple2 = (40, 50, 60)

result = tuple1 + tuple2

print(result)
```

**Output:**
```text
(10, 20, 30, 40, 50, 60)
```

**Explanation:**

- `tuple1` এবং `tuple2` যুক্ত হয়েছে।
- `+` operator একটি নতুন Tuple তৈরি করেছে।
- Original Tuple দুটি পরিবর্তন হয়নি।

## 3. Tuple Repetition (*)

একটি Tuple-এর element একাধিকবার repeat করতে `*` operator ব্যবহার করা হয়।

**Example:**

```python
numbers = (10, 20, 30)

result = numbers * 3

print(result)
```

**Output:**
```text
(10, 20, 30, 10, 20, 30, 10, 20, 30)
```

এখানে Tuple-এর element তিনবার repeat হয়েছে।

**Another Example:**

```python
fruits = ("Apple", "Mango")

print(fruits * 2)
```

**Output:**
```text
('Apple', 'Mango', 'Apple', 'Mango')
```

## 4. Membership Operations (in and not in)

Tuple-এর মধ্যে কোনো নির্দিষ্ট element আছে কি না check করতে Membership Operator ব্যবহার করা হয়।

দুটি Membership Operator রয়েছে:

- `in` = Element থাকলে `True` return করে।
- `not in` = Element না থাকলে `True` return করে।

**Example:**

```python
fruits = ("Apple", "Banana", "Mango")

print("Apple" in fruits)
print("Orange" in fruits)

print("Orange" not in fruits)
print("Banana" not in fruits)
```

**Output:**
```text
True
False
True
False
```

## 5. Tuple Comparison

Python-এ দুটি Tuple-এর মধ্যে Comparison Operator ব্যবহার করে তুলনা করা যায়।

গুরুত্বপূর্ণ Comparison Operators:

| Operator | Meaning |
|---|---|
| `==` | Equal to |
| `!=` | Not equal to |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal |
| `<=` | Less than or equal |

**Example 1: Equality Comparison**

```python
tuple1 = (10, 20, 30)
tuple2 = (10, 20, 30)

print(tuple1 == tuple2)
print(tuple1 != tuple2)
```

**Output:**
```text
True
False
```

**Example 2: Greater Than and Less Than**

```python
tuple1 = (10, 20, 30)
tuple2 = (10, 20, 40)

print(tuple1 < tuple2)
print(tuple1 > tuple2)
```

**Output:**
```text
True
False
```

**Explanation:**

Python Tuple comparison-এর সময় বাম দিক থেকে element তুলনা করে। প্রথম যে element দুটি আলাদা হয়, সেটির ভিত্তিতে ফলাফল নির্ধারণ করে।

এখানে:
- প্রথম element দুটি সমান: `10 == 10`
- দ্বিতীয় element দুটি সমান: `20 == 20`
- তৃতীয় element: `30 < 40`

তাই `tuple1 < tuple2` এর ফলাফল `True`।

## 6. Finding the Length of a Tuple

`len()` function ব্যবহার করে Tuple-এর মোট element সংখ্যা জানা যায়।

**Example:**

```python
numbers = (10, 20, 30, 40, 50)

print(len(numbers))
```

**Output:**
```text
5
```

এখানে Tuple-এর মোট element সংখ্যা 5।

## 7. Iterating Through a Tuple

`for` loop ব্যবহার করে Tuple-এর প্রতিটি element একে একে access করা যায়।

**Example:**

```python
fruits = ("Apple", "Banana", "Mango")

for fruit in fruits:
    print(fruit)
```

**Output:**
```text
Apple
Banana
Mango
```

এখানে `for` loop Tuple-এর প্রতিটি element access করেছে।

## 8. Combining Multiple Tuple Operations

একটি program-এ একাধিক Tuple operation একসঙ্গে ব্যবহার করা যায়।

**Example:**

```python
numbers = (10, 20, 30)
extra = (40, 50)

result = numbers + extra

print(result)
print(result * 2)
print(20 in result)
print(len(result))
```

**Output:**
```text
(10, 20, 30, 40, 50)
(10, 20, 30, 40, 50, 10, 20, 30, 40, 50)
True
5
```

## 9. Important Rules

1. `+` operator ব্যবহার করে দুটি Tuple যুক্ত করা যায়।
2. `*` operator ব্যবহার করে Tuple repeat করা যায়।
3. `in` operator element আছে কি না check করে।
4. `not in` operator element নেই কি না check করে।
5. Comparison Operator দিয়ে দুটি Tuple তুলনা করা যায়।
6. Tuple comparison বাম দিক থেকে শুরু হয়।
7. `len()` দিয়ে Tuple-এর মোট element সংখ্যা জানা যায়।
8. `for` loop দিয়ে Tuple-এর প্রতিটি element access করা যায়।
9. এসব operation সাধারণত Original Tuple পরিবর্তন করে না।

## 10. Common Mistakes

**Mistake 1: Concatenating Different Data Structures**

```python
numbers = (10, 20, 30)
values = [40, 50]

result = numbers + values
```

**Output:**
```text
TypeError: can only concatenate tuple (not "list") to tuple
```

কারণ সরাসরি Tuple এবং List concatenate করা যায় না।

**Correct Way:**

```python
numbers = (10, 20, 30)
values = (40, 50)

result = numbers + values

print(result)
```

**Output:**
```text
(10, 20, 30, 40, 50)
```

**Mistake 2: Forgetting That Repetition Creates a New Tuple**

```python
numbers = (10, 20, 30)

numbers * 2

print(numbers)
```

**Output:**
```text
(10, 20, 30)
```

কারণ `numbers * 2` একটি নতুন Tuple তৈরি করে। সেটি `numbers`-এ assign করা হয়নি।

**Mistake 3: Confusing in and not in**

```python
numbers = (10, 20, 30)

print(10 not in numbers)
```

**Output:**
```text
False
```

কারণ `10` Tuple-এর মধ্যে রয়েছে। তাই `10 not in numbers` এর ফলাফল `False`।

## 11. Practice Exercises

**Exercise 1:** দুটি Tuple concatenate করে নতুন Tuple তৈরি করো।

```python
tuple1 = (10, 20, 30)
tuple2 = (40, 50)
```

**Solution:**

```python
tuple1 = (10, 20, 30)
tuple2 = (40, 50)

result = tuple1 + tuple2

print(result)
```

**Output:**
```text
(10, 20, 30, 40, 50)
```

**Exercise 2:** একটি Tuple-এর element তিনবার repeat করো।

```python
numbers = (1, 2, 3)
```

**Solution:**

```python
numbers = (1, 2, 3)

print(numbers * 3)
```

**Output:**
```text
(1, 2, 3, 1, 2, 3, 1, 2, 3)
```

**Exercise 3:** Tuple-এর মধ্যে `50` আছে কি না check করো।

```python
numbers = (10, 20, 30, 40, 50)
```

**Solution:**

```python
numbers = (10, 20, 30, 40, 50)

print(50 in numbers)
```

**Output:**
```text
True
```

**Exercise 4:** দুটি Tuple compare করো।

```python
tuple1 = (10, 20, 30)
tuple2 = (10, 20, 40)
```

**Solution:**

```python
tuple1 = (10, 20, 30)
tuple2 = (10, 20, 40)

print(tuple1 == tuple2)
print(tuple1 < tuple2)
```

**Output:**
```text
False
True
```

**Exercise 5:** `for` loop ব্যবহার করে Tuple-এর সব element print করো।

```python
subjects = ("Python", "Java", "C++")
```

**Solution:**

```python
subjects = ("Python", "Java", "C++")

for subject in subjects:
    print(subject)
```

**Output:**
```text
Python
Java
C++
```

## 12. Chapter Summary

- `+` দিয়ে Tuple concatenate করা যায়।
- `*` দিয়ে Tuple repeat করা যায়।
- `in` এবং `not in` দিয়ে element check করা যায়।
- Comparison Operators দিয়ে দুটি Tuple তুলনা করা যায়।
- `len()` দিয়ে Tuple-এর length জানা যায়।
- `for` loop দিয়ে Tuple iterate করা যায়।

## 13. Self-Assessment Checklist

- [ ] Tuple Concatenation করতে পারি।
- [ ] Tuple Repetition করতে পারি।
- [ ] `in` এবং `not in` ব্যবহার করতে পারি।
- [ ] Tuple Comparison বুঝি।
- [ ] `len()` ব্যবহার করতে পারি।
- [ ] `for` loop দিয়ে Tuple iterate করতে পারি।
- [ ] একাধিক Tuple operation একসঙ্গে ব্যবহার করতে পারি।

## 14. Next Topic

**39. Tuple Built-in Functions in Python**

পরবর্তী topic-এ Tuple-এর সঙ্গে ব্যবহার করা যায় এমন গুরুত্বপূর্ণ built-in functions যেমন `max()`, `min()`, `sum()` এবং `sorted()` শিখব।