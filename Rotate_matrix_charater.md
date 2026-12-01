This problem is different from rotating an entire matrix by 90 degrees.
- Rotate the entire matrix: Every element changes its position, including the center.
- Rotate matrix elements (this problem): Move the elements of each outer and inner ring one position clockwise. The center element of an odd-sized matrix remains unchanged.

Recommended interview method: Use the boundary-based approach with four loops. It modifies the original matrix, uses constant extra space, and demonstrates good understanding of 2D arrays and index manipulation.
1. Problem definition
Given a matrix, rotate the elements of every ring one position clockwise.

Example:

Input:
matrix = [    [1,  2,  3,  4],    [5,  6,  7,  8],    [9, 10, 11, 12],    [13,14, 15, 16]]



Output:
[    [5,  1,  2,  3],    [9, 10,  6,  4],    [13,11,  7,  8],    [14,15, 16, 12]]



2. Why, where, and when?
- Why? To move every ring's elements one position clockwise.
- Purpose: To understand matrix traversal, boundary management, and in-place updates.
- How? Move elements along the top row, right column, bottom row, and left column.
- Where? Matrix-based coding problems and grid manipulation.
- When? When the problem asks you to rotate the boundary elements rather than rotate the entire matrix.

3. Understand the rotation ::
For the outer ring:
1. Top row moves right.
2. Right column moves down.
3. Bottom row moves left.
4. Left column moves up.
Then repeat the same process for the inner ring.
4. Method 1: Boundary traversal (recommended)
This is the same approach as the code in your question.

def rotate_matrix(mat):
    if not mat or not mat[0]:
        return mat

    top = 0
    bottom = len(mat) - 1
    left = 0
    right = len(mat[0]) - 1

    while top < bottom and left < right:

        prev = mat[top + 1][left]

        # Move top row right
        for i in range(left, right + 1):
            curr = mat[top][i]
            mat[top][i] = prev
            prev = curr

        top += 1

        # Move right column down
        for i in range(top, bottom + 1):
            curr = mat[i][right]
            mat[i][right] = prev
            prev = curr

        right -= 1

        # Move bottom row left
        for i in range(right, left - 1, -1):
            curr = mat[bottom][i]
            mat[bottom][i] = prev
            prev = curr

        bottom -= 1

        # Move left column up
        for i in range(bottom, top - 1, -1):
            curr = mat[i][left]
            mat[i][left] = prev
            prev = curr

        left += 1

    return mat


matrix = [
    [1,  2,  3,  4],
    [5,  6,  7,  8],
    [9, 10, 11, 12],
    [13,14, 15, 16]
]

result = rotate_matrix(matrix)

for row in result:
    print(row)



Output: 

[5, 1, 2, 3]
[9, 10, 6, 4]
[13, 11, 7, 8]
[14, 15, 16, 12]

Important variables
Variable	Meaning
top	First row of the current ring
bottom	Last row of the current ring
left	First column of the current ring
right	Last column of the current ring
prev	Temporarily stores the element to move
curr	Stores the current element before replacing it.


How do prev and curr work?
Suppose the first row is:
[1, 2, 3, 4]



Initially:
prev = 5



Now execute:
curr = mat[top][i]mat[top][i] = prevprev = curr



Step	Current element	New element	prev after update
1	1	5	1
2	2	1	2
3	3	2	3
4	4	3	4

The result becomes:
[5, 1, 2, 3]



The old value is saved in prev before the next position is updated. This prevents losing elements.
Dry run: 4 × 4 matrix
Initial matrix:
 1   2   3   4
 5   6   7   8
 9  10  11  12
13  14  15  16


First iteration – outer ring
- Top row: 5, 1, 2, 3
- Right column: 4, 8, 12
- Bottom row: 13, 14, 15, 16
- Left column: 9, 13, 14 (the values are moved as the loop progresses)
After completing the outer ring:
 5   1   2   3
 9   6   7   4
13  10  11   8
14  15  16  12


Second iteration – inner ring

The boundaries now describe the inner 2 × 2 matrix:
6   7
10 11


Rotate it one position clockwise:
10   6
11   7


Final matrix:
 5   1   2   3
 9  10   6   4
13  11   7   8
14  15  16  12


Why does the while loop stop?
while top < bottom and left < right:



