# 50. Set Intersection in Python

## 1. What Is Set Intersection?

Python-এ **Intersection** হলো একটি Set Operation, যার মাধ্যমে দুটি বা একাধিক Set-এর মধ্যে থাকা Common বা একই elements পাওয়া যায়।

অর্থাৎ, যে elements সবগুলো Set-এ উপস্থিত থাকে, সেগুলো নিয়ে একটি নতুন Set তৈরি করাকে Intersection বলে।

**Example:**

```python
set1 = {10, 20, 30, 40}
set2 = {30, 40, 50, 60}

result = set1.intersection(set2)

print(result)
```

**Output (order may vary):**

```text
{30, 40}
```

এখানে:

- `set1`-এ রয়েছে `10, 20, 30, 40`।
- `set2`-এ রয়েছে `30, 40, 50, 60`।
- উভয় Set-এ Common elements হলো `30` এবং `40`।
- তাই Intersection Result হলো `{30, 40}`।

---

## 2. Using intersection() Method

Python-এ `intersection()` method ব্যবহার করে দুটি বা একাধিক Set-এর Common elements বের করা যায়।

**Syntax:**

```python
new_set = set1.intersection(set2)
```

**Example:**

```python
numbers1 = {1, 2, 3, 4}
numbers2 = {3, 4, 5, 6}

result = numbers1.intersection(numbers2)

print(result)
```

**Output (order may vary):**

```text
{3, 4}
```

এখানে `intersection()` method দুটি Set-এর Common elements নিয়ে একটি নতুন Set return করেছে।

**Important:** `intersection()` method original Set পরিবর্তন করে না।

---

## 3. Using Intersection Operator `&`

`intersection()` method ছাড়াও Ampersand Operator `&` ব্যবহার করে দুটি Set-এর Intersection করা যায়।

**Syntax:**

```python
result = set1 & set2
```

**Example:**

```python
set1 = {10, 20, 30, 40}
set2 = {30, 40, 50, 60}

result = set1 & set2

print(result)
```

**Output (order may vary):**

```text
{30, 40}
```

এখানে `&` operator ব্যবহার করে দুটি Set-এর Common elements বের করা হয়েছে।

---

## 4. Intersection of Multiple Sets

একসাথে দুইটির বেশি Set-এর Intersection করা যায়।

এক্ষেত্রে যে elements সবগুলো Set-এ Common থাকবে, শুধু সেগুলোই Result-এ পাওয়া যাবে।

**Example Using intersection():**

```python
set1 = {1, 2, 3, 4, 5}
set2 = {2, 3, 4, 6}
set3 = {3, 4, 7, 8}

result = set1.intersection(set2, set3)

print(result)
```

**Output (order may vary):**

```text
{3, 4}
```

এখানে:

- `3` সবগুলো Set-এ রয়েছে।
- `4` সবগুলো Set-এ রয়েছে।
- তাই Result হলো `{3, 4}`।

**Example Using `&` Operator:**

```python
set1 = {1, 2, 3, 4, 5}
set2 = {2, 3, 4, 6}
set3 = {3, 4, 7, 8}

result = set1 & set2 & set3

print(result)
```

**Output (order may vary):**

```text
{3, 4}
```

---

## 5. Intersection with List and Tuple

`intersection()` method ব্যবহার করে Set-এর সাথে List বা Tuple-এর Common elements বের করা যায়।

**Example with List:**

```python
numbers = {10, 20, 30, 40}
new_numbers = [30, 40, 50, 60]

result = numbers.intersection(new_numbers)

print(result)
```

**Output (order may vary):**

```text
{30, 40}
```

**Example with Tuple:**

```python
numbers = {10, 20, 30, 40}
new_numbers = (20, 40, 60)

result = numbers.intersection(new_numbers)

print(result)
```

**Output (order may vary):**

```text
{20, 40}
```

এখানে Set এবং List বা Tuple-এর মধ্যে থাকা Common elements পাওয়া গেছে।

**Note:** `&` operator ব্যবহার করতে হলে উভয় operand-ই Set হতে হবে। List বা Tuple-এর সাথে সরাসরি `&` ব্যবহার করা যায় না।

