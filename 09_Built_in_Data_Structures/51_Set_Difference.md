# 51. Set Difference in Python

## 1. What Is Set Difference?

Python-এ **Difference** হলো একটি Set Operation, যার মাধ্যমে একটি Set-এ থাকা কিন্তু অন্য Set-এ নেই এমন elements বের করা যায়।

অর্থাৎ, প্রথম Set থেকে দ্বিতীয় Set-এর Common elements বাদ দিলে যে elements অবশিষ্ট থাকে, সেগুলোই Difference Result।

**Example:**

```python
set1 = {10, 20, 30, 40}
set2 = {30, 40, 50, 60}

result = set1.difference(set2)

print(result)
```

**Output (order may vary):**

```text
{10, 20}
```

এখানে:

- `set1`-এ রয়েছে `10, 20, 30, 40`।
- `set2`-এ রয়েছে `30, 40, 50, 60`।
- উভয় Set-এ Common elements হলো `30` এবং `40`।
- `set1` থেকে Common elements বাদ দিলে থাকে `10` এবং `20`।

তাই Result হলো `{10, 20}`।

**Important:** Difference-এর Result কোন Set আগে এবং কোন Set পরে দেওয়া হয়েছে তার ওপর নির্ভর করে।

---

## 2. Using difference() Method

Python-এ `difference()` method ব্যবহার করে দুটি বা একাধিক Set-এর Difference বের করা যায়।

**Syntax:**

```python
new_set = set1.difference(set2)
```

**Example:**

```python
numbers1 = {1, 2, 3, 4, 5}
numbers2 = {3, 4, 5, 6, 7}

result = numbers1.difference(numbers2)

print(result)
```

**Output (order may vary):**

```text
{1, 2}
```

এখানে `numbers1` থেকে `numbers2`-এর Common elements বাদ দেওয়া হয়েছে।

**Important:** `difference()` method original Set পরিবর্তন করে না। এটি একটি নতুন Set return করে।

---

## 3. Using Difference Operator `-`

`difference()` method ছাড়াও Minus Operator `-` ব্যবহার করে Set Difference করা যায়।

**Syntax:**

```python
result = set1 - set2
```

**Example:**

```python
set1 = {10, 20, 30, 40}
set2 = {30, 40, 50, 60}

result = set1 - set2

print(result)
```

**Output (order may vary):**

```text
{10, 20}
```

এখানে `-` operator ব্যবহার করে `set1` থেকে `set2`-এর Common elements বাদ দেওয়া হয়েছে।

---

## 4. Difference Between A - B and B - A

Set Difference-এর ক্ষেত্রে Set-এর order খুব গুরুত্বপূর্ণ।

কারণ `A - B` এবং `B - A` একই Result দেয় না।

**Example:**

```python
A = {1, 2, 3, 4}
B = {3, 4, 5, 6}

result1 = A - B
result2 = B - A

print("A - B:", result1)
print("B - A:", result2)
```

**Output (set order may vary):**

```text
A - B: {1, 2}
B - A: {5, 6}
```

এখানে:

- `A - B` অর্থ A-তে আছে কিন্তু B-তে নেই।
- `B - A` অর্থ B-তে আছে কিন্তু A-তে নেই।

**Remember:** Difference হলো Directional Operation। তাই Set-এর order পরিবর্তন করলে Result-ও পরিবর্তিত হতে পারে।

---

## 5. Difference of Multiple Sets

একসাথে একাধিক Set-এর Difference বের করা যায়।

এক্ষেত্রে প্রথম Set থেকে বাকি সব Set-এর elements বাদ দেওয়া হয়।

**Example Using difference():**

```python
set1 = {1, 2, 3, 4, 5, 6}
set2 = {2, 3, 4}
set3 = {5, 6, 7}

result = set1.difference(set2, set3)

print(result)
```

**Output (order may vary):**

```text
{1}
```

এখানে:

- প্রথম Set-এ রয়েছে `1, 2, 3, 4, 5, 6`।
- দ্বিতীয় ও তৃতীয় Set-এর elements বাদ দেওয়া হয়েছে।
- শুধু `1` অবশিষ্ট রয়েছে।

**Example Using `-` Operator:**

```python
set1 = {1, 2, 3, 4, 5, 6}
set2 = {2, 3, 4}
set3 = {5, 6, 7}

result = set1 - set2 - set3

print(result)
```

**Output:**

```text
{1}
```

---

## 6. Difference with List and Tuple

`difference()` method ব্যবহার করে Set-এর সাথে List বা Tuple-এর Difference বের করা যায়।

