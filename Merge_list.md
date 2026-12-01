# Merge Two Lists in Python

## 1. Problem Statement

Given two lists, combine all elements from both lists into one list.

### Example

```python
list1 = [1, 2, 3]
list2 = [4, 5, 6]
```

Output:

```python
[1, 2, 3, 4, 5, 6]
```

## 2. Definition

**Merging lists** means combining elements from two or more lists into a single list.

## 3. Why, Purpose, Where & When?

- **Why?** To combine data stored in different lists.
- **Purpose:** To create one list containing elements from multiple lists.
- **Where?** Data processing, combining student records, product lists, or datasets.
- **When?** When we need to work with elements from multiple lists together.

---

# Method 1: Using `+` Operator (Recommended for Beginners ⭐)

### How does it work?

The `+` operator concatenates two lists and creates a new list. The original lists remain unchanged.

### Code

```python
list1 = [1, 2, 3]
list2 = [4, 5, 6]

merged = list1 + list2

print(merged)
```

### Output

```text
[1, 2, 3, 4, 5, 6]
```

### Syntax Explanation

| Syntax | Meaning |
|---|---|
| `list1 + list2` | Combines both lists |
| `merged` | Stores the new list |
| `print()` | Displays the output |

### Dry Run

| Step | Operation | Result |
|---|---|---|
| 1 | Read `list1` | `[1, 2, 3]` |
| 2 | Read `list2` | `[4, 5, 6]` |
| 3 | Combine using `+` | `[1, 2, 3, 4, 5, 6]` |
| 4 | Store in `merged` | New list created |

### Complexity

**Time: O(n + m)**

Why? Python copies all elements from both lists into a new list. If the first list contains n elements and the second contains m elements, total work is proportional to n + m.

**Space: O(n + m)**

Why? A new list stores all elements from both input lists.

### Advantage

- Simple and readable.
- Original lists are unchanged.
- Best for combining two small or medium lists.

---

# Method 2: Using `extend()` (Modifies Existing List)

### How does it work?

The `extend()` method adds every element from the second list to the end of the first list.

### Code

```python
list1 = [1, 2, 3]
list2 = [4, 5, 6]

list1.extend(list2)

print(list1)
```

### Output

```text
[1, 2, 3, 4, 5, 6]
```

### Syntax

```python
list1.extend(list2)
```

### Dry Run

Before:

```python
list1 = [1, 2, 3]
list2 = [4, 5, 6]
```

After executing:

```python
list1.extend(list2)
```

Result:

```python
list1 = [1, 2, 3, 4, 5, 6]
```

`list2` remains unchanged.

### Complexity

**Time: O(m)**

Why? It adds the m elements of the second list into the first list.

**Space: O(m) auxiliary space**

Why? It doesn't create another complete merged list. However, the destination list may need additional storage for the added elements. Python lists may allocate extra capacity internally, so this is generally more memory-efficient than creating a separate merged list.

### Advantage

Useful when you already have a list and want to update it directly.

### Important Interview Question

What is the difference between `append()` and `extend()`?

```python
a = [1, 2, 3]
b = [4, 5, 6]

a.append(b)
print(a)
```

Output:

```python
[1, 2, 3, [4, 5, 6]]
```

`append()` adds the entire second list as one element.

But:

```python
a = [1, 2, 3]
b = [4, 5, 6]

a.extend(b)
print(a)
```

Output:

```python
[1, 2, 3, 4, 5, 6]
```

`extend()` adds the individual elements.

---

# Method 3: Using `*` Unpacking Operator

### How does it work?

The `*` operator unpacks elements from both lists into a new list.

### Code

```python
list1 = [1, 2, 3]
list2 = [4, 5, 6]

merged = [*list1, *list2]

print(merged)
```

### Output

```text
[1, 2, 3, 4, 5, 6]
```

### Syntax Explanation

```python
[*list1, *list2]
```

- `*list1` → Unpacks all elements of list1.
- `*list2` → Unpacks all elements of list2.
- `[]` → Creates a new list containing those elements.

### Dry Run

```python
list1 = [1, 2, 3]
list2 = [4, 5, 6]
```

Unpacking:

```python
[*[1, 2, 3], *[4, 5, 6]]
```

Final result:

```python
[1, 2, 3, 4, 5, 6]
```

### Complexity

**Time: O(n + m)**

Why? All elements from both lists are copied into the new list.

**Space: O(n + m)**

Why? A new list stores all the combined elements.

### Advantage

Useful when combining multiple lists or individual elements.

Example:

```python
merged = [0, *list1, 99, *list2]
```

Output:

```python
[0, 1, 2, 3, 99, 4, 5, 6]
```

---

# Method 4: Using a `for` Loop (Logic-Based Interview Method)

### How does it work?

1. Create an empty list.
2. Iterate through the first list and append each element.
3. Iterate through the second list and append each element.
4. Print the result.

### Code

```python
list1 = [1, 2, 3]
list2 = [4, 5, 6]

merged = []

for item in list1:
    merged.append(item)

for item in list2:
    merged.append(item)

print(merged)
```

### Output

```text
[1, 2, 3, 4, 5, 6]
```

### Dry Run

| Iteration | Element | Merged List |
|---|---|---|
| First loop | 1 | `[1]` |
| First loop | 2 | `[1, 2]` |
| First loop | 3 | `[1, 2, 3]` |
| Second loop | 4 | `[1, 2, 3, 4]` |
| Second loop | 5 | `[1, 2, 3, 4, 5]` |
| Second loop | 6 | `[1, 2, 3, 4, 5, 6]` |

