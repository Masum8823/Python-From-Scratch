# 74. Mutable vs Immutable Data Structures in Python

## 1. What Is Mutability?

Python-এ **Mutability** বলতে কোনো Object তৈরি করার পর তার Content পরিবর্তন করা যায় কি না, তা বোঝায়।

Python-এর Data Structures প্রধানত দুই ধরনের:

1. **Mutable:** Object তৈরি করার পর তার Content পরিবর্তন করা যায়।
2. **Immutable:** Object তৈরি করার পর তার Content পরিবর্তন করা যায় না।

**Examples:**

- Mutable: List, Dictionary, Set
- Immutable: Tuple, String, Integer, Float, Boolean, Frozenset

---

## 2. What Is a Mutable Object?

**Mutable Object** হলো এমন Object, যার Content তৈরি করার পরও পরিবর্তন করা যায়।

Python-এর Mutable Data Structures:

- List
- Dictionary
- Set

**Example:**

```python
numbers = [10, 20, 30]

numbers[0] = 100

print(numbers)
```

**Output:**

```text
[100, 20, 30]
```

এখানে List-এর প্রথম Value পরিবর্তন করা হয়েছে। নতুন List তৈরি হয়নি; আগের List-টিই পরিবর্তিত হয়েছে।

---

## 3. What Is an Immutable Object?

**Immutable Object** হলো এমন Object, যার Content তৈরি হওয়ার পর সরাসরি পরিবর্তন করা যায় না।

Python-এর কিছু Immutable Objects:

- Tuple
- String
- Integer
- Float
- Boolean
- Frozenset

**Example:**

```python
numbers = (10, 20, 30)

numbers[0] = 100
```

**Output:**

```text
TypeError: 'tuple' object does not support item assignment
```

এখানে Tuple-এর Item পরিবর্তন করার চেষ্টা করায় `TypeError` হয়েছে।

**Note:** Immutable Object পরিবর্তন করতে চাইলে সাধারণত নতুন Object তৈরি করতে হয়।

---

## 4. Mutable vs Immutable Data Structures

| Feature | Mutable | Immutable |
|---|---|---|
| Meaning | Content পরিবর্তন করা যায় | Content পরিবর্তন করা যায় না |
| Modification | Allowed | Not Allowed |
| Original Object | পরিবর্তিত হতে পারে | অপরিবর্তিত থাকে |
| Examples | List, Dictionary, Set | Tuple, String, Frozenset |
| Adding Items | Possible | Not Directly Possible |
| Removing Items | Possible | Not Directly Possible |

---

## 5. Mutable List Example

List একটি Mutable Data Structure। তাই এর Items সহজেই Add, Remove এবং Modify করা যায়।

**Example:**

```python
students = ["Masum", "Rahim"]

# Adding an item
students.append("Karim")

# Modifying an item
students[0] = "Abdulla"

# Removing an item
students.remove("Rahim")

print(students)
```

**Output:**

```text
['Abdulla', 'Karim']
```

এখানে একই List-এর মধ্যে তিনটি পরিবর্তন করা হয়েছে।

---

## 6. Mutable Dictionary Example

Dictionary-ও Mutable। তাই এর Key-Value Pairs Add, Update এবং Remove করা যায়।

**Example:**

```python
student = {
    "name": "Masum",
    "cgpa": 3.80
}

# Adding a new item
student["department"] = "CSE"

# Updating a value
student["cgpa"] = 3.95

# Removing an item
del student["department"]

print(student)
```

**Output:**

```text
{'name': 'Masum', 'cgpa': 3.95}
```

এখানে Original Dictionary পরিবর্তিত হয়েছে।

---

## 7. Mutable Set Example

Set একটি Mutable Data Structure। এতে নতুন Item Add এবং Remove করা যায়।

**Example:**

```python
numbers = {10, 20, 30}

numbers.add(40)
numbers.remove(20)

print(numbers)
```

**Output:**

```text
{10, 30, 40}
```

এখানে Set-এর Items পরিবর্তন করা হয়েছে।

**Note:** Set Unordered হওয়ায় Output-এর Item Order নির্দিষ্ট নয়।