**Example with List:**

```python
numbers = {10, 20, 30, 40}
new_numbers = [20, 40, 50, 60]

result = numbers.difference(new_numbers)

print(result)
```

**Output (order may vary):**

```text
{10, 30}
```

**Example with Tuple:**

```python
numbers = {10, 20, 30, 40}
new_numbers = (10, 30, 50)

result = numbers.difference(new_numbers)

print(result)
```

**Output (order may vary):**

```text
{20, 40}
```

এখানে Set-এর মধ্যে থাকা কিন্তু List বা Tuple-এ নেই এমন elements পাওয়া গেছে।

**Note:** `-` operator ব্যবহার করতে হলে উভয় operand Set হতে হবে। List বা Tuple-এর সাথে সরাসরি `-` ব্যবহার করা যায় না।

---

## 7. Using difference_update() Method

`difference_update()` method ব্যবহার করে একটি Set থেকে অন্য Set-এর elements remove করা যায়।

এটি original Set পরিবর্তন করে এবং নতুন Set return করে না।

**Example:**

```python
set1 = {10, 20, 30, 40}
set2 = {30, 40, 50, 60}

set1.difference_update(set2)

print(set1)
```

**Output (order may vary):**

```text
{10, 20}
```

এখানে:

- `set1` থেকে `30` এবং `40` remove হয়েছে।
- `set1` পরিবর্তিত হয়ে `{10, 20}` হয়েছে।

**Important:** `difference_update()` original Set modify করে এবং `None` return করে।

---

## 8. Difference Between difference() and `-` Operator

| Feature | `difference()` | `-` Operator |
|---|---|---|
| Type | Method | Operator |
| Syntax | `set1.difference(set2)` | `set1 - set2` |
| Multiple Sets | Yes | Yes |
| List or Tuple | Supported | Not directly supported |
| Original Set | Unchanged | Unchanged |
| Return | New Set | New Set |

---

## 9. Difference Between difference() and difference_update()

| Feature | difference() | difference_update() |
|---|---|---|
| Purpose | Difference বের করে | Original Set থেকে elements remove করে |
| Original Set | Unchanged | Modified |
| New Set | Return করে | Return করে না |
| Return Value | New Set | `None` |

**Example:**

```python
set1 = {10, 20, 30, 40}
set2 = {30, 40, 50}

result = set1.difference(set2)

print("Result:", result)
print("Original:", set1)
```

**Output (order may vary):**

```text
Result: {10, 20}
Original: {10, 20, 30, 40}
```

এখানে original `set1` পরিবর্তন হয়নি।

অন্যদিকে:

```python
set1 = {10, 20, 30, 40}
set2 = {30, 40, 50}

set1.difference_update(set2)

print(set1)
```

**Output (order may vary):**

```text
{10, 20}
```

এখানে original `set1` পরিবর্তিত হয়েছে।

---

## 10. Real-Life Example: Students Who Study Different Subjects

ধরো, দুটি Student-এর পড়া Subject আলাদা Set-এ রাখা হয়েছে। Masum এমন কোন Subject পড়ে যা Rahim পড়ে না, তা বের করতে হবে।

**Example:**

```python
masum_subjects = {"Python", "Java", "C++", "Database"}
rahim_subjects = {"Python", "C++", "Networking"}

result = masum_subjects.difference(rahim_subjects)

print(result)
```

**Output (order may vary):**

```text
{'Java', 'Database'}
```

এখানে Masum `Java` এবং `Database` পড়ে, কিন্তু Rahim এই Subject-গুলো পড়ে না।

---

## 11. Important Points to Remember

1. Difference একটি Set থেকে অন্য Set-এর elements বাদ দেয়।
2. `difference()` method দিয়ে Difference করা যায়।
3. `-` operator দিয়েও Difference করা যায়।
4. Difference-এর Result Set-এর order-এর ওপর নির্ভর করে।
5. `A - B` এবং `B - A` সাধারণত আলাদা Result দেয়।
6. `difference()` একটি নতুন Set return করে।
7. `difference_update()` original Set modify করে।
8. `difference()` method-এর মাধ্যমে List এবং Tuple-এর সাথেও Difference করা যায়।
9. `-` operator ব্যবহার করতে উভয় operand Set হতে হবে।

---

## 12. Common Beginner Mistakes

### Mistake 1: Set-এর Order পরিবর্তন করলে Result একই হবে মনে করা

```python
A = {1, 2, 3, 4}
B = {3, 4, 5, 6}

print(A - B)
print(B - A)
```

