# 44. Unique Elements and Duplicate Removal in Python

## 1. What are Unique Elements?

Unique Elements হলো এমন elements, যেগুলোর কোনো duplicate নেই।

Python Set শুধুমাত্র unique elements সংরক্ষণ করে। একই value একাধিকবার দেওয়া হলেও Set সেটিকে একবারই রাখে।

**Example:**

```python
numbers = {10, 20, 10, 30, 20, 40}

print(numbers)
```

**Possible Output:**

```text
{10, 20, 30, 40}
```

এখানে `10` এবং `20` duplicate ছিল। Set automatically duplicate values remove করেছে।

## 2. Removing Duplicates Using Set

একটি List থেকে duplicate values remove করার সবচেয়ে সহজ উপায় হলো `set()` function ব্যবহার করা।

**Example:**

```python
numbers = [10, 20, 10, 30, 20, 40]

unique_numbers = set(numbers)

print(unique_numbers)
```

**Possible Output:**

```text
{10, 20, 30, 40}
```

এখানে `set()` function List-টিকে Set-এ convert করেছে এবং duplicate values remove করেছে।

## 3. Converting a Set Back to a List

কখনো কখনো duplicate remove করার পর আবার List হিসেবে data প্রয়োজন হয়।

এক্ষেত্রে `list()` function ব্যবহার করা যায়।

**Example:**

```python
numbers = [10, 20, 10, 30, 20, 40]

unique_numbers = list(set(numbers))

print(unique_numbers)
```

**Possible Output:**

```text
[10, 20, 30, 40]
```

এখানে:

1. `set(numbers)` duplicate values remove করেছে।
2. `list()` আবার Set-কে List-এ convert করেছে।

**Important:** Set unordered হওয়ায় original List-এর order বজায় থাকার নিশ্চয়তা নেই।

## 4. Removing Duplicate Strings

String-এর List থেকেও duplicate values remove করা যায়।

**Example:**

```python
fruits = ["Apple", "Mango", "Apple", "Banana", "Mango"]

unique_fruits = set(fruits)

print(unique_fruits)
```

**Possible Output:**

```text
{'Apple', 'Mango', 'Banana'}
```

এখানে duplicate `"Apple"` এবং `"Mango"` remove হয়েছে।

## 5. Removing Duplicate Characters from a String

String-কে Set-এ convert করলে প্রতিটি unique character আলাদা element হিসেবে পাওয়া যায়।

**Example:**

```python
word = "programming"

unique_characters = set(word)

print(unique_characters)
```

**Possible Output:**

```text
{'p', 'r', 'o', 'g', 'a', 'm', 'i', 'n'}
```

এখানে প্রতিটি character একবার করে রাখা হয়েছে।

## 6. Removing Duplicates While Preserving Order

সাধারণভাবে `set()` ব্যবহার করলে original List-এর order বজায় থাকে না।

যদি duplicate remove করার পাশাপাশি original order বজায় রাখতে চাই, তাহলে `dict.fromkeys()` ব্যবহার করা যায়।

**Example:**

```python
numbers = [10, 20, 10, 30, 20, 40]

unique_numbers = list(dict.fromkeys(numbers))

print(unique_numbers)
```

**Output:**

```text
[10, 20, 30, 40]
```

এখানে:

- Duplicate values remove হয়েছে।
- Original order বজায় রয়েছে।

**Note:** `dict.fromkeys()` Dictionary-এর insertion order ব্যবহার করে unique values সংরক্ষণ করে।

## 7. Counting Unique Elements

একটি List-এ কতগুলো unique element রয়েছে, তা জানার জন্য `set()` এবং `len()` একসাথে ব্যবহার করা যায়।

**Example:**

```python
numbers = [10, 20, 10, 30, 20, 40]

unique_count = len(set(numbers))

print(unique_count)
```

**Output:**

```text
4
```

এখানে মোট চারটি unique element রয়েছে।

## 8. Real-Life Example: Unique Student Names

একটি Class-এর Student Name List থেকে duplicate names remove করা যাক।

**Example:**

```python
students = [
    "Masum",
    "Rahim",
    "Karim",
    "Masum",
    "Rahim"
]

unique_students = set(students)

print(unique_students)
```

**Possible Output:**

```text
{'Masum', 'Rahim', 'Karim'}
```

