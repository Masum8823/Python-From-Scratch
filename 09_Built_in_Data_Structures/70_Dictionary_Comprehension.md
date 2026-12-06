# 70. Dictionary Comprehension in Python

## 1. What Is Dictionary Comprehension?

**Dictionary Comprehension** হলো Python-এর একটি সহজ এবং সংক্ষিপ্ত পদ্ধতি, যার মাধ্যমে একটি Expression ব্যবহার করে নতুন Dictionary তৈরি করা যায়।

সাধারণত `for` Loop ব্যবহার করে Dictionary তৈরি করতে একাধিক Line Code লিখতে হয়। কিন্তু Dictionary Comprehension ব্যবহার করে একই কাজ এক লাইনে করা যায়।

**Example:**

```python
# Using a for loop

squares = {}

for number in range(1, 6):
    squares[number] = number ** 2

print(squares)
```

**Output:**

```text
{1: 1, 2: 4, 3: 9, 4: 16, 5: 25}
```

একই কাজ Dictionary Comprehension ব্যবহার করে আরও সহজে করা যায়।

```python
squares = {number: number ** 2 for number in range(1, 6)}

print(squares)
```

**Output:**

```text
{1: 1, 2: 4, 3: 9, 4: 16, 5: 25}
```

এখানে একটি Expression ব্যবহার করে Dictionary তৈরি করা হয়েছে।

---

## 2. Basic Syntax of Dictionary Comprehension

Dictionary Comprehension-এর মাধ্যমে নতুন Dictionary তৈরি করতে Curly Braces `{}` ব্যবহার করা হয়।

**Syntax:**

```python
new_dictionary = {key_expression: value_expression for item in iterable}
```

এখানে:

- `new_dictionary` হলো নতুন Dictionary-এর নাম।
- `key_expression` হলো Dictionary-এর Key।
- `value_expression` হলো Dictionary-এর Value।
- `for item in iterable` দিয়ে প্রতিটি Item Access করা হয়।

**Example:**

```python
numbers = [1, 2, 3, 4, 5]

result = {number: number * 2 for number in numbers}

print(result)
```

**Output:**

```text
{1: 2, 2: 4, 3: 6, 4: 8, 5: 10}
```

এখানে:

- List-এর প্রতিটি Number Key হিসেবে ব্যবহার হয়েছে।
- প্রতিটি Number-এর দ্বিগুণ Value হিসেবে Store হয়েছে।

---

## 3. Creating a Dictionary from a List

একটি List থেকে Dictionary তৈরি করতে Dictionary Comprehension ব্যবহার করা যায়।

**Example:**

```python
names = ["Masum", "Rahim", "Karim"]

students = {index: name for index, name in enumerate(names, start=1)}

print(students)
```

**Output:**

```text
{1: 'Masum', 2: 'Rahim', 3: 'Karim'}
```

এখানে:

- `enumerate()` প্রতিটি Item-এর সঙ্গে Index প্রদান করেছে।
- Index Dictionary-এর Key হয়েছে।
- Name Dictionary-এর Value হয়েছে।

---

## 4. Creating a Dictionary Using range()

`range()` Function ব্যবহার করেও Dictionary Comprehension তৈরি করা যায়।

**Example 1:**

```python
numbers = {number: number for number in range(1, 6)}

print(numbers)
```

**Output:**

```text
{1: 1, 2: 2, 3: 3, 4: 4, 5: 5}
```

এখানে প্রতিটি Number একই সঙ্গে Key এবং Value হিসেবে ব্যবহৃত হয়েছে।

**Example 2:**

```python
squares = {number: number ** 2 for number in range(1, 6)}

print(squares)
```

**Output:**

```text
{1: 1, 2: 4, 3: 9, 4: 16, 5: 25}
```

এখানে প্রতিটি Number-এর Square Value হিসেবে Store হয়েছে।

---

## 5. Dictionary Comprehension with Conditions

Dictionary Comprehension-এর মধ্যে `if` Condition ব্যবহার করে নির্দিষ্ট Item নিয়ে Dictionary তৈরি করা যায়।

**Syntax:**

```python
new_dictionary = {
    key_expression: value_expression
    for item in iterable
    if condition
}
```

এখানে `if` Condition True হলে শুধু সেই Item Dictionary-তে যোগ হবে।

**Example:**

```python
numbers = [1, 2, 3, 4, 5, 6, 7, 8]

even_numbers = {
    number: number ** 2
    for number in numbers
    if number % 2 == 0
}

print(even_numbers)
```

**Output:**

```text
{2: 4, 4: 16, 6: 36, 8: 64}
```

এখানে শুধু Even Numbers Dictionary-তে রাখা হয়েছে।

---

## 6. Dictionary Comprehension with if-else

