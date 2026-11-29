# **34. Tuple Immutability in Python**

## 1. Introduction

Python-এ Tuple হলো একটি **Immutable Data Structure**।

Immutable অর্থ হলো, Tuple তৈরি করার পর এর element সরাসরি পরিবর্তন, যোগ বা মুছে ফেলা যায় না।

```python
numbers = (10, 20, 30)

print(numbers)
```

**Output:**
```text
(10, 20, 30)
```

এখানে Tuple তৈরি হওয়ার পর এর element সরাসরি পরিবর্তন করা যাবে না।

## 2. What is Immutability?

Immutability হলো এমন একটি বৈশিষ্ট্য, যেখানে কোনো object তৈরি হওয়ার পর তার value পরিবর্তন করা যায় না।

Tuple-এর ক্ষেত্রে:

- Element পরিবর্তন করা যায় না।
- নতুন element সরাসরি যোগ করা যায় না।
- Existing element সরাসরি remove করা যায় না।

## 3. Cannot Change Tuple Elements

Tuple-এর কোনো element-এর value পরিবর্তন করার চেষ্টা করলে `TypeError` হয়।

**Example:**

```python
numbers = (10, 20, 30)

numbers[1] = 50

print(numbers)
```

**Output:**
```text
TypeError: 'tuple' object does not support item assignment
```

**Explanation:**

এখানে `numbers[1]`-এর value পরিবর্তন করে `50` করতে চাওয়া হয়েছে। কিন্তু Tuple immutable হওয়ায় এটি সম্ভব নয়।

## 4. Cannot Add Elements to a Tuple

Tuple তৈরি হওয়ার পর সরাসরি `append()` ব্যবহার করে নতুন element যোগ করা যায় না।

**Example:**

```python
numbers = (10, 20, 30)

numbers.append(40)
```

**Output:**
```text
AttributeError: 'tuple' object has no attribute 'append'
```

কারণ Tuple-এ `append()` method নেই।

## 5. Cannot Remove Elements from a Tuple

Tuple থেকে সরাসরি `remove()` ব্যবহার করে কোনো element মুছে ফেলা যায় না।

**Example:**

```python
numbers = (10, 20, 30)

numbers.remove(20)
```

**Output:**
```text
AttributeError: 'tuple' object has no attribute 'remove'
```

কারণ Tuple-এ `remove()` method নেই।

## 6. How to Modify a Tuple?

Tuple immutable হলেও প্রয়োজনে Tuple-কে List-এ convert করে পরিবর্তন করা যায়।

পরিবর্তন করার পর আবার List-কে Tuple-এ convert করা যায়।

**Example:**

```python
numbers = (10, 20, 30)

# Convert Tuple into List
temp = list(numbers)

# Modify the List
temp[1] = 50

# Convert List into Tuple
numbers = tuple(temp)

print(numbers)
```

**Output:**
```text
(10, 50, 30)
```

**Explanation:**

1. `list(numbers)` দিয়ে Tuple-কে List-এ convert করা হয়েছে।
2. List-এর দ্বিতীয় element পরিবর্তন করা হয়েছে।
3. `tuple(temp)` দিয়ে আবার Tuple তৈরি করা হয়েছে।

এভাবে নতুন Tuple তৈরি করে পরিবর্তিত value রাখা যায়।

## 7. Adding Elements by Creating a New Tuple

`+` operator ব্যবহার করে আগের Tuple-এর সঙ্গে নতুন Tuple যুক্ত করা যায়।

এতে original Tuple পরিবর্তন হয় না; বরং নতুন Tuple তৈরি হয়।

**Example:**

```python
numbers = (10, 20, 30)

numbers = numbers + (40,)

print(numbers)
```

**Output:**
```text
(10, 20, 30, 40)
```

**Explanation:**

- `(40,)` একটি single-element Tuple।
- `+` operator দুটি Tuple যুক্ত করেছে।
- নতুন Tuple-টি `numbers` variable-এ assign করা হয়েছে।

## 8. Removing Elements by Creating a New Tuple

Slicing ব্যবহার করে প্রয়োজনীয় element রেখে নতুন Tuple তৈরি করা যায়।

**Example:**

```python
numbers = (10, 20, 30, 40)

numbers = numbers[:1] + numbers[2:]

print(numbers)
```

**Output:**
```text
(10, 30, 40)
```

**Explanation:**

- `numbers[:1]` = `(10,)`
- `numbers[2:]` = `(30, 40)`
- দুটি অংশ যুক্ত করে নতুন Tuple তৈরি হয়েছে।

এখানে original Tuple-এর পরিবর্তে নতুন Tuple তৈরি করে `numbers`-এ রাখা হয়েছে।

## 9. Mutable Elements Inside a Tuple

Tuple immutable হলেও এর মধ্যে কোনো Mutable Object, যেমন List থাকলে সেই List-এর content পরিবর্তন করা যায়।

**Example:**

```python
data = (10, [20, 30], 40)

data[1].append(50)

print(data)
```

**Output:**
```text
(10, [20, 30, 50], 40)
```

