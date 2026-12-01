# Remove Duplicates from a List in Python

## 1. Problem Statement

Given a list containing duplicate elements, remove the repeated elements and return a list containing only unique elements.

### Example

```python
Input:  [1, 2, 2, 3, 4, 4, 5]
Output: [1, 2, 3, 4, 5]
```

The original order should be preserved.

---

## 2. Definition

Removing duplicates means keeping only one occurrence of each element in a list.

## 3. Why, Purpose, Where & When?

- **Why?** To avoid repeated data.
- **Purpose:** To create a list containing unique values.
- **Where?** Data cleaning, processing records, removing repeated names or IDs.
- **When?** When a list contains repeated values and we need only unique elements.

---

# Method 1: Using `dict.fromkeys()` (Simplest Python Method)

### How does it work?

Dictionary keys cannot contain duplicate keys. When we convert a list into dictionary keys, repeated values are automatically removed.

### Code

```python
items = [1, 2, 2, 3, 4, 4, 5]

unique_items = list(dict.fromkeys(items))

print(unique_items)
```

### Output

```text
[1, 2, 3, 4, 5]
```

### Syntax Explanation

| Syntax | Meaning |
|---|---|
| `dict.fromkeys(items)` | Creates dictionary keys from the list |
| `dict` | Dictionary data type |
| `list()` | Converts the dictionary keys into a list |
| `unique_items` | Stores the final unique elements |

### Dry Run

Input:

```python
items = [1, 2, 2, 3, 4, 4, 5]
```

Dictionary creation:

```python
dict.fromkeys(items)
```

Result:

```python
{1: None, 2: None, 3: None, 4: None, 5: None}
```

Duplicate keys are automatically removed.

Converting back to a list:

```python
list(dict.fromkeys(items))
```

Output:

```python
[1, 2, 3, 4, 5]
```

### Complexity

**Time: O(n)**

Why? Dictionary creation processes the list elements once on average. Dictionary key lookup and insertion take O(1) average time.

**Space: O(n)**

Why? The dictionary stores the unique elements. In the worst case, all elements are unique, so it stores n elements.

### Limitation

Elements must be hashable. It does not work directly with nested lists or dictionaries.

---

# Method 2: Using `set()` (Order Not Guaranteed)

### How does it work?

A set stores only unique elements. Converting the list into a set removes duplicates.

### Code

```python
items = [1, 2, 2, 3, 4, 4, 5]

unique_items = list(set(items))

print(unique_items)
```

### Output

```text
[1, 2, 3, 4, 5]
```

The displayed order may happen to be the same, but **set does not guarantee the original list order**.

### Dry Run

```python
items = [1, 2, 2, 3, 4, 4, 5]
```

Convert to set:

```python
{1, 2, 3, 4, 5}
```

Convert back to list:

```python
[1, 2, 3, 4, 5]
```

### Complexity

**Time: O(n) average**

Why? Each element is inserted into the set once on average.

**Space: O(n)**

Why? The set stores the unique elements.

### Limitation

- Original order is not guaranteed.
- Nested lists and dictionaries cannot be stored directly inside a set.

---

# Method 3: Using a Basic `for` Loop (Beginner-Friendly)

### How does it work?

1. Create an empty list.
2. Check each element.
3. If the element is not already present, add it.
4. Return the final list.

### Code

```python
items = [1, 2, 2, 3, 4, 4, 5]

unique_items = []

for x in items:

    if x not in unique_items:
        unique_items.append(x)

print(unique_items)
```

### Output

```text
[1, 2, 3, 4, 5]
```

### Syntax Explanation

| Syntax | Meaning |
|---|---|
| `for x in items` | Iterates through each element |
| `if x not in unique_items` | Checks whether the element already exists |
| `append(x)` | Adds an element to the list |
| `unique_items = []` | Creates an empty list |

### Dry Run

| Element | Condition | Result |
|---|---|---|
| 1 | Not present | Add 1 |
| 2 | Not present | Add 2 |
| 2 | Already present | Skip |
| 3 | Not present | Add 3 |
| 4 | Not present | Add 4 |
| 4 | Already present | Skip |
| 5 | Not present | Add 5 |

Final list:

```python
[1, 2, 3, 4, 5]
```

### Complexity

**Time: O(n²)**

Why? For every element, `x not in unique_items` may scan the existing list. In the worst case, the list contains all unique elements, so the number of comparisons becomes approximately:

\(1+2+3+\cdots+(n-1)=\frac{n(n-1)}{2}\)

Therefore, the time complexity is O(n²).

