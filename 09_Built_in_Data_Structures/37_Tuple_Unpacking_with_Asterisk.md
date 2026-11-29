# **37. Tuple Methods: count() and index()**

## 1. Introduction

Python Tuple-এ দুটি গুরুত্বপূর্ণ built-in method রয়েছে:

1. `count()` – কোনো element Tuple-এর মধ্যে কতবার আছে তা গণনা করে।
2. `index()` – কোনো element-এর প্রথম অবস্থান বা index number return করে।

**Example:**

```python
numbers = (10, 20, 10, 30, 10)

print(numbers.count(10))
print(numbers.index(20))
```

**Output:**
```text
3
1
```

## 2. count() Method

`count()` method ব্যবহার করে Tuple-এর মধ্যে কোনো নির্দিষ্ট element কতবার আছে তা জানা যায়।

**Syntax:**

```python
tuple_name.count(element)
```

**Example 1:**

```python
numbers = (10, 20, 10, 30, 10, 40)

print(numbers.count(10))
print(numbers.count(20))
print(numbers.count(50))
```

**Output:**
```text
3
1
0
```

**Explanation:**

- `count(10)` = 3 বার।
- `count(20)` = 1 বার।
- `count(50)` = 0 বার, কারণ Tuple-এ 50 নেই।

## 3. Counting String Elements

String-এর ক্ষেত্রেও `count()` method ব্যবহার করা যায়।

```python
fruits = ("Apple", "Banana", "Apple", "Mango", "Apple")

print(fruits.count("Apple"))
print(fruits.count("Banana"))
```

**Output:**
```text
3
1
```

এখানে `"Apple"` তিনবার এবং `"Banana"` একবার রয়েছে।

## 4. index() Method

`index()` method ব্যবহার করে Tuple-এর মধ্যে কোনো element-এর প্রথম অবস্থান বা index number পাওয়া যায়।

**Syntax:**

```python
tuple_name.index(element)
```

**Example:**

```python
numbers = (10, 20, 30, 40, 50)

print(numbers.index(10))
print(numbers.index(30))
print(numbers.index(50))
```

**Output:**
```text
0
2
4
```

**Explanation:**

- `index(10)` = 0
- `index(30)` = 2
- `index(50)` = 4

## 5. index() with Duplicate Elements

Tuple-এ একই element একাধিকবার থাকলে `index()` শুধু প্রথম occurrence-এর index return করে।

```python
numbers = (10, 20, 30, 20, 40, 20)

print(numbers.index(20))
```

**Output:**
```text
1
```

এখানে `20` তিনবার থাকলেও প্রথম `20`-এর index `1` return হয়েছে।

## 6. Using start and end Parameters in index()

`index()` method-এর মাধ্যমে নির্দিষ্ট range-এর মধ্যে কোনো element খোঁজা যায়।

**Syntax:**

```python
tuple_name.index(element, start, end)
```

এখানে:

- `element` = যে element খুঁজবে।
- `start` = যে index থেকে খোঁজা শুরু হবে।
- `end` = যে index-এর আগ পর্যন্ত খোঁজা হবে।

**Example 1:**

```python
numbers = (10, 20, 30, 20, 40, 20)

print(numbers.index(20, 2))
```

**Output:**
```text
3
```

এখানে index `2` থেকে খোঁজা শুরু হয়েছে। তাই প্রথম `20` পাওয়া গেছে index `3`-এ।

**Example 2:**

```python
numbers = (10, 20, 30, 20, 40, 20)

print(numbers.index(20, 2, 5))
```

**Output:**
```text
3
```

এখানে index `2` থেকে `5`-এর আগ পর্যন্ত খোঁজা হয়েছে।

## 7. ValueError in index()

Tuple-এর মধ্যে কোনো element না থাকলে `index()` method ব্যবহার করলে `ValueError` হয়।

```python
numbers = (10, 20, 30, 40)

print(numbers.index(50))
```

**Output:**
```text
ValueError: tuple.index(x): x not in tuple
```

কারণ Tuple-এর মধ্যে `50` নেই।

## 8. Difference Between count() and index()

| count() | index() |
|---|---|
| Element কতবার আছে তা গণনা করে। | Element-এর প্রথম index return করে। |
| Occurrence সংখ্যা return করে। | Index number return করে। |
| Element না থাকলে `0` return করে। | Element না থাকলে `ValueError` হয়। |
| Syntax: `t.count(x)` | Syntax: `t.index(x)` |

