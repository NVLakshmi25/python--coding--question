# Check Whether a List Is a Palindrome in Python

## 1. Problem Statement

Given a list, check whether it reads the same from left to right and right to left.

### Examples

```python
Input:  [1, 2, 3, 2, 1]
Output: True

Input:  [1, 2, 3, 4]
Output: False

Input:  [10, 20, 20, 10]
Output: True
```

## 2. Definition

A **palindrome list** is a list that contains the same elements in the same order when read forward and backward.

## 3. Why, Purpose, Where & When?

- **Why?** To check whether a list is symmetrical.
- **Purpose:** To identify lists that remain the same when reversed.
- **Where?** Coding problems, data validation, and sequence checking.
- **When?** When we need to check whether the first and last elements match, followed by the next pair.

---

# Method 1: Using List Slicing (Easiest Method)

### How does it work?

`[::-1]` reverses the list by creating a new list. We compare the original list with the reversed list.

### Code

```python
def is_palindrome(lst):
    return lst == lst[::-1]


print(is_palindrome([1, 2, 3, 2, 1]))
print(is_palindrome([1, 2, 3, 4]))
```

### Output

```text
True
False
```

### Syntax Explanation

```python
lst[::-1]
```

- First `:` means the full list.
- `-1` means move backward one step at a time.
- It creates a reversed copy of the list.

### Dry Run

```python
lst = [1, 2, 3, 2, 1]
```

Original list:

```text
[1, 2, 3, 2, 1]
```

Reversed list:

```text
[1, 2, 3, 2, 1]
```

Comparison:

```python
lst == lst[::-1]
```

Output:

```text
True
```

### Complexity

- **Time: O(n)** — Reversing and comparing may each visit all n elements.
- **Space: O(n)** — Slicing creates a new reversed list.

### Advantage

Very simple and readable. Good for everyday Python coding.

---

# Method 2: Using `reversed()` and `list()`

### How does it work?

`reversed()` returns an iterator that produces elements in reverse order. We convert it into a list and compare it with the original.

### Code

```python
def is_palindrome(lst):
    return lst == list(reversed(lst))


print(is_palindrome([1, 2, 3, 2, 1]))
print(is_palindrome([1, 2, 3, 4]))
```

### Output

```text
True
False
```

### Syntax Explanation

| Syntax | Meaning |
|---|---|
| `reversed(lst)` | Returns a reverse iterator |
| `list()` | Converts the iterator into a list |
| `==` | Compares both lists |

### Dry Run

```python
lst = [1, 2, 3, 2, 1]
```

Step 1:

```python
reversed(lst)
```

Produces elements in this order:

```text
1, 2, 3, 2, 1
```

Step 2:

```python
list(reversed(lst))
```

Result:

```python
[1, 2, 3, 2, 1]
```

Step 3: Compare both lists.

Output:

```text
True
```

### Complexity

- **Time: O(n)** — Reversing and comparing take linear time.
- **Space: O(n)** — `list()` creates a new reversed list.

### Advantage

Useful when you want to understand Python's reverse iterator.

---

# Method 3: Using Two Pointers (Recommended for Interviews ⭐)

### How does it work?

We use two variables:

- `left` starts at the first index.
- `right` starts at the last index.

Compare both elements:

1. If they are different, return `False`.
2. If they match, move `left` forward and `right` backward.
3. Continue until both pointers meet or cross.
4. If all pairs match, return `True`.

### Code

```python
def is_palindrome(lst):

    left = 0
    right = len(lst) - 1

    while left < right:

        if lst[left] != lst[right]:
            return False

        left += 1
        right -= 1

    return True


print(is_palindrome([1, 2, 3, 2, 1]))
print(is_palindrome([1, 2, 3, 4]))
```

### Output

```text
True
False
```

### Syntax Explanation

| Syntax | Meaning |
|---|---|
| `len(lst)` | Returns the number of elements |
| `len(lst) - 1` | Gets the last index |
| `while left < right` | Continues until pointers meet or cross |
| `lst[left]` | Gets the left-side element |
| `lst[right]` | Gets the right-side element |
| `left += 1` | Moves left pointer forward |
| `right -= 1` | Moves right pointer backward |

### Dry Run

Input:

```python
lst = [1, 2, 3, 2, 1]
```

Initial values:

```text
left = 0
right = 4
```

