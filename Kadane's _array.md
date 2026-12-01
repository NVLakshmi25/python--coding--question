# Python Program to Find the Maximum Subarray Sum (Kadane's Algorithm)

## 1. Problem Statement

Given an integer list, find the **maximum sum of a contiguous subarray**.

Example:

```python
nums = [-2, 1, -3, 4, -1, 2, 1, -5, 4]
```

Expected Output:

```python
6
```

The subarray producing the maximum sum is:

```python
[4, -1, 2, 1]
```

Calculation:

`4 + (-1) + 2 + 1 = 6`

**Important:** A subarray must contain continuous elements. We cannot skip elements in between.

---

## 2. Definition, Purpose and Uses

**Definition:** Maximum subarray sum means finding the largest sum among all contiguous subarrays.

**Why:** To find the most profitable or valuable continuous section of data.

**Purpose:** To find the maximum sum efficiently without checking every possible subarray.

**Where:** Stock analysis, profit calculations, sales data, numerical analysis.

**When:** When we need the maximum sum of consecutive elements.

---

## 3. Important Syntax

| Syntax | Purpose |
|---|---|
| `max()` | Returns the largest value |
| `current_sum` | Stores the current subarray sum |
| `max_sum` | Stores the maximum sum found so far |
| `float('-inf')` | Represents negative infinity |
| `nums[1:]` | Starts iteration from the second element |
| `if` | Checks a condition |

---

## 4. Method 1: Kadane's Algorithm (Recommended for Interviews)

### Code

```python
def max_subarray(nums):
    current_sum = max_sum = nums[0]

    for num in nums[1:]:
        current_sum = max(num, current_sum + num)
        max_sum = max(max_sum, current_sum)

    return max_sum


nums = [-2, 1, -3, 4, -1, 2, 1, -5, 4]

print(max_subarray(nums))
```

**Output:**

```text
6
```

### How does it work?

At every number, we have two choices:

1. Start a new subarray from the current number.
2. Extend the previous subarray by adding the current number.

We choose whichever gives the larger sum.

```python
current_sum = max(num, current_sum + num)
```

Then we update the maximum sum:

```python
max_sum = max(max_sum, current_sum)
```

### Dry Run (Tracing)

Initial values:

```python
current_sum = -2
max_sum = -2
```

| num | Extend previous | Start new | current_sum | max_sum |
|---:|---:|---:|---:|---:|
| -2 | — | — | -2 | -2 |
| 1 | -1 | 1 | 1 | 1 |
| -3 | -2 | -3 | -2 | 1 |
| 4 | 2 | 4 | 4 | 4 |
| -1 | 3 | -1 | 3 | 4 |
| 2 | 5 | 2 | 5 | 5 |
| 1 | 6 | 1 | 6 | 6 |
| -5 | 1 | -5 | 1 | 6 |
| 4 | 5 | 4 | 5 | 6 |

Final answer:

```text
6
```

### Why do we use `max()`?

```python
current_sum = max(num, current_sum + num)
```

Because a negative previous sum can reduce the future sum.

We compare:

- `num` → Start a new subarray.
- `current_sum + num` → Continue the previous subarray.

We choose the better option.

### Complexity

**Time Complexity: O(n)**

Why? We visit each element only once. Each iteration performs a constant number of operations.

**Auxiliary Space Complexity: O(1)**

Why? We only use two variables, `current_sum` and `max_sum`. We don't create another list.

---

## 5. Method 2: Reset-to-Zero Method

This method is easier to understand conceptually.

### Code

```python
def max_subarray(nums):
    max_sum = float('-inf')
    current_sum = 0

    for num in nums:
        current_sum += num

        if current_sum > max_sum:
            max_sum = current_sum

        if current_sum < 0:
            current_sum = 0

    return max_sum


nums = [-2, 1, -3, 4, -1, 2, 1, -5, 4]

print(max_subarray(nums))
```

**Output:**

```text
6
```

### How does it work?

