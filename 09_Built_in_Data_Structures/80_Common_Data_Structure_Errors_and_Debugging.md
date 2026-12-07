# 80. Common Data Structure Errors and Debugging in Python

## 1. Introduction

Python-এ List, Tuple, Set এবং Dictionary নিয়ে কাজ করার সময় বিভিন্ন ধরনের error হতে পারে।

সাধারণত ভুল Index ব্যবহার, ভুল Key access, ভুল data type এবং unsupported operation-এর কারণে এসব error দেখা যায়।

**Debugging** হলো program-এর error খুঁজে বের করা এবং সেগুলো ঠিক করার প্রক্রিয়া।

এই topic-এ আমরা Data Structures-এর common errors এবং তাদের solutions শিখব।

---

## 2. IndexError

**IndexError** হয় যখন List বা Tuple-এর এমন কোনো index access করার চেষ্টা করা হয়, যা collection-এর মধ্যে নেই।

### Example:

```python
numbers = [10, 20, 30]

print(numbers[5])
```

**Output:**

```text
IndexError: list index out of range
```

**Reason:**

এখানে List-এ মোট ৩টি element রয়েছে। তাই valid index হলো `0`, `1` এবং `2`।

কিন্তু আমরা `5` নম্বর index access করার চেষ্টা করেছি।

**Correct Way:**

```python
numbers = [10, 20, 30]

print(numbers[2])
```

**Output:**

```text
30
```

**Another Way:**

Index valid কি না পরীক্ষা করতে `len()` ব্যবহার করা যায়।

```python
numbers = [10, 20, 30]

index = 2

if index < len(numbers):
    print(numbers[index])
else:
    print("Invalid Index")
```

**Output:**

```text
30
```

---

## 3. KeyError

**KeyError** হয় যখন Dictionary-তে নেই এমন কোনো Key দিয়ে Value access করার চেষ্টা করা হয়।

### Example:

```python
student = {
    "name": "Masum",
    "age": 22
}

print(student["cgpa"])
```

**Output:**

```text
KeyError: 'cgpa'
```

**Reason:**

Dictionary-তে `"cgpa"` নামে কোনো Key নেই।

**Correct Way 1: Using get()**

```python
student = {
    "name": "Masum",
    "age": 22
}

print(student.get("cgpa", "Not Found"))
```

**Output:**

```text
Not Found
```

**Correct Way 2: Using in**

```python
student = {
    "name": "Masum",
    "age": 22
}

if "cgpa" in student:
    print(student["cgpa"])
else:
    print("CGPA Not Found")
```

**Output:**

```text
CGPA Not Found
```

---

## 4. TypeError

**TypeError** হয় যখন কোনো operation ভুল বা unsupported data type-এর উপর ব্যবহার করা হয়।

### Example 1: Adding a String to an Integer

```python
numbers = [10, 20, 30]

result = numbers + "40"

print(result)
```

**Output:**

```text
TypeError
```

**Reason:**

List-এর সাথে সরাসরি String যোগ করা যায় না।

**Correct Way:**

```python
numbers = [10, 20, 30]

result = numbers + [40]

print(result)
```

**Output:**

```text
[10, 20, 30, 40]
```

### Example 2: Using join() with Integers

```python
numbers = [10, 20, 30]

result = "-".join(numbers)

print(result)
```

**Output:**

```text
TypeError
```

**Reason:**

`join()` method-এর elements অবশ্যই String হতে হবে।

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

---

## 5. ValueError

**ValueError** হয় যখন কোনো function সঠিক data type পেলেও এমন value পায়, যা operation-এর জন্য গ্রহণযোগ্য নয়।

### Example: Using remove() with a Missing Value

```python
numbers = [10, 20, 30]

numbers.remove(50)
```

**Output:**

```text
ValueError: list.remove(x): x not in list
```

**Reason:**

List-এর মধ্যে `50` নেই।

**Correct Way:**

```python
numbers = [10, 20, 30]

if 50 in numbers:
    numbers.remove(50)
else:
    print("Value Not Found")
```

**Output:**

```text
Value Not Found
```

---

## 6. AttributeError

**AttributeError** হয় যখন কোনো object-এর নেই এমন method বা attribute ব্যবহার করার চেষ্টা করা হয়।