---

## 8. Immutable Tuple Example

Tuple Immutable হওয়ায় এর কোনো Item সরাসরি Modify করা যায় না।

**Example:**

```python
numbers = (10, 20, 30)

numbers[1] = 100

print(numbers)
```

**Output:**

```text
TypeError: 'tuple' object does not support item assignment
```

Tuple-এর Item পরিবর্তন করার চেষ্টা করলে Error হয়।

তবে নতুন Tuple তৈরি করা যায়।

```python
numbers = (10, 20, 30)

new_numbers = numbers + (40,)

print(new_numbers)
```

**Output:**

```text
(10, 20, 30, 40)
```

এখানে Original Tuple পরিবর্তন হয়নি। একটি নতুন Tuple তৈরি হয়েছে।

---

## 9. Immutable String Example

String Immutable। তাই String-এর কোনো Character সরাসরি পরিবর্তন করা যায় না।

**Example:**

```python
name = "Masum"

name[0] = "R"

print(name)
```

**Output:**

```text
TypeError: 'str' object does not support item assignment
```

String-এর Character সরাসরি Modify করা যায় না।

তবে নতুন String তৈরি করা যায়।

**Example:**

```python
name = "Masum"

new_name = "R" + name[1:]

print(new_name)
print(name)
```

**Output:**

```text
Rasum
Masum
```

এখানে `new_name` নামে নতুন String তৈরি হয়েছে। Original String অপরিবর্তিত রয়েছে।

---

## 10. Understanding Object Identity Using id()

Python-এ `id()` Function ব্যবহার করে কোনো Object-এর Identity বা পরিচয় জানা যায়।

Mutable এবং Immutable Objects-এর Behaviour বোঝার জন্য এটি গুরুত্বপূর্ণ।

### Mutable Object Identity

```python
numbers = [10, 20, 30]

print(id(numbers))

numbers.append(40)

print(id(numbers))
```

**Possible Output:**

```text
140234567890000
140234567890000
```

এখানে একই List পরিবর্তন হয়েছে। তাই দুইবার `id()` একই পাওয়া যায়।

### Immutable Object Identity

```python
number = 10

print(id(number))

number = number + 5

print(id(number))
```

**Possible Output:**

```text
140234567890000
140234567890160
```

এখানে নতুন Integer Object তৈরি হয়েছে এবং Variable `number` সেটিকে Refer করছে।

**Note:** `id()`-এর Actual Value Python Environment অনুযায়ী ভিন্ন হতে পারে। উপরের সংখ্যাগুলো শুধু উদাহরণ।

---

## 11. Difference Between Assignment and Modification

Python-এ Variable Assignment এবং Object Modification এক বিষয় নয়।

**Example:**

```python
numbers = [10, 20, 30]

numbers = [40, 50, 60]

print(numbers)
```

**Output:**

```text
[40, 50, 60]
```

এখানে আগের List পরিবর্তন হয়নি। `numbers` Variable-কে নতুন List-এর সঙ্গে Assign করা হয়েছে।

অন্যদিকে:

```python
numbers = [10, 20, 30]

numbers[0] = 40

print(numbers)
```

**Output:**

```text
[40, 20, 30]
```

এখানে আগের List-এর Content পরিবর্তন হয়েছে।

---

## 12. Mutable Objects and Multiple References

একাধিক Variable একই Mutable Object-কে Refer করতে পারে।

এক্ষেত্রে একটি Variable দিয়ে Object পরিবর্তন করলে অন্য Variable দিয়েও পরিবর্তনটি দেখা যায়।

**Example:**

```python
first = [10, 20, 30]

second = first

second.append(40)

print(first)
print(second)
```

**Output:**

```text
[10, 20, 30, 40]
[10, 20, 30, 40]
```

এখানে:

- `first` একটি List তৈরি করেছে।
- `second = first` একই List-কে Refer করেছে।
- `second` দিয়ে Item যোগ করায় একই List পরিবর্তিত হয়েছে।
- তাই উভয় Variable-এ পরিবর্তন দেখা যাচ্ছে।

