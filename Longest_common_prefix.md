# Python Program to Find the Longest Common Prefix

## 1. Problem Statement

Given a list of strings, find the longest prefix that is common to all strings.

**Example:**

```python
strs = ["flower", "flow", "flight"]
```

**Expected Output:**

```python
"fl"
```

**Explanation:**

- `flower` starts with `fl`.
- `flow` starts with `fl`.
- `flight` starts with `fl`.

But the third character is different in each word, so the answer is `"fl"`.

---

## 2. Definition, Purpose and Uses

**Definition:** A longest common prefix is the longest sequence of characters shared at the beginning of every string.

**Why:** To identify the common starting characters among multiple strings.

**Purpose:** To find matching prefixes efficiently.

**Where:** Search suggestions, autocomplete, file names, text processing and string comparisons.

**When:** When multiple strings have the same starting characters.

---

## 3. Important Syntax

| Syntax | Purpose |
|---|---|
| `len()` | Returns string length |
| `range()` | Generates indexes |
| `str[i]` | Accesses a character |
| `str[:i]` | Extracts characters before index i |
| `startswith()` | Checks whether a string starts with a prefix |
| `sort()` | Sorts strings alphabetically |
| `zip()` | Groups characters at matching positions |
| `set()` | Removes duplicate values |

---

## 4. Method 1: Vertical Scanning (Recommended for Interviews)

### Code

```python
def longest_common_prefix(strs):
    if not strs:
        return ""

    for i in range(len(strs[0])):
        char = strs[0][i]

        for word in strs[1:]:
            if i == len(word) or word[i] != char:
                return strs[0][:i]

    return strs[0]


strs = ["flower", "flow", "flight"]

print(longest_common_prefix(strs))
```

**Output:**

```text
fl
```

### How does it work?

1. Check whether the list is empty.
2. Take the first word as the reference.
3. Compare characters at the same index in all words.
4. If a character doesn't match, return the prefix before that index.
5. If all characters match, continue to the next position.

### Dry Run

Input:

```python
["flower", "flow", "flight"]
```

| Index | flower | flow | flight | Result |
|---|---|---|---|---|
| 0 | f | f | f | Match |
| 1 | l | l | l | Match |
| 2 | o | o | i | Mismatch |

At index 2, `o` and `i` are different.

Therefore:

```python
strs[0][:2]
```

Output:

```text
fl
```

### Important Syntax

```python
strs[0][:i]
```

This returns the characters from the beginning of the first string up to index `i` (excluding `i`).

### Complexity

- **Time: O(N × M)** – In the worst case, we compare M characters across N strings.
- **Auxiliary Space: O(1)** – We only use a few variables, excluding the returned prefix.

Here, N is the number of strings and M is the length of the shortest string.

**When to use:** Coding interviews and when you want simple, understandable logic.

---

## 5. Method 2: Horizontal Scanning

This method starts with the first word as the prefix and keeps reducing it until it matches every word.

### Code

```python
def longest_common_prefix(strs):
    if not strs:
        return ""

    prefix = strs[0]

    for word in strs[1:]:
        while not word.startswith(prefix):
            prefix = prefix[:-1]

            if not prefix:
                return ""

    return prefix


strs = ["flower", "flow", "flight"]

print(longest_common_prefix(strs))
```

**Output:**

```text
fl
```

### How does it work?

1. Assume the first word is the common prefix.
2. Compare it with the next word.
3. If the word doesn't start with the prefix, remove its last character.
4. Repeat until it matches.
5. Continue checking the remaining words.

### Dry Run

Initial prefix:

```text
flower
```

Compare with `flow`:

```text
flower → flow
```

Now prefix:

```text
flow
```

Compare with `flight`:

```text
flow → flo → fl
```

`flight` starts with `fl`.

Final output:

```text
fl
```

### Important Syntax

```python
prefix = prefix[:-1]
```

Removes the last character from the prefix.

```python
word.startswith(prefix)
```