**Explanation:**

- Tuple-এর element সরাসরি পরিবর্তন করা হয়নি।
- Tuple-এর ভিতরে থাকা List-এর content পরিবর্তন করা হয়েছে।
- তাই List-এর নতুন value দেখা যাচ্ছে।

**Important:** Tuple-এর ভিতরে থাকা List পরিবর্তন করা গেলেও Tuple-এর element-কে অন্য object দিয়ে replace করা যায় না।

## 10. Tuple vs List Mutability

| Feature | Tuple | List |
|---|---|---|
| Mutable | No | Yes |
| Element Change | No | Yes |
| Add Elements | No direct method | Yes |
| Remove Elements | No direct method | Yes |
| Syntax | `()` | `[]` |

## 11. Important Rules

1. Tuple হলো Immutable Data Structure।
2. Tuple-এর element সরাসরি পরিবর্তন করা যায় না।
3. Tuple-এ সরাসরি `append()` ব্যবহার করা যায় না।
4. Tuple থেকে সরাসরি `remove()` ব্যবহার করা যায় না।
5. List-এ convert করে পরিবর্তন করা সম্ভব।
6. `+` operator ব্যবহার করে নতুন Tuple তৈরি করা যায়।
7. Tuple-এর ভিতরে থাকা Mutable Object-এর content পরিবর্তন করা যায়।

## 12. Common Mistakes

**Mistake 1: Directly changing an element**

```python
numbers = (10, 20, 30)

numbers[0] = 100
```

**Output:**
```text
TypeError: 'tuple' object does not support item assignment
```

কারণ Tuple-এর element সরাসরি পরিবর্তন করা যায় না।

**Mistake 2: Forgetting the comma in a single-element Tuple**

```python
numbers = (10)

print(type(numbers))
```

**Output:**
```text
<class 'int'>
```

সঠিকভাবে Single-element Tuple তৈরি করতে comma দিতে হবে।

```python
numbers = (10,)

print(type(numbers))
```

**Output:**
```text
<class 'tuple'>
```

**Mistake 3: Thinking that concatenation modifies the original Tuple**

```python
numbers = (10, 20, 30)

numbers + (40,)

print(numbers)
```

**Output:**
```text
(10, 20, 30)
```

কারণ `+` একটি নতুন Tuple তৈরি করে। সেটি `numbers`-এ assign করা হয়নি।

## 13. Practice Exercises

**Exercise 1:** নিচের Tuple-এর দ্বিতীয় element পরিবর্তন করে `100` করো।

```python
numbers = (10, 20, 30)
```

**Solution:**
```python
numbers = (10, 20, 30)

temp = list(numbers)
temp[1] = 100

numbers = tuple(temp)

print(numbers)
```

**Output:**
```text
(10, 100, 30)
```

**Exercise 2:** Tuple-এর শেষে `40` যোগ করো।

```python
numbers = (10, 20, 30)
```

**Solution:**
```python
numbers = (10, 20, 30)

numbers = numbers + (40,)

print(numbers)
```

**Output:**
```text
(10, 20, 30, 40)
```

**Exercise 3:** Tuple থেকে `20` বাদ দিয়ে নতুন Tuple তৈরি করো।

```python
numbers = (10, 20, 30, 40)
```

**Solution:**
```python
numbers = (10, 20, 30, 40)

numbers = numbers[:1] + numbers[2:]

print(numbers)
```

**Output:**
```text
(10, 30, 40)
```

**Exercise 4:** Tuple-এর ভিতরে থাকা List-এর একটি element যোগ করো।

```python
data = (10, [20, 30], 40)
```

**Solution:**
```python
data = (10, [20, 30], 40)

data[1].append(50)

print(data)
```

**Output:**
```text
(10, [20, 30, 50], 40)
```

## 14. Chapter Summary

- Tuple একটি Immutable Data Structure।
- Tuple-এর element সরাসরি পরিবর্তন করা যায় না।
- Tuple-এ সরাসরি element add বা remove করা যায় না।
- List-এ convert করে পরিবর্তন করা যায়।
- `+` operator দিয়ে নতুন Tuple তৈরি করা যায়।
- Tuple-এর ভিতরে থাকা List-এর content পরিবর্তন করা যায়।

## 15. Self-Assessment Checklist

- [ ] Immutability বুঝি।
- [ ] Tuple কেন Immutable তা বুঝি।
- [ ] Tuple element পরিবর্তন করলে কী error হয় জানি।
- [ ] Tuple-কে List-এ convert করতে পারি।
- [ ] পরিবর্তিত List-কে আবার Tuple-এ convert করতে পারি।
- [ ] `+` operator ব্যবহার করে নতুন Tuple তৈরি করতে পারি।
- [ ] Tuple-এর ভিতরে থাকা List পরিবর্তন করতে পারি।

## 16. Next Topic

**35. Tuple Packing and Unpacking in Python**

পরবর্তী topic-এ Tuple Packing এবং Unpacking কীভাবে কাজ করে তা শিখব।