Dictionary Comprehension-এর মধ্যে `if-else` ব্যবহার করে Condition অনুযায়ী আলাদা Value Assign করা যায়।

**Syntax:**

```python
new_dictionary = {
    key_expression: value1 if condition else value2
    for item in iterable
}
```

এখানে:

- Condition True হলে `value1` Assign হবে।
- Condition False হলে `value2` Assign হবে।

**Example:**

```python
numbers = [1, 2, 3, 4, 5]

result = {
    number: "Even" if number % 2 == 0 else "Odd"
    for number in numbers
}

print(result)
```

**Output:**

```text
{1: 'Odd', 2: 'Even', 3: 'Odd', 4: 'Even', 5: 'Odd'}
```

এখানে প্রতিটি Number Even নাকি Odd তা Check করে Value Assign করা হয়েছে।

**Important:** Dictionary Comprehension-এ `if-else` Value Expression-এর অংশ হিসেবে ব্যবহার হয়। অন্যদিকে শুধু `if` ব্যবহার করলে Condition False হওয়া Item Dictionary-তে যোগ হয় না।

---

## 7. Creating a Dictionary from Two Lists

দুটি List থেকে একটি Dictionary তৈরি করতে `zip()` Function-এর সঙ্গে Dictionary Comprehension ব্যবহার করা যায়।

**Example:**

```python
names = ["Masum", "Rahim", "Karim"]
marks = [85, 90, 78]

students = {
    name: mark
    for name, mark in zip(names, marks)
}

print(students)
```

**Output:**

```text
{'Masum': 85, 'Rahim': 90, 'Karim': 78}
```

এখানে:

- প্রথম List থেকে Name নেওয়া হয়েছে।
- দ্বিতীয় List থেকে Marks নেওয়া হয়েছে।
- Name Dictionary-এর Key হয়েছে।
- Marks Dictionary-এর Value হয়েছে।

**Note:** `zip()` সাধারণত সবচেয়ে ছোট Iterable-এর Length অনুযায়ী Pair তৈরি করে।

---

## 8. Dictionary Comprehension with String

String-এর Characters ব্যবহার করেও Dictionary তৈরি করা যায়।

**Example:**

```python
word = "Python"

letters = {
    index: character
    for index, character in enumerate(word)
}

print(letters)
```

**Output:**

```text
{0: 'P', 1: 'y', 2: 't', 3: 'h', 4: 'o', 5: 'n'}
```

এখানে প্রতিটি Character-এর Index Key এবং Character Value হিসেবে Store হয়েছে।

---

## 9. Dictionary Comprehension with Existing Dictionary

একটি Existing Dictionary থেকে নতুন Dictionary তৈরি করতেও Dictionary Comprehension ব্যবহার করা যায়।

**Example:**

```python
marks = {
    "Masum": 85,
    "Rahim": 70,
    "Karim": 90
}

updated_marks = {
    name: mark + 5
    for name, mark in marks.items()
}

print(updated_marks)
```

**Output:**

```text
{'Masum': 90, 'Rahim': 75, 'Karim': 95}
```

এখানে:

- `items()` দিয়ে Key এবং Value Access করা হয়েছে।
- প্রতিটি Student-এর Marks 5 করে বাড়ানো হয়েছে।
- নতুন Dictionary তৈরি হয়েছে।

Original Dictionary পরিবর্তন হয়নি।

---

## 10. Filtering Dictionary Items

Dictionary Comprehension ব্যবহার করে Condition অনুযায়ী Existing Dictionary থেকে নির্দিষ্ট Item Filter করা যায়।

**Example:**

```python
marks = {
    "Masum": 85,
    "Rahim": 70,
    "Karim": 90,
    "Rafi": 60
}

passed_students = {
    name: mark
    for name, mark in marks.items()
    if mark >= 80
}

print(passed_students)
```

**Output:**

```text
{'Masum': 85, 'Karim': 90}
```

এখানে শুধু যাদের Marks 80 বা তার বেশি, তাদের Dictionary-তে রাখা হয়েছে।

---

## 11. Nested Dictionary Comprehension

একটি Dictionary-এর মধ্যে অন্য Dictionary তৈরি করতেও Dictionary Comprehension ব্যবহার করা যায়।

**Example:**

```python
students = {
    name: {
        "department": "CSE",
        "cgpa": cgpa
    }
    for name, cgpa in [
        ("Masum", 3.95),
        ("Rahim", 3.80)
    ]
}

print(students)
```

**Output:**

```text
{'Masum': {'department': 'CSE', 'cgpa': 3.95}, 'Rahim': {'department': 'CSE', 'cgpa': 3.8}}
```

এখানে প্রতিটি Student-এর জন্য একটি Inner Dictionary তৈরি করা হয়েছে।

