# 77. Iterating Through Different Data Structures in Python

## 1. Introduction

Python-এ কোনো data structure-এর elements একে একে access করাকে **Iteration** বলা হয়।

Iteration করার জন্য সাধারণত `for` এবং `while` loop ব্যবহার করা হয়।

Python-এর বিভিন্ন data structure-এর মধ্যে রয়েছে:

- List
- Tuple
- Set
- Dictionary
- String

প্রতিটি data structure-এর elements Loop ব্যবহার করে access করা যায়।

## 2. Iterating Through a List

List-এর প্রতিটি element access করার জন্য `for` loop ব্যবহার করা যায়।

### Example:

```python
numbers = [10, 20, 30, 40]

for number in numbers:
    print(number)
```

**Output:**
```text
10
20
30
40
```

**Explanation:**

- `for` loop List-এর প্রতিটি element access করে।
- প্রতিটি element `number` variable-এ সংরক্ষিত হয়।
- `print()` প্রতিটি value output দেখায়।

## 3. Iterating Through a Tuple

Tuple-এর elements-ও `for` loop দিয়ে access করা যায়।

### Example:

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

**Explanation:**

Tuple immutable হলেও এর elements Loop দিয়ে access করা যায়।

## 4. Iterating Through a Set

Set-এর elements access করার জন্যও `for` loop ব্যবহার করা যায়।

### Example:

```python
numbers = {10, 20, 30, 40}

for number in numbers:
    print(number)
```

**Possible Output:**
```text
40
10
20
30
```

**Explanation:**

- `for` loop Set-এর প্রতিটি element access করে।
- Set-এর নির্দিষ্ট order নেই।
- তাই output-এর order পরিবর্তিত হতে পারে।

## 5. Iterating Through a Dictionary

Dictionary-তে Key এবং Value থাকে। Loop ব্যবহার করে এগুলো বিভিন্নভাবে access করা যায়।

### Method 1: Iterating Through Keys

Dictionary-এর উপর সরাসরি `for` loop চালালে Keys পাওয়া যায়।

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

for key in student:
    print(key)
```

**Output:**
```text
name
age
department
```

### Method 2: Iterating Through Values

`values()` method ব্যবহার করে Dictionary-এর Values access করা যায়।

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

for value in student.values():
    print(value)
```

**Output:**
```text
Masum
22
CSE
```

### Method 3: Iterating Through Keys and Values

`items()` method ব্যবহার করে একই সঙ্গে Key এবং Value access করা যায়।

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

for key, value in student.items():
    print(key, ":", value)
```

**Output:**
```text
name : Masum
age : 22
department : CSE
```

**Explanation:**

- `keys()` → শুধু Keys দেয়।
- `values()` → শুধু Values দেয়।
- `items()` → Key এবং Value pairs দেয়।

## 6. Iterating Through a String

String-এর প্রতিটি character Loop ব্যবহার করে access করা যায়।

### Example:

```python
name = "Masum"

for character in name:
    print(character)
```

**Output:**
```text
M
a
s
u
m
```

**Explanation:**

String একটি sequence of characters। তাই Loop দিয়ে প্রতিটি character access করা যায়।

## 7. Iterating Using range()

`range()` function ব্যবহার করে List-এর elements index অনুযায়ী access করা যায়।

### Example:

```python
numbers = [10, 20, 30, 40]

for i in range(len(numbers)):
    print(numbers[i])
```

**Output:**
```text
10
20
30
40
```

**Explanation:**

- `len(numbers)` List-এর মোট elements সংখ্যা দেয়।
- `range()` index তৈরি করে।
- `numbers[i]` ব্যবহার করে প্রতিটি element access করা হয়।

## 8. Iterating Using enumerate()

`enumerate()` ব্যবহার করে একই সঙ্গে element-এর index এবং value পাওয়া যায়।

### Example:

```python
fruits = ["Apple", "Banana", "Mango"]

for index, fruit in enumerate(fruits):
    print(index, fruit)
```

**Output:**
```text
0 Apple
1 Banana
2 Mango
```

**Explanation:**

- `enumerate()` index এবং value একসঙ্গে দেয়।
- Default index `0` থেকে শুরু হয়।
- `enumerate(fruits, start=1)` ব্যবহার করলে index `1` থেকে শুরু হবে।

### Example: Starting Index from 1

```python
fruits = ["Apple", "Banana", "Mango"]