---

## 6. Using intersection_update() Method

`intersection_update()` method ব্যবহার করে একটি Set-কে শুধু Common elements দিয়ে update করা যায়।

অর্থাৎ, এটি original Set পরিবর্তন করে এবং অন্য Set-এর সাথে Common elements ছাড়া বাকি elements remove করে দেয়।

**Example:**

```python
set1 = {10, 20, 30, 40}
set2 = {30, 40, 50, 60}

set1.intersection_update(set2)

print(set1)
```

**Output (order may vary):**

```text
{30, 40}
```

এখানে `set1` পরিবর্তিত হয়ে শুধু Common elements রেখেছে।

**Important:** `intersection_update()` নতুন Set return করে না। এটি original Set modify করে এবং `None` return করে।

---

## 7. Difference Between intersection() and `&` Operator

| Feature | `intersection()` | `&` Operator |
|---|---|---|
| Type | Method | Operator |
| Syntax | `set1.intersection(set2)` | `set1 & set2` |
| Multiple Sets | Yes | Yes |
| List or Tuple | Supported | Not directly supported |
| Original Set | Unchanged | Unchanged |
| Return | New Set | New Set |

---

## 8. Difference Between intersection() and intersection_update()

| Feature | intersection() | intersection_update() |
|---|---|---|
| Purpose | Common elements বের করে | Original Set-কে Common elements দিয়ে update করে |
| Original Set | Unchanged | Modified |
| New Set | Return করে | Return করে না |
| Return Value | New Set | `None` |

**Example:**

```python
set1 = {10, 20, 30}
set2 = {20, 30, 40}

result = set1.intersection(set2)

print("Result:", result)
print("Original:", set1)
```

**Output (order may vary):**

```text
Result: {20, 30}
Original: {10, 20, 30}
```

এখানে original `set1` পরিবর্তিত হয়নি।

অন্যদিকে:

```python
set1 = {10, 20, 30}
set2 = {20, 30, 40}

set1.intersection_update(set2)

print(set1)
```

**Output (order may vary):**

```text
{20, 30}
```

এখানে original `set1` পরিবর্তিত হয়েছে।

---

## 9. Real-Life Example: Common Subjects Between Students

ধরো, দুটি Student-এর পছন্দের Subject আলাদা Set-এ রাখা হয়েছে। তারা কোন Subject-গুলো পছন্দ করে, তা বের করতে হবে।

**Example:**

```python
masum_subjects = {"Python", "Java", "C++", "Database"}
rahim_subjects = {"Python", "C++", "Networking"}

common_subjects = masum_subjects.intersection(rahim_subjects)

print(common_subjects)
```

**Output (order may vary):**

```text
{'Python', 'C++'}
```

এখানে দুইজন Student-এর Common পছন্দের Subject হলো `Python` এবং `C++`।

---

## 10. Important Points to Remember

1. Intersection দুটি বা একাধিক Set-এর Common elements বের করে।
2. `intersection()` method ব্যবহার করে Intersection করা যায়।
3. `&` operator দিয়েও Intersection করা যায়।
4. Intersection Result-এ শুধু Common elements থাকে।
5. `intersection()` একটি নতুন Set return করে।
6. `intersection_update()` original Set modify করে।
7. `intersection()` method-এর মাধ্যমে List এবং Tuple-এর সাথেও Intersection করা যায়।
8. `&` operator ব্যবহার করতে উভয় operand Set হতে হয়।
9. Set-এর output order নির্দিষ্ট নয়।

---

## 11. Common Beginner Mistakes

### Mistake 1: Intersection-এ সব elements থাকবে মনে করা

```python
set1 = {10, 20, 30}
set2 = {30, 40, 50}

result = set1.intersection(set2)

print(result)
```

**Output:**

```text
{30}
```

Intersection-এ শুধু Common elements থাকে। সব elements পেতে Union ব্যবহার করতে হয়।

### Mistake 2: `&` Operator-এর সাথে List ব্যবহার করা

```python
set1 = {10, 20, 30}
numbers = [20, 30, 40]

result = set1 & numbers
```

**Output:**

```text
TypeError
```