---

## 12. Difference Between Normal Dictionary and Dictionary Comprehension

| Normal Dictionary | Dictionary Comprehension |
|---|---|
| সাধারণত একাধিক Line প্রয়োজন হয় | এক লাইনে লেখা যায় |
| `for` Loop আলাদাভাবে ব্যবহার করা হয় | `for` Loop Syntax-এর মধ্যে থাকে |
| বড় Logic সহজে লেখা যায় | ছোট এবং সাধারণ Logic সংক্ষিপ্ত হয় |
| Step-by-step Dictionary তৈরি করা যায় | Expression দিয়ে Dictionary তৈরি করা হয় |

**Example:**

Normal Dictionary:

```python
squares = {}

for number in range(1, 4):
    squares[number] = number ** 2

print(squares)
```

Dictionary Comprehension:

```python
squares = {number: number ** 2 for number in range(1, 4)}

print(squares)
```

**Output:**

```text
{1: 1, 2: 4, 3: 9}
```

দুটি Code-এর Output একই।

---

## 13. Important Points to Remember

1. Dictionary Comprehension দিয়ে সংক্ষিপ্তভাবে নতুন Dictionary তৈরি করা যায়।
2. Dictionary Comprehension-এ Curly Braces `{}` ব্যবহার করা হয়।
3. Key এবং Value-এর মধ্যে Colon `:` ব্যবহার করতে হয়।
4. `for` Loop ব্যবহার করে Iterable-এর প্রতিটি Item Access করা যায়।
5. `if` Condition ব্যবহার করে নির্দিষ্ট Item Filter করা যায়।
6. `if-else` ব্যবহার করে Condition অনুযায়ী Value Assign করা যায়।
7. `zip()` দিয়ে দুটি List থেকে Dictionary তৈরি করা যায়।
8. `items()` দিয়ে Existing Dictionary থেকে নতুন Dictionary তৈরি করা যায়।
9. Dictionary Comprehension দিয়ে Nested Dictionary তৈরি করা যায়।
10. একই Key একাধিকবার তৈরি হলে Dictionary-তে সর্বশেষ Value Store হয়।
11. Dictionary Comprehension Original Dictionary পরিবর্তন না করে নতুন Dictionary তৈরি করে, যদি নতুন Dictionary আলাদাভাবে Assign করা হয়।

---

## 14. Common Beginner Mistakes

### Mistake 1: Using Incorrect Syntax

Incorrect:

```python
numbers = [1, 2, 3]

result = {number, number ** 2 for number in numbers}
```

এখানে Key এবং Value-এর মধ্যে Colon `:` ব্যবহার করা হয়নি।

**Correct Way:**

```python
result = {number: number ** 2 for number in numbers}

print(result)
```

**Output:**

```text
{1: 1, 2: 4, 3: 9}
```

### Mistake 2: Confusing if and if-else

শুধু `if` ব্যবহার করলে Condition False হওয়া Item বাদ পড়ে যায়।

```python
numbers = [1, 2, 3, 4]

result = {
    number: number
    for number in numbers
    if number % 2 == 0
}

print(result)
```

**Output:**

```text
{2: 2, 4: 4}
```

কিন্তু `if-else` ব্যবহার করলে প্রতিটি Item-এর জন্য Value Assign হয়।

```python
result = {
    number: "Even" if number % 2 == 0 else "Odd"
    for number in numbers
}

print(result)
```

**Output:**

```text
{1: 'Odd', 2: 'Even', 3: 'Odd', 4: 'Even'}
```

### Mistake 3: Forgetting items() When Using an Existing Dictionary

Incorrect:

```python
marks = {
    "Masum": 85,
    "Rahim": 70
}

result = {name: mark + 5 for name, mark in marks}
```

এখানে Dictionary সরাসরি Iterate করলে শুধু Keys পাওয়া যায়। তাই দুইটি Variable-এ Key Unpack করতে গেলে Error হতে পারে।

**Correct Way:**

```python
result = {
    name: mark + 5
    for name, mark in marks.items()
}

print(result)
```

**Output:**

```text
{'Masum': 90, 'Rahim': 75}
```

### Mistake 4: Using Duplicate Keys

```python
numbers = [1, 2, 1, 3]

result = {number: number * 2 for number in numbers}

print(result)
```

**Output:**

```text
{1: 2, 2: 4, 3: 6}
```

এখানে `1` দুইবার থাকলেও Dictionary-তে একই Key একবারই থাকে। সর্বশেষ Value Store হয়।

---

## 15. Practice Exercises

### Exercise 1

`range()` ব্যবহার করে 1 থেকে 5 পর্যন্ত Number এবং তাদের Square দিয়ে একটি Dictionary তৈরি করো।

**Solution:**

