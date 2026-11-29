# 48. Set Methods: add(), update(), remove() and discard() in Python

## 1. Introduction to Set Methods

Python Set-এর elements যোগ এবং remove করার জন্য কয়েকটি গুরুত্বপূর্ণ built-in method রয়েছে।

এই Topic-এ আমরা চারটি method শিখব:

1. `add()` — একটি নতুন element যোগ করে।
2. `update()` — একাধিক elements যোগ করে।
3. `remove()` — নির্দিষ্ট element remove করে।
4. `discard()` — নির্দিষ্ট element remove করে, তবে element না থাকলেও error দেয় না।

## 2. add() Method

`add()` method ব্যবহার করে Set-এর মধ্যে একটি নতুন element যোগ করা যায়।

**Syntax:**

```python
set_name.add(element)
```

**Example:**

```python
numbers = {10, 20, 30}

numbers.add(40)

print(numbers)
```

**Possible Output:**

```text
{10, 20, 30, 40}
```

এখানে `add(40)` ব্যবহার করে Set-এর মধ্যে একটি নতুন element যোগ করা হয়েছে।

**Adding a Duplicate Element:**

```python
numbers = {10, 20, 30}

numbers.add(20)

print(numbers)
```

**Possible Output:**

```text
{10, 20, 30}
```

এখানে `20` আগে থেকেই ছিল। তাই নতুন করে কোনো duplicate element যোগ হয়নি।

## 3. update() Method

`update()` method ব্যবহার করে একসাথে একাধিক elements Set-এর মধ্যে যোগ করা যায়।

**Syntax:**

```python
set_name.update(iterable)
```

**Example:**

```python
numbers = {10, 20, 30}

numbers.update([40, 50, 60])

print(numbers)
```

**Possible Output:**

```text
{10, 20, 30, 40, 50, 60}
```

এখানে List-এর সব elements Set-এর মধ্যে যোগ হয়েছে।

**Example with Tuple:**

```python
numbers = {10, 20}

numbers.update((30, 40, 50))

print(numbers)
```

**Possible Output:**

```text
{10, 20, 30, 40, 50}
```

এখানে Tuple-এর elements Set-এর মধ্যে যোগ হয়েছে।

## 4. remove() Method

`remove()` method ব্যবহার করে Set থেকে নির্দিষ্ট একটি element remove করা যায়।

**Syntax:**

```python
set_name.remove(element)
```

**Example:**

```python
numbers = {10, 20, 30, 40}

numbers.remove(20)

print(numbers)
```

**Possible Output:**

```text
{10, 30, 40}
```

এখানে `remove(20)` ব্যবহার করে `20` remove করা হয়েছে।

**Important:** Set-এর মধ্যে নির্দিষ্ট element না থাকলে `remove()` একটি `KeyError` তৈরি করে।

**Example:**

```python
numbers = {10, 20, 30}

numbers.remove(50)
```

**Output:**

```text
KeyError: 50
```

## 5. discard() Method

`discard()` method ব্যবহার করেও Set থেকে নির্দিষ্ট element remove করা যায়।

**Syntax:**

```python
set_name.discard(element)
```

**Example:**

```python
numbers = {10, 20, 30, 40}

numbers.discard(20)

print(numbers)
```

**Possible Output:**

```text
{10, 30, 40}
```

এখানে `discard(20)` ব্যবহার করে `20` remove করা হয়েছে।

**Example with a Missing Element:**

```python
numbers = {10, 20, 30}

numbers.discard(50)

print(numbers)
```

**Output:**

```text
{10, 20, 30}
```

এখানে `50` Set-এর মধ্যে ছিল না। তারপরও কোনো error তৈরি হয়নি।

## 6. Difference Between Four Set Methods

| Method | Purpose | Argument |
|---|---|---|
| `add()` | একটি element যোগ করে | Single element |
| `update()` | একাধিক elements যোগ করে | Iterable |
| `remove()` | নির্দিষ্ট element remove করে | Single element |
| `discard()` | নির্দিষ্ট element remove করে | Single element |

## 7. Difference Between remove() and discard()

এই দুটি method-এর কাজ প্রায় একই। তবে element না থাকলে এদের আচরণ আলাদা।

| Feature | remove() | discard() |
|---|---|---|
| Element Exists | Remove করে | Remove করে |
| Element Missing | `KeyError` দেয় | Error দেয় না |
| Use | Element থাকা নিশ্চিত হলে | Element না থাকলেও নিরাপদে remove করতে |

**Example:**

```python
numbers = {10, 20, 30}

numbers.remove(40)
```

**Output:**

```text
KeyError: 40
```

অন্যদিকে:

```python
numbers = {10, 20, 30}

numbers.discard(40)

print(numbers)
```

**Output:**

```text
{10, 20, 30}
```

## 8. Using All Four Methods Together

চারটি method একসাথে ব্যবহার করা যাক।

**Example:**

```python
numbers = {10, 20, 30}

numbers.add(40)

numbers.update([50, 60])

numbers.remove(20)

numbers.discard(100)

print(numbers)
```

**Possible Output:**

```text
{10, 30, 40, 50, 60}
```

