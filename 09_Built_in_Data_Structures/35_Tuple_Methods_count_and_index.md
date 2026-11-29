# **35. Tuple Packing and Unpacking in Python**

## 1. Introduction

Python-এ **Tuple Packing** এবং **Tuple Unpacking** হলো Tuple-এর দুটি গুরুত্বপূর্ণ concept।

- **Tuple Packing:** একাধিক value একসঙ্গে একটি Tuple-এর মধ্যে রাখা।
- **Tuple Unpacking:** একটি Tuple-এর value আলাদা আলাদা variable-এ রাখা।

## 2. Tuple Packing

একাধিক value একসঙ্গে একটি Tuple-এর মধ্যে রাখাকে Tuple Packing বলে।

```python
student = "Masum", 22, "CSE"

print(student)
print(type(student))
```

**Output:**
```text
('Masum', 22, 'CSE')
<class 'tuple'>
```

এখানে তিনটি value একসঙ্গে `student` Tuple-এর মধ্যে রাখা হয়েছে।

এটিই Tuple Packing।

### Tuple Packing with Parentheses

Parentheses ব্যবহার করেও Tuple Packing করা যায়।

```python
student = ("Masum", 22, "CSE")

print(student)
```

**Output:**
```text
('Masum', 22, 'CSE')
```

## 3. Tuple Unpacking

একটি Tuple-এর value আলাদা আলাদা variable-এ রাখাকে Tuple Unpacking বলে।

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

এখানে:
- `name` পেয়েছে `"Masum"`।
- `age` পেয়েছে `22`।
- `department` পেয়েছে `"CSE"`।

## 4. Number of Variables Must Match

সাধারণ Tuple Unpacking-এর সময় variable-এর সংখ্যা এবং Tuple-এর element-এর সংখ্যা সমান হতে হবে।

**Example 1: Correct Unpacking**

```python
numbers = (10, 20, 30)

a, b, c = numbers

print(a, b, c)
```

**Output:**
```text
10 20 30
```

**Example 2: Incorrect Unpacking**

```python
numbers = (10, 20, 30)

a, b = numbers
```

**Output:**
```text
ValueError: too many values to unpack (expected 2)
```

কারণ Tuple-এ তিনটি value আছে, কিন্তু variable দেওয়া হয়েছে দুটি।

## 5. Unpacking with Different Data Types

Tuple-এর বিভিন্ন data type-এর value আলাদা variable-এ unpack করা যায়।

```python
data = ("Masum", 3.95, True)

name, cgpa, status = data

print(name)
print(cgpa)
print(status)
```

**Output:**
```text
Masum
3.95
True
```

## 6. Unpacking Using Asterisk (*)

Asterisk (`*`) ব্যবহার করে একাধিক element একটি List-এর মধ্যে রাখা যায়।

এটি Extended Iterable Unpacking নামে পরিচিত।

```python
numbers = (10, 20, 30, 40, 50)

first, *middle, last = numbers

print(first)
print(middle)
print(last)
```

**Output:**
```text
10
[20, 30, 40]
50
```

**Explanation:**

- `first` পেয়েছে প্রথম value।
- `middle` পেয়েছে মাঝের সব value।
- `last` পেয়েছে শেষ value।

মনে রাখতে হবে, `*` দিয়ে পাওয়া variable-এর value একটি List হয়।

## 7. Unpacking with * at the Beginning

Asterisk ব্যবহার করে প্রথমে একাধিক value একটি List-এ রাখা যায়।

```python
numbers = (10, 20, 30, 40, 50)

*first, last = numbers

print(first)
print(last)
```

**Output:**
```text
[10, 20, 30, 40]
50
```

এখানে `first` variable-এ শেষ element ছাড়া বাকি সব value রাখা হয়েছে।

## 8. Unpacking with * at the End

Asterisk ব্যবহার করে শেষে একাধিক value একটি List-এ রাখা যায়।

```python
numbers = (10, 20, 30, 40, 50)

first, *remaining = numbers

print(first)
print(remaining)
```

**Output:**
```text
10
[20, 30, 40, 50]
```

এখানে `first` প্রথম value পেয়েছে এবং `remaining` বাকি সব value পেয়েছে।

## 9. Swapping Variables Using Tuple Unpacking

Tuple Packing এবং Unpacking ব্যবহার করে সহজেই দুটি variable-এর value swap করা যায়।

```python
a = 10
b = 20

a, b = b, a

print("a =", a)
print("b =", b)
```

**Output:**
```text
a = 20
b = 10
```

এখানে temporary variable ছাড়াই দুটি variable-এর value পরিবর্তন হয়েছে।