**Example:**

```python
numbers = (10, 20, 10, 30, 10)

print(numbers.count(10))
print(numbers.index(10))
```

**Output:**
```text
3
0
```

## 9. Important Rules

1. `count()` কোনো element কতবার আছে তা গণনা করে।
2. `index()` কোনো element-এর প্রথম index return করে।
3. Duplicate element থাকলে `index()` প্রথম occurrence return করে।
4. `count()` element না পেলে `0` return করে।
5. `index()` element না পেলে `ValueError` দেয়।
6. `index()` method-এ `start` এবং `end` parameter ব্যবহার করা যায়।
7. `end` index search-এর মধ্যে অন্তর্ভুক্ত হয় না।

## 10. Common Mistakes

**Mistake 1: Confusing count() and index()**

```python
numbers = (10, 20, 10, 30)

print(numbers.count(10))
print(numbers.index(10))
```

**Output:**
```text
2
0
```

মনে রাখতে হবে:

- `count(10)` = 2 বার আছে।
- `index(10)` = প্রথম অবস্থান 0।

**Mistake 2: Using index() for a missing element**

```python
numbers = (10, 20, 30)

print(numbers.index(50))
```

**Output:**
```text
ValueError: tuple.index(x): x not in tuple
```

খোঁজার আগে element Tuple-এ আছে কি না, তা `in` operator দিয়ে check করা যায়।

```python
numbers = (10, 20, 30)

if 50 in numbers:
    print(numbers.index(50))
else:
    print("Element not found")
```

**Output:**
```text
Element not found
```

**Mistake 3: Thinking index() returns all positions**

```python
numbers = (10, 20, 10, 30)

print(numbers.index(10))
```

**Output:**
```text
0
```

`index()` সব position return করে না। এটি শুধু প্রথম occurrence-এর index দেয়।

## 11. Practice Exercises

**Exercise 1:** নিচের Tuple-এ `20` কতবার আছে তা বের করো।

```python
numbers = (10, 20, 30, 20, 40, 20)
```

**Solution:**

```python
numbers = (10, 20, 30, 20, 40, 20)

print(numbers.count(20))
```

**Output:**
```text
3
```

**Exercise 2:** `"Python"`-এর প্রথম index বের করো।

```python
languages = ("Java", "Python", "C++", "Python")
```

**Solution:**

```python
languages = ("Java", "Python", "C++", "Python")

print(languages.index("Python"))
```

**Output:**
```text
1
```

**Exercise 3:** নির্দিষ্ট range-এর মধ্যে `30`-এর index বের করো।

```python
numbers = (10, 20, 30, 40, 30, 50)
```

**Solution:**

```python
numbers = (10, 20, 30, 40, 30, 50)

print(numbers.index(30, 3))
```

**Output:**
```text
4
```

**Exercise 4:** কোনো element Tuple-এ আছে কি না check করে তার index print করো।

```python
numbers = (10, 20, 30, 40)
```

**Solution:**

```python
numbers = (10, 20, 30, 40)

if 30 in numbers:
    print(numbers.index(30))
else:
    print("Element not found")
```

**Output:**
```text
2
```

## 12. Chapter Summary

- Tuple-এর দুটি গুরুত্বপূর্ণ method হলো `count()` এবং `index()`।
- `count()` element-এর occurrence সংখ্যা গণনা করে।
- `index()` element-এর প্রথম index return করে।
- Duplicate element থাকলে `index()` প্রথম occurrence return করে।
- Element না থাকলে `count()` `0` এবং `index()` `ValueError` দেয়।
- `index()`-এ `start` এবং `end` parameter ব্যবহার করা যায়।

## 13. Self-Assessment Checklist

- [ ] `count()` method বুঝি।
- [ ] `index()` method বুঝি।
- [ ] Duplicate element count করতে পারি।
- [ ] প্রথম occurrence-এর index বের করতে পারি।
- [ ] `start` এবং `end` parameter ব্যবহার করতে পারি।
- [ ] `ValueError` কেন হয় বুঝি।
- [ ] `count()` এবং `index()`-এর পার্থক্য বুঝি।

## 14. Next Topic

**38. Tuple Operations in Python**

পরবর্তী topic-এ Tuple-এর বিভিন্ন operations যেমন Concatenation, Repetition, Membership এবং Comparison শিখব।