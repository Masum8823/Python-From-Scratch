# 54. Frozen Sets in Python

## 1. What Is a Frozen Set?

Python-এ **Frozen Set** হলো এমন একটি Set, যার elements তৈরি করার পর পরিবর্তন করা যায় না।

সাধারণ Set হলো Mutable, কিন্তু Frozen Set হলো Immutable।

Frozen Set-এ Duplicate elements থাকে না এবং এটি সাধারণ Set-এর মতো Unique elements সংরক্ষণ করে।

**Example:**

```python
numbers = frozenset([10, 20, 30, 40])

print(numbers)
print(type(numbers))
```

**Possible Output (order may vary):**

```text
frozenset({10, 20, 30, 40})
<class 'frozenset'>
```

এখানে:

- `frozenset()` ব্যবহার করে Frozen Set তৈরি করা হয়েছে।
- এর elements পরিবর্তন করা যায় না।
- Duplicate elements থাকলে সেগুলো automatically remove হয়।

---

## 2. Creating a Frozen Set

Python-এ `frozenset()` constructor ব্যবহার করে Frozen Set তৈরি করা হয়।

**Syntax:**

```python
new_set = frozenset(iterable)
```

এখানে `iterable` হিসেবে List, Tuple, Set বা অন্য Iterable ব্যবহার করা যায়।

**Example with List:**

```python
numbers = [10, 20, 30, 40]

frozen_numbers = frozenset(numbers)

print(frozen_numbers)
```

**Possible Output (order may vary):**

```text
frozenset({10, 20, 30, 40})
```

**Example with Tuple:**

```python
numbers = (10, 20, 30, 40)

frozen_numbers = frozenset(numbers)

print(frozen_numbers)
```

**Possible Output (order may vary):**

```text
frozenset({10, 20, 30, 40})
```

**Example with Set:**

```python
numbers = {10, 20, 30, 40}

frozen_numbers = frozenset(numbers)

print(frozen_numbers)
```

**Possible Output (order may vary):**

```text
frozenset({10, 20, 30, 40})
```

---

## 3. Creating an Empty Frozen Set

Empty Frozen Set তৈরি করতে `frozenset()` ব্যবহার করা হয়।

**Example:**

```python
empty_set = frozenset()

print(empty_set)
print(type(empty_set))
```

**Output:**

```text
frozenset()
<class 'frozenset'>
```

**Remember:** সাধারণ Empty Set তৈরি করতে `set()` ব্যবহার করা হয়, আর Empty Frozen Set তৈরি করতে `frozenset()` ব্যবহার করা হয়।

---

## 4. Frozen Set Does Not Allow Modification

Frozen Set Immutable হওয়ায় এর elements Add, Remove বা Update করা যায় না।

**Example:**

```python
numbers = frozenset([10, 20, 30])

numbers.add(40)
```

**Output:**

```text
AttributeError
```

এখানে `add()` method Frozen Set-এ কাজ করে না।

একইভাবে নিচের Methods-গুলোও Frozen Set-এ ব্যবহার করা যায় না:

- `add()`
- `update()`
- `remove()`
- `discard()`
- `pop()`
- `clear()`

---

## 5. Accessing and Iterating Frozen Set Elements

Frozen Set-এ Indexing ব্যবহার করে elements access করা যায় না। তবে Loop ব্যবহার করে elements access করা যায়।

**Example:**

```python
numbers = frozenset([10, 20, 30, 40])

for num in numbers:
    print(num)
```

**Possible Output:**

```text
40
10
20
30
```

**Note:** Frozen Set Unordered হওয়ায় output-এর order পরিবর্তিত হতে পারে।

---

## 6. Frozen Set Supports Set Operations

Frozen Set Immutable হলেও সাধারণ Set-এর মতো অনেক Set Operations করা যায়।

যেমন:

- Union
- Intersection
- Difference
- Symmetric Difference

এসব Operations নতুন Set বা Frozen Set return করতে পারে।

**Example:**

```python
A = frozenset([1, 2, 3])
B = frozenset([3, 4, 5])

print("Union:", A | B)
print("Intersection:", A & B)
print("Difference:", A - B)
print("Symmetric Difference:", A ^ B)
```

**Possible Output (order may vary):**

```text
Union: frozenset({1, 2, 3, 4, 5})
Intersection: frozenset({3})
Difference: frozenset({1, 2})
Symmetric Difference: frozenset({1, 2, 4, 5})
```

এখানে প্রতিটি Operation-এর Result একটি নতুন Frozen Set।

---

## 7. Frozen Set Comparison

Frozen Set-এর ক্ষেত্রেও সাধারণ Set-এর মতো Comparison করা যায়।

যেমন:

- Equality (`==`)
- Inequality (`!=`)
- Subset (`<=`)
- Proper Subset (`<`)
- Superset (`>=`)
- Proper Superset (`>`)

