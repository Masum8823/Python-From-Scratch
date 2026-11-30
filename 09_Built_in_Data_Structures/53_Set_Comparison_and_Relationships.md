# 53. Set Comparison and Relationships in Python

## 1. What Is Set Comparison?

Python-এ **Set Comparison** ব্যবহার করে দুটি Set-এর মধ্যে সম্পর্ক পরীক্ষা করা যায়।

এর মাধ্যমে আমরা জানতে পারি:

- দুটি Set সমান কি না।
- একটি Set অন্য Set-এর Subset কি না।
- একটি Set অন্য Set-এর Superset কি না।
- দুটি Set-এর মধ্যে কোনো Common element আছে কি না।

Set Comparison সাধারণত Boolean Result (`True` অথবা `False`) return করে।

---

## 2. Comparing Sets Using Equality Operator `==`

`==` operator ব্যবহার করে দুটি Set-এর elements একই কি না পরীক্ষা করা যায়।

দুটি Set-এ একই elements থাকলে এবং তাদের order আলাদা হলেও Result `True` হবে।

**Example:**

```python
set1 = {10, 20, 30}
set2 = {30, 20, 10}
set3 = {10, 20, 40}

print(set1 == set2)
print(set1 == set3)
```

**Output:**

```text
True
False
```

এখানে:

- `set1` এবং `set2`-এর elements একই, তাই `True`।
- `set1` এবং `set3`-এর elements আলাদা, তাই `False`।

---

## 3. Comparing Sets Using Inequality Operator `!=`

`!=` operator ব্যবহার করে দুটি Set সমান নয় কি না পরীক্ষা করা যায়।

দুটি Set-এর elements আলাদা হলে Result `True` হবে।

**Example:**

```python
set1 = {1, 2, 3}
set2 = {1, 2, 3}
set3 = {1, 2, 4}

print(set1 != set2)
print(set1 != set3)
```

**Output:**

```text
False
True
```

এখানে:

- `set1` এবং `set2` সমান, তাই `False`।
- `set1` এবং `set3` সমান নয়, তাই `True`।

---

## 4. What Is a Subset?

একটি Set-এর সব elements যদি অন্য একটি Set-এর মধ্যে থাকে, তাহলে প্রথম Set-কে দ্বিতীয় Set-এর **Subset** বলা হয়।

Python-এ Subset পরীক্ষা করার জন্য `issubset()` method অথবা `<=` operator ব্যবহার করা যায়।

**Example:**

```python
A = {1, 2}
B = {1, 2, 3, 4}

print(A.issubset(B))
```

**Output:**

```text
True
```

এখানে A-এর সব elements B-এর মধ্যে রয়েছে। তাই A হলো B-এর Subset।

**Using `<=` Operator:**

```python
A = {1, 2}
B = {1, 2, 3, 4}

print(A <= B)
```

**Output:**

```text
True
```

**Remember:** প্রতিটি Set নিজেরও Subset।

```python
A = {1, 2, 3}

print(A.issubset(A))
```

**Output:**

```text
True
```

---

## 5. What Is a Proper Subset?

একটি Set যদি অন্য Set-এর Subset হয় এবং দুটি Set সমান না হয়, তাহলে প্রথম Set-কে **Proper Subset** বলা হয়।

Python-এ Proper Subset পরীক্ষা করতে `<` operator ব্যবহার করা হয়।

**Example:**

```python
A = {1, 2}
B = {1, 2, 3, 4}

print(A < B)
```

**Output:**

```text
True
```

এখানে A হলো B-এর Proper Subset।

**Important:** Proper Subset-এর ক্ষেত্রে দুটি Set সমান হতে পারবে না।

```python
A = {1, 2, 3}
B = {1, 2, 3}

print(A < B)
```

**Output:**

```text
False
```

---

## 6. What Is a Superset?

একটি Set-এর মধ্যে যদি অন্য একটি Set-এর সব elements থাকে, তাহলে প্রথম Set-কে দ্বিতীয় Set-এর **Superset** বলা হয়।

Python-এ Superset পরীক্ষা করার জন্য `issuperset()` method অথবা `>=` operator ব্যবহার করা যায়।

**Example:**

```python
A = {1, 2, 3, 4}
B = {1, 2}

print(A.issuperset(B))
```

**Output:**

```text
True
```

এখানে A-এর মধ্যে B-এর সব elements রয়েছে। তাই A হলো B-এর Superset।

**Using `>=` Operator:**

```python
A = {1, 2, 3, 4}
B = {1, 2}

print(A >= B)
```

**Output:**

```text
True
```

**Remember:** প্রতিটি Set নিজেরও Superset।

```python
A = {1, 2, 3}

print(A.issuperset(A))
```