এখানে:

1. `add(40)` একটি element যোগ করেছে।
2. `update([50, 60])` দুটি elements যোগ করেছে।
3. `remove(20)` একটি element remove করেছে।
4. `discard(100)` কোনো error ছাড়াই কাজ শেষ করেছে।

## 9. Return Values of Set Methods

এই চারটি method-এর কোনোটিই নতুন Set return করে না। সবগুলো original Set-কে modify করে এবং return value হিসেবে `None` দেয়।

**Example:**

```python
numbers = {10, 20, 30}

result = numbers.add(40)

print(result)
print(numbers)
```

**Output:**

```text
None
{10, 20, 30, 40}
```

এখানে `result`-এর value `None`, কারণ `add()` method নতুন Set return করে না।

## 10. Important Points to Remember

1. `add()` দিয়ে একটি element যোগ করা হয়।
2. `update()` দিয়ে একাধিক elements যোগ করা হয়।
3. `remove()` দিয়ে নির্দিষ্ট element remove করা হয়।
4. `discard()` দিয়েও নির্দিষ্ট element remove করা হয়।
5. `remove()` element না পেলে `KeyError` দেয়।
6. `discard()` element না পেলেও error দেয় না।
7. চারটি method-ই original Set modify করে।
8. চারটি method-এর return value হলো `None`।
9. Set duplicate elements সংরক্ষণ করে না।

## 11. Common Beginner Mistakes

**Mistake 1: add() দিয়ে একাধিক elements যোগ করার চেষ্টা করা।**

```python
numbers = {10, 20}

numbers.add([30, 40])
```

**Output:**

```text
TypeError: unhashable type: 'list'
```

**Correct Way:**

```python
numbers = {10, 20}

numbers.update([30, 40])

print(numbers)
```

**Possible Output:**

```text
{10, 20, 30, 40}
```

**Mistake 2: remove() দিয়ে missing element remove করা।**

```python
numbers = {10, 20, 30}

numbers.remove(50)
```

এটি `KeyError` তৈরি করবে।

**Correct Way:**

```python
numbers = {10, 20, 30}

numbers.discard(50)

print(numbers)
```

**Output:**

```text
{10, 20, 30}
```

**Mistake 3: Method-এর return value-কে Set মনে করা।**

```python
numbers = {10, 20}

numbers = numbers.add(30)

print(numbers)
```

**Output:**

```text
None
```

কারণ `add()` নতুন Set return করে না।

## 12. Practice Exercises

**Exercise 1:** `add()` ব্যবহার করে একটি Set-এ `50` যোগ করো।

**Solution:**

```python
numbers = {10, 20, 30, 40}

numbers.add(50)

print(numbers)
```

**Possible Output:**

```text
{10, 20, 30, 40, 50}
```

**Exercise 2:** `update()` ব্যবহার করে একটি Set-এ 40, 50 এবং 60 যোগ করো।

**Solution:**

```python
numbers = {10, 20, 30}

numbers.update([40, 50, 60])

print(numbers)
```

**Possible Output:**

```text
{10, 20, 30, 40, 50, 60}
```

**Exercise 3:** `remove()` ব্যবহার করে একটি Set থেকে `20` remove করো।

**Solution:**

```python
numbers = {10, 20, 30, 40}

numbers.remove(20)

print(numbers)
```

**Possible Output:**

```text
{10, 30, 40}
```

**Exercise 4:** `discard()` ব্যবহার করে এমন একটি element remove করো, যা Set-এর মধ্যে নেই।

**Solution:**

```python
numbers = {10, 20, 30}

numbers.discard(50)

print(numbers)
```

**Output:**

```text
{10, 20, 30}
```

**Exercise 5:** চারটি method একসাথে ব্যবহার করো।

**Solution:**

```python
numbers = {10, 20, 30}

numbers.add(40)
numbers.update([50, 60])
numbers.remove(20)
numbers.discard(100)

print(numbers)
```

**Possible Output:**

```text
{10, 30, 40, 50, 60}
```

## 13. Chapter Summary

- `add()` একটি element যোগ করে।
- `update()` একাধিক elements যোগ করে।
- `remove()` নির্দিষ্ট element remove করে এবং element না থাকলে `KeyError` দেয়।
- `discard()` নির্দিষ্ট element remove করে, কিন্তু element না থাকলে error দেয় না।
- চারটি method-ই original Set modify করে।
- চারটি method-এর return value হলো `None`।

## 14. Self-Assessment Checklist

- [ ] What is the use of `add()`?
- [ ] What is the use of `update()`?
- [ ] What is the use of `remove()`?
- [ ] What is the use of `discard()`?
- [ ] What is the difference between `add()` and `update()`?
- [ ] What is the difference between `remove()` and `discard()`?
- [ ] What happens if an element is not found when using `remove()`?
- [ ] What happens if an element is not found when using `discard()`?
- [ ] What do these four methods return?

## 15. Next Topic

**49. Set Union in Python**

পরবর্তী Topic-এ Python Set-এর Union operation শিখব, যার মাধ্যমে দুটি Set-এর সব unique elements একসাথে পাওয়া যায়।