**Example:**

```python
A = frozenset([1, 2])
B = frozenset([1, 2, 3, 4])

print(A == B)
print(A <= B)
print(B >= A)
print(A < B)
```

**Output:**

```text
False
True
True
True
```

---

## 8. Frozen Set Methods

Frozen Set-এ কিছু Set Methods ব্যবহার করা যায়, যেগুলো original Frozen Set পরিবর্তন করে না।

| Method | Purpose |
|---|---|
| `union()` | সব Unique elements বের করে |
| `intersection()` | Common elements বের করে |
| `difference()` | অন্য Set-এ নেই এমন elements বের করে |
| `symmetric_difference()` | Non-Common elements বের করে |
| `issubset()` | Subset পরীক্ষা করে |
| `issuperset()` | Superset পরীক্ষা করে |
| `isdisjoint()` | Disjoint Relationship পরীক্ষা করে |
| `copy()` | একই Frozen Set-এর Copy return করে |

**Example:**

```python
A = frozenset([1, 2, 3])
B = frozenset([3, 4, 5])

print(A.union(B))
print(A.intersection(B))
print(A.difference(B))
print(A.isdisjoint(B))
```

**Possible Output:**

```text
frozenset({1, 2, 3, 4, 5})
frozenset({3})
frozenset({1, 2})
False
```

---

## 9. Frozen Set as a Dictionary Key

Frozen Set Immutable এবং Hashable হওয়ায় এটিকে Dictionary-এর Key হিসেবে ব্যবহার করা যায়।

সাধারণ Set Mutable এবং Unhashable, তাই Dictionary Key হিসেবে ব্যবহার করা যায় না।

**Example:**

```python
subjects = frozenset(["Python", "Java", "C++"])

student = {
    subjects: "Masum"
}

print(student[subjects])
```

**Output:**

```text
Masum
```

এখানে `frozenset` Dictionary-এর Key হিসেবে কাজ করেছে।

---

## 10. Frozen Set Inside Another Set

Frozen Set Hashable হওয়ায় এটিকে অন্য একটি Set-এর element হিসেবেও রাখা যায়।

কিন্তু সাধারণ Set-কে অন্য Set-এর element হিসেবে রাখা যায় না।

**Example:**

```python
A = frozenset([1, 2])
B = frozenset([3, 4])

my_set = {A, B}

print(my_set)
```

**Possible Output (order may vary):**

```text
{frozenset({1, 2}), frozenset({3, 4})}
```

এখানে দুটি Frozen Set একটি সাধারণ Set-এর element হিসেবে রাখা হয়েছে।

---

## 11. Difference Between Set and Frozen Set

| Feature | Set | Frozen Set |
|---|---|---|
| Mutability | Mutable | Immutable |
| Elements | Unique | Unique |
| Add Elements | Allowed | Not Allowed |
| Remove Elements | Allowed | Not Allowed |
| Set Operations | Supported | Supported |
| Indexing | Not Supported | Not Supported |
| Hashable | No | Yes |
| Dictionary Key | Not Allowed | Allowed |
| Constructor | `set()` | `frozenset()` |

**Example:**

```python
A = {10, 20, 30}
B = frozenset([10, 20, 30])

A.add(40)

print(A)
print(B)
```

**Possible Output:**

```text
{40, 10, 20, 30}
frozenset({10, 20, 30})
```

এখানে সাধারণ Set পরিবর্তন হয়েছে, কিন্তু Frozen Set অপরিবর্তিত রয়েছে।

---

## 12. Real-Life Example: Fixed Course Categories

ধরো, একটি University-এর নির্দিষ্ট Course Categories সংরক্ষণ করতে হবে, যেগুলো পরিবর্তন করা যাবে না।

এক্ষেত্রে Frozen Set ব্যবহার করা যায়।

**Example:**

```python
courses = frozenset([
    "CSE",
    "EEE",
    "BBA",
    "English"
])

print(courses)
print("CSE" in courses)
print("Law" in courses)
```

**Possible Output (set order may vary):**

```text
frozenset({'CSE', 'EEE', 'BBA', 'English'})
True
False
```

এখানে Frozen Set ব্যবহার করে Fixed Course Categories সংরক্ষণ করা হয়েছে।

---

## 13. Important Points to Remember

1. Frozen Set হলো Immutable Set।
2. `frozenset()` constructor দিয়ে Frozen Set তৈরি করা হয়।
3. Frozen Set-এ Duplicate elements থাকে না।
4. Frozen Set-এর elements Add, Remove বা Update করা যায় না।
5. Frozen Set-এ Indexing ব্যবহার করা যায় না।
6. Loop ব্যবহার করে elements access করা যায়।
7. Frozen Set Union, Intersection, Difference এবং Symmetric Difference support করে।
8. Frozen Set Hashable হওয়ায় Dictionary Key হিসেবে ব্যবহার করা যায়।
9. Frozen Set-কে অন্য Set-এর element হিসেবেও রাখা যায়।
10. সাধারণ Set Mutable, কিন্তু Frozen Set Immutable।