```python
squares = {
    number: number ** 2
    for number in range(1, 6)
}

print(squares)
```

**Output:**

```text
{1: 1, 2: 4, 3: 9, 4: 16, 5: 25}
```

### Exercise 2

একটি List থেকে শুধু Even Numbers নিয়ে Dictionary তৈরি করো।

**Solution:**

```python
numbers = [1, 2, 3, 4, 5, 6]

even_numbers = {
    number: number
    for number in numbers
    if number % 2 == 0
}

print(even_numbers)
```

**Output:**

```text
{2: 2, 4: 4, 6: 6}
```

### Exercise 3

একটি List-এর প্রতিটি Number Even নাকি Odd তা Dictionary-তে Store করো।

**Solution:**

```python
numbers = [1, 2, 3, 4, 5]

result = {
    number: "Even" if number % 2 == 0 else "Odd"
    for number in numbers
}

print(result)
```

**Output:**

```text
{1: 'Odd', 2: 'Even', 3: 'Odd', 4: 'Even', 5: 'Odd'}
```

### Exercise 4

দুটি List থেকে Student-এর Name এবং Marks দিয়ে Dictionary তৈরি করো।

**Solution:**

```python
names = ["Masum", "Rahim", "Karim"]
marks = [85, 90, 78]

students = {
    name: mark
    for name, mark in zip(names, marks)
}

print(students)
```

**Output:**

```text
{'Masum': 85, 'Rahim': 90, 'Karim': 78}
```

### Exercise 5

একটি Existing Dictionary থেকে 80 বা তার বেশি Marks পাওয়া Students নিয়ে নতুন Dictionary তৈরি করো।

**Solution:**

```python
marks = {
    "Masum": 85,
    "Rahim": 70,
    "Karim": 90
}

result = {
    name: mark
    for name, mark in marks.items()
    if mark >= 80
}

print(result)
```

**Output:**

```text
{'Masum': 85, 'Karim': 90}
```

### Exercise 6

নিচের Dictionary-এর প্রতিটি Value 10 করে বাড়িয়ে নতুন Dictionary তৈরি করো।

**Solution:**

```python
prices = {
    "Book": 100,
    "Pen": 20,
    "Bag": 500
}

updated_prices = {
    item: price + 10
    for item, price in prices.items()
}

print(updated_prices)
```

**Output:**

```text
{'Book': 110, 'Pen': 30, 'Bag': 510}
```

### Exercise 7

নিচের Code-এর Output Predict করো।

```python
numbers = [2, 3, 4, 5, 6]

result = {
    number: number ** 2
    for number in numbers
    if number % 2 == 0
}

print(result)
```

**Solution:**

```text
{2: 4, 4: 16, 6: 36}
```

---

## 16. Chapter Summary

এই Topic-এ আমরা Dictionary Comprehension শিখেছি।

- Dictionary Comprehension দিয়ে সহজে নতুন Dictionary তৈরি করা যায়।
- `for` Loop ব্যবহার করে Dictionary-এর Key এবং Value তৈরি করা যায়।
- `if` Condition দিয়ে নির্দিষ্ট Item Filter করা যায়।
- `if-else` দিয়ে Condition অনুযায়ী Value Assign করা যায়।
- `zip()` দিয়ে দুটি List থেকে Dictionary তৈরি করা যায়।
- Existing Dictionary থেকে নতুন Dictionary তৈরি করা যায়।
- Nested Dictionary Comprehension ব্যবহার করে Nested Dictionary তৈরি করা যায়।

---

## 17. Self-Assessment Checklist

নিজে যাচাই করো:

- [ ] Dictionary Comprehension কী বুঝতে পেরেছি।
- [ ] Basic Syntax লিখতে পারি।
- [ ] `for` Loop ব্যবহার করে Dictionary তৈরি করতে পারি।
- [ ] `range()` দিয়ে Dictionary তৈরি করতে পারি।
- [ ] `if` Condition ব্যবহার করতে পারি।
- [ ] `if-else` ব্যবহার করতে পারি।
- [ ] `zip()` দিয়ে Dictionary তৈরি করতে পারি।
- [ ] Existing Dictionary থেকে নতুন Dictionary তৈরি করতে পারি।
- [ ] Dictionary Filtering করতে পারি।
- [ ] Nested Dictionary Comprehension বুঝতে পেরেছি।

---

## 18. Next Topic

**71. Dictionary Unpacking and Merging in Python**

পরবর্তী Topic-এ আমরা Dictionary Unpacking এবং Merging শিখব। এর মাধ্যমে কীভাবে একটি Dictionary-এর Items অন্য Dictionary-তে ব্যবহার করা যায় এবং একাধিক Dictionary একসঙ্গে Combine করা যায় তা বিস্তারিত জানব।