### Complexity

**Time: O(n + m)**

Why? Both lists are traversed once, and each append operation takes O(1) amortized time.

**Space: O(n + m)**

Why? The new list stores every element from both lists.

### Advantage

Good for interviews when the interviewer wants you to demonstrate your logic instead of using a built-in shortcut.

---

# Method 5: Using List Comprehension

### How does it work?

List comprehension creates a new list by iterating through the elements of the combined lists.

### Code

```python
list1 = [1, 2, 3]
list2 = [4, 5, 6]

merged = [item for item in list1 + list2]

print(merged)
```

### Output

```text
[1, 2, 3, 4, 5, 6]
```

### Syntax

```python
[item for item in iterable]
```

- `item` → Element added to the new list.
- `for item in iterable` → Iterates through the elements.

### Dry Run

First:

```python
list1 + list2
```

Result:

```python
[1, 2, 3, 4, 5, 6]
```

Then comprehension iterates over every element and adds it to the new list.

Final result:

```python
[1, 2, 3, 4, 5, 6]
```

### Complexity

**Time: O(n + m)**

Why? Every element is visited once to construct the final list.

**Space: O(n + m)**

Why? The new result list contains all the elements. Additionally, `list1 + list2` creates a temporary list, so this approach may use extra memory compared with a direct loop.

### Advantage

Useful when you want to filter or modify elements while merging.

Example:

```python
merged = [x for x in list1 + list2 if x > 3]
```

Output:

```python
[4, 5, 6]
```

---

# Method 6: Using `itertools.chain()` (Useful for Large Data)

### How does it work?

`chain()` connects multiple iterables and returns an iterator. It doesn't immediately create a combined list.

### Code

```python
from itertools import chain

list1 = [1, 2, 3]
list2 = [4, 5, 6]

merged = list(chain(list1, list2))

print(merged)
```

### Output

```text
[1, 2, 3, 4, 5, 6]
```

### Syntax Explanation

| Syntax | Meaning |
|---|---|
| `from itertools import chain` | Imports chain |
| `chain(list1, list2)` | Produces elements from both lists sequentially |
| `list()` | Converts the iterator into a list |

### Dry Run

```python
chain(list1, list2)
```

Produces elements in order:

```text
1 → 2 → 3 → 4 → 5 → 6
```

After converting to a list:

```python
[1, 2, 3, 4, 5, 6]
```

### Complexity

**Time: O(n + m)** to consume all elements.

Why? Every element is produced once.

**Space: O(1) auxiliary space** for the chain iterator itself.

Why? The iterator does not create a full combined list.

However, if you call `list(chain(...))`, the final list requires O(n + m) space.

### Advantage

Useful for processing large iterables without immediately creating a merged list.

---

# 7. Method Comparison

| Method | Original List Modified? | Time | Extra Space |
|---|---|---|---|
| `+` | No | O(n + m) | O(n + m) |
| `extend()` | Yes | O(m) | O(m) destination growth |
| `*` unpacking | No | O(n + m) | O(n + m) |
| For loop | No | O(n + m) | O(n + m) |
| List comprehension | No | O(n + m) | O(n + m), plus temporary |
| `chain()` | No | O(n + m) | O(1) iterator; O(n + m) if converted to list |

---

# 8. Which Method Should I Follow?

### Interview Recommendation

**First choice: `+` operator**

```python
merged = list1 + list2
```

Why?

- Simple and readable.
- Easy to explain.
- Creates a new list.
- Does not modify the original lists.

**If the interviewer asks you to implement the logic using loops:**

Use the `for` loop method.

**If they ask how to modify an existing list:**

Use `extend()`.

**If they ask about memory-efficient processing of large iterables:**

Use `itertools.chain()`.

---

# 9. Interviewee Explanation

"I can merge two lists using the plus operator. It concatenates both lists and creates a new list containing all the elements from the first list followed by the second list.

The original lists remain unchanged. The time complexity is O(n + m), because all elements from both lists are copied into the new list. The space complexity is also O(n + m), because the new list stores all elements."

---

# 10. Interview Questions & Answers

**Q1. What is list merging?**

Combining elements from two or more lists into one list.

**Q2. What is the difference between `+` and `extend()`?**

`+` creates a new list. `extend()` modifies the existing list.

**Q3. What is the difference between `append()` and `extend()`?**

`append()` adds one object as a single element. `extend()` adds each element from an iterable.

**Q4. What is the time complexity of merging two lists using `+`?**

O(n + m), because both lists' elements must be copied.

**Q5. Can we merge more than two lists using unpacking?**

Yes.

```python
a = [1, 2]
b = [3, 4]
c = [5, 6]

merged = [*a, *b, *c]
```

Output:

```python
[1, 2, 3, 4, 5, 6]
```

**Q6. What is `chain()`?**

It returns an iterator that produces elements from multiple iterables one after another.

---

# 11. Summary

- `+` combines lists and creates a new list.
- `extend()` modifies the original list.
- `append()` adds the second list as a nested element.
- `*` unpacks multiple lists into a new list.
- `for` loop demonstrates merging logic.
- List comprehension is useful for filtering or transforming.
- `chain()` is useful for memory-efficient iterable processing.
- **Recommended beginner/interview method: `+` operator — O(n + m) time and O(n + m) space.**