---

## 14. Common Beginner Mistakes

### Mistake 1: Frozen Set-এ add() ব্যবহার করা

```python
numbers = frozenset([10, 20, 30])

numbers.add(40)
```

**Output:**

```text
AttributeError
```

Frozen Set Immutable হওয়ায় `add()` ব্যবহার করা যায় না।

### Mistake 2: Empty Frozen Set তৈরি করতে `{}` ব্যবহার করা

```python
numbers = {}
print(type(numbers))
```

**Output:**

```text
<class 'dict'>
```

`{}` ব্যবহার করলে Empty Dictionary তৈরি হয়।

**Correct Way:**

```python
numbers = frozenset()

print(type(numbers))
```

**Output:**

```text
<class 'frozenset'>
```

### Mistake 3: Frozen Set-এ Indexing ব্যবহার করা

```python
numbers = frozenset([10, 20, 30])

print(numbers[0])
```

**Output:**

```text
TypeError
```

Frozen Set Unordered হওয়ায় Indexing support করে না।

### Mistake 4: Frozen Set-এর Operation Original Set পরিবর্তন করে মনে করা

```python
A = frozenset([1, 2])
B = frozenset([2, 3])

result = A.union(B)

print(A)
print(result)
```

**Possible Output:**

```text
frozenset({1, 2})
frozenset({1, 2, 3})
```

`union()` একটি নতুন Frozen Set return করে। Original Frozen Set পরিবর্তন হয় না।

---

## 15. Practice Exercises

### Exercise 1

একটি Frozen Set তৈরি করে Print করো।

**Solution:**

```python
numbers = frozenset([10, 20, 30, 40])

print(numbers)
```

**Possible Output (order may vary):**

```text
frozenset({10, 20, 30, 40})
```

### Exercise 2

দুটি Frozen Set-এর Union বের করো।

**Solution:**

```python
A = frozenset([1, 2, 3])
B = frozenset([3, 4, 5])

result = A.union(B)

print(result)
```

**Possible Output:**

```text
frozenset({1, 2, 3, 4, 5})
```

### Exercise 3

দুটি Frozen Set-এর Common elements বের করো।

**Solution:**

```python
A = frozenset([10, 20, 30])
B = frozenset([20, 30, 40])

result = A.intersection(B)

print(result)
```

**Possible Output:**

```text
frozenset({20, 30})
```

### Exercise 4

Frozen Set-কে Dictionary Key হিসেবে ব্যবহার করো।

**Solution:**

```python
subjects = frozenset(["Python", "Java"])

student = {
    subjects: "Masum"
}

print(student[subjects])
```

**Output:**

```text
Masum
```

### Exercise 5

একটি Frozen Set-এর elements Loop দিয়ে Print করো।

**Solution:**

```python
numbers = frozenset([10, 20, 30])

for num in numbers:
    print(num)
```

**Possible Output:**

```text
10
20
30
```

Output-এর order পরিবর্তিত হতে পারে।

---

## 16. Chapter Summary

এই Topic-এ আমরা Python Frozen Set শিখেছি।

- Frozen Set হলো Immutable Set।
- `frozenset()` দিয়ে Frozen Set তৈরি করা হয়।
- Frozen Set-এর elements পরিবর্তন করা যায় না।
- Frozen Set Set Operations support করে।
- Frozen Set Hashable হওয়ায় Dictionary Key হিসেবে ব্যবহার করা যায়।
- Frozen Set-কে অন্য Set-এর element হিসেবেও রাখা যায়।
- সাধারণ Set Mutable, কিন্তু Frozen Set Immutable।

---

## 17. Self-Assessment Checklist

নিজে যাচাই করো:

- [ ] Frozen Set কী তা বুঝতে পেরেছি।
- [ ] `frozenset()` ব্যবহার করে Frozen Set তৈরি করতে পারি।
- [ ] Empty Frozen Set তৈরি করতে পারি।
- [ ] Frozen Set কেন Immutable তা বুঝতে পেরেছি।
- [ ] Frozen Set-এর Set Operations ব্যবহার করতে পারি।
- [ ] Frozen Set-কে Dictionary Key হিসেবে ব্যবহার করতে পারি।
- [ ] Set এবং Frozen Set-এর পার্থক্য বুঝতে পেরেছি।
- [ ] Frozen Set-related code-এর output predict করতে পারি।

---

## 18. Next Topic

**55. Set Comprehension in Python**

পরবর্তী Topic-এ আমরা Set Comprehension শিখব। এর মাধ্যমে একটি মাত্র expression ব্যবহার করে সহজে নতুন Set তৈরি করা যায়।