### Example:

```python
numbers = [10, 20, 30]

numbers.add(40)
```

**Output:**

```text
AttributeError
```

**Reason:**

List-এর `add()` method নেই। `add()` method Set-এর জন্য ব্যবহার করা হয়।

**Correct Way:**

```python
numbers = [10, 20, 30]

numbers.append(40)

print(numbers)
```

**Output:**

```text
[10, 20, 30, 40]
```

---

## 7. Duplicate Values in Sets

Set duplicate values রাখে না। তাই একই value একাধিকবার যোগ করলেও সেটি একবারই থাকবে।

### Example:

```python
numbers = {10, 20, 30}

numbers.add(20)

print(numbers)
```

**Output (order may vary):**

```text
{10, 20, 30}
```

**Explanation:**

এখানে কোনো error হয়নি। Set-এর বৈশিষ্ট্য অনুযায়ী duplicate value automatically বাদ পড়েছে।

---

## 8. Modifying a Tuple

Tuple হলো Immutable Data Structure। তাই Tuple তৈরি করার পর এর element সরাসরি পরিবর্তন করা যায় না।

### Example:

```python
numbers = (10, 20, 30)

numbers[0] = 100
```

**Output:**

```text
TypeError: 'tuple' object does not support item assignment
```

**Reason:**

Tuple-এর element পরিবর্তন করা যায় না।

**Correct Way:**

প্রয়োজনে Tuple-কে List-এ convert করে পরিবর্তন করা যায়।

```python
numbers = (10, 20, 30)

numbers = list(numbers)

numbers[0] = 100

numbers = tuple(numbers)

print(numbers)
```

**Output:**

```text
(100, 20, 30)
```

---

## 9. Unhashable Type Error

Set-এর element এবং Dictionary-এর Key অবশ্যই Hashable হতে হয়।

List এবং Dictionary Hashable নয়। তাই এগুলো সরাসরি Set-এর element বা Dictionary-এর Key হিসেবে ব্যবহার করা যায় না।

### Example 1: List Inside a Set

```python
numbers = {1, 2, [3, 4]}

print(numbers)
```

**Output:**

```text
TypeError: unhashable type: 'list'
```

**Reason:**

List mutable এবং unhashable। তাই Set-এর element হিসেবে List ব্যবহার করা যায় না।

**Correct Way:**

Tuple ব্যবহার করা যায়, কারণ সাধারণত Tuple-এর সব elements hashable হলে Tuple-টিও hashable হয়।

```python
numbers = {1, 2, (3, 4)}

print(numbers)
```

**Output (order may vary):**

```text
{1, 2, (3, 4)}
```

### Example 2: List as Dictionary Key

```python
student = {
    ["name"]: "Masum"
}

print(student)
```

**Output:**

```text
TypeError: unhashable type: 'list'
```

**Correct Way:**

```python
student = {
    "name": "Masum"
}

print(student)
```

**Output:**

```text
{'name': 'Masum'}
```

---

## 10. Modifying a List During Iteration

Loop চলার সময় একই List থেকে element remove করলে কিছু elements skip হয়ে যেতে পারে।

### Example:

```python
numbers = [10, 20, 30, 40, 50]

for number in numbers:
    if number % 2 == 0:
        numbers.remove(number)

print(numbers)
```

**Output:**

```text
[20, 40]
```

**Reason:**

List থেকে element remove হওয়ার কারণে পরবর্তী elements-এর index পরিবর্তিত হয়। ফলে কিছু elements skip হয়ে যায়।

**Correct Way: Using List Comprehension**

```python
numbers = [10, 20, 30, 40, 50]

result = [number for number in numbers if number % 2 != 0]

print(result)
```

**Output:**

```text
[10, 30, 50]
```

এখানে নতুন List তৈরি করে শুধু Odd Numbers রাখা হয়েছে।

---

## 11. Nested Data Structure Errors

Nested List বা Dictionary access করার সময় ভুল index বা key ব্যবহার করলে error হতে পারে।

### Example 1: Wrong Nested List Index

```python
students = [
    ["Masum", 22],
    ["Rahim", 23]
]

print(students[0][5])
```

**Output:**