for index, fruit in enumerate(fruits, start=1):
    print(index, fruit)
```

**Output:**
```text
1 Apple
2 Banana
3 Mango
```

## 9. Iterating Using while Loop

`while` loop ব্যবহার করেও List-এর elements একে একে access করা যায়।

### Example:

```python
numbers = [10, 20, 30, 40]

i = 0

while i < len(numbers):
    print(numbers[i])
    i += 1
```

**Output:**
```text
10
20
30
40
```

**Explanation:**

- `i = 0` দিয়ে index শুরু হয়েছে।
- `while` loop index-এর সীমা পর্যন্ত চলবে।
- `i += 1` প্রতিবার index বাড়াবে।

## 10. Iterating Through Nested Data Structures

Nested data structure-এর elements access করার জন্য একাধিক Loop ব্যবহার করা যায়।

### Example 1: Nested List

```python
numbers = [[1, 2], [3, 4], [5, 6]]

for row in numbers:
    for number in row:
        print(number)
```

**Output:**
```text
1
2
3
4
5
6
```

**Explanation:**

- Outer loop প্রতিটি nested List access করে।
- Inner loop সেই List-এর elements access করে।

### Example 2: Nested Dictionary

```python
students = {
    "student1": {
        "name": "Masum",
        "age": 22
    },
    "student2": {
        "name": "Rahim",
        "age": 23
    }
}

for student_id, details in students.items():
    print(student_id)

    for key, value in details.items():
        print(key, ":", value)
```

**Output:**
```text
student1
name : Masum
age : 22
student2
name : Rahim
age : 23
```

## 11. Using break and continue During Iteration

Loop-এর iteration control করার জন্য `break` এবং `continue` ব্যবহার করা যায়।

### Example 1: Using break

`break` ব্যবহার করলে Loop সম্পূর্ণ বন্ধ হয়ে যায়।

```python
numbers = [10, 20, 30, 40, 50]

for number in numbers:
    if number == 30:
        break

    print(number)
```

**Output:**
```text
10
20
```

### Example 2: Using continue

`continue` ব্যবহার করলে বর্তমান iteration skip করে পরবর্তী iteration শুরু হয়।

```python
numbers = [10, 20, 30, 40, 50]

for number in numbers:
    if number == 30:
        continue

    print(number)
```

**Output:**
```text
10
20
40
50
```

## 12. Modifying Data During Iteration

Iteration করার সময় একই List থেকে element remove করলে কিছু elements skip হয়ে যেতে পারে।

### Example:

```python
numbers = [10, 20, 30, 40, 50]

for number in numbers:
    if number == 20:
        numbers.remove(number)

print(numbers)
```

**Output:**
```text
[10, 30, 40, 50]
```

এখানে List পরিবর্তন করতে গিয়ে unexpected behavior তৈরি হতে পারে।

**Better Way:**

একটি নতুন List তৈরি করে প্রয়োজনীয় elements রাখা যায়।

```python
numbers = [10, 20, 30, 40, 50]

result = []

for number in numbers:
    if number != 20:
        result.append(number)

print(result)
```

**Output:**
```text
[10, 30, 40, 50]
```

## 13. Data Structures Iteration Comparison

| Data Structure | What We Can Access |
|---|---|
| List | Elements |
| Tuple | Elements |
| Set | Elements |
| Dictionary | Keys, Values, Key-value pairs |
| String | Characters |

**Important:** সবগুলো data structure-এর উপর `for` loop ব্যবহার করা যায়। তবে Dictionary-এর ক্ষেত্রে `keys()`, `values()` এবং `items()` বিশেষভাবে কাজে লাগে।

## 14. Important Points to Remember

1. Iteration মানে elements একে একে access করা।
2. `for` loop সবচেয়ে common iteration method।
3. `while` loop দিয়েও iteration করা যায়।
4. List, Tuple এবং Set-এর elements সরাসরি access করা যায়।
5. Dictionary-এর উপর সরাসরি Loop চালালে Keys পাওয়া যায়।
6. `values()` দিয়ে Dictionary-এর Values পাওয়া যায়।
7. `items()` দিয়ে Key-value pairs পাওয়া যায়।
8. `enumerate()` index এবং value একসঙ্গে দেয়।
9. `range(len())` ব্যবহার করে index অনুযায়ী iteration করা যায়।
10. Nested data structures-এর জন্য nested loops ব্যবহার করা যায়।
11. `break` Loop বন্ধ করে।
12. `continue` বর্তমান iteration skip করে।

## 15. Common Beginner Mistakes

### Mistake 1: Forgetting Dictionary Values

```python
student = {
    "name": "Masum",
    "age": 22
}