1. Start with `current_sum = 0`.
2. Add each number to the running sum.
3. Update `max_sum` whenever the current sum is larger.
4. If `current_sum` becomes negative, reset it to zero.
5. Continue until all numbers are processed.

### Dry Run

| num | current_sum after addition | max_sum | Reset? |
|---:|---:|---:|---|
| -2 | -2 | -2 | Yes → 0 |
| 1 | 1 | 1 | No |
| -3 | -2 | 1 | Yes → 0 |
| 4 | 4 | 4 | No |
| -1 | 3 | 4 | No |
| 2 | 5 | 5 | No |
| 1 | 6 | 6 | No |
| -5 | 1 | 6 | No |
| 4 | 5 | 6 | No |

Final answer:

```text
6
```

### Why do we reset to zero?

When the running sum becomes negative, it decreases the sum of any future subarray.

So, we discard that negative running sum and start fresh from the next element.

**Important:** We update `max_sum` before resetting. This allows the algorithm to handle arrays containing only negative numbers.

### Complexity

- Time: O(n) – One loop processes every element once.
- Auxiliary Space: O(1) – Only two variables are used.

**When to use:** When you want to explain the negative-sum reset logic clearly.

---

## 6. Method 3: Dynamic Programming (DP Array)

We store the best subarray sum ending at each index.

### Code

```python
def max_subarray(nums):
    dp = nums.copy()

    for i in range(1, len(dp)):
        if dp[i - 1] > 0:
            dp[i] += dp[i - 1]

    return max(dp)


nums = [-2, 1, -3, 4, -1, 2, 1, -5, 4]

print(max_subarray(nums))
```

**Output:**

```text
6
```

### Definition

Dynamic Programming solves a problem by storing previous results and reusing them.

### How does it work?

1. Copy the original list into `dp`.
2. Check the previous value.
3. If the previous sum is positive, add it to the current element.
4. Otherwise, keep the current element unchanged.
5. Find the maximum value in `dp`.

### Dry Run

| Index | Original number | Previous DP | DP value |
|---:|---:|---:|---:|
| 0 | -2 | — | -2 |
| 1 | 1 | -2 | 1 |
| 2 | -3 | 1 | -2 |
| 3 | 4 | -2 | 4 |
| 4 | -1 | 4 | 3 |
| 5 | 2 | 3 | 5 |
| 6 | 1 | 5 | 6 |
| 7 | -5 | 6 | 1 |
| 8 | 4 | 1 | 5 |

DP array:

```python
[-2, 1, -2, 4, 3, 5, 6, 1, 5]
```

Maximum value:

```text
6
```

### Complexity

- Time: O(n) – We process each element once.
- Auxiliary Space: O(n) – `nums.copy()` creates a new list containing n elements.

**When to use:** When learning Dynamic Programming and understanding how previous results help solve the next step.

---

## 7. Method 4: Find the Maximum Sum and Actual Subarray

Sometimes the interviewer asks for both the maximum sum and the elements that produce it.

### Code

```python
def max_subarray(nums):
    max_sum = current_sum = nums[0]

    start = end = temp_start = 0

    for i in range(1, len(nums)):
        if nums[i] > current_sum + nums[i]:
            current_sum = nums[i]
            temp_start = i
        else:
            current_sum += nums[i]

        if current_sum > max_sum:
            max_sum = current_sum
            start = temp_start
            end = i

    return max_sum, nums[start:end + 1]


nums = [-2, 1, -3, 4, -1, 2, 1, -5, 4]

total, subarray = max_subarray(nums)

print("Maximum Sum:", total)
print("Subarray:", subarray)
```

**Output:**

```text
Maximum Sum: 6
Subarray: [4, -1, 2, 1]
```

### How does it work?

- `temp_start` stores the possible starting index of the current subarray.
- `start` stores the starting index of the maximum subarray.
- `end` stores the ending index.
- Whenever a better sum is found, we update the indexes.

### Complexity

- Time: O(n) – We scan the list once.
- Auxiliary Space: O(1) – Only a few variables are used.
- Returned subarray space: O(k) – The slice stores k elements.