Checks whether the word begins with the given prefix.

### Complexity

- **Time: O(N × M²)** in a conservative worst-case analysis because the prefix may shrink repeatedly, with string comparisons and slicing each time.
- **Auxiliary Space: O(M)** because string slicing creates new prefix strings.

**When to use:** When you want to understand how a prefix can be gradually reduced.

---

## 6. Method 3: Using Sorting

Sorting places strings in alphabetical order. We only need to compare the first and last strings.

### Code

```python
def longest_common_prefix(strs):
    if not strs:
        return ""

    strs.sort()

    first = strs[0]
    last = strs[-1]

    i = 0

    while i < len(first) and i < len(last):
        if first[i] != last[i]:
            break

        i += 1

    return first[:i]


strs = ["flower", "flow", "flight"]

print(longest_common_prefix(strs))
```

**Output:**

```text
fl
```

### How does it work?

1. Sort the strings alphabetically.
2. Take the first and last strings.
3. Compare their characters from the beginning.
4. Stop when the characters differ.
5. Return the matching prefix.

### Dry Run

Original list:

```python
["flower", "flow", "flight"]
```

After sorting:

```python
["flight", "flow", "flower"]
```

Compare first and last:

```text
flight
flower
```

| Index | flight | flower | Match? |
|---|---|---|---|
| 0 | f | f | Yes |
| 1 | l | l | Yes |
| 2 | i | o | No |

Return:

```python
first[:2]
```

Output:

```text
fl
```

### Important Syntax

```python
strs.sort()
```

Sorts the list in alphabetical order in place.

```python
strs[-1]
```

Accesses the last element.

### Complexity

- **Time: O(N log N × M)** – Sorting N strings requires comparisons, and each string comparison may examine up to M characters. Finding the prefix afterward takes O(M).
- **Auxiliary Space: O(N)** in the worst case for Python's sorting temporary storage.

**Important:** `sort()` changes the original list.

**When to use:** When you understand sorting and want an alternative approach.

---

## 7. Method 4: Using zip() and set()

This method groups characters at the same position across all strings.

### Code

```python
def longest_common_prefix(strs):
    prefix = []

    for chars in zip(*strs):
        if len(set(chars)) == 1:
            prefix.append(chars[0])
        else:
            break

    return "".join(prefix)


strs = ["flower", "flow", "flight"]

print(longest_common_prefix(strs))
```

**Output:**

```text
fl
```

### How does it work?

1. `zip(*strs)` groups characters at the same position.
2. `set(chars)` removes duplicate characters.
3. If the set contains only one character, all words match at that position.
4. Add that character to the prefix.
5. Stop when characters differ.
6. `join()` combines the characters into a string.

### Dry Run

```python
zip(*strs)
```

Groups:

```text
('f', 'f', 'f')
('l', 'l', 'l')
('o', 'o', 'i')
```

| Characters | Set | Length | Action |
|---|---|---:|---|
| (f, f, f) | {f} | 1 | Add f |
| (l, l, l) | {l} | 1 | Add l |
| (o, o, i) | {o, i} | 2 | Stop |

Final output:

```text
fl
```

### Important Syntax

```python
zip(*strs)
```

Unpacks strings and groups characters by position.

```python
len(set(chars)) == 1
```

Checks whether all characters are identical.

```python
"".join(prefix)
```

Combines characters into a single string.

### Complexity

- **Time: O(N × M)** – Each position checks the characters from all N strings.
- **Auxiliary Space: O(N + M)** – A set stores up to N characters, and the prefix list stores up to M characters.

**When to use:** When you want to practise `zip()`, unpacking and sets.

---

## 8. Method 5: Using os.path.commonprefix()

Python provides a built-in function.

### Code

```python
import os

strs = ["flower", "flow", "flight"]

print(os.path.commonprefix(strs))
```

**Output:**

```text
fl
```

### How does it work?

`commonprefix()` finds the common starting characters among strings.

