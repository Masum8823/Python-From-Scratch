# 75. Shallow Copy vs Deep Copy in Python

## 1. Introduction

Python-এ কোনো List, Dictionary বা অন্য কোনো data structure-এর copy তৈরি করার সময় দুই ধরনের copying পদ্ধতি ব্যবহার করা যায়:

1. **Shallow Copy**
2. **Deep Copy**

এগুলো মূলত nested বা ভিতরে অন্য data structure থাকা object copy করার সময় গুরুত্বপূর্ণ।

## 2. Assignment Is Not Copying

একটি variable থেকে অন্য variable-এ value assign করলে সবসময় নতুন copy তৈরি হয় না।

```python
numbers = [10, 20, 30]

new_numbers = numbers

new_numbers.append(40)

print(numbers)
print(new_numbers)
```

**Output:**
```text
[10, 20, 30, 40]
[10, 20, 30, 40]
```

**Explanation:**

- `new_numbers = numbers` নতুন List তৈরি করে না।
- দুটি variable একই List-কে refer করে।
- তাই একটি variable দিয়ে পরিবর্তন করলে অন্য variable-এও পরিবর্তন দেখা যায়।

এটিকে **Reference Assignment** বলা হয়।

## 3. What Is Shallow Copy?

**Shallow Copy** হলো এমন একটি copying পদ্ধতি যেখানে নতুন outer object তৈরি হয়, কিন্তু এর ভিতরে থাকা nested mutable objects-এর reference একই থাকে।

অর্থাৎ:

- Outer object আলাদা হয়।
- Nested mutable objects shared থাকে।

### Example 1: Shallow Copy Using copy()

```python
import copy

original = [[1, 2], [3, 4]]

copied = copy.copy(original)

print(original)
print(copied)
```

**Output:**
```text
[[1, 2], [3, 4]]
[[1, 2], [3, 4]]
```

এখানে `copy.copy()` একটি Shallow Copy তৈরি করেছে।

### Example 2: Changing a Nested Element

```python
import copy

original = [[1, 2], [3, 4]]

copied = copy.copy(original)

original[0][0] = 100

print(original)
print(copied)
```

**Output:**
```text
[[100, 2], [3, 4]]
[[100, 2], [3, 4]]
```

**Explanation:**

- `original` এবং `copied` আলাদা outer List।
- কিন্তু ভিতরের nested Lists একই object-কে refer করে।
- তাই nested List পরিবর্তন করলে দুই জায়গাতেই পরিবর্তন দেখা যায়।

## 4. Ways to Create a Shallow Copy

Python-এ List-এর Shallow Copy তৈরি করার কয়েকটি উপায় রয়েছে।

### Method 1: copy()

```python
numbers = [10, 20, 30]

copied = numbers.copy()

print(copied)
```

**Output:**
```text
[10, 20, 30]
```

### Method 2: Slicing

```python
numbers = [10, 20, 30]

copied = numbers[:]

print(copied)
```

**Output:**
```text
[10, 20, 30]
```

### Method 3: list()

```python
numbers = [10, 20, 30]

copied = list(numbers)

print(copied)
```

**Output:**
```text
[10, 20, 30]
```

### Method 4: copy.copy()

```python
import copy

numbers = [10, 20, 30]

copied = copy.copy(numbers)

print(copied)
```

**Output:**
```text
[10, 20, 30]
```

**Important:** এই চারটি পদ্ধতিই Shallow Copy তৈরি করে। Nested mutable objects থাকলে সেগুলো shared থাকে।

## 5. What Is Deep Copy?

**Deep Copy** হলো এমন একটি copying পদ্ধতি যেখানে নতুন outer object তৈরি হওয়ার পাশাপাশি ভিতরের nested objects-গুলোরও আলাদা copy তৈরি হয়।

অর্থাৎ:

- Outer object আলাদা হয়।
- Nested objects-ও আলাদা হয়।
- Original data পরিবর্তন করলে copied data পরিবর্তিত হয় না।

Deep Copy তৈরি করতে Python-এর `copy` module ব্যবহার করা হয়।

**Syntax:**

```python
copy.deepcopy(object)
```

### Example: Deep Copy