**Space: O(n)**

Why? We create a new list to store the unique elements.

### Advantage

Works with unhashable elements such as nested lists, as long as equality comparisons are supported.

---

# Method 4: Loop + Tracking Set (Recommended for Interviews ⭐)

### How does it work?

We use two data structures:

- `seen` → checks whether an element was already visited.
- `unique_items` → stores unique elements in the original order.

A set provides fast membership checking, while a list preserves order.

### Code

```python
items = [1, 2, 2, 3, 4, 4, 5]

seen = set()
unique_items = []

for x in items:

    if x not in seen:
        seen.add(x)
        unique_items.append(x)

print(unique_items)
```

### Output

```text
[1, 2, 3, 4, 5]
```

### Syntax Explanation

| Syntax | Meaning |
|---|---|
| `seen = set()` | Creates an empty set |
| `x not in seen` | Checks whether the value was visited |
| `seen.add(x)` | Stores the value inside the set |
| `unique_items.append(x)` | Adds the value to the result list |

### Dry Run

Input:

```python
items = [1, 2, 2, 3, 4, 4, 5]
```

| x | Is it in `seen`? | Action | `seen` | `unique_items` |
|---|---|---|---|---|
| 1 | No | Add | `{1}` | `[1]` |
| 2 | No | Add | `{1,2}` | `[1,2]` |
| 2 | Yes | Skip | `{1,2}` | `[1,2]` |
| 3 | No | Add | `{1,2,3}` | `[1,2,3]` |
| 4 | No | Add | `{1,2,3,4}` | `[1,2,3,4]` |
| 4 | Yes | Skip | `{1,2,3,4}` | `[1,2,3,4]` |
| 5 | No | Add | `{1,2,3,4,5}` | `[1,2,3,4,5]` |

Final Output:

```python
[1, 2, 3, 4, 5]
```

### Complexity

**Time: O(n) average**

Why? We visit each element once. Set membership checking and insertion take O(1) average time. Therefore, n elements take O(n) time.

**Space: O(n)**

Why? We store unique elements in both the set and the result list. In the worst case, all n elements are unique, so both structures grow proportionally to n. Overall, the extra space is O(n).

### Limitation

The elements must be hashable. For example, integers, strings, and tuples of hashable values work, but lists and dictionaries cannot be added directly to a set.

---

# 5. Method Comparison

| Method | Preserves Order? | Time | Space |
|---|---|---|---|
| `dict.fromkeys()` | Yes | O(n) average | O(n) |
| `set()` | No guarantee | O(n) average | O(n) |
| Basic loop | Yes | O(n²) | O(n) |
| Loop + set | Yes | O(n) average | O(n) |

## Which Method Should I Follow?

**Recruiter / Interview Recommendation: Loop + Set**

Why?

- Shows your programming logic clearly.
- Preserves the original order.
- Efficient for large lists.
- Demonstrates knowledge of both lists and sets.
- Easy to explain during an interview.

If the interviewer asks for a one-line solution, use:

```python
unique_items = list(dict.fromkeys(items))
```

---

# 6. Interviewee Explanation

"I create an empty set to track the elements I have already seen and an empty list to store the unique elements.

I iterate through the original list. If an element is not present in the set, I add it to both the set and the result list. If it is already present, I skip it.

This approach preserves the original order and takes O(n) average time because set membership checking is O(1) on average."

---

# 7. Interview Questions & Answers

**Q1. Why do you use a set?**

A set stores only unique elements and provides fast membership checking on average.

**Q2. Why do you use a separate list?**

The list preserves the original order of unique elements.

**Q3. Why not use only a set?**

A set does not guarantee the original list order.

**Q4. What is the time complexity of the basic loop?**

O(n²), because checking whether an element exists in a list takes O(n) in the worst case.

**Q5. What is the time complexity of the loop + set method?**

O(n) average, because set membership checking and insertion take O(1) average time.

**Q6. Can we use `dict.fromkeys()`?**

Yes. It removes duplicates while preserving insertion order. It is a shorter Python solution.

**Q7. Can we use this method for nested lists?**

The loop-only method can. The set-based methods cannot directly handle nested lists because lists are unhashable.

---

# 8. Summary

- Removing duplicates means keeping only unique elements.
- `set()` removes duplicates but doesn't guarantee original order.
- `dict.fromkeys()` is the simplest order-preserving solution.
- Basic loop is beginner-friendly but O(n²).
- Loop + set is efficient and preserves order.
- **Recommended interview solution: Loop + Set — O(n) average time and O(n) space.**