**Output:**

```text
True
```

---

## 7. What Is a Proper Superset?

একটি Set যদি অন্য Set-এর Superset হয় এবং দুটি Set সমান না হয়, তাহলে প্রথম Set-কে **Proper Superset** বলা হয়।

Python-এ Proper Superset পরীক্ষা করতে `>` operator ব্যবহার করা হয়।

**Example:**

```python
A = {1, 2, 3, 4}
B = {1, 2}

print(A > B)
```

**Output:**

```text
True
```

এখানে A হলো B-এর Proper Superset।

**Important:** Proper Superset-এর ক্ষেত্রে দুটি Set সমান হতে পারবে না।

```python
A = {1, 2, 3}
B = {1, 2, 3}

print(A > B)
```

**Output:**

```text
False
```

---

## 8. What Is a Disjoint Set?

দুটি Set-এর মধ্যে কোনো Common element না থাকলে তাদের **Disjoint Sets** বলা হয়।

Python-এ Disjoint পরীক্ষা করার জন্য `isdisjoint()` method ব্যবহার করা হয়।

**Example:**

```python
A = {1, 2, 3}
B = {4, 5, 6}

print(A.isdisjoint(B))
```

**Output:**

```text
True
```

এখানে A এবং B-এর মধ্যে কোনো Common element নেই। তাই Result `True`।

**Example with Common Elements:**

```python
A = {1, 2, 3}
B = {3, 4, 5}

print(A.isdisjoint(B))
```

**Output:**

```text
False
```

এখানে `3` উভয় Set-এ রয়েছে। তাই তারা Disjoint নয়।

---

## 9. Set Comparison Operators

Python-এ Set Comparison-এর জন্য নিচের operators ব্যবহার করা হয়।

| Operator | Meaning |
|---|---|
| `==` | Equal |
| `!=` | Not Equal |
| `<=` | Subset |
| `<` | Proper Subset |
| `>=` | Superset |
| `>` | Proper Superset |

**Example:**

```python
A = {1, 2}
B = {1, 2, 3, 4}

print(A == B)
print(A != B)
print(A <= B)
print(A < B)
print(B >= A)
print(B > A)
```

**Output:**

```text
False
True
True
True
True
True
```

---

## 10. Set Comparison Methods

Python-এর গুরুত্বপূর্ণ Set Comparison Methods:

| Method | Purpose |
|---|---|
| `issubset()` | Subset পরীক্ষা করে |
| `issuperset()` | Superset পরীক্ষা করে |
| `isdisjoint()` | Disjoint Relationship পরীক্ষা করে |

**Example:**

```python
A = {1, 2}
B = {1, 2, 3, 4}
C = {5, 6}

print(A.issubset(B))
print(B.issuperset(A))
print(A.isdisjoint(C))
```

**Output:**

```text
True
True
True
```

---

## 11. Difference Between Subset and Superset

| Feature | Subset | Superset |
|---|---|---|
| Meaning | অন্য Set-এর সব elements নিজের মধ্যে আছে কি না পরীক্ষা করে | অন্য Set-এর সব elements নিজের মধ্যে ধারণ করে কি না পরীক্ষা করে |
| Method | `issubset()` | `issuperset()` |
| Operator | `<=` | `>=` |
| Example | `A <= B` | `B >= A` |

**Example:**

```python
A = {1, 2}
B = {1, 2, 3}

print(A <= B)
print(B >= A)
```

**Output:**

```text
True
True
```

এখানে A হলো B-এর Subset এবং B হলো A-এর Superset।

---

## 12. Real-Life Example: Course Enrollment

ধরো, দুটি Student কোন কোন Course-এ Enrolled আছে তা Set-এ রাখা হয়েছে।

আমরা পরীক্ষা করব, একজন Student-এর সব Course অন্য Student-এর মধ্যে আছে কি না।

**Example:**

```python
masum_courses = {"Python", "Java", "Database"}
rahim_courses = {"Python", "Java", "Database", "Networking"}

print(masum_courses.issubset(rahim_courses))
print(rahim_courses.issuperset(masum_courses))
```

**Output:**

```text
True
True
```

এখানে:

- Masum-এর সব Course Rahim-এর Course List-এ রয়েছে।
- তাই Masum-এর Course Set হলো Rahim-এর Course Set-এর Subset।
- Rahim-এর Course Set হলো Masum-এর Course Set-এর Superset।

---

## 13. Important Points to Remember

