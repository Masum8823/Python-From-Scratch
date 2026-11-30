# 55. Set Comprehension in Python

## 1. What is Set Comprehension?

**Set Comprehension** হলো Python-এ একটি সহজ উপায়, যার মাধ্যমে একটি iterable থেকে নতুন Set তৈরি করা যায়।

এটি ব্যবহার করে একই সঙ্গে কোনো value পরিবর্তন (transform) এবং নির্দিষ্ট condition অনুযায়ী filter করা যায়।

**Example:**

```python
numbers = [1, 2, 3, 4, 5]

squares = {num ** 2 for num in numbers}

print(squares)
```

**Possible Output (order may vary):**

```text
{1, 4, 9, 16, 25}
```

এখানে প্রতিটি সংখ্যার square করে একটি নতুন Set তৈরি করা হয়েছে।

## 2. Syntax of Set Comprehension

Set Comprehension-এর সাধারণ syntax:

```python
{expression for item in iterable if condition}
```

এখানে:

- `expression`: Set-এ কোন value যুক্ত হবে।
- `item`: প্রতিটি element গ্রহণ করে।
- `iterable`: List, Tuple, String বা অন্য iterable।
- `if condition`: কোন element Set-এ যুক্ত হবে তা নির্ধারণ করে।

**Example:**

```python
numbers = [1, 2, 3, 4, 5]

even_numbers = {num for num in numbers if num % 2 == 0}

print(even_numbers)
```

**Output:**

```text
{2, 4}
```

এখানে শুধু even numbers Set-এ যুক্ত হয়েছে।

## 3. Creating a Set Using Set Comprehension

Set Comprehension ব্যবহার করে খুব সহজেই নতুন Set তৈরি করা যায়।

**Example:**

```python
numbers = [1, 2, 3, 4, 5]

result = {num for num in numbers}

print(result)
```

**Possible Output (order may vary):**

```text
{1, 2, 3, 4, 5}
```

এখানে List-এর প্রতিটি element নিয়ে একটি নতুন Set তৈরি হয়েছে।

## 4. Set Comprehension with Mathematical Expressions

Set Comprehension ব্যবহার করে বিভিন্ন mathematical operation করা যায়।

**Example 1: Square Numbers**

```python
numbers = [1, 2, 3, 4, 5]

squares = {num ** 2 for num in numbers}

print(squares)
```

**Possible Output (order may vary):**

```text
{1, 4, 9, 16, 25}
```

**Example 2: Multiplication**

```python
numbers = [1, 2, 3, 4, 5]

doubles = {num * 2 for num in numbers}

print(doubles)
```

**Possible Output (order may vary):**

```text
{2, 4, 6, 8, 10}
```

## 5. Set Comprehension with if Condition

Set Comprehension-এ `if` ব্যবহার করে নির্দিষ্ট condition পূরণ করা elements নির্বাচন করা যায়।

**Example 1: Even Numbers**

```python
numbers = [1, 2, 3, 4, 5, 6]

even_numbers = {num for num in numbers if num % 2 == 0}

print(even_numbers)
```

**Possible Output (order may vary):**

```text
{2, 4, 6}
```

**Example 2: Odd Numbers**

```python
numbers = [1, 2, 3, 4, 5, 6]

odd_numbers = {num for num in numbers if num % 2 != 0}

print(odd_numbers)
```

**Possible Output (order may vary):**

```text
{1, 3, 5}
```

## 6. Removing Duplicate Values Using Set Comprehension

Set Comprehension automatically duplicate values বাদ দিয়ে unique values রাখে।

**Example:**

```python
numbers = [1, 2, 2, 3, 3, 4, 4, 5]

unique_numbers = {num for num in numbers}

print(unique_numbers)
```

**Possible Output (order may vary):**

```text
{1, 2, 3, 4, 5}
```

এখানে duplicate values automatically বাদ পড়েছে।

## 7. Set Comprehension with Strings

String-এর characters নিয়েও Set Comprehension ব্যবহার করা যায়।

**Example:**

```python
name = "programming"

letters = {char for char in name}

print(letters)
```

**Possible Output (order may vary):**

```text
{'p', 'r', 'o', 'g', 'a', 'm', 'i', 'n'}
```

এখানে প্রতিটি unique character Set-এ রাখা হয়েছে।

## 8. Set Comprehension with String Methods

Set Comprehension ব্যবহার করে String-এর elements পরিবর্তন করা যায়।

**Example:**

```python
names = ["masum", "rahim", "karim"]

upper_names = {name.upper() for name in names}

print(upper_names)
```

**Possible Output (order may vary):**

```text
{'MASUM', 'RAHIM', 'KARIM'}
```

এখানে `upper()` method ব্যবহার করে প্রতিটি name uppercase করা হয়েছে।

## 9. Set Comprehension with Multiple Conditions

একাধিক condition ব্যবহার করেও Set Comprehension তৈরি করা যায়।

**Example:**

```python
numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

result = {
    num for num in numbers
    if num > 3 and num < 9
}

print(result)
```

**Possible Output (order may vary):**

```text
{4, 5, 6, 7, 8}
```

এখানে শুধু 3-এর বড় এবং 9-এর ছোট সংখ্যাগুলো নেওয়া হয়েছে।

## 10. Set Comprehension with Nested Loops

Set Comprehension-এ একাধিক `for` loop ব্যবহার করা যায়।

**Example:**

```python
numbers1 = [1, 2]
numbers2 = [3, 4]

result = {
    (x, y)
    for x in numbers1
    for y in numbers2
}

print(result)
```

**Possible Output (order may vary):**