### Complexity

- Time: O(N × M) in the worst case.
- Auxiliary Space: O(M) for the returned prefix.

**When to use:** Quick scripts where using a built-in function is acceptable.

**Interview note:** I wouldn't recommend this as your main interview answer because the interviewer wants to see your logic.

---

## 9. Method Comparison

| Method | Time Complexity | Extra Space | Best Use |
|---|---|---|---|
| Vertical scanning | O(N × M) | O(1) | Interviews |
| Horizontal scanning | O(N × M²)* | O(M) | Understanding prefix shrinking |
| Sorting | O(N log N × M) | O(N)* | Alternative approach |
| zip() + set() | O(N × M) | O(N + M) | Pythonic approach |
| commonprefix() | O(N × M) | O(M) | Quick built-in solution |

*Conservative worst-case estimates for the implementations above. N = number of strings, M = shortest string length.

---

## 10. Which Method Should You Follow in Interviews?

### My recommendation: Vertical Scanning

Why?

- Simple nested loops.
- Easy to explain.
- No sorting required.
- Stops immediately when a mismatch is found.
- Uses constant auxiliary space.
- Handles empty lists and strings.

### Recruiter's point of view

The interviewer checks whether you can:

- Compare strings character by character.
- Use indexes correctly.
- Understand string slicing.
- Handle empty input.
- Stop when a mismatch occurs.
- Explain complexity.

**First practise vertical scanning.** After you understand it, learn sorting and `zip()` as alternative methods.

---

## 11. Interview Questions and Answers

**Q1. What is a prefix?**

A prefix is a sequence of characters at the beginning of a string.

**Q2. What is the longest common prefix?**

The longest sequence of starting characters shared by all strings.

**Q3. Why do we compare characters at the same index?**

To check whether all strings have the same character at that position.

**Q4. Why do we use `strs[0][:i]`?**

To return the matching characters before the mismatch.

**Q5. What happens if the list is empty?**

We return an empty string.

**Q6. What happens if one string is empty?**

The longest common prefix is an empty string.

**Q7. What is the time complexity of vertical scanning?**

O(N × M), because we may compare M characters across N strings.

**Q8. What is the auxiliary space complexity?**

O(1), because we use only a few variables, excluding the returned string.

**Q9. Why is sorting useful?**

After sorting, the first and last strings represent the extreme strings alphabetically. Their common prefix is the common prefix of the entire collection.

---

## 12. Interviewee Explanation (Natural English)

"I use vertical scanning to find the longest common prefix. First, I check whether the list is empty. Then I take the first word as a reference and compare its characters with the corresponding characters of the remaining words. If any character doesn't match, I return the prefix before that position. If all characters match, I continue checking the next position. Finally, I return the common prefix.

The time complexity is O(N × M), and the auxiliary space complexity is O(1)."

---

## 13. What, Why, How, Where and When – Quick Revision

| Question | Simple Answer |
|---|---|
| What? | Find the common starting characters of all strings. |
| Why? | To identify a shared prefix. |
| Purpose? | Find the longest matching prefix. |
| How? | Compare characters at the same index. |
| Where? | Search, autocomplete and text processing. |
| When? | When multiple strings share the same beginning. |

---

## 14. Final Summary

- **Problem:** Find the longest common starting characters.
- **Recommended method:** Vertical scanning.
- **Input:** `["flower", "flow", "flight"]`
- **Output:** `"fl"`
- **Time Complexity:** O(N × M).
- **Auxiliary Space Complexity:** O(1).

**Remember:** Compare character by character. When a mismatch occurs, return the characters before that position.

```python
if word[i] != char:
    return strs[0][:i]
```

This is the core logic of the problem.

Your interview practice
Try this input by yourself:
strs = ["geeksforgeeks", "geeks", "geek", "geezer"]



Expected answer: "gee".

Trace index 0, 1, 2, and 3. At which index do the characters stop matching? That is the key to solving this problem.