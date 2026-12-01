# Check for Balanced Parentheses in Python

## 1. Problem Statement

Given a string containing brackets `()`, `[]`, and `{}`, check whether all brackets are properly balanced.

A string is balanced if:

1. Every opening bracket has a matching closing bracket.
2. The brackets are of the same type.
3. The brackets are closed in the correct order.
4. No opening or closing bracket is left unmatched.

### Examples

| Input | Output | Reason |
|---|---|---|
| `"({[]})"` | `True` | All brackets match correctly |
| `"([)]"` | `False` | Wrong closing order |
| `"((("` | `False` | Opening brackets remain |
| `"))"` | `False` | Closing brackets have no matching openings |
| `"{}[]()"` | `True` | All brackets are matched |

---

## 2. Definition

**Balanced parentheses** means every opening bracket has its corresponding closing bracket, and the brackets follow the correct nesting order.

## 3. Why & Purpose

- **Why?** To check whether brackets are correctly opened and closed.
- **Purpose:** To validate expressions, mathematical formulas, and code syntax.
- **Where?** Compilers, syntax validation, code editors, and expression parsing.
- **When?** Whenever we need to verify that brackets are properly nested.

---

# Method 1: Stack + Dictionary (Recommended for Interviews ⭐)

### How does it work?

A stack follows the **LIFO (Last In, First Out)** principle.

1. Push opening brackets onto the stack.
2. When a closing bracket appears, check the top of the stack.
3. If it matches, pop the opening bracket.
4. If it doesn't match, return `False`.
5. At the end, the stack must be empty.

### Code

```python
def is_valid(s: str) -> bool:
    stack = []

    pairs = {
        ')': '(',
        ']': '[',
        '}': '{'
    }

    for char in s:

        # Opening brackets
        if char in '([{':
            stack.append(char)

        # Closing brackets
        elif char in pairs:

            if not stack:
                return False

            top = stack.pop()

            if pairs[char] != top:
                return False

    return len(stack) == 0


print(is_valid("({[]})"))
print(is_valid("([)]"))
print(is_valid("((("))
print(is_valid("()[]{}"))
```

### Output

```text
True
False
False
True
```

### Syntax Explanation

| Syntax | Meaning |
|---|---|
| `stack = []` | Creates an empty list |
| `stack.append(char)` | Pushes an element onto the stack |
| `stack.pop()` | Removes and returns the last element |
| `pairs = {}` | Creates a dictionary |
| `pairs[char]` | Gets the matching opening bracket |
| `if not stack` | Checks whether the stack is empty |
| `return False` | Stops the function and returns False |
| `len(stack) == 0` | Checks whether the stack is empty |

### Dry Run

Input:

```python
s = "({[]})"
```

| Character | Action | Stack |
|---|---|---|
| `(` | Push | `['(']` |
| `{` | Push | `['(', '{']` |
| `[` | Push | `['(', '{', '[']` |
| `]` | Match and pop `[` | `['(', '{']` |
| `}` | Match and pop `{` | `['(']` |
| `)` | Match and pop `(` | `[]` |

At the end, the stack is empty.

**Output: `True`**

### Wrong Order Dry Run

Input:

```python
s = "([)]"
```

| Character | Action | Stack |
|---|---|---|
| `(` | Push | `['(']` |
| `[` | Push | `['(', '[']` |
| `)` | Expected `(`, but top is `[` | Mismatch |

The function returns `False` immediately.

### Complexity

**Time Complexity: O(n)**

Why? We visit each character once. Each push and pop operation takes O(1) time. So, for `n` characters, the total time is O(n).

**Space Complexity: O(n)**

Why? In the worst case, the string contains only opening brackets, such as `"((((("`. All of them are stored in the stack.

---

# Method 2: String Replacement

### How does it work?

Repeatedly remove valid adjacent pairs:

- `()`
- `[]`
- `{}`

If the string becomes empty, it is balanced. Otherwise, it is unbalanced.

### Code

```python
def is_valid_replace(s: str) -> bool:

    while "()" in s or "[]" in s or "{}" in s:

        s = s.replace("()", "")
        s = s.replace("[]", "")
        s = s.replace("{}", "")

    return s == ""


print(is_valid_replace("({[]})"))
print(is_valid_replace("([)]"))
```

### Output

```text
True
False
```

### Dry Run

Input:

```python
s = "({[]})"
```

| Step | String |
|---|---|
| Initial | `({[]})` |
| Remove `[]` | `({})` |
| Remove `{}` | `()` |
| Remove `()` | `""` |

The string becomes empty.

**Output: `True`**

### Complexity

**Time Complexity: O(n²)**