এখানে প্রতিটি Student-এর নাম একবার করে রাখা হয়েছে।

## 9. Important Points to Remember

1. Set শুধুমাত্র unique elements সংরক্ষণ করে।
2. Duplicate values automatically remove হয়।
3. `set()` function দিয়ে List-এর duplicates remove করা যায়।
4. `list(set(my_list))` দিয়ে আবার List তৈরি করা যায়।
5. Set ব্যবহার করলে original order বজায় থাকার নিশ্চয়তা নেই।
6. `dict.fromkeys()` ব্যবহার করে order বজায় রেখে duplicates remove করা যায়।
7. `len(set(my_list))` দিয়ে unique elements-এর সংখ্যা জানা যায়।

## 10. Common Beginner Mistakes

**Mistake 1: Set ব্যবহার করে original order বজায় থাকবে মনে করা।**

```python
numbers = [30, 10, 20, 10]

unique_numbers = list(set(numbers))

print(unique_numbers)
```

Set-এর কারণে original order বজায় থাকার নিশ্চয়তা নেই।

**Mistake 2: Set-এর মধ্যে List রাখা।**

```python
numbers = {[10, 20], [30, 40]}
```

**Output:**

```text
TypeError: unhashable type: 'list'
```

Set-এর মধ্যে List রাখা যায় না।

**Mistake 3: Duplicate values remove না করে শুধু নতুন List তৈরি করা।**

```python
numbers = [10, 20, 10, 30]

unique_numbers = list(numbers)

print(unique_numbers)
```

**Output:**

```text
[10, 20, 10, 30]
```

এখানে শুধু List copy হয়েছে, duplicate remove হয়নি।

**Correct Way:**

```python
unique_numbers = list(set(numbers))

print(unique_numbers)
```

**Possible Output:**

```text
[10, 20, 30]
```

## 11. Practice Exercises

**Exercise 1:** নিচের List থেকে duplicate values remove করে একটি Set তৈরি করো।

```python
numbers = [5, 10, 5, 15, 10, 20]
```

**Solution:**

```python
numbers = [5, 10, 5, 15, 10, 20]

unique_numbers = set(numbers)

print(unique_numbers)
```

**Possible Output:**

```text
{5, 10, 15, 20}
```

**Exercise 2:** Duplicate remove করে আবার List তৈরি করো।

```python
fruits = ["Apple", "Mango", "Apple", "Banana"]
```

**Solution:**

```python
fruits = ["Apple", "Mango", "Apple", "Banana"]

unique_fruits = list(set(fruits))

print(unique_fruits)
```

**Possible Output:**

```text
['Apple', 'Mango', 'Banana']
```

**Exercise 3:** Original order বজায় রেখে duplicate values remove করো।

**Solution:**

```python
numbers = [10, 20, 10, 30, 20, 40]

unique_numbers = list(dict.fromkeys(numbers))

print(unique_numbers)
```

**Output:**

```text
[10, 20, 30, 40]
```

**Exercise 4:** একটি List-এ কতগুলো unique number রয়েছে তা বের করো।

**Solution:**

```python
numbers = [10, 20, 10, 30, 20, 40]

count = len(set(numbers))

print(count)
```

**Output:**

```text
4
```

## 12. Chapter Summary

- Unique Elements হলো duplicate ছাড়া elements।
- Set automatically duplicate values remove করে।
- `set()` দিয়ে List-এর duplicate values remove করা যায়।
- `list(set())` দিয়ে আবার List তৈরি করা যায়।
- Set ব্যবহার করলে original order বজায় থাকে না।
- `dict.fromkeys()` দিয়ে order বজায় রেখে duplicate remove করা যায়।
- `len(set())` দিয়ে unique elements count করা যায়।

## 13. Self-Assessment Checklist

- [ ] What are Unique Elements?
- [ ] How does Set remove duplicate values?
- [ ] How can we remove duplicates from a List?
- [ ] How can we convert a Set back to a List?
- [ ] Does Set preserve the original order?
- [ ] How can we remove duplicates while preserving order?
- [ ] How can we count unique elements?
- [ ] What is the use of `dict.fromkeys()`?

## 14. Next Topic

**45. Accessing and Iterating Set Elements**

পরবর্তী Topic-এ Set-এর elements কীভাবে access এবং iterate করতে হয়, তা শেখা হবে।