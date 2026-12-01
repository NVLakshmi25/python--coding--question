# Count Word Frequency in Python

## 1. Problem Statement

Given a string, count how many times each word appears and store the result in a dictionary.

Each unique word becomes a dictionary key, and its frequency becomes the value.

**Example:**

```python
text = "apple banana apple orange banana apple"
```

**Output:**

```python
{'apple': 3, 'banana': 2, 'orange': 1}
```

## 2. Definition

Word frequency means counting how many times each word appears in a given string.

## 3. Why, Purpose, How, Where, When?

- **Why?** To identify how frequently each word appears.
- **Purpose?** To store word counts in a dictionary.
- **How?** Split the string into words and count each occurrence.
- **Where?** Text analysis, search engines, and natural language processing.
- **When?** When we need to find repeated words or analyze text.

## 4. Common Syntax

```python
words = text.split()

frequency = {}

for word in words:
    frequency[word] = frequency.get(word, 0) + 1
```

- `split()` converts a string into a list of words.
- `{}` creates an empty dictionary.
- `get(word, 0)` returns the current count or `0` if the word is new.
- `+ 1` increases the word count.

## 5. Method 1: Using `collections.Counter`

**Definition:** `Counter` is a class from Python's `collections` module. It automatically counts how many times each item appears.

**Code:**

```python
from collections import Counter

text = "apple banana apple orange banana apple"

words = text.split()

frequency = dict(Counter(words))

print(frequency)
```

**Output:**

```python
{'apple': 3, 'banana': 2, 'orange': 1}
```

**How does it work?**

1. `split()` separates the words.
2. `Counter(words)` counts each word.
3. `dict()` converts the Counter object into a normal dictionary.

**Time Complexity:** O(n)

**Space Complexity:** O(k)

Why?
- Time is O(n) because Counter processes each word once on average.
- Space is O(k) because it stores counts for k unique words.

Here, n is the total number of words and k is the number of unique words.

## 6. Method 2: Using Dictionary with `get()` ⭐

**Definition:** The `get()` method retrieves a dictionary value. If the key does not exist, it returns a default value.

**Code:**

```python
text = "apple banana apple orange banana apple"

words = text.split()

frequency = {}

for word in words:
    frequency[word] = frequency.get(word, 0) + 1

print(frequency)
```

**Output:**

```python
{'apple': 3, 'banana': 2, 'orange': 1}
```

**Dry Run:**

The words are:

```python
['apple', 'banana', 'apple', 'orange', 'banana', 'apple']
```

| Word | Previous count | New dictionary |
|---|---:|---|
| apple | 0 | `{'apple': 1}` |
| banana | 0 | `{'apple': 1, 'banana': 1}` |
| apple | 1 | `{'apple': 2, 'banana': 1}` |
| orange | 0 | `{'apple': 2, 'banana': 1, 'orange': 1}` |
| banana | 1 | `{'apple': 2, 'banana': 2, 'orange': 1}` |
| apple | 2 | `{'apple': 3, 'banana': 2, 'orange': 1}` |

**Final Output:**

```python
{'apple': 3, 'banana': 2, 'orange': 1}
```

**Why use `get(word, 0)`?**

- If the word already exists, it returns its current count.
- If the word is new, it returns `0`.
- Then `+ 1` increases the count.

**Time Complexity:** O(n) average.

**Space Complexity:** O(k) for the frequency dictionary, plus O(n) for the list created by `split()`.

Why?
- The loop processes n words once.
- The dictionary stores k unique words.
- The split list stores all n words.

## 7. Method 3: Using Basic `if / else`

**Definition:** Manually checks whether a word already exists in the dictionary.

**Code:**

```python
text = "apple banana apple orange banana apple"

words = text.split()

frequency = {}

for word in words:
    if word in frequency:
        frequency[word] += 1
    else:
        frequency[word] = 1

print(frequency)
```

**Output:**

```python
{'apple': 3, 'banana': 2, 'orange': 1}
```

**How does it work?**

- If the word exists, increase its count by 1.
- Otherwise, add the word with an initial count of 1.

**Time Complexity:** O(n) average.

**Space Complexity:** O(k) for the dictionary, plus O(n) for the split list.

## 8. Method 4: Using `defaultdict(int)`

**Definition:** `defaultdict` automatically assigns a default value when a new key is accessed.