---

## 13. Immutable Objects and Multiple References

Immutable Object-এর ক্ষেত্রে একই Object একাধিক Variable দ্বারা Refer করা যেতে পারে।

কিন্তু একটি Variable-এ নতুন Value Assign করলে অন্য Variable পরিবর্তিত হয় না।

**Example:**

```python
first = "Python"

second = first

first = "Java"

print(first)
print(second)
```

**Output:**

```text
Java
Python
```

এখানে:

- `first` এবং `second` প্রথমে একই String Object Refer করেছে।
- পরে `first`-এ নতুন String Assign করা হয়েছে।
- `second` আগের String-কে Refer করছে।

---

## 14. Mutable and Immutable Objects in Function Calls

Function-এর মধ্যে Mutable Object পরিবর্তন করলে Function-এর বাইরেও সেই পরিবর্তন দেখা যায়।

**Example:**

```python
def update_list(items):
    items.append(40)


numbers = [10, 20, 30]

update_list(numbers)

print(numbers)
```

**Output:**

```text
[10, 20, 30, 40]
```

এখানে Function-এর মধ্যে Original List পরিবর্তন হয়েছে।

অন্যদিকে Immutable Object-এর ক্ষেত্রে নতুন Value Assign করলে Original Variable পরিবর্তিত হয় না।

**Example:**

```python
def update_number(value):
    value = value + 10


number = 20

update_number(number)

print(number)
```

**Output:**

```text
20
```

এখানে Function-এর Local Variable `value`-তে নতুন Integer Assign হয়েছে। বাইরের `number` পরিবর্তিত হয়নি।

---

## 15. Important Points to Remember

1. Mutability বলতে Object-এর Content পরিবর্তন করা যায় কি না বোঝায়।
2. Mutable Object তৈরি করার পর তার Content পরিবর্তন করা যায়।
3. Immutable Object-এর Content সরাসরি পরিবর্তন করা যায় না।
4. List, Dictionary এবং Set হলো Mutable।
5. Tuple, String এবং Frozenset হলো Immutable।
6. Integer, Float এবং Boolean-ও Immutable।
7. `id()` Function দিয়ে Object Identity জানা যায়।
8. Mutable Object-এর Content পরিবর্তন করলে একই Object পরিবর্তিত হয়।
9. Immutable Object-এর Value পরিবর্তনের মতো Operation করলে নতুন Object তৈরি হয়।
10. একাধিক Variable একই Mutable Object Refer করতে পারে।
11. Function-এর মধ্যে Mutable Object Modify করলে বাইরের Object-ও পরিবর্তিত হতে পারে।

---

## 16. Common Beginner Mistakes

### Mistake 1: Thinking Tuple Can Be Modified

Incorrect:

```python
numbers = (10, 20, 30)

numbers[0] = 100
```

**Output:**

```text
TypeError: 'tuple' object does not support item assignment
```

Tuple Immutable হওয়ায় সরাসরি পরিবর্তন করা যায় না।

**Correct Way:**

```python
numbers = (10, 20, 30)

numbers = (100, 20, 30)

print(numbers)
```

**Output:**

```text
(100, 20, 30)
```

এখানে নতুন Tuple তৈরি করে Variable-এ Assign করা হয়েছে।

### Mistake 2: Confusing Assignment with Copying

```python
first = [10, 20, 30]

second = first

second.append(40)

print(first)
```

**Output:**

```text
[10, 20, 30, 40]
```

এখানে `second = first` নতুন List তৈরি করেনি। উভয় Variable একই List Refer করছে।

### Mistake 3: Thinking String Can Be Modified

Incorrect:

```python
name = "Masum"

name[0] = "R"
```

**Output:**

```text
TypeError: 'str' object does not support item assignment
```

String Immutable হওয়ায় Character সরাসরি পরিবর্তন করা যায় না।

**Correct Way:**

```python
name = "Masum"

name = "R" + name[1:]

print(name)
```

**Output:**

```text
Rasum
```

### Mistake 4: Thinking Every Operation Creates a New Object

```python
numbers = [10, 20, 30]

numbers.append(40)

print(numbers)
```