```text
IndexError: list index out of range
```

**Reason:**

প্রথম Student-এর List-এ মাত্র দুটি elements রয়েছে।

**Correct Way:**

```python
print(students[0][1])
```

**Output:**

```text
22
```

### Example 2: Wrong Nested Dictionary Key

```python
student = {
    "name": "Masum",
    "details": {
        "department": "CSE",
        "cgpa": 3.95
    }
}

print(student["details"]["age"])
```

**Output:**

```text
KeyError: 'age'
```

**Reason:**

Nested Dictionary-তে `"age"` নামে কোনো Key নেই।

**Correct Way:**

```python
print(student["details"]["cgpa"])
```

**Output:**

```text
3.95
```

---

## 12. Debugging Techniques

Python program-এর error খুঁজে বের করার জন্য কয়েকটি সহজ technique ব্যবহার করা যায়।

### 12.1 Using print()

`print()` ব্যবহার করে variable-এর বর্তমান value পরীক্ষা করা যায়।

```python
numbers = [10, 20, 30]

print("Current List:", numbers)

numbers.append(40)

print("Updated List:", numbers)
```

**Output:**

```text
Current List: [10, 20, 30]
Updated List: [10, 20, 30, 40]
```

### 12.2 Using type()

কোনো variable-এর data type পরীক্ষা করতে `type()` ব্যবহার করা হয়।

```python
numbers = [10, 20, 30]

print(type(numbers))
```

**Output:**

```text
<class 'list'>
```

### 12.3 Using len()

কোনো collection-এ মোট কয়টি element আছে তা জানতে `len()` ব্যবহার করা হয়।

```python
numbers = [10, 20, 30, 40]

print(len(numbers))
```

**Output:**

```text
4
```

### 12.4 Using try-except

Program চালানোর সময় কোনো error হলে সেটি handle করার জন্য `try-except` ব্যবহার করা যায়।

```python
numbers = [10, 20, 30]

try:
    print(numbers[5])
except IndexError:
    print("Invalid Index")
```

**Output:**

```text
Invalid Index
```

**Explanation:**

- `try` block-এ risky code রাখা হয়।
- Error হলে matching `except` block execute হয়।
- এতে program error handle করতে পারে।

**Important:** `try-except` ব্যবহার করার আগে সম্ভব হলে error-এর মূল কারণ ঠিক করা উচিত।

---

## 13. Common Data Structure Errors Summary

| Error | Common Reason |
|---|---|
| IndexError | Invalid List or Tuple index |
| KeyError | Missing Dictionary key |
| TypeError | Unsupported operation or wrong type |
| ValueError | Invalid value for an operation |
| AttributeError | Using a method that does not exist |
| Unhashable Type Error | Using an unhashable object as a Set element or Dictionary key |

---

## 14. Important Points to Remember

1. IndexError হয় invalid index access করলে।
2. KeyError হয় Dictionary-তে নেই এমন Key access করলে।
3. TypeError হয় unsupported operation বা ভুল type ব্যবহার করলে।
4. ValueError হয় operation-এর জন্য invalid value দিলে।
5. AttributeError হয় object-এর নেই এমন method ব্যবহার করলে।
6. List এবং Dictionary সরাসরি Set-এর element হতে পারে না।
7. Dictionary-এর Key অবশ্যই Hashable হতে হয়।
8. Tuple Immutable, তাই এর element সরাসরি modify করা যায় না।
9. Loop চলার সময় একই List modify করলে elements skip হতে পারে।
10. `print()`, `type()` এবং `len()` debugging-এ সাহায্য করে।
11. `try-except` ব্যবহার করে নির্দিষ্ট error handle করা যায়।
12. Error message ভালোভাবে পড়লে সমস্যার কারণ খুঁজে পাওয়া সহজ হয়।

---

## 15. Common Beginner Mistakes

### Mistake 1: Ignoring the Error Message

```python
numbers = [10, 20, 30]

print(numbers[5])
```

**Output:**

```text
IndexError: list index out of range
```

**Solution:** Error message পড়ে বুঝতে হবে যে ব্যবহৃত index List-এর সীমার বাইরে।

### Mistake 2: Using the Wrong Method

