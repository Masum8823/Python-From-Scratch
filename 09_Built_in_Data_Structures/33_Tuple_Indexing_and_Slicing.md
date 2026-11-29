# **33. Tuple Indexing and Slicing in Python**

## 1. Introduction

Python-এ Tuple-এর নির্দিষ্ট element access করার জন্য **Indexing** এবং একাধিক element access করার জন্য **Slicing** ব্যবহার করা হয়।

- **Indexing:** নির্দিষ্ট একটি element access করে।
- **Slicing:** নির্দিষ্ট একটি অংশের একাধিক element access করে।

```python
numbers = (10, 20, 30, 40, 50)

print(numbers[1])
print(numbers[1:4])
```

**Output:**
```text
20
(20, 30, 40)
```

## 2. Tuple Indexing

Indexing ব্যবহার করে Tuple-এর নির্দিষ্ট position-এর element access করা যায়।

```python
fruits = ("Apple", "Banana", "Mango", "Orange")

print(fruits[0])
print(fruits[2])
print(fruits[-1])
```

**Output:**
```text
Apple
Mango
Orange
```

এখানে:
- `fruits[0]` = প্রথম element
- `fruits[2]` = তৃতীয় element
- `fruits[-1]` = শেষ element

## 3. Tuple Slicing

Slicing ব্যবহার করে Tuple-এর একটি নির্দিষ্ট অংশ বের করা যায়।

**Syntax:**

```python
tuple[start:stop]
```

এখানে:
- `start` = যে index থেকে শুরু হবে।
- `stop` = যে index-এর আগ পর্যন্ত যাবে।
- `stop` index-এর element অন্তর্ভুক্ত হবে না।

**Example:**

```python
numbers = (10, 20, 30, 40, 50)

print(numbers[1:4])
```

**Output:**
```text
(20, 30, 40)
```

এখানে index `1` থেকে শুরু হয়েছে এবং index `4`-এর আগ পর্যন্ত element নিয়েছে।

## 4. Slicing from the Beginning

Start index না দিলে Python শুরু থেকে slicing করে।

```python
numbers = (10, 20, 30, 40, 50)

print(numbers[:3])
```

**Output:**
```text
(10, 20, 30)
```

এখানে শুরু থেকে index `3`-এর আগ পর্যন্ত element নেওয়া হয়েছে।

## 5. Slicing to the End

Stop index না দিলে Tuple-এর শেষ পর্যন্ত slicing করা হয়।

```python
numbers = (10, 20, 30, 40, 50)

print(numbers[2:])
```

**Output:**
```text
(30, 40, 50)
```

এখানে index `2` থেকে শেষ পর্যন্ত element নেওয়া হয়েছে।

## 6. Negative Indexing with Slicing

Slicing-এর সময় Negative Index ব্যবহার করা যায়।

```python
fruits = ("Apple", "Banana", "Mango", "Orange", "Grape")

print(fruits[-4:-1])
```

**Output:**
```text
('Banana', 'Mango', 'Orange')
```

এখানে `-4` থেকে শুরু হয়েছে এবং `-1` index-এর আগ পর্যন্ত element নেওয়া হয়েছে।

## 7. Slicing with Step

Step ব্যবহার করে নির্দিষ্ট বিরতিতে element নেওয়া যায়।

**Syntax:**

```python
tuple[start:stop:step]
```

এখানে:
- `start` = শুরু করার index।
- `stop` = যে index-এর আগ পর্যন্ত যাবে।
- `step` = কত ঘর পর পর element নেবে।

**Example:**

```python
numbers = (10, 20, 30, 40, 50, 60)

print(numbers[0:6:2])
```

**Output:**
```text
(10, 30, 50)
```

এখানে প্রতি 2 index পর পর element নেওয়া হয়েছে।

## 8. Reverse a Tuple Using Slicing

Step হিসেবে `-1` ব্যবহার করলে Tuple-এর element বিপরীত ক্রমে পাওয়া যায়।

```python
numbers = (10, 20, 30, 40, 50)

print(numbers[::-1])
```

**Output:**
```text
(50, 40, 30, 20, 10)
```

এখানে `[::-1]` Tuple-কে reverse করে একটি নতুন Tuple তৈরি করেছে।

## 9. Omitting Start, Stop and Step

Slicing-এর সময় প্রয়োজন অনুযায়ী start, stop এবং step বাদ দেওয়া যায়।

```python
numbers = (10, 20, 30, 40, 50)

print(numbers[:])
print(numbers[::2])
print(numbers[::-1])
```

**Output:**
```text
(10, 20, 30, 40, 50)
(10, 30, 50)
(50, 40, 30, 20, 10)
```

**Explanation:**