1. Set Comparison দুটি Set-এর মধ্যে Relationship পরীক্ষা করে।
2. `==` দুটি Set সমান কি না পরীক্ষা করে।
3. `!=` দুটি Set আলাদা কি না পরীক্ষা করে।
4. `issubset()` অথবা `<=` দিয়ে Subset পরীক্ষা করা যায়।
5. `<` দিয়ে Proper Subset পরীক্ষা করা যায়।
6. `issuperset()` অথবা `>=` দিয়ে Superset পরীক্ষা করা যায়।
7. `>` দিয়ে Proper Superset পরীক্ষা করা যায়।
8. `isdisjoint()` দিয়ে Common elements আছে কি না পরীক্ষা করা যায়।
9. Set Comparison সাধারণত `True` অথবা `False` return করে।
10. Set-এর elements-এর order Comparison-এর ক্ষেত্রে গুরুত্বপূর্ণ নয়।

---

## 14. Common Beginner Mistakes

### Mistake 1: Subset এবং Superset-এর Direction ভুল করা

```python
A = {1, 2}
B = {1, 2, 3, 4}

print(A.issubset(B))
print(B.issubset(A))
```

**Output:**

```text
True
False
```

A হলো B-এর Subset, কিন্তু B হলো A-এর Subset নয়।

### Mistake 2: Proper Subset-কে Normal Subset মনে করা

```python
A = {1, 2, 3}
B = {1, 2, 3}

print(A <= B)
print(A < B)
```

**Output:**

```text
True
False
```

এখানে দুটি Set সমান হওয়ায় Normal Subset `True`, কিন্তু Proper Subset `False`।

### Mistake 3: isdisjoint() এর Result ভুল বোঝা

```python
A = {1, 2, 3}
B = {3, 4, 5}

print(A.isdisjoint(B))
```

**Output:**

```text
False
```

`False` মানে দুটি Set Disjoint নয়। কারণ তাদের মধ্যে Common element `3` রয়েছে।

---

## 15. Practice Exercises

### Exercise 1

দুটি Set সমান কি না পরীক্ষা করো।

```python
A = {10, 20, 30}
B = {30, 20, 10}
```

**Solution:**

```python
A = {10, 20, 30}
B = {30, 20, 10}

print(A == B)
```

**Output:**

```text
True
```

### Exercise 2

একটি Set অন্য Set-এর Subset কি না পরীক্ষা করো।

**Solution:**

```python
A = {1, 2}
B = {1, 2, 3, 4}

print(A.issubset(B))
```

**Output:**

```text
True
```

### Exercise 3

একটি Set অন্য Set-এর Superset কি না পরীক্ষা করো।

**Solution:**

```python
A = {1, 2, 3, 4}
B = {1, 2}

print(A.issuperset(B))
```

**Output:**

```text
True
```

### Exercise 4

দুটি Set Disjoint কি না পরীক্ষা করো।

**Solution:**

```python
A = {10, 20, 30}
B = {40, 50, 60}

print(A.isdisjoint(B))
```

**Output:**

```text
True
```

### Exercise 5

Subset, Superset এবং Equality একসাথে পরীক্ষা করো।

**Solution:**

```python
A = {1, 2, 3}
B = {1, 2, 3, 4}

print(A <= B)
print(B >= A)
print(A == B)
```

**Output:**

```text
True
True
False
```

---

## 16. Chapter Summary

এই Topic-এ আমরা Python Set Comparison এবং Relationships শিখেছি।

- `==` এবং `!=` দিয়ে Set Equality পরীক্ষা করা যায়।
- `issubset()` এবং `<=` দিয়ে Subset পরীক্ষা করা যায়।
- `<` দিয়ে Proper Subset পরীক্ষা করা যায়।
- `issuperset()` এবং `>=` দিয়ে Superset পরীক্ষা করা যায়।
- `>` দিয়ে Proper Superset পরীক্ষা করা যায়।
- `isdisjoint()` দিয়ে Disjoint Relationship পরীক্ষা করা যায়।
- Set Comparison সাধারণত `True` অথবা `False` return করে।

---

## 17. Self-Assessment Checklist

নিজে যাচাই করো:

- [ ] Set Equality এবং Inequality পরীক্ষা করতে পারি।
- [ ] Subset এবং Superset বুঝতে পেরেছি।
- [ ] Proper Subset এবং Proper Superset-এর পার্থক্য বুঝতে পেরেছি।
- [ ] `issubset()` method ব্যবহার করতে পারি।
- [ ] `issuperset()` method ব্যবহার করতে পারি।
- [ ] `isdisjoint()` method ব্যবহার করতে পারি।
- [ ] Set Comparison Operators ব্যবহার করতে পারি।
- [ ] Comparison-related code-এর output predict করতে পারি।

---

## 18. Next Topic

**54. Frozen Sets in Python**

পরবর্তী Topic-এ আমরা Python-এর `frozenset` শিখব। এটি এমন একটি Set, যার elements তৈরি করার পর পরিবর্তন করা যায় না।