```text
{(1, 3), (1, 4), (2, 3), (2, 4)}
```

এখানে প্রতিটি `x`-এর সঙ্গে `numbers2`-এর প্রতিটি `y` নিয়ে Tuple তৈরি করা হয়েছে।

## 11. Set Comprehension vs Traditional for Loop

একই কাজ Set Comprehension এবং সাধারণ `for` loop দিয়ে করা যায়।

**Using Traditional for Loop:**

```python
numbers = [1, 2, 3, 4, 5]

squares = set()

for num in numbers:
    squares.add(num ** 2)

print(squares)
```

**Using Set Comprehension:**

```python
numbers = [1, 2, 3, 4, 5]

squares = {num ** 2 for num in numbers}

print(squares)
```

দুই ক্ষেত্রেই একই ধরনের Set তৈরি হবে।

Set Comprehension ব্যবহার করলে code ছোট এবং সহজে পড়া যায়।

## 12. Set Comprehension vs List Comprehension

Set Comprehension এবং List Comprehension-এর মধ্যে প্রধান পার্থক্য হলো তাদের output data structure।

| Feature | Set Comprehension | List Comprehension |
|---|---|---|
| Syntax | `{}` | `[]` |
| Output | Set | List |
| Duplicate Values | Removed | Allowed |
| Order | Unordered | Ordered |
| Mutable | Yes | Yes |

**Example:**

```python
numbers = [1, 2, 2, 3, 3, 4]

my_set = {num for num in numbers}
my_list = [num for num in numbers]

print(my_set)
print(my_list)
```

**Possible Output:**

```text
{1, 2, 3, 4}
[1, 2, 2, 3, 3, 4]
```

## 13. Important Points to Remember

- Set Comprehension দিয়ে সহজে নতুন Set তৈরি করা যায়।
- এর syntax হলো `{expression for item in iterable}`।
- `if` ব্যবহার করে elements filter করা যায়।
- Duplicate values automatically removed হয়।
- Set Comprehension-এর output একটি mutable Set।
- Set-এর elements-এর order guaranteed নয়।
- Set Comprehension-এ একাধিক `for` loop ব্যবহার করা যায়।
- Empty Set তৈরি করতে `set()` ব্যবহার করতে হয়।
- Immutable Set প্রয়োজন হলে `frozenset()` ব্যবহার করতে হয়।

## 14. Common Beginner Mistakes

**Mistake 1: Using List Comprehension Syntax**

Incorrect:

```python
numbers = [1, 2, 3]

result = [num for num in numbers]

print(type(result))
```

Output:

```text
<class 'list'>
```

Correct:

```python
numbers = [1, 2, 3]

result = {num for num in numbers}

print(type(result))
```

Output:

```text
<class 'set'>
```

**Mistake 2: Expecting Duplicate Values**

```python
numbers = [1, 1, 2, 2, 3]

result = {num for num in numbers}

print(result)
```

Possible Output:

```text
{1, 2, 3}
```

Set-এ duplicate values রাখা যায় না।

**Mistake 3: Assuming a Fixed Order**

```python
numbers = [5, 2, 8, 1]

result = {num for num in numbers}

print(result)
```

Set-এর output সবসময় List-এর মতো একই order-এ থাকবে না।

**Mistake 4: Using `{}` for an Empty Set**

```python
empty_set = {}

print(type(empty_set))
```

Output:

```text
<class 'dict'>
```

Correct:

```python
empty_set = set()

print(type(empty_set))
```

Output:

```text
<class 'set'>
```

## 15. Practice Exercises

**Exercise 1:** Set Comprehension ব্যবহার করে 1 থেকে 10 পর্যন্ত সংখ্যার square তৈরি করো।

**Solution:**

```python
squares = {num ** 2 for num in range(1, 11)}

print(squares)
```

**Exercise 2:** একটি List থেকে শুধু even numbers নিয়ে Set তৈরি করো।

```python
numbers = [10, 15, 20, 25, 30, 35]

even_numbers = {
    num for num in numbers if num % 2 == 0
}

print(even_numbers)
```

**Exercise 3:** একটি String থেকে unique characters বের করো।

```python
word = "banana"

unique_chars = {char for char in word}

print(unique_chars)
```

**Exercise 4:** 1 থেকে 20 পর্যন্ত যেসব সংখ্যা 3 দিয়ে বিভাজ্য, সেগুলো নিয়ে Set তৈরি করো।

```python
numbers = {
    num for num in range(1, 21)
    if num % 3 == 0
}

print(numbers)
```

## 16. Chapter Summary

- Set Comprehension হলো Set তৈরির সংক্ষিপ্ত পদ্ধতি।
- `{}` ব্যবহার করে Set Comprehension লেখা হয়।
- `for` loop দিয়ে iterable-এর elements নেওয়া হয়।
- `if` condition দিয়ে elements filter করা যায়।
- Duplicate values automatically বাদ যায়।
- Set-এর elements unordered থাকে।

## 17. Self-Assessment Checklist

- [ ] Set Comprehension কী বুঝতে পেরেছি।
- [ ] Set Comprehension-এর syntax লিখতে পারি।
- [ ] Mathematical expression ব্যবহার করতে পারি।
- [ ] `if` condition দিয়ে elements filter করতে পারি।
- [ ] String থেকে unique characters বের করতে পারি।
- [ ] Nested loops ব্যবহার করতে পারি।
- [ ] Set Comprehension এবং List Comprehension-এর পার্থক্য বুঝতে পেরেছি।

## 18. Next Topic

**Next: 56. Set vs List and Tuple in Python**