| Step | Left Element | Right Element | Comparison | Action |
|---|---:|---:|---|---|
| 1 | 1 | 1 | Equal | Move both pointers |
| 2 | 2 | 2 | Equal | Move both pointers |
| 3 | 3 | 3 | Pointers meet | Stop |

All pairs match.

Output:

```text
True
```

### Example: Not a Palindrome

Input:

```python
lst = [1, 2, 3, 4]
```

| Step | Left Element | Right Element | Comparison |
|---|---:|---:|---|
| 1 | 1 | 4 | Not equal |

The function immediately returns:

```text
False
```

### Complexity

- **Time: O(n)** — In the worst case, we compare approximately n/2 pairs. O(n/2) simplifies to O(n).
- **Space: O(1)** — We use only two pointer variables. No additional list is created.

### Advantage

- Efficient and memory-friendly.
- Easy to explain using left and right pointers.
- Shows problem-solving skills in interviews.

---

# Method 4: Using `for` Loop with `all()`

### How does it work?

`all()` returns `True` if every comparison is `True`.

We compare elements from the beginning with their corresponding elements from the end.

### Code

```python
def is_palindrome(lst):

    return all(
        lst[i] == lst[-(i + 1)]
        for i in range(len(lst) // 2)
    )


print(is_palindrome([1, 2, 3, 2, 1]))
print(is_palindrome([1, 2, 3, 4]))
```

### Output

```text
True
False
```

### Syntax Explanation

| Syntax | Meaning |
|---|---|
| `all()` | Returns True if all conditions are True |
| `range()` | Generates index values |
| `len(lst) // 2` | Checks only the first half |
| `lst[i]` | Gets an element from the beginning |
| `lst[-(i + 1)]` | Gets the matching element from the end |

### Dry Run

Input:

```python
lst = [1, 2, 3, 2, 1]
```

The loop checks:

| i | `lst[i]` | `lst[-(i+1)]` | Result |
|---|---:|---:|---|
| 0 | 1 | 1 | True |
| 1 | 2 | 2 | True |

All comparisons are True.

Output:

```text
True
```

### Complexity

- **Time: O(n)** — At most half the elements are compared.
- **Space: O(1) auxiliary space** — The generator expression produces comparisons one at a time; it does not create another list.

### Advantage

Compact and memory-efficient, but the two-pointer method is usually easier to explain step by step.

---

# 5. Method Comparison

| Method | Time | Extra Space | Best Use |
|---|---|---|---|
| Slicing `[::-1]` | O(n) | O(n) | Simple Python solution |
| `reversed()` | O(n) | O(n) | Reverse iterator practice |
| Two Pointers | O(n) | O(1) | Coding interviews |
| `all()` | O(n) | O(1) | Compact solution |

---

# 6. Which Method Should I Follow?

**Recommended: Two-Pointer Method**

Why?

- It demonstrates your own logic.
- It does not create a reversed copy.
- It uses O(1) auxiliary space.
- It stops immediately when it finds a mismatch.
- It is a common approach for palindrome and array problems.

For a short Python solution, you can also use:

```python
lst == lst[::-1]
```

---

# 7. Interviewee Explanation

"I use the two-pointer approach to check whether a list is a palindrome.

I initialize one pointer at the beginning and another pointer at the end of the list. I compare their elements. If they are different, I return False. Otherwise, I move the left pointer forward and the right pointer backward.

I continue until the pointers meet or cross. If all pairs match, I return True.

The time complexity is O(n), and the auxiliary space complexity is O(1)."

---

# 8. Interview Questions & Answers

**Q1. What is a palindrome list?**

A list that reads the same forward and backward.

**Q2. Why do you use two pointers?**

To compare elements from both ends without reversing or copying the list.

**Q3. Why is the condition `left < right` used?**

We only need to compare pairs until the pointers meet or cross. The middle element does not need to be compared with itself.

**Q4. What is the time complexity?**

O(n), because we check at most half of the elements, which is still linear time.

**Q5. What is the auxiliary space complexity of the two-pointer method?**

O(1), because we use only two pointer variables.

**Q6. Can an empty list be a palindrome?**

Yes. The function returns True because there are no mismatching elements.

**Q7. Can a list with one element be a palindrome?**

Yes. A single-element list is always a palindrome.

---

# 9. Summary

- A palindrome list reads the same forward and backward.
- Slicing is the easiest Python solution.
- `reversed()` returns a reverse iterator.
- Two pointers compare elements from both ends.
- `all()` checks whether every comparison is True.
- **Recommended interview method: Two Pointers — O(n) time and O(1) auxiliary space.**