- `[:]` = সম্পূর্ণ Tuple-এর একটি shallow copy তৈরি করে।
- `[::2]` = প্রতি 2 ঘর পর পর element নেয়।
- `[::-1]` = Tuple reverse করে।

## 10. Important Rules

1. Indexing-এর মাধ্যমে একটি element পাওয়া যায়।
2. Slicing-এর মাধ্যমে একাধিক element পাওয়া যায়।
3. Slicing-এর `stop` index অন্তর্ভুক্ত হয় না।
4. Start বাদ দিলে শুরু থেকে slicing হয়।
5. Stop বাদ দিলে শেষ পর্যন্ত slicing হয়।
6. Step ব্যবহার করে element-এর ব্যবধান নির্ধারণ করা যায়।
7. Negative step ব্যবহার করে reverse order-এ element পাওয়া যায়।
8. Slicing-এর ফলাফল একটি নতুন Tuple হয়।
9. Slicing-এ invalid range থাকলেও সাধারণত `IndexError` হয় না।

## 11. Common Mistakes

**Mistake 1: Including the stop index**

```python
numbers = (10, 20, 30, 40, 50)

print(numbers[1:3])
```

**Output:**
```text
(20, 30)
```

মনে রাখতে হবে, stop index `3` অন্তর্ভুক্ত হয় না।

**Mistake 2: Using zero as a step**

```python
numbers = (10, 20, 30, 40)

print(numbers[::0])
```

**Output:**
```text
ValueError: slice step cannot be zero
```

Step কখনো `0` হতে পারে না।

**Mistake 3: Confusing indexing and slicing**

```python
numbers = (10, 20, 30, 40)

print(numbers[1])
print(numbers[1:2])
```

**Output:**
```text
20
(20,)
```

এখানে:
- `numbers[1]` একটি integer return করে।
- `numbers[1:2]` একটি Tuple return করে।

## 12. Practice Exercises

**Exercise 1:** Indexing ব্যবহার করে তৃতীয় element print করো।

```python
numbers = (5, 10, 15, 20, 25)
```

**Solution:**
```python
numbers = (5, 10, 15, 20, 25)

print(numbers[2])
```

**Output:**
```text
15
```

**Exercise 2:** Slicing ব্যবহার করে দ্বিতীয় থেকে চতুর্থ element print করো।

```python
numbers = (10, 20, 30, 40, 50)
```

**Solution:**
```python
numbers = (10, 20, 30, 40, 50)

print(numbers[1:4])
```

**Output:**
```text
(20, 30, 40)
```

**Exercise 3:** Negative slicing ব্যবহার করে শেষ তিনটি element print করো।

```python
numbers = (10, 20, 30, 40, 50)
```

**Solution:**
```python
numbers = (10, 20, 30, 40, 50)

print(numbers[-3:])
```

**Output:**
```text
(30, 40, 50)
```

**Exercise 4:** Step ব্যবহার করে প্রতি দুই ঘর পর পর element print করো।

```python
numbers = (10, 20, 30, 40, 50, 60)
```

**Solution:**
```python
numbers = (10, 20, 30, 40, 50, 60)

print(numbers[::2])
```

**Output:**
```text
(10, 30, 50)
```

**Exercise 5:** Slicing ব্যবহার করে Tuple reverse করো।

```python
numbers = (1, 2, 3, 4, 5)
```

**Solution:**
```python
numbers = (1, 2, 3, 4, 5)

print(numbers[::-1])
```

**Output:**
```text
(5, 4, 3, 2, 1)
```

## 13. Chapter Summary

- Indexing দিয়ে নির্দিষ্ট element access করা যায়।
- Slicing দিয়ে Tuple-এর নির্দিষ্ট অংশ পাওয়া যায়।
- `start:stop` দিয়ে slicing করা হয়।
- `start:stop:step` দিয়ে step নির্ধারণ করা যায়।
- Negative indexing ব্যবহার করে ডান দিক থেকে element access করা যায়।
- `[::-1]` ব্যবহার করে Tuple reverse করা যায়।

## 14. Self-Assessment Checklist

- [ ] Tuple indexing বুঝি।
- [ ] Tuple slicing করতে পারি।
- [ ] Start এবং stop index ব্যবহার করতে পারি।
- [ ] Negative slicing করতে পারি।
- [ ] Step ব্যবহার করতে পারি।
- [ ] Tuple reverse করতে পারি।
- [ ] Indexing এবং slicing-এর পার্থক্য বুঝি।

## 15. Next Topic

**34. Tuple Immutability in Python**

পরবর্তী topic-এ Tuple কেন immutable এবং এর element পরিবর্তন করা যায় না কেন, তা শিখব।