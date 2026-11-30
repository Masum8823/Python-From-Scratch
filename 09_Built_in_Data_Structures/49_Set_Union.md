# 49. Set Union in Python

## 1. What Is Set Union?

Python-এ **Union** হলো একটি Set Operation, যার মাধ্যমে দুটি বা একাধিক Set-এর সব unique elements একসাথে পাওয়া যায়।

অর্থাৎ, দুটি Set-এর সব elements নিয়ে একটি নতুন Set তৈরি করাকে Union বলে।

Union করার সময় duplicate elements একবারই রাখা হয়।

**Example:**

```python
set1 = {10, 20, 30}
set2 = {30, 40, 50}

result = set1.union(set2)

print(result)
```

**Output (order may vary):**

```text
{10, 20, 30, 40, 50}
```

এখানে:

- `set1`-এ রয়েছে `10, 20, 30`।
- `set2`-এ রয়েছে `30, 40, 50`।
- Union করার পর সব unique elements পাওয়া গেছে।
- Duplicate value `30` একবারই রাখা হয়েছে।

---

## 2. Using union() Method

Python-এ `union()` method ব্যবহার করে দুটি বা একাধিক Set-এর Union করা যায়।

**Syntax:**

```python
new_set = set1.union(set2)
```

**Example:**

```python
numbers1 = {1, 2, 3}
numbers2 = {3, 4, 5}

result = numbers1.union(numbers2)

print(result)
```

**Output (order may vary):**

```text
{1, 2, 3, 4, 5}
```

এখানে `union()` method দুটি Set-এর সব unique elements নিয়ে একটি নতুন Set return করেছে।

**Important:** `union()` method original Set পরিবর্তন করে না।

---

## 3. Using Union Operator `|`

`union()` method ছাড়াও Pipe Operator `|` ব্যবহার করে দুটি Set-এর Union করা যায়।

**Syntax:**

```python
result = set1 | set2
```

**Example:**

```python
set1 = {10, 20, 30}
set2 = {30, 40, 50}

result = set1 | set2

print(result)
```

**Output (order may vary):**

```text
{10, 20, 30, 40, 50}
```

এখানে `|` operator ব্যবহার করে দুটি Set-এর Union করা হয়েছে।

---

## 4. Union of Multiple Sets

একসাথে দুইটির বেশি Set-এর Union করা যায়।

**Example Using union():**

```python
set1 = {1, 2, 3}
set2 = {3, 4, 5}
set3 = {5, 6, 7}

result = set1.union(set2, set3)

print(result)
```

**Output (order may vary):**

```text
{1, 2, 3, 4, 5, 6, 7}
```

এখানে তিনটি Set-এর সব unique elements একসাথে পাওয়া গেছে।

**Example Using `|` Operator:**

```python
set1 = {1, 2, 3}
set2 = {3, 4, 5}
set3 = {5, 6, 7}

result = set1 | set2 | set3

print(result)
```

**Output (order may vary):**

```text
{1, 2, 3, 4, 5, 6, 7}
```

---

## 5. Union with List and Tuple

`union()` method-এর মাধ্যমে Set-এর সাথে List বা Tuple-এর মতো iterable থেকেও Union করা যায়।

**Example with List:**

```python
numbers = {10, 20, 30}

result = numbers.union([30, 40, 50])

print(result)
```

**Output (order may vary):**

```text
{10, 20, 30, 40, 50}
```

**Example with Tuple:**

```python
numbers = {10, 20, 30}

result = numbers.union((30, 40, 50))

print(result)
```

**Output (order may vary):**

```text
{10, 20, 30, 40, 50}
```

এখানে List এবং Tuple-এর elements Set-এর সাথে যুক্ত হয়েছে। Duplicate elements একবারই রাখা হয়েছে।

**Note:** `|` operator ব্যবহার করতে হলে উভয় operand-ই Set হতে হবে। List বা Tuple-এর সাথে সরাসরি `|` ব্যবহার করা যায় না।

---

## 6. Using update() for Union

`update()` method ব্যবহার করেও একটি Set-এর মধ্যে অন্য Set-এর সব unique elements যোগ করা যায়।

**Example:**

```python
set1 = {10, 20, 30}
set2 = {30, 40, 50}

set1.update(set2)

print(set1)
```

**Output (order may vary):**

```text
{10, 20, 30, 40, 50}
```

এখানে `update()` method `set2`-এর elements `set1`-এ যোগ করেছে।

**Difference:**

- `union()` একটি নতুন Set return করে।
- `update()` original Set-কে modify করে।

---

## 7. Difference Between union() and `|` Operator

| Feature | `union()` | `|` Operator |
|---|---|---|
| Type | Method | Operator |
| Syntax | `set1.union(set2)` | `set1 \| set2` |
| Multiple Sets | Yes | Yes |
| List or Tuple | Supported | Not directly supported |
| Original Set | Unchanged | Unchanged |
| Return | New Set | New Set |

---

## 8. Real-Life Example: Combining Student Groups

ধরো, একটি University-এর দুটি Group-এ কিছু শিক্ষার্থী রয়েছে। দুটি Group-এর সব unique Student Name একসাথে বের করতে হবে।

**Example:**

```python
group_a = {"Masum", "Rahim", "Karim"}
group_b = {"Karim", "Hasan", "Sakib"}

all_students = group_a.union(group_b)

print(all_students)
```

**Output (order may vary):**

```text
{'Masum', 'Rahim', 'Karim', 'Hasan', 'Sakib'}
```