for item in student:
    print(item)
```

**Output:**
```text
name
age
```

**Reason:** Dictionary-এর উপর সরাসরি Loop চালালে Keys পাওয়া যায়।

**Correct Way:**

```python
for item in student.values():
    print(item)
```

**Output:**
```text
Masum
22
```

### Mistake 2: Forgetting to Update while Loop Index

```python
numbers = [10, 20, 30]

i = 0

while i < len(numbers):
    print(numbers[i])
```

**Problem:** এখানে `i` বাড়ানো হয়নি। তাই Loop কখনো শেষ হবে না।

**Correct Way:**

```python
numbers = [10, 20, 30]

i = 0

while i < len(numbers):
    print(numbers[i])
    i += 1
```

**Output:**
```text
10
20
30
```

### Mistake 3: Expecting Fixed Set Order

```python
numbers = {10, 20, 30}

for number in numbers:
    print(number)
```

**Reason:** Set-এর নির্দিষ্ট order নেই। তাই output-এর order নিশ্চিত নয়।

## 16. Practice Exercises with Solutions

### Exercise 1: List Iteration

একটি List-এর সব elements print করো।

```python
numbers = [5, 10, 15, 20]

for number in numbers:
    print(number)
```

**Output:**
```text
5
10
15
20
```

### Exercise 2: Dictionary Iteration

Dictionary-এর সব Keys এবং Values print করো।

```python
student = {
    "name": "Masum",
    "age": 22,
    "department": "CSE"
}

for key, value in student.items():
    print(key, value)
```

**Output:**
```text
name Masum
age 22
department CSE
```

### Exercise 3: enumerate()

Index এবং value একসঙ্গে print করো।

```python
fruits = ["Apple", "Banana", "Mango"]

for index, fruit in enumerate(fruits):
    print(index, fruit)
```

**Output:**
```text
0 Apple
1 Banana
2 Mango
```

### Exercise 4: Sum of List Elements

Loop ব্যবহার করে List-এর সব elements-এর যোগফল বের করো।

```python
numbers = [10, 20, 30, 40]

total = 0

for number in numbers:
    total += number

print("Total:", total)
```

**Output:**
```text
Total: 100
```

### Exercise 5: Nested List Iteration

Nested List-এর সব elements print করো।

```python
numbers = [[1, 2], [3, 4], [5, 6]]

for row in numbers:
    for number in row:
        print(number)
```

**Output:**
```text
1
2
3
4
5
6
```

## 17. Chapter Summary

এই topic-এ আমরা শিখেছি:

- Iteration কী এবং কেন প্রয়োজন।
- List, Tuple ও Set-এর iteration।
- Dictionary-এর Keys, Values এবং Items access।
- String-এর character iteration।
- `range()` এবং `enumerate()` ব্যবহার।
- `while` loop দিয়ে iteration।
- Nested data structures-এর iteration।
- `break` এবং `continue` ব্যবহার।
- Iteration করার সময় common mistakes।

## 18. Self-Assessment Checklist

নিজেকে যাচাই করো:

- [ ] Iteration কী বুঝতে পারি।
- [ ] List, Tuple ও Set-এর উপর Loop চালাতে পারি।
- [ ] Dictionary-এর Keys এবং Values access করতে পারি।
- [ ] `items()` ব্যবহার করতে পারি।
- [ ] String-এর প্রতিটি character access করতে পারি।
- [ ] `range()` ব্যবহার করে iteration করতে পারি।
- [ ] `enumerate()` ব্যবহার করতে পারি।
- [ ] `while` loop দিয়ে iteration করতে পারি।
- [ ] Nested data structures access করতে পারি।
- [ ] `break` এবং `continue` ব্যবহার করতে পারি।

## 19. Next Topic

**Topic 78: Nested Data Structures in Real Programs**

পরবর্তী topic-এ আমরা বাস্তব প্রোগ্রামে Nested List, Tuple, Set এবং Dictionary কীভাবে ব্যবহার করা হয় তা শিখব।