It continues only while there is a ring with at least two rows and two columns. When no such ring remains, rotation is complete.
Complexity
- Time: O(m × n) – Every element belonging to a ring is visited once. For an n × n matrix, this is O(n²).
- Auxiliary space: O(1) – Only a few variables (prev, curr, and boundaries) are used. The original matrix is modified directly.
5. Method 2: Using a coordinate list (creates a new matrix)
This method is useful for understanding how elements move from one position to another.

def rotate_matrix_copy(mat):
    if not mat or not mat[0]:
        return mat

    rows = len(mat)
    cols = len(mat[0])
    result = [row[:] for row in mat]

    top, bottom = 0, rows - 1
    left, right = 0, cols - 1

    while top < bottom and left < right:

        positions = []

        # Top row
        for j in range(left, right + 1):
            positions.append((top, j))

        # Right column
        for i in range(top + 1, bottom + 1):
            positions.append((i, right))

        # Bottom row
        for j in range(right - 1, left - 1, -1):
            positions.append((bottom, j))

        # Left column
        for i in range(bottom - 1, top, -1):
            positions.append((i, left))

        # Move each element one position clockwise
        for k in range(len(positions)):
            r1, c1 = positions[k]
            r2, c2 = positions[(k + 1) % len(positions)]

            result[r2][c2] = mat[r1][c1]

        top += 1
        bottom -= 1
        left += 1
        right -= 1

    return result


How does it work?
1. Collect the coordinates of each ring in clockwise order.
2. Take each element from the original matrix.
3. Place it at the next coordinate in the ring.
4. Repeat for the inner rings.
For example, the outer ring coordinates are visited in this order:
(0,0) → (0,1) → (0,2) → (0,3)
                              ↓
(1,0)                    (1,3)
  ↓                           ↓
(2,0)                    (2,3)
  ↓                           ↓
(3,0) ← (3,1) ← (3,2) ← (3,3)


Each element moves to the next coordinate, and the last element moves back to the first coordinate.

Complexity
- Time: O(m × n) – Each ring's positions are collected and visited once.
- Auxiliary space: O(m × n) – The result matrix and coordinate list require additional memory.
This method is easier to visualize, but it uses more memory than Method 1.
6. Method comparison
Method	Modifies original?	Time	Auxiliary space
Boundary traversal	Yes	O(m × n)	O(1)
Coordinate list	No	O(m × n)	O(m × n)

My recommendation
 Follow Method 1 – Boundary traversal for coding interviews.

Why?
- It avoids creating another matrix.
- It demonstrates in-place array manipulation.
- It uses constant auxiliary space.
- It clearly shows your understanding of matrix boundaries and nested loops.
Important interview distinction: zip() rotation, transpose-and-reverse, and numpy.rot90() rotate the entire matrix by 90 degrees. They do not solve this problem, which rotates each ring by only one position.
7. Interview explanation (simple natural English)
You can explain it like this:
We are given a matrix, and we need to rotate every ring of elements one position clockwise. I use four boundaries: top, bottom, left, and right. First, I move the top row to the right, then the right column down, the bottom row to the left, and the left column up. I use a temporary variable to avoid losing elements during swapping. After completing the outer ring, I update the boundaries and repeat the process for the inner rings. This solution takes O(m × n) time and O(1) auxiliary space.

8. Important syntax to remember
Syntax	Purpose
while top < bottom and left < right	Checks whether another ring exists
range(left, right + 1)	Traverses from left to right
range(right, left - 1, -1)	Traverses from right to left
range(bottom, top - 1, -1)	Traverses from bottom to top
curr = mat[i][j]	Temporarily stores an element
mat[i][j] = prev	Places the previous element
prev = curr	Saves the old element for the next position

9. README.md
Here is the complete README content for your Python interview preparation.


# Rotate Matrix Elements Clockwise – Python

## 1. Problem Statement

Given a matrix, rotate the elements of each ring one position clockwise.

The outer ring rotates first, followed by the inner rings.

**Example:**

Input:
```python
matrix = [
    [1,  2,  3,  4],
    [5,  6,  7,  8],
    [9, 10, 11, 12],
    [13,14, 15, 16]
]
```

Output:
```python
[
    [5,  1,  2,  3],
    [9, 10,  6,  4],
    [13,11,  7,  8],
    [14,15, 16, 12]
]
```

## 2. Definition

Matrix ring rotation means moving the elements of every outer and inner boundary one position clockwise.

It does not rotate the entire matrix by 90 degrees.

## 3. Why and Purpose