```python
import copy

original = [[1, 2], [3, 4]]

copied = copy.deepcopy(original)

original[0][0] = 100

print(original)
print(copied)
```

**Output:**
```text
[[100, 2], [3, 4]]
[[1, 2], [3, 4]]
```

**Explanation:**

- `deepcopy()` সম্পূর্ণ nested structure-এর independent copy তৈরি করেছে।
- তাই original List পরিবর্তন করলেও copied List অপরিবর্তিত থাকে।

## 6. Difference Between Shallow Copy and Deep Copy

| Shallow Copy | Deep Copy |
|---|---|
| Creates a new outer object. | Creates a new outer object and copies nested objects. |
| Nested mutable objects are shared. | Nested mutable objects are independent. |
| Uses `copy.copy()`. | Uses `copy.deepcopy()`. |
| Usually faster. | Usually slower. |
| Uses less memory in many cases. | May use more memory. |

## 7. Outer Object vs Nested Object

Shallow Copy-এর ক্ষেত্রে outer object আলাদা হলেও nested object shared থাকে।

### Example:

```python
import copy

original = [[1, 2], [3, 4]]

shallow = copy.copy(original)

print(original is shallow)
print(original[0] is shallow[0])
```

**Output:**
```text
False
True
```

**Explanation:**

- `original is shallow` → False, কারণ outer Lists আলাদা।
- `original[0] is shallow[0]` → True, কারণ প্রথম nested List একই।

এখানে `is` operator দুটি variable একই object-কে refer করছে কি না তা পরীক্ষা করে।

## 8. Changing an Outer Element in Shallow Copy

Shallow Copy-তে outer List-এর কোনো element নতুন object দিয়ে replace করলে copied List-এ সেই পরিবর্তন দেখা যায় না।

### Example:

```python
import copy

original = [[1, 2], [3, 4]]

shallow = copy.copy(original)

original[0] = [9, 9]

print(original)
print(shallow)
```

**Output:**
```text
[[9, 9], [3, 4]]
[[1, 2], [3, 4]]
```

**Explanation:**

এখানে `original[0]`-এ নতুন List assign করা হয়েছে। কিন্তু `shallow[0]` এখনো আগের nested List-কে refer করছে।

## 9. Shallow Copy vs Deep Copy with Dictionary

Dictionary-এর `.copy()` method-ও Shallow Copy তৈরি করে।

### Example: Dictionary Shallow Copy

```python
student = {
    "name": "Masum",
    "marks": [85, 90]
}

copied = student.copy()

copied["marks"][0] = 100

print(student)
print(copied)
```

**Output:**
```text
{'name': 'Masum', 'marks': [100, 90]}
{'name': 'Masum', 'marks': [100, 90]}
```

**Explanation:**

- `student` এবং `copied` আলাদা Dictionary।
- কিন্তু ভিতরের `marks` List একই।
- তাই একটি List পরিবর্তন করলে অন্য Dictionary-তেও পরিবর্তন দেখা যায়।

## 10. When Should We Use Shallow Copy and Deep Copy?

### Use Shallow Copy When:

- শুধু outer object-এর আলাদা copy প্রয়োজন।
- Nested objects shared থাকলে সমস্যা নেই।
- Data structure-এ শুধু immutable values থাকে।

### Use Deep Copy When:

- Nested objects-এরও independent copy প্রয়োজন।
- Original data পরিবর্তন করলেও copied data অপরিবর্তিত রাখতে হবে।
- Complex nested List বা Dictionary নিয়ে কাজ করতে হবে।

## 11. Important Points to Remember

1. Assignment কোনো নতুন copy তৈরি করে না।
2. Shallow Copy নতুন outer object তৈরি করে।
3. Shallow Copy-এর nested mutable objects shared থাকে।
4. Deep Copy nested objects-সহ independent copy তৈরি করে।
5. `copy.copy()` Shallow Copy তৈরি করে।
6. `copy.deepcopy()` Deep Copy তৈরি করে।
7. `list.copy()` এবং `dict.copy()` Shallow Copy তৈরি করে।
8. Slicing `[:]` দিয়েও List-এর Shallow Copy তৈরি করা যায়।
9. Deep Copy সাধারণত Shallow Copy-এর চেয়ে বেশি time ও memory ব্যবহার করতে পারে।
10. সাধারণ flat List-এ immutable values থাকলে Shallow Copy অনেক সময় যথেষ্ট।