```python
numbers = [10, 20, 30]

numbers.add(40)
```

**Output:**

```text
AttributeError
```

**Solution:** List-এর জন্য `append()` ব্যবহার করতে হবে।

### Mistake 3: Assuming get() and [] Behave the Same

```python
student = {"name": "Masum"}

print(student.get("age"))
print(student["age"])
```

**Output:**

```text
None
KeyError: 'age'
```

**Solution:** Key না থাকলে error এড়াতে `get()` ব্যবহার করা যায়। তবে `get()` Key না পেলে default হিসেবে `None` return করে, যদি অন্য default value দেওয়া না হয়।

### Mistake 4: Forgetting Data Type

```python
numbers = [10, 20, 30]

print(numbers + [40])
```

**Output:**

```text
[10, 20, 30, 40]
```

**Solution:** List-এর সাথে List যোগ করতে হবে। List-এর সাথে সরাসরি Integer বা String যোগ করা যাবে না।

---

## 16. Practice Exercises

### Exercise 1: Find the Error

নিচের code-এ কী error হবে?

```python
numbers = [10, 20, 30]

print(numbers[4])
```

**Solution:**

```text
IndexError
```

কারণ index `4` List-এর মধ্যে নেই।

### Exercise 2: Fix the Dictionary Error

```python
student = {
    "name": "Masum",
    "age": 22
}

print(student["department"])
```

**Correct Solution:**

```python
print(student.get("department", "Not Found"))
```

**Output:**

```text
Not Found
```

### Exercise 3: Fix the List Method Error

```python
numbers = [10, 20, 30]

numbers.add(40)
```

**Correct Solution:**

```python
numbers = [10, 20, 30]

numbers.append(40)

print(numbers)
```

**Output:**

```text
[10, 20, 30, 40]
```

### Exercise 4: Handle an IndexError

```python
numbers = [10, 20, 30]

try:
    print(numbers[5])
except IndexError:
    print("Index Not Found")
```

**Output:**

```text
Index Not Found
```

### Exercise 5: Find the Output

```python
numbers = [10, 20, 30]

print(type(numbers))
print(len(numbers))
print(20 in numbers)
```

**Solution:**

```text
<class 'list'>
3
True
```

### Exercise 6: Fix the Tuple Error

```python
numbers = (10, 20, 30)

numbers[1] = 100
```

**Correct Solution:**

```python
numbers = (10, 20, 30)

numbers = list(numbers)
numbers[1] = 100

print(numbers)
```

**Output:**

```text
[10, 100, 30]
```

---

## 17. Chapter Summary

এই topic-এ আমরা Python Data Structures-এর বিভিন্ন common errors এবং debugging techniques শিখেছি।

- IndexError এবং KeyError-এর কারণ ও সমাধান।
- TypeError, ValueError এবং AttributeError।
- Unhashable Type Error।
- Tuple modify করার error।
- Loop চলার সময় List modify করার সমস্যা।
- Nested Data Structure-এর common errors।
- `print()`, `type()` এবং `len()` দিয়ে debugging।
- `try-except` ব্যবহার করে error handling।

---

## 18. Self-Assessment Checklist

নিজে যাচাই করো:

- [ ] IndexError কী এবং কেন হয় বুঝতে পেরেছি।
- [ ] KeyError identify এবং fix করতে পারি।
- [ ] TypeError এবং ValueError-এর পার্থক্য বুঝি।
- [ ] AttributeError-এর কারণ বুঝতে পারি।
- [ ] Unhashable Type Error বুঝতে পারি।
- [ ] Tuple modification error বুঝতে পারি।
- [ ] List iteration-এর সময় modification-এর সমস্যা বুঝি।
- [ ] Nested data structure-এর error identify করতে পারি।
- [ ] `print()`, `type()` এবং `len()` ব্যবহার করে debugging করতে পারি।
- [ ] `try-except` ব্যবহার করে error handle করতে পারি।

---

## 19. Next Topic

**81. Data Structure Best Practices in Python**

পরবর্তী topic-এ আমরা শিখব Python programming-এ List, Tuple, Set এবং Dictionary ব্যবহারের গুরুত্বপূর্ণ best practices এবং কীভাবে clean, readable ও efficient code লেখা যায়।