**Output (order may vary):**

```text
{1, 2}
{5, 6}
```

`A - B` এবং `B - A` একই Result দেয় না।

### Mistake 2: `-` Operator-এর সাথে List ব্যবহার করা

```python
numbers = {10, 20, 30}
new_numbers = [20, 30, 40]

result = numbers - new_numbers
```

**Output:**

```text
TypeError
```

`-` operator ব্যবহার করতে হলে উভয় operand Set হতে হবে।

**Correct Way:**

```python
result = numbers.difference(new_numbers)

print(result)
```

**Output:**

```text
{10}
```

### Mistake 3: difference() Original Set পরিবর্তন করে মনে করা

```python
set1 = {10, 20, 30}
set2 = {20, 30, 40}

set1.difference(set2)

print(set1)
```

**Output:**

```text
{10, 20, 30}
```

`difference()` original Set পরিবর্তন করে না।

**Correct Way:**

```python
set1 = {10, 20, 30}
set2 = {20, 30, 40}

set1 = set1.difference(set2)

print(set1)
```

**Output:**

```text
{10}
```

---

## 13. Practice Exercises

### Exercise 1

দুটি Set-এর Difference বের করো।

```python
set1 = {10, 20, 30, 40}
set2 = {30, 40, 50, 60}
```

**Solution:**

```python
set1 = {10, 20, 30, 40}
set2 = {30, 40, 50, 60}

result = set1.difference(set2)

print(result)
```

**Output (order may vary):**

```text
{10, 20}
```

### Exercise 2

`-` operator ব্যবহার করে `B - A` বের করো।

```python
A = {1, 2, 3, 4}
B = {3, 4, 5, 6}
```

**Solution:**

```python
A = {1, 2, 3, 4}
B = {3, 4, 5, 6}

result = B - A

print(result)
```

**Output (order may vary):**

```text
{5, 6}
```

### Exercise 3

তিনটি Set-এর Difference বের করো।

**Solution:**

```python
set1 = {1, 2, 3, 4, 5, 6}
set2 = {2, 3}
set3 = {5, 6}

result = set1.difference(set2, set3)

print(result)
```

**Output:**

```text
{1, 4}
```

### Exercise 4

একটি Set-এর সাথে একটি List-এর Difference বের করো।

**Solution:**

```python
numbers = {10, 20, 30, 40}
new_numbers = [20, 40, 50]

result = numbers.difference(new_numbers)

print(result)
```

**Output (order may vary):**

```text
{10, 30}
```

### Exercise 5

`difference_update()` ব্যবহার করে একটি Set update করো।

**Solution:**

```python
set1 = {10, 20, 30, 40}
set2 = {30, 40, 50, 60}

set1.difference_update(set2)

print(set1)
```

**Output (order may vary):**

```text
{10, 20}
```

---

## 14. Chapter Summary

এই Topic-এ আমরা Python Set-এর Difference Operation শিখেছি।

- Difference একটি Set থেকে অন্য Set-এর elements বাদ দেয়।
- `difference()` method দিয়ে Difference করা যায়।
- `-` operator দিয়েও Difference করা যায়।
- `A - B` এবং `B - A` আলাদা Result দিতে পারে।
- `difference()` একটি নতুন Set return করে।
- `difference_update()` original Set modify করে।
- `difference()` method-এর মাধ্যমে List এবং Tuple-এর সাথেও Difference করা যায়।

---

## 15. Self-Assessment Checklist

নিজে যাচাই করো:

- [ ] Set Difference কী তা বুঝতে পেরেছি।
- [ ] `difference()` method ব্যবহার করতে পারি।
- [ ] `-` operator ব্যবহার করতে পারি।
- [ ] `A - B` এবং `B - A`-এর পার্থক্য বুঝতে পেরেছি।
- [ ] একাধিক Set-এর Difference করতে পারি।
- [ ] List এবং Tuple-এর সাথে `difference()` ব্যবহার করতে পারি।
- [ ] `difference()` এবং `difference_update()`-এর পার্থক্য বুঝতে পেরেছি।
- [ ] Difference-related code-এর output predict করতে পারি।

---

## 16. Next Topic

**52. Set Symmetric Difference in Python**

পরবর্তী Topic-এ আমরা Set-এর Symmetric Difference শিখব। এর মাধ্যমে দুটি Set-এর মধ্যে থাকা এমন elements পাওয়া যায়, যেগুলো শুধু একটি Set-এ আছে, কিন্তু উভয় Set-এ Common নয়।