## 12. Common Beginner Mistakes

### Mistake 1: Assignment as Copy

```python
a = [10, 20]
b = a

b.append(30)

print(a)
```

**Output:**
```text
[10, 20, 30]
```

**Reason:** `b = a` নতুন copy তৈরি করেনি।

### Mistake 2: Thinking copy() Creates Deep Copy

```python
a = [[1, 2], [3, 4]]
b = a.copy()

a[0].append(5)

print(b)
```

**Output:**
```text
[[1, 2, 5], [3, 4]]
```

**Reason:** `.copy()` শুধু Shallow Copy তৈরি করে।

### Mistake 3: Confusing is and ==

- `==` দুইটি object-এর value সমান কি না পরীক্ষা করে।
- `is` দুইটি variable একই object-কে refer করছে কি না পরীক্ষা করে।

```python
a = [10, 20]
b = a.copy()

print(a == b)
print(a is b)
```

**Output:**
```text
True
False
```

## 13. Practice Exercises with Solutions

### Exercise 1: Reference Assignment

নিচের code-এর output কী হবে?

```python
a = [10, 20, 30]
b = a

b[0] = 100

print(a)
print(b)
```

**Solution:**

```text
[100, 20, 30]
[100, 20, 30]
```

কারণ দুটি variable একই List-কে refer করছে।

### Exercise 2: Shallow Copy

নিচের code-এর output কী হবে?

```python
import copy

a = [[1, 2], [3, 4]]
b = copy.copy(a)

a[0][0] = 50

print(a)
print(b)
```

**Solution:**

```text
[[50, 2], [3, 4]]
[[50, 2], [3, 4]]
```

কারণ nested List shared থাকে।

### Exercise 3: Deep Copy

নিচের code-এর output কী হবে?

```python
import copy

a = [[1, 2], [3, 4]]
b = copy.deepcopy(a)

a[0][0] = 50

print(a)
print(b)
```

**Solution:**

```text
[[50, 2], [3, 4]]
[[1, 2], [3, 4]]
```

কারণ Deep Copy nested objects-এরও আলাদা copy তৈরি করে।

### Exercise 4: Identity Checking

নিচের code-এর output কী হবে?

```python
a = [10, 20, 30]
b = a.copy()

print(a == b)
print(a is b)
```

**Solution:**

```text
True
False
```

কারণ value একই হলেও object আলাদা।

## 14. Chapter Summary

এই topic-এ আমরা শিখেছি:

- Assignment এবং Copy-এর পার্থক্য।
- Shallow Copy কীভাবে কাজ করে।
- Deep Copy কীভাবে কাজ করে।
- `copy.copy()` এবং `copy.deepcopy()` ব্যবহার।
- List ও Dictionary-এর Copy তৈরি।
- Nested objects-এর উপর copying-এর প্রভাব।
- `is` এবং `==` operator-এর পার্থক্য।
- কখন Shallow Copy এবং Deep Copy ব্যবহার করতে হয়।

## 15. Self-Assessment Checklist

নিজেকে যাচাই করো:

- [ ] Assignment এবং Copy-এর পার্থক্য বুঝতে পারি।
- [ ] Shallow Copy ব্যাখ্যা করতে পারি।
- [ ] Deep Copy ব্যাখ্যা করতে পারি।
- [ ] `copy.copy()` ব্যবহার করতে পারি।
- [ ] `copy.deepcopy()` ব্যবহার করতে পারি।
- [ ] List ও Dictionary-এর Shallow Copy তৈরি করতে পারি।
- [ ] Nested objects-এর ক্ষেত্রে copying-এর output predict করতে পারি।
- [ ] `is` এবং `==`-এর পার্থক্য বুঝতে পারি।

## 16. Next Topic

**Topic 76: Converting Between Data Structures**

পরবর্তী topic-এ আমরা শিখব কীভাবে List, Tuple, Set এবং Dictionary-এর মধ্যে data convert করতে হয়।