**Code:**

```python
from collections import defaultdict

text = "apple banana apple orange banana apple"

frequency = defaultdict(int)

for word in text.split():
    frequency[word] += 1

print(dict(frequency))
```

**Output:**

```python
{'apple': 3, 'banana': 2, 'orange': 1}
```

**How does it work?**

- `defaultdict(int)` gives new keys an initial value of `0`.
- `frequency[word] += 1` increases the count.
- `dict()` converts it into a normal dictionary for printing.

**Time Complexity:** O(n) average.

**Space Complexity:** O(k) for the dictionary, plus O(n) for the split list if you store it separately. This code does not store a separate list.

## 9. Method 5: Using Dictionary Comprehension

**Definition:** Dictionary comprehension creates a dictionary in a single expression.

**Code:**

```python
text = "apple banana apple orange banana apple"

words = text.split()

frequency = {
    word: words.count(word)
    for word in set(words)
}

print(frequency)
```

**Output:**

```python
{'apple': 3, 'banana': 2, 'orange': 1}
```

**How does it work?**

- `set(words)` gives only unique words.
- `words.count(word)` counts how often each unique word appears.
- Dictionary comprehension stores each word and its count.

**Time Complexity:** O(n × k), worst case O(n²).

**Space Complexity:** O(n + k) for the split list, set, and dictionary.

**Why is it slower?**

For every unique word, `count()` scans the entire list again. This repeats the work.

## 10. Method Comparison

| Method | Time | Space | Best use |
|---|---|---|---|
| `Counter` | O(n) | O(k), excluding split list | Quick counting |
| `dict.get()` | O(n) | O(k), excluding split list | Interviews |
| `if / else` | O(n) | O(k), excluding split list | Beginners |
| `defaultdict` | O(n) | O(k) | Automatic default values |
| Dictionary comprehension | O(n × k) | O(n + k) | Small inputs |

Here:
- n = total number of words.
- k = number of unique words.

## 11. Which Method Should You Follow in Interviews?

**My recommendation: Dictionary with `dict.get()`.**

Why would I choose it from an interviewer's point of view?

1. It demonstrates dictionary knowledge.
2. It shows that you understand loops and conditions.
3. It avoids unnecessary imports.
4. It has O(n) average time complexity.
5. The code is simple, readable, and efficient.

**Also remember:** `Counter` is the best shortcut when the interviewer asks for a Python built-in solution.

## 12. Interviewee Explanation

"I first use the `split()` method to convert the given string into a list of words. Then I create an empty dictionary and iterate through each word. I use the `get()` method to check its current count. If the word is new, it returns zero; otherwise, it returns the existing count. Finally, I add one to the count and store it in the dictionary. This solution takes O(n) average time."

## 13. Interview Questions and Answers

**Q1. What does word frequency mean?**

It means counting how many times each word appears in a string.

**Q2. Why do we use `split()`?**

To convert a string into a list of words.

**Q3. What does `get(word, 0)` do?**

It returns the word's current count. If the word does not exist, it returns zero.

**Q4. Why do we use a dictionary?**

Because dictionaries store key-value pairs. Here, the word is the key and its frequency is the value.

**Q5. What is the difference between `Counter` and `dict.get()`?**

`Counter` counts items automatically, while `dict.get()` lets us implement the counting logic manually.

**Q6. Which method is suitable for interviews?**

Dictionary with `get()` because it is simple, efficient, and demonstrates core Python knowledge.

**Q7. What is the time complexity?**

O(n) average because we process each word once and dictionary operations take O(1) average time.

**Q8. What happens if the input string is empty?**

`split()` returns an empty list, so the output is `{}`.

## 14. Important Note

The above solutions are case-sensitive and count punctuation as part of a word.

For example:

```python
text = "Python python Python"
```

Output:

```python
{'Python': 2, 'python': 1}
```

If you want case-insensitive counting, use:

```python
words = text.lower().split()
```

## 15. Summary

- `Counter` – easiest and cleanest shortcut.
- `dict.get()` – recommended interview approach.
- `if / else` – best for understanding the basic logic.
- `defaultdict` – automatically initializes new keys.
- Dictionary comprehension – concise but less efficient.

**Remember:** For interviews, practise the `dict.get()` method first and understand its dry run and complexity.