**When to use:** When the interviewer asks to return the actual subarray, not just its sum.

---

## 8. Method Comparison

| Method | Time | Extra Space | Best Use |
|---|---|---|---|
| Standard Kadane's | O(n) | O(1) | Interviews |
| Reset-to-zero | O(n) | O(1) | Easy logic and tracing |
| DP array | O(n) | O(n) | Learning DP |
| With indexes | O(n) | O(1)* | Return actual subarray |

*Excludes the space needed to return the subarray slice.*

---

## 9. Which Method Should You Follow in Interviews?

### My recommendation

**First priority: Standard Kadane's Algorithm**

```python
current_sum = max(num, current_sum + num)
max_sum = max(max_sum, current_sum)
```

Why?

- It is efficient.
- It handles all-negative arrays.
- It uses constant extra space.
- It is easy to explain after practising.
- It is a well-known interview solution.

### Recruiter's point of view

The interviewer wants to check whether you can:

- Understand a contiguous subarray.
- Avoid unnecessary nested loops.
- Handle negative numbers correctly.
- Use a running sum.
- Optimize time and space complexity.

Start with Kadane's Algorithm. If you understand the logic, you can confidently explain why it works.

---

## 10. Interview Questions and Answers

**Q1. What is a subarray?**

A subarray is a continuous part of an array.

**Q2. What is Kadane's Algorithm?**

It is an algorithm used to find the maximum sum of a contiguous subarray efficiently.

**Q3. Why do we use `current_sum`?**

To store the sum of the current subarray.

**Q4. Why do we use `max_sum`?**

To store the largest sum found so far.

**Q5. Why do we use `max(num, current_sum + num)`?**

To decide whether to start a new subarray or extend the previous subarray.

**Q6. Why do we discard a negative running sum?**

Because adding a negative sum to future elements can reduce their total.

**Q7. Does Kadane's Algorithm work with all-negative numbers?**

Yes. Initializing both variables with `nums[0]` ensures that the largest negative number is returned.

**Q8. What is the time complexity?**

O(n), because every element is visited once.

**Q9. What is the auxiliary space complexity?**

O(1), because we use only a fixed number of variables.

---

## 11. Interviewee Explanation (Natural English)

"I use Kadane's Algorithm to find the maximum sum of a contiguous subarray. I initialize current_sum and max_sum with the first element. Then I iterate through the remaining elements. At each element, I decide whether to start a new subarray or extend the previous one. I update max_sum whenever I find a larger sum. Finally, I return max_sum.

The time complexity is O(n) because I traverse the list once, and the auxiliary space complexity is O(1) because I use only two variables."

---

## 12. What, Why, How, Where and When – Quick Revision

| Question | Simple Answer |
|---|---|
| What? | Find the largest sum of a continuous subarray. |
| Why? | To find the best continuous section of values. |
| Purpose? | Efficiently find the maximum subarray sum. |
| How? | Maintain a running sum and maximum sum. |
| Where? | Profit analysis, sales data and numerical problems. |
| When? | When we need the maximum sum of consecutive elements. |

---

## 13. Final Summary

- **Problem:** Find the maximum sum of a contiguous subarray.
- **Algorithm:** Kadane's Algorithm.
- **Recommended method:** Standard Kadane's.
- **Maximum sum:** 6.
- **Subarray:** `[4, -1, 2, 1]`.
- **Time Complexity:** O(n).
- **Auxiliary Space Complexity:** O(1).

**Remember this logic:**

If extending the current subarray is better, continue it. Otherwise, start fresh from the current number.

```python
current_sum = max(num, current_sum + num)
max_sum = max(max_sum, current_sum)
```

Practise tracing these two lines with a negative number. Once you understand them, the entire algorithm becomes easy.

Interview practice tip
Try tracing this smaller example without looking at the answer:
nums = [-4, -2, -7]



Expected answer: -2.

This is a useful test because it proves your algorithm doesn't incorrectly return 0 when all numbers are negative.