## 10. Returning Multiple Values from a Function

Python-এ একটি function থেকে একাধিক value return করা যায়। এক্ষেত্রে Python স্বয়ংক্রিয়ভাবে একটি Tuple তৈরি করে।

```python
def student_info():
    return "Masum", 22, "CSE"

name, age, department = student_info()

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

এখানে function তিনটি value return করেছে এবং সেগুলো আলাদা variable-এ unpack হয়েছে।

## 11. Important Rules

1. Tuple Packing-এ একাধিক value একটি Tuple-এ রাখা হয়।
2. Tuple Unpacking-এ Tuple-এর value আলাদা variable-এ রাখা হয়।
3. সাধারণ unpacking-এ variable এবং element-এর সংখ্যা সমান হতে হয়।
4. Unpacking করার সময় value-এর order বজায় থাকে।
5. `*` ব্যবহার করে একাধিক value একটি List-এ রাখা যায়।
6. একটি unpacking statement-এ সর্বোচ্চ একটি starred target ব্যবহার করা যায়।
7. Tuple Unpacking ব্যবহার করে variable swap করা যায়।

## 12. Common Mistakes

**Mistake 1: Using fewer variables**

```python
numbers = (10, 20, 30)

a, b = numbers
```

**Output:**
```text
ValueError: too many values to unpack (expected 2)
```

সাধারণ unpacking-এর সময় variable-এর সংখ্যা Tuple-এর element সংখ্যার সমান হতে হবে।

**Mistake 2: Using more variables**

```python
numbers = (10, 20)

a, b, c = numbers
```

**Output:**
```text
ValueError: not enough values to unpack (expected 3, got 2)
```

কারণ Tuple-এ দুটি value আছে, কিন্তু variable দেওয়া হয়েছে তিনটি।

**Mistake 3: Forgetting that starred unpacking creates a List**

```python
numbers = (10, 20, 30, 40)

first, *remaining = numbers

print(type(remaining))
```

**Output:**
```text
<class 'list'>
```

মনে রাখতে হবে, `*` দিয়ে unpack করা অংশ একটি List হয়, Tuple নয়।

## 13. Practice Exercises

**Exercise 1:** Tuple Packing ব্যবহার করে তিনটি value একটি Tuple-এ রাখো।

```python
# Your task:
# Store your name, age and department in a Tuple.
```

**Solution:**
```python
student = "Masum", 22, "CSE"

print(student)
```

**Output:**
```text
('Masum', 22, 'CSE')
```

**Exercise 2:** Tuple Unpacking ব্যবহার করে তিনটি value আলাদা variable-এ রাখো।

```python
numbers = (10, 20, 30)
```

**Solution:**
```python
numbers = (10, 20, 30)

a, b, c = numbers

print(a)
print(b)
print(c)
```

**Output:**
```text
10
20
30
```

**Exercise 3:** Asterisk ব্যবহার করে মাঝের value-গুলো আলাদা করো।

```python
numbers = (10, 20, 30, 40, 50)
```

**Solution:**
```python
numbers = (10, 20, 30, 40, 50)

first, *middle, last = numbers

print(middle)
```

**Output:**
```text
[20, 30, 40]
```

**Exercise 4:** Tuple Unpacking ব্যবহার করে দুটি variable-এর value swap করো।

```python
a = 100
b = 200
```

**Solution:**
```python
a = 100
b = 200

a, b = b, a

print(a, b)
```

**Output:**
```text
200 100
```

## 14. Chapter Summary

- Tuple Packing একাধিক value-কে একটি Tuple-এ রাখে।
- Tuple Unpacking Tuple-এর value আলাদা variable-এ রাখে।
- সাধারণ unpacking-এ variable ও element-এর সংখ্যা সমান হতে হয়।
- `*` দিয়ে একাধিক value একটি List-এ রাখা যায়।
- Tuple Unpacking দিয়ে variable swap করা যায়।
- Function থেকে একাধিক value return এবং unpack করা যায়।

## 15. Self-Assessment Checklist

- [ ] Tuple Packing বুঝি।
- [ ] Tuple Unpacking করতে পারি।
- [ ] Variable ও element-এর সংখ্যা মিলিয়ে unpack করতে পারি।
- [ ] Asterisk (`*`) ব্যবহার করে unpack করতে পারি।
- [ ] Variable swapping করতে পারি।
- [ ] Function থেকে multiple values return ও unpack করতে পারি।

## 16. Next Topic

**36. Nested Tuples in Python**

পরবর্তী topic-এ Nested Tuple কী এবং একটি Tuple-এর ভিতরে কীভাবে আরেকটি Tuple রাখা যায়, তা শিখব।