- To understand 2D matrix traversal.
- To learn how to manipulate matrix elements in place.
- To understand boundary-based loops.
- To practice temporary variables and index manipulation.

## 4. How It Works

Use four boundaries:

- `top`: Starting row
- `bottom`: Ending row
- `left`: Starting column
- `right`: Ending column

Rotate each ring in four steps:

1. Move the top row right.
2. Move the right column down.
3. Move the bottom row left.
4. Move the left column up.

After completing one ring, update all four boundaries and process the next inner ring.

## 5. Method 1 – Boundary Traversal (Recommended)

```python
def rotate_matrix(mat):
    if not mat or not mat[0]:
        return mat

    top = 0
    bottom = len(mat) - 1
    left = 0
    right = len(mat[0]) - 1

    while top < bottom and left < right:

        prev = mat[top + 1][left]

        # Move top row right
        for i in range(left, right + 1):
            curr = mat[top][i]
            mat[top][i] = prev
            prev = curr

        top += 1

        # Move right column down
        for i in range(top, bottom + 1):
            curr = mat[i][right]
            mat[i][right] = prev
            prev = curr

        right -= 1

        # Move bottom row left
        for i in range(right, left - 1, -1):
            curr = mat[bottom][i]
            mat[bottom][i] = prev
            prev = curr

        bottom -= 1

        # Move left column up
        for i in range(bottom, top - 1, -1):
            curr = mat[i][left]
            mat[i][left] = prev
            prev = curr

        left += 1

    return mat


matrix = [
    [1,  2,  3,  4],
    [5,  6,  7,  8],
    [9, 10, 11, 12],
    [13,14, 15, 16]
]

result = rotate_matrix(matrix)

for row in result:
    print(row)
```

### Output

```text
[5, 1, 2, 3]
[9, 10, 6, 4]
[13, 11, 7, 8]
[14, 15, 16, 12]
```

## 6. Dry Run

Initial matrix:

```text
 1   2   3   4
 5   6   7   8
 9  10  11  12
13  14  15  16
```

### First iteration – Outer ring

The elements move clockwise:

- Top row: 1, 2, 3, 4
- Right column: 8, 12, 16
- Bottom row: 15, 14, 13
- Left column: 9, 5

After rotation:

```text
 5   1   2   3
 9   6   7   4
13  10  11   8
14  15  16  12
```

### Second iteration – Inner ring

The inner matrix is:

```text
6   7
10 11
```

After rotation:

```text
10   6
11   7
```

Final output:

```text
 5   1   2   3
 9  10   6   4
13  11   7   8
14  15  16  12
```

## 7. Time and Space Complexity

**Time Complexity: O(m × n)**

Every element in the matrix that belongs to a ring is visited once. Therefore, the total work is proportional to the number of matrix elements.

For an n × n matrix, the time complexity is O(n²).

**Auxiliary Space: O(1)**

The algorithm uses only a few temporary variables and modifies the original matrix. It does not create another matrix.

## 8. Important Interview Questions

**Q1. Why do we use four boundaries?**

To identify the current ring and move its elements in four directions.

**Q2. Why do we use `prev` and `curr`?**

To temporarily store values and prevent losing elements while moving them.

**Q3. Why do we update the boundaries?**

After rotating the outer ring, we need to move inside and rotate the next ring.

**Q4. Does this rotate the entire matrix by 90 degrees?**

No. It rotates each ring by one position clockwise.

**Q5. Does this modify the original matrix?**

Yes. It performs the rotation in place.

**Q6. What is the time complexity?**

O(m × n), because each ring element is visited once.

**Q7. What is the auxiliary space complexity?**

O(1), because only a constant number of temporary variables are used.

## 9. Interview Explanation

We need to rotate every ring of a matrix one position clockwise. I use four boundaries: top, bottom, left, and right. First, I rotate the outer ring by moving elements in four directions. I use temporary variables to preserve the elements while moving them. Then I update the boundaries and repeat the same process for the inner rings. This solution takes O(m × n) time and O(1) auxiliary space.

## 10. Summary

- Recommended approach: Boundary traversal.
- Technique: Four boundaries and temporary variables.
- Rotation: One position clockwise for every ring.
- Original matrix: Modified in place.
- Time complexity: O(m × n).
- Auxiliary space complexity: O(1).
- Best interview choice: Method 1 – Boundary traversal.

**Remember:** Ring rotation is different from rotating the entire matrix by 90 degrees.