Why? Each replacement scans and creates a new string. Multiple iterations may be needed, and in the worst case the string can shrink only a small amount per iteration.

**Space Complexity: O(n)**

Why? String replacement creates new strings that can temporarily require memory proportional to the original string length.

### Limitation

It is easy to write, but less efficient than the stack method for large inputs.

---

# Method 3: Counter (Only for One Type of Parenthesis)

### How does it work?

Use a variable to count opening and closing parentheses.

- `(` → increase count by 1.
- `)` → decrease count by 1.
- If count becomes negative, return `False`.
- At the end, count must be zero.

### Code

```python
def is_valid_counter(s: str) -> bool:

    count = 0

    for char in s:

        if char == '(':
            count += 1

        elif char == ')':
            count -= 1

        if count < 0:
            return False

    return count == 0


print(is_valid_counter("(())()"))
print(is_valid_counter("())("))
```

### Output

```text
True
False
```

### Dry Run

Input:

```python
s = "(())()"
```

| Character | Count |
|---|---:|
| `(` | 1 |
| `(` | 2 |
| `)` | 1 |
| `)` | 0 |
| `(` | 1 |
| `)` | 0 |

Final count = `0`.

**Output: `True`**

### Complexity

**Time Complexity: O(n)**

Why? Each character is checked only once.

**Space Complexity: O(1)**

Why? Only one integer variable is used. Its memory usage does not increase with the input size.

### Limitation

It works only for one type of bracket.

It cannot check the correct nesting order of different bracket types.

Example:

```python
s = "([)]"
```

The number of opening and closing brackets is equal, but the order is incorrect.

---

# Method 4: Regular Expression (Only for One Type)

### How does it work?

Repeatedly find and remove adjacent empty pairs `()` until no more pairs exist.

If the string becomes empty, the parentheses are balanced.

### Code

```python
import re

def is_valid_regex(s: str) -> bool:

    while re.search(r'\(\)', s):
        s = re.sub(r'\(\)', '', s)

    return s == ""


print(is_valid_regex("(())()"))
print(is_valid_regex("())("))
```

### Output

```text
True
False
```

### Syntax Explanation

| Syntax | Meaning |
|---|---|
| `import re` | Imports the regular expression module |
| `re.search()` | Checks whether a pattern exists |
| `r'\(\)'` | Matches literal `()` |
| `re.sub()` | Replaces matching patterns |
| `''` | Replaces the matched pair with an empty string |

### Complexity

**Time Complexity: O(n²)** in the worst case, because repeated searches and replacements scan and recreate strings.

**Space Complexity: O(n)** because replacement creates new strings.

### Limitation

This code handles only round brackets `()` and does not validate `[]` or `{}`.

---

# 5. Method Comparison

| Method | Multiple Brackets | Time | Space |
|---|---|---|---|
| Stack + Dictionary | Yes | O(n) | O(n) |
| String Replacement | Yes | O(n²) | O(n) |
| Counter | No | O(n) | O(1) |
| Regular Expression | No | O(n²) | O(n) |

## Which Method Should I Follow?

**Stack + Dictionary is the best choice for interviews.**

Why?

- Handles multiple bracket types.
- Checks correct nesting order.
- Efficient for large inputs.
- Easy to explain using LIFO.
- Commonly accepted interview approach.

---

# 6. Interviewee Explanation

"I use a stack to solve this problem because brackets must be closed in reverse order of opening.

I push every opening bracket onto the stack. When I find a closing bracket, I check whether the top of the stack contains its matching opening bracket. If it matches, I pop it. Otherwise, I return False.

Finally, if the stack is empty, all brackets are balanced. This solution takes O(n) time and O(n) space in the worst case."

---

# 7. Interview Questions & Answers

**Q1. Why do you use a stack?**

A stack follows LIFO, so the most recently opened bracket must be closed first.

**Q2. Why do you use a dictionary?**

To quickly identify which opening bracket matches each closing bracket.

**Q3. What happens if the stack is empty when a closing bracket appears?**

There is no matching opening bracket, so we return False.

**Q4. Why check the stack at the end?**

Opening brackets may remain unmatched. An empty stack means all opening brackets have been closed.

**Q5. Can a counter solve all bracket types?**

No. A counter tracks quantity, but it cannot track bracket types or nesting order.

**Q6. What is LIFO?**

Last In, First Out. The last element inserted is the first element removed.

---

# 8. Summary

- A balanced string has matching brackets in the correct order.
- Stack is the best solution for multiple bracket types.
- Dictionary helps match closing brackets to opening brackets.
- Counter is suitable only for one type of bracket.
- String replacement and regex are simple but less efficient.
- Recommended interview solution: **Stack + Dictionary — O(n) time and O(n) space.**