**Output:**

```text
[10, 20, 30, 40]
```

`append()` Original List পরিবর্তন করে। এটি নতুন List Return করে না।

---

## 17. Practice Exercises

### Exercise 1

একটি Mutable List তৈরি করে তার প্রথম Item পরিবর্তন করো।

**Solution:**

```python
numbers = [10, 20, 30]

numbers[0] = 100

print(numbers)
```

**Output:**

```text
[100, 20, 30]
```

### Exercise 2

একটি Immutable Tuple-এর Item পরিবর্তন করার চেষ্টা করো।

**Solution:**

```python
numbers = (10, 20, 30)

numbers[0] = 100
```

**Output:**

```text
TypeError: 'tuple' object does not support item assignment
```

### Exercise 3

একটি String-এর প্রথম Character পরিবর্তনের মতো নতুন String তৈরি করো।

**Solution:**

```python
name = "Masum"

new_name = "R" + name[1:]

print(new_name)
```

**Output:**

```text
Rasum
```

### Exercise 4

দুটি Variable একই List Refer করছে কি না তা দেখাও।

**Solution:**

```python
first = [10, 20, 30]

second = first

print(first is second)
```

**Output:**

```text
True
```

### Exercise 5

একটি Function-এর মধ্যে List Modify করে দেখাও।

**Solution:**

```python
def add_number(numbers):
    numbers.append(40)


values = [10, 20, 30]

add_number(values)

print(values)
```

**Output:**

```text
[10, 20, 30, 40]
```

### Exercise 6

নিচের Code-এর Output Predict করো।

```python
first = [1, 2, 3]

second = first

first.append(4)

print(second)
```

**Solution:**

```text
[1, 2, 3, 4]
```

কারণ উভয় Variable একই List Refer করছে।

### Exercise 7

নিচের Code-এর Output Predict করো।

```python
first = "Hello"

second = first

first = "Python"

print(first)
print(second)
```

**Solution:**

```text
Python
Hello
```

কারণ `first`-এ নতুন String Assign হয়েছে। `second` আগের String Refer করছে।

---

## 18. Chapter Summary

এই Topic-এ আমরা Mutable এবং Immutable Objects সম্পর্কে শিখেছি।

- Mutable Object-এর Content পরিবর্তন করা যায়।
- Immutable Object-এর Content সরাসরি পরিবর্তন করা যায় না।
- List, Dictionary এবং Set হলো Mutable।
- Tuple, String এবং Frozenset হলো Immutable।
- `id()` দিয়ে Object Identity জানা যায়।
- একাধিক Variable একই Object Refer করতে পারে।
- Mutable Object Modify করলে একই Object পরিবর্তিত হয়।
- Immutable Object-এর Value পরিবর্তনের মতো Operation করলে নতুন Object তৈরি হয়।

---

## 19. Self-Assessment Checklist

নিজে যাচাই করো:

- [ ] Mutability কী বুঝতে পেরেছি।
- [ ] Mutable এবং Immutable-এর পার্থক্য বলতে পারি।
- [ ] List, Dictionary এবং Set Mutable জানি।
- [ ] Tuple, String এবং Frozenset Immutable জানি।
- [ ] Mutable Object Modify করতে পারি।
- [ ] Immutable Object সরাসরি Modify করা যায় না বুঝেছি।
- [ ] `id()` Function ব্যবহার করতে পারি।
- [ ] Multiple References কী বুঝতে পেরেছি।
- [ ] Function-এর মধ্যে Mutable Object Modify করার Behaviour বুঝেছি।
- [ ] Assignment এবং Modification-এর পার্থক্য বুঝেছি।

---

## 20. Next Topic

**75. Shallow Copy vs Deep Copy in Python**

পরবর্তী Topic-এ আমরা Shallow Copy এবং Deep Copy সম্পর্কে বিস্তারিত শিখব। এর মাধ্যমে কীভাবে Nested Data Structures Copy করতে হয় এবং Original Data-এর সঙ্গে Copy-এর সম্পর্ক কীভাবে কাজ করে তা বুঝব।