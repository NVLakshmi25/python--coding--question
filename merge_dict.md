# Merge Two Dictionaries in Python

## 1. Problem Statement

Given two dictionaries, combine their key-value pairs into one dictionary.

If both dictionaries contain the same key, the value from the second dictionary should overwrite the value from the first dictionary.

**Example:**

```python
d1 = {"x": 1, "y": 2}
d2 = {"y": 3, "z": 4}
```

**Output:**

```python
{'x': 1, 'y': 3, 'z': 4}
```

Here, the value of `"y"` changes from `2` to `3` because `d2` is merged after `d1`.

## 2. Definition

Dictionary merging means combining two or more dictionaries into a single dictionary containing their key-value pairs.

## 3. Why, Purpose, How, Where, When?

- **Why?** To combine data stored in different dictionaries.
- **Purpose?** To create one dictionary containing all the required information.
- **How?** Use the `|` operator, unpacking, `update()`, or a loop.
- **Where?** Combining user details, configuration settings, and API data.
- **When?** When information is stored in multiple dictionaries but needs to be processed together.

## 4. Common Syntax

```python
merged = d1 | d2
```

Or:

```python
merged = {**d1, **d2}
```

Remember: If a key is repeated, the rightmost dictionary's value wins.

## 5. Method 1: Using the `|` Merge Operator (Python 3.9+) ⭐

**Definition:** The pipe (`|`) operator combines two dictionaries and creates a new dictionary.

**Code:**

```python
d1 = {"x": 1, "y": 2}
d2 = {"y": 3, "z": 4}

merged = d1 | d2

print(merged)
print(d1)
print(d2)
```

**Output:**

```python
{'x': 1, 'y': 3, 'z': 4}
{'x': 1, 'y': 2}
{'y': 3, 'z': 4}
```

**Dry Run:**

| Step | Operation | Result |
|---|---|---|
| 1 | Read `d1` | `{'x': 1, 'y': 2}` |
| 2 | Read `d2` | `{'y': 3, 'z': 4}` |
| 3 | Copy key `x` | `{'x': 1}` |
| 4 | Copy key `y` from `d1` | `{'x': 1, 'y': 2}` |
| 5 | Copy key `y` from `d2` | `{'x': 1, 'y': 3}` |
| 6 | Copy key `z` | `{'x': 1, 'y': 3, 'z': 4}` |

**Why use it?**
- Simple and readable.
- Creates a new dictionary.
- Does not modify the original dictionaries.
- Automatically handles duplicate keys.

**Time Complexity:** O(n + m)

**Space Complexity:** O(n + m)

Why?
- Python processes the entries from both dictionaries.
- The new dictionary stores the combined key-value pairs.

Here, `n` is the number of entries in `d1` and `m` is the number of entries in `d2`.

## 6. Method 2: Using Dictionary Unpacking (`**`)

**Definition:** Dictionary unpacking copies key-value pairs from existing dictionaries into a new dictionary.

**Code:**

```python
d1 = {"x": 1, "y": 2}
d2 = {"y": 3, "z": 4}

merged = {**d1, **d2}

print(merged)
```

**Output:**

```python
{'x': 1, 'y': 3, 'z': 4}
```

**Dry Run:**

1. `**d1` inserts `x: 1` and `y: 2`.
2. `**d2` inserts `y: 3` and `z: 4`.
3. The second `y` replaces the first `y`.
4. The final dictionary contains all three unique keys.

**Why use it?**
- Works in Python 3.5 and later.
- Can merge multiple dictionaries.
- Creates a new dictionary.
- Useful when supporting older Python versions.

**Time Complexity:** O(n + m)

**Space Complexity:** O(n + m)

Why? Both dictionaries are processed, and a new dictionary stores their combined entries.

## 7. Method 3: Using `update()`

**Definition:** The `update()` method adds key-value pairs from one dictionary into another dictionary.

**Code:**

```python
d1 = {"x": 1, "y": 2}
d2 = {"y": 3, "z": 4}

d1.update(d2)

print(d1)
```

**Output:**

```python
{'x': 1, 'y': 3, 'z': 4}
```

**Dry Run:**

1. Initially, `d1 = {'x': 1, 'y': 2}`.
2. Read the first pair from `d2`: `y: 3`.
3. Update the existing `y` value from `2` to `3`.
4. Read the next pair: `z: 4`.
5. Add `z: 4` to `d1`.

**Important:** `update()` modifies the original dictionary. It returns `None`.

```python
result = d1.update(d2)
print(result)  # None
```

**Why use it?**
- Useful when you want to modify an existing dictionary.
- Does not require creating a separate merged dictionary.
- Simple and efficient.

**Time Complexity:** O(m) average.

**Space Complexity:** O(1) auxiliary space, excluding the storage needed for new dictionary entries.

Why?
- It processes the `m` entries in `d2`.
- It updates `d1` directly instead of creating another dictionary.

## 8. Method 4: Using a For Loop

**Definition:** A loop manually copies each key-value pair into a new dictionary.

**Code:**