`&` operator ব্যবহার করতে হলে উভয় পাশে Set থাকতে হবে।

**Correct Way:**

```python
result = set1.intersection(numbers)

print(result)
```

**Output (order may vary):**

```text
{20, 30}
```

### Mistake 3: intersection() Original Set পরিবর্তন করে মনে করা

```python
set1 = {10, 20, 30}
set2 = {20, 30, 40}

set1.intersection(set2)

print(set1)
```

**Output:**

```text
{10, 20, 30}
```

`intersection()` original Set পরিবর্তন করে না।

**Correct Way:**

```python
set1 = {10, 20, 30}
set2 = {20, 30, 40}

set1 = set1.intersection(set2)

print(set1)
```

**Output (order may vary):**

```text
{20, 30}
```

---

## 12. Practice Exercises

### Exercise 1

দুটি Set-এর Intersection বের করো।

```python
set1 = {10, 20, 30, 40}
set2 = {30, 40, 50, 60}
```

**Solution:**

```python
set1 = {10, 20, 30, 40}
set2 = {30, 40, 50, 60}

result = set1.intersection(set2)

print(result)
```

**Output (order may vary):**

```text
{30, 40}
```

### Exercise 2

`&` operator ব্যবহার করে দুটি Set-এর Common elements বের করো।

**Solution:**

```python
set1 = {1, 2, 3, 4}
set2 = {3, 4, 5, 6}

result = set1 & set2

print(result)
```

**Output (order may vary):**

```text
{3, 4}
```

### Exercise 3

তিনটি Set-এর Common elements বের করো।

**Solution:**

```python
set1 = {1, 2, 3, 4, 5}
set2 = {2, 3, 4, 6}
set3 = {3, 4, 7, 8}

result = set1.intersection(set2, set3)

print(result)
```

**Output (order may vary):**

```text
{3, 4}
```

### Exercise 4

একটি Set-এর সাথে একটি List-এর Intersection বের করো।

**Solution:**

```python
numbers = {10, 20, 30, 40}
new_numbers = [20, 40, 60, 80]

result = numbers.intersection(new_numbers)

print(result)
```

**Output (order may vary):**

```text
{20, 40}
```

### Exercise 5

`intersection_update()` ব্যবহার করে একটি Set-কে Common elements দিয়ে update করো।

**Solution:**

```python
set1 = {10, 20, 30, 40}
set2 = {30, 40, 50, 60}

set1.intersection_update(set2)

print(set1)
```

**Output (order may vary):**

```text
{30, 40}
```

---

## 13. Chapter Summary

এই Topic-এ আমরা Python Set-এর Intersection Operation শিখেছি।

- Intersection দুটি বা একাধিক Set-এর Common elements বের করে।
- `intersection()` method দিয়ে Intersection করা যায়।
- `&` operator দিয়েও Intersection করা যায়।
- `intersection()` একটি নতুন Set return করে।
- `intersection_update()` original Set modify করে।
- `intersection()` method-এর মাধ্যমে List এবং Tuple-এর সাথেও Intersection করা যায়।
- Intersection Result-এ শুধু Common elements থাকে।

---

## 14. Self-Assessment Checklist

নিজে যাচাই করো:

- [ ] Set Intersection কী তা বুঝতে পেরেছি।
- [ ] `intersection()` method ব্যবহার করতে পারি।
- [ ] `&` operator ব্যবহার করতে পারি।
- [ ] একাধিক Set-এর Intersection করতে পারি।
- [ ] List এবং Tuple-এর সাথে `intersection()` ব্যবহার করতে পারি।
- [ ] `intersection()` এবং `intersection_update()`-এর পার্থক্য বুঝতে পেরেছি।
- [ ] Intersection করার সময় শুধু Common elements কীভাবে পাওয়া যায় তা বুঝতে পেরেছি।
- [ ] Intersection-related code-এর output predict করতে পারি।

---

## 15. Next Topic

**51. Set Difference in Python**

পরবর্তী Topic-এ আমরা Set-এর Difference Operation শিখব। এর মাধ্যমে একটি Set-এ থাকা কিন্তু অন্য Set-এ না থাকা elements বের করা যায়।