এখানে দুটি Group-এর সব unique Student Name একসাথে পাওয়া গেছে।

---

## 9. Important Points to Remember

1. Union দুটি বা একাধিক Set-এর সব unique elements একসাথে করে।
2. `union()` method ব্যবহার করে Union করা যায়।
3. `|` operator দিয়েও Union করা যায়।
4. Union করার সময় duplicate elements একবারই রাখা হয়।
5. `union()` original Set পরিবর্তন করে না।
6. `update()` ব্যবহার করে একটি Set-কে অন্য Set-এর elements দিয়ে modify করা যায়।
7. `union()`-এর মাধ্যমে List এবং Tuple-এর elements-ও ব্যবহার করা যায়।
8. Set-এর output order নির্দিষ্ট নয়।

---

## 10. Common Beginner Mistakes

### Mistake 1: Union করলে duplicate values থাকবে মনে করা

```python
set1 = {10, 20, 30}
set2 = {30, 40, 50}

result = set1.union(set2)

print(result)
```

**Output (order may vary):**

```text
{10, 20, 30, 40, 50}
```

এখানে `30` দুইটি Set-এ থাকলেও Union Result-এ একবারই রয়েছে।

### Mistake 2: `|` Operator-এর সাথে List ব্যবহার করা

```python
set1 = {10, 20, 30}
numbers = [30, 40, 50]

result = set1 | numbers
```

**Output:**

```text
TypeError: unsupported operand type(s) for |: 'set' and 'list'
```

`|` operator ব্যবহার করতে হলে উভয় পাশে Set থাকতে হবে।

**Correct Way:**

```python
result = set1.union(numbers)

print(result)
```

**Possible Output:**

```text
{10, 20, 30, 40, 50}
```

### Mistake 3: union() Original Set পরিবর্তন করে মনে করা

```python
set1 = {10, 20}
set2 = {30, 40}

set1.union(set2)

print(set1)
```

**Output:**

```text
{10, 20}
```

এখানে `union()` একটি নতুন Set return করেছে, কিন্তু সেটি `set1`-এ assign করা হয়নি।

**Correct Way:**

```python
set1 = {10, 20}
set2 = {30, 40}

set1 = set1.union(set2)

print(set1)
```

**Output (order may vary):**

```text
{10, 20, 30, 40}
```

---

## 11. Practice Exercises

### Exercise 1

দুটি Set-এর Union বের করো।

```python
set1 = {10, 20, 30}
set2 = {30, 40, 50}
```

**Solution:**

```python
set1 = {10, 20, 30}
set2 = {30, 40, 50}

result = set1.union(set2)

print(result)
```

**Output (order may vary):**

```text
{10, 20, 30, 40, 50}
```

### Exercise 2

`|` operator ব্যবহার করে দুটি Set-এর Union বের করো।

**Solution:**

```python
set1 = {1, 2, 3}
set2 = {3, 4, 5}

result = set1 | set2

print(result)
```

**Output (order may vary):**

```text
{1, 2, 3, 4, 5}
```

### Exercise 3

তিনটি Set-এর Union বের করো।

**Solution:**

```python
set1 = {1, 2}
set2 = {2, 3}
set3 = {3, 4}

result = set1.union(set2, set3)

print(result)
```

**Output (order may vary):**

```text
{1, 2, 3, 4}
```

### Exercise 4

একটি Set-এর সাথে একটি List-এর Union বের করো।

**Solution:**

```python
numbers = {10, 20, 30}
new_numbers = [30, 40, 50]

result = numbers.union(new_numbers)

print(result)
```

**Output (order may vary):**

```text
{10, 20, 30, 40, 50}
```

### Exercise 5

`update()` method ব্যবহার করে একটি Set-এর মধ্যে অন্য Set-এর elements যোগ করো।

**Solution:**

```python
set1 = {10, 20, 30}
set2 = {30, 40, 50}

set1.update(set2)

print(set1)
```

**Output (order may vary):**

```text
{10, 20, 30, 40, 50}
```

---

## 12. Chapter Summary

এই Topic-এ আমরা Python Set-এর Union Operation শিখেছি।

- Union দুটি বা একাধিক Set-এর সব unique elements একসাথে করে।
- `union()` method দিয়ে Union করা যায়।
- `|` operator দিয়েও Union করা যায়।
- Union করার সময় duplicate elements remove হয়ে যায়।
- `union()` একটি নতুন Set return করে।
- `update()` original Set modify করে অন্য Set-এর elements যোগ করে।
- `union()` method-এর মাধ্যমে List এবং Tuple-এর elements-ও ব্যবহার করা যায়।

---

## 13. Self-Assessment Checklist

নিজে যাচাই করো:

- [ ] Set Union কী তা বুঝতে পেরেছি।
- [ ] `union()` method ব্যবহার করতে পারি।
- [ ] `|` operator ব্যবহার করতে পারি।
- [ ] একাধিক Set-এর Union করতে পারি।
- [ ] List এবং Tuple-এর সাথে `union()` ব্যবহার করতে পারি।
- [ ] `union()` এবং `update()`-এর পার্থক্য বুঝতে পেরেছি।
- [ ] Union করার সময় duplicate values কীভাবে handle হয় তা বুঝতে পেরেছি।
- [ ] Union-related code-এর output predict করতে পারি।

---

## 14. Next Topic

**50. Set Intersection in Python**

পরবর্তী Topic-এ আমরা Set-এর Intersection Operation শিখব। এর মাধ্যমে দুটি Set-এর মধ্যে থাকা Common বা একই elements বের করা যায়।