```python
d1 = {"x": 1, "y": 2}
d2 = {"y": 3, "z": 4}

merged = d1.copy()

for key, value in d2.items():
    merged[key] = value

print(merged)
```

**Output:**

```python
{'x': 1, 'y': 3, 'z': 4}
```

**Dry Run:**

- `d1.copy()` creates a copy: `{'x': 1, 'y': 2}`.
- First loop: `key = 'y'`, `value = 3`. Update `y`.
- Second loop: `key = 'z'`, `value = 4`. Add `z`.
- The final dictionary is `{'x': 1, 'y': 3, 'z': 4}`.

**Why use it?**
- Helps understand how dictionary merging works internally.
- Gives flexibility to filter or modify values while merging.
- Preserves the original dictionaries.

**Time Complexity:** O(n + m)

**Space Complexity:** O(n + m)

Why?
- Copying `d1` takes O(n).
- Processing `d2` takes O(m).
- The copied dictionary stores the combined entries.

## 9. Method 5: Using Dictionary Comprehension

This is useful when merging a list of multiple dictionaries.

**Code:**

```python
dicts = [
    {"a": 1},
    {"b": 2},
    {"c": 3}
]

merged = {
    key: value
    for dictionary in dicts
    for key, value in dictionary.items()
}

print(merged)
```

**Output:**

```python
{'a': 1, 'b': 2, 'c': 3}
```

**How does it work?**

1. The outer loop visits each dictionary.
2. The inner loop reads its key-value pairs.
3. The comprehension adds each pair to the new dictionary.
4. If a key repeats, the later value overwrites the earlier value.

**Time Complexity:** O(T)

**Space Complexity:** O(T)

Why? Every entry across all dictionaries is processed and stored once on average. Here, `T` is the total number of entries across all dictionaries.

## 10. Method Comparison

| Method | Creates new dict? | Python version | Best use |
|---|---|---|---|
| `d1 \| d2` | Yes | 3.9+ | Clean modern syntax |
| `{**d1, **d2}` | Yes | 3.5+ | Older-version compatibility |
| `d1.update(d2)` | No | All | Modify existing dictionary |
| `for` loop | Yes, with `copy()` | All | Custom merging logic |
| Comprehension | Yes | 3.0+ | Merge multiple dictionaries |

## 11. Which Method Should You Follow in Interviews?

**My recommendation: Use the `|` operator first for Python 3.9+.**

From an interviewer's point of view:

1. It demonstrates knowledge of modern Python.
2. It is easy to read and understand.
3. It creates a new dictionary without changing the originals.
4. It handles duplicate keys automatically.
5. It has O(n + m) time complexity.

Also prepare these two alternatives:

- **Dictionary unpacking:** If the interviewer asks about compatibility with Python 3.5–3.8.
- **`update()`:** If the interviewer asks you to modify the existing dictionary.

## 12. Interviewee Explanation

"Dictionary merging means combining two dictionaries into one. I can use the pipe operator (`|`) to merge them. It creates a new dictionary without modifying the original dictionaries. If both dictionaries have the same key, the value from the second dictionary overwrites the first one. The time complexity is O(n + m), because we process the entries from both dictionaries."

## 13. Interview Questions and Answers

**Q1. What is dictionary merging?**

Combining two or more dictionaries into a single dictionary.

**Q2. What happens when both dictionaries have the same key?**

The value from the rightmost dictionary overwrites the previous value.

**Q3. What is the difference between `|` and `update()`?**

`|` creates a new dictionary, while `update()` modifies the existing dictionary.

**Q4. Which Python version introduced the `|` operator for dictionaries?**

Python 3.9.

**Q5. What is dictionary unpacking?**

Using `**` to insert all key-value pairs from a dictionary into another dictionary.

**Q6. Does `update()` return a new dictionary?**

No. It modifies the original dictionary and returns `None`.

**Q7. What is the time complexity of merging two dictionaries?**

O(n + m), because entries from both dictionaries must be processed.

**Q8. How can you merge more than two dictionaries?**

Using unpacking:

```python
merged = {**d1, **d2, **d3}
```

Or, in Python 3.9+:

```python
merged = d1 | d2 | d3
```

## 14. Important Note

Dictionary merging is a shallow operation. If dictionaries contain nested dictionaries, the nested dictionaries are not recursively merged.

Example:

```python
d1 = {"user": {"name": "Lakshmi", "age": 22}}
d2 = {"user": {"city": "Hyderabad"}}

merged = d1 | d2

print(merged)
```

Output:

```python
{'user': {'city': 'Hyderabad'}}
```

The second `"user"` value replaces the entire first nested dictionary.

## 15. Summary

- `|` – recommended modern method (Python 3.9+).
- `**` – useful for compatibility and merging multiple dictionaries.
- `update()` – modifies an existing dictionary.
- `for` loop – useful for custom merging logic.
- Dictionary comprehension – useful for merging a collection of dictionaries.

**Remember:** Practise the `|` operator first, understand duplicate-key handling, and be ready to explain how `update()` differs.