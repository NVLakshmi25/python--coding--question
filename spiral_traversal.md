Spiral Matrix Traversal in Python
1. Problem Statement
Question: Given a matrix, print or return all elements in spiral order.

Spiral order means traversing the matrix in this direction:
1. Left to Right → Top row
2. Top to Bottom → Right column
3. Right to Left → Bottom row
4. Bottom to Top → Left column
5. Repeat the same process for the inner elements.
Example 1
Input:
matrix = [    [1, 2, 3],    [4, 5, 6],    [7, 8, 9]]



Output:
[1, 2, 3, 6, 9, 8, 7, 4, 5]


Visual Understanding
Spiral traversal direction
1
Start

2
→

3
↓

4
↑

5
Last

6
↓

7
↑

8
←

9
←


Traversal order: 1 → 2 → 3 → 6 → 9 → 8 → 7 → 4 → 5
2. Definition
Spiral traversal means visiting every element of a matrix in a clockwise spiral pattern, starting from the top-left corner.
3. Why & Purpose?
- To understand 2D arrays and matrix traversal.
- To practice nested loops and boundary conditions.
- To improve problem-solving skills.
- It is useful in matrix processing, image processing and coding interviews.
4. Important Terms
Term	Meaning
top	First available row
bottom	Last available row
left	First available column
right	Last available column
result	Stores visited elements


5. Method 1 – Boundary Shrinking ⭐ Recommended
Best for coding interviews
Definition
Boundary shrinking means traversing the outer boundary of a matrix and moving the boundaries inward after each traversal.
Why do we use it?
- No need for a visited set.
- Does not modify the original matrix.
- Uses constant auxiliary space apart from the output.
- Works with square and rectangular matrices.
Code
def spiral_order(matrix):    result = []    top = 0    bottom = len(matrix) - 1    left = 0    right = len(matrix[0]) - 1    while top <= bottom and left <= right:        # 1. Left to Right        for col in range(left, right + 1):            result.append(matrix[top][col])        top += 1        # 2. Top to Bottom        for row in range(top, bottom + 1):            result.append(matrix[row][right])        right -= 1        # 3. Right to Left        if top <= bottom:            for col in range(right, left - 1, -1):                result.append(matrix[bottom][col])            bottom -= 1        # 4. Bottom to Top        if left <= right:            for row in range(bottom, top - 1, -1):                result.append(matrix[row][left])            left += 1    return resultmatrix = [    [1, 2, 3],    [4, 5, 6],    [7, 8, 9]]print(spiral_order(matrix))



Output
[1, 2, 3, 6, 9, 8, 7, 4, 5]


Syntax
while top <= bottom and left <= right:



This condition checks whether there are still elements available to visit.
How does it work?
1. Traverse the top row from left to right.
2. Increase top because that row is completed.
3. Traverse the right column from top to bottom.
4. Decrease right because that column is completed.
5. Traverse the bottom row from right to left.
6. Decrease bottom.
7. Traverse the left column from bottom to top.
8. Increase left.
9. Repeat until all boundaries cross.

6. Dry Run – Boundary Shrinking
Input:
matrix = [    [1, 2, 3],    [4, 5, 6],    [7, 8, 9]]



Initially:
top = 0bottom = 2left = 0right = 2result = []



Step-by-step tracing
Step	Direction	Elements added	Result
1	Left → Right	1, 2, 3	[1, 2, 3]
2	Top → Bottom	6, 9	[1, 2, 3, 6, 9]
3	Right → Left	8, 7	[1, 2, 3, 6, 9, 8, 7]
4	Bottom → Top	4	[1, 2, 3, 6, 9, 8, 7, 4]

Now the boundaries move inward:
top = 1bottom = 1left = 1right = 1



Only the middle element remains:
matrix[1][1] = 5



Final output:
[1, 2, 3, 6, 9, 8, 7, 4, 5]



Why do we use if conditions?
if top <= bottom:



Checks whether the bottom row is still available.
if left <= right:



Checks whether the left column is still available.

These conditions prevent duplicate elements when processing a single remaining row or column.
Complexity
- Time: O(m × n) – Every element is visited exactly once.
- Auxiliary space: O(1) – Only four boundary variables are used, excluding the output list.
- Output space: O(m × n) – We store all matrix elements in the result.

7. Method 2 – Direction Simulation (Visited Matrix)
Definition
Direction simulation means moving through the matrix like walking through a path and changing direction whenever we reach a boundary or an already visited cell.
Why?
It is useful for understanding movement and direction changes in a matrix.
Code
def spiral_order(matrix):    rows, cols = len(matrix), len(matrix[0])    visited = set()    directions = [        (0, 1),   # Right        (1, 0),   # Down        (0, -1),  # Left        (-1, 0)   # Up    ]    r, c = 0, 0    direction = 0    result = []    for _ in range(rows * cols):        result.append(matrix[r][c])        visited.add((r, c))        nr = r + directions[direction][0]        nc = c + directions[direction][1]        if not (0 <= nr < rows and                0 <= nc < cols and                (nr, nc) not in visited):            direction = (direction + 1) % 4        r += directions[direction][0]        c += directions[direction][1]    return resultmatrix = [    [1, 2, 3],    [4, 5, 6],    [7, 8, 9]]print(spiral_order(matrix))



Output
[1, 2, 3, 6, 9, 8, 7, 4, 5]


How?
- Start from position (0, 0).
- Move right, down, left and up.
- Store visited positions in a set.
- Change direction when the next position is invalid or already visited.
- Continue until all elements are visited.
Dry Run
Position	Value	Direction
(0, 0)	1	Right
(0, 1)	2	Right
(0, 2)	3	Down
(1, 2)	6	Down
(2, 2)	9	Left
(2, 1)	8	Left
(2, 0)	7	Up
(1, 0)	4	Up
(1, 1)	5	Finished

Complexity
- Time: O(m × n) – Every cell is visited once.
- Auxiliary space: O(m × n) – The visited set stores cell coordinates.
- Output space: O(m × n) – Stores the answer.

8. Method 3 – Pop and Rotate
Definition
This method repeatedly removes the first row and rotates the remaining matrix to get the next row to traverse.
Code
def spiral_order(matrix):    result = []    while matrix:        result += matrix.pop(0)        matrix = list(zip(*matrix))[::-1]    return resultmatrix = [    [1, 2, 3],    [4, 5, 6],    [7, 8, 9]]print(spiral_order(matrix))



Output
[1, 2, 3, 6, 9, 8, 7, 4, 5]


Dry Run
Initially:
[    [1, 2, 3],    [4, 5, 6],    [7, 8, 9]]



Step 1: Remove the first row.
result = [1, 2, 3]



Step 2: Rotate the remaining matrix.
[    [8, 5, 4],    [9, 6, 7]]



Step 3: Remove the first row.
result = [1, 2, 3, 8, 5, 4]



Continue until the matrix becomes empty.

Final output:
[1, 2, 3, 6, 9, 8, 7, 4, 5]



Important: This code modifies the original matrix. Use a copy if you need to preserve it.
Complexity
- Time: Up to O(m × n × min(m, n)) due to repeated rotations and list operations.
- Space: Additional matrix storage is required during rotation.
When? Useful as a short Python trick, but not my first choice for interviews.

9. Method 4 – Recursive Layer Peeling
Definition
Recursion means a function calls itself to solve a smaller version of the same problem.

Here, we process the outer layer and then recursively process the inner matrix.
Code
def spiral_order(matrix, top, bottom, left, right):    if top > bottom or left > right:        return []    result = []    # Top row    for col in range(left, right + 1):        result.append(matrix[top][col])    # Right column    for row in range(top + 1, bottom + 1):        result.append(matrix[row][right])    # Bottom row    if top < bottom:        for col in range(right - 1, left - 1, -1):            result.append(matrix[bottom][col])    # Left column    if left < right:        for row in range(bottom - 1, top, -1):            result.append(matrix[row][left])    return result + spiral_order(        matrix,        top + 1,        bottom - 1,        left + 1,        right - 1    )matrix = [    [1, 2, 3],    [4, 5, 6],    [7, 8, 9]]print(spiral_order(matrix, 0, 2, 0, 2))



Output
[1, 2, 3, 6, 9, 8, 7, 4, 5]


How?
1. Process the outer boundary.
2. Increase top and left.
3. Decrease bottom and right.
4. Call the same function for the inner matrix.
5. Stop when the boundaries cross.
Complexity
- Time: O(m × n) – Every element is processed once.
- Auxiliary space: O(min(m, n)) recursion stack in a rectangular matrix, plus output storage of O(m × n).
When? Useful for understanding recursion, but iterative boundary traversal is simpler for interviews.

10. Method Comparison
Method	Best For	Time Complexity	Auxiliary Space
Boundary shrinking	Coding interviews	O(m × n)	O(1)
Direction simulation	Understanding movement	O(m × n)	O(m × n)
Pop and rotate	Short Python code	Up to O(m × n × min(m,n))	O(m × n)
Recursion	Learning recursion	O(m × n) traversal, with extra concatenation overhead	O(min(m,n)) stack

Output storage of O(m × n) is excluded from auxiliary space.
11. Which Method Should You Choose? (Recruiter Point of View)
My first recommendation
Boundary Shrinking

Why?
- Demonstrates logical thinking.
- Uses four simple boundary variables.
- No visited set is required.
- Works for rectangular and square matrices.
- Has O(m × n) time complexity and O(1) auxiliary space.

My learning order
1. Nested loops and boundary shrinking.
2. Direction simulation.
3. Recursive approach.
4. Pop and rotate as an additional Python technique.

An interviewer may ask you to explain:
- Why do we use four boundaries?
- Why do we update top, bottom, left, and right?
- Why are if conditions necessary?
- How do you prevent duplicate elements?
- What is the time and space complexity?
- Does your solution work for rectangular matrices?

12. Interviewee Explanation (Natural English)
Main interview answer (30–40 seconds)
"First, I initialize four boundaries: top, bottom, left and right. Then I traverse the top row from left to right and move the top boundary inward. Next, I traverse the right column from top to bottom and decrease the right boundary. I repeat the same process for the bottom row and left column. I use conditions to avoid duplicate elements. Finally, I return the result. The time complexity is O(m × n), and the auxiliary space complexity is O(1), excluding the output list."

Short answer (15 seconds)
"I use boundary traversal to print the matrix in clockwise spiral order. I maintain four boundaries and shrink them after visiting each side until all elements are traversed."


13. Important Edge Cases
Case 1: Single row
matrix = [[1, 2, 3, 4]]



Output:
[1, 2, 3, 4]


Case 2: Single column
matrix = [    [1],    [2],    [3]]



Output:
[1, 2, 3]


Case 3: Rectangular matrix
matrix = [    [1, 2, 3, 4],    [5, 6, 7, 8]]



Output:
[1, 2, 3, 4, 8, 7, 6, 5]


Case 4: Empty matrix
matrix = []



Expected output:
[]


Add this at the beginning of the boundary method:
if not matrix or not matrix[0]:    return []



This prevents errors when the matrix is empty.

14. Complete README.md File
Copy this entire content into your README.md file.
Spiral Matrix Traversal in Python
1. Problem Statement
Given a matrix, return all its elements in clockwise spiral order.
Input
matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]
Output
[1, 2, 3, 6, 9, 8, 7, 4, 5]
Traversal Direction
1. Left to Right
2. Top to Bottom
3. Right to Left
4. Bottom to Top
5. Repeat for the remaining inner elements.

2. Definition
Spiral traversal means visiting every element of a matrix in a clockwise spiral pattern, starting from the top-left corner.
3. Why?
- To understand 2D matrix traversal.
- To practice nested loops and conditions.
- To improve logical thinking.
- To solve coding interview problems.
4. Purpose
The purpose is to visit all matrix elements in clockwise spiral order without missing or repeating any element.
5. Important Variables
Variable	Meaning
top	First available row
bottom	Last available row
left	First available column
right	Last available column
result	Stores traversed elements
Method 1: Boundary Shrinking
Definition
Boundary shrinking means traversing the outer boundary of a matrix and moving the boundaries inward after each traversal.
Code
def spiral_order(matrix):

    if not matrix or not matrix[0]:
        return []

    result = []

    top = 0
    bottom = len(matrix) - 1
    left = 0
    right = len(matrix[0]) - 1

    while top <= bottom and left <= right:

        # Left to Right
        for col in range(left, right + 1):
            result.append(matrix[top][col])
        top += 1

        # Top to Bottom
        for row in range(top, bottom + 1):
            result.append(matrix[row][right])
        right -= 1

        # Right to Left
        if top <= bottom:
            for col in range(right, left - 1, -1):
                result.append(matrix[bottom][col])
            bottom -= 1

        # Bottom to Top
        if left <= right:
            for row in range(bottom, top - 1, -1):
                result.append(matrix[row][left])
            left += 1

    return result


matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]

print(spiral_order(matrix))
Output
[1, 2, 3, 6, 9, 8, 7, 4, 5]
How?
1. Traverse the top row from left to right.
2. Increase the top boundary.
3. Traverse the right column from top to bottom.
4. Decrease the right boundary.
5. Traverse the bottom row from right to left.
6. Decrease the bottom boundary.
7. Traverse the left column from bottom to top.
8. Increase the left boundary.
9. Repeat until all elements are visited.
Dry Run
Input:
[
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]
Initially:
top = 0
bottom = 2
left = 0
right = 2

result = []
Step	Direction	Elements
1	Left to Right	1, 2, 3
2	Top to Bottom	6, 9
3	Right to Left	8, 7
4	Bottom to Top	4
5	Inner element	5Final result:
[1, 2, 3, 6, 9, 8, 7, 4, 5]
Why do we use if conditions?
if top <= bottom:
Checks whether the bottom row is still available.
if left <= right:
Checks whether the left column is still available.

These conditions prevent duplicate elements.
Complexity
- Time: O(m × n) – Every element is visited exactly once.
- Auxiliary Space: O(1) – Only boundary variables are used, excluding output.
- Output Space: O(m × n) – Stores all elements in the result list.

Method 2: Direction Simulation
Definition
Direction simulation means moving through the matrix in four directions and changing direction when we reach a boundary or an already visited cell.
Code
def spiral_order(matrix):

    if not matrix or not matrix[0]:
        return []

    rows, cols = len(matrix), len(matrix[0])

    visited = set()

    directions = [
        (0, 1),   # Right
        (1, 0),   # Down
        (0, -1),  # Left
        (-1, 0)   # Up
    ]

    r, c = 0, 0
    direction = 0
    result = []

    for _ in range(rows * cols):

        result.append(matrix[r][c])
        visited.add((r, c))

        nr = r + directions[direction][0]
        nc = c + directions[direction][1]

        if not (0 <= nr < rows and
                0 <= nc < cols and
                (nr, nc) not in visited):

            direction = (direction + 1) % 4

        r += directions[direction][0]
        c += directions[direction][1]

    return result


matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]

print(spiral_order(matrix))
Output
[1, 2, 3, 6, 9, 8, 7, 4, 5]
How?
- Start from the top-left position.
- Move right, down, left and up.
- Store visited positions in a set.
- Change direction when the next position is invalid or already visited.
- Continue until all elements are visited.
Dry Run
Position	Value	Direction
(0, 0)	1	Right
(0, 1)	2	Right
(0, 2)	3	Down
(1, 2)	6	Down
(2, 2)	9	Left
(2, 1)	8	Left
(2, 0)	7	Up
(1, 0)	4	Up
(1, 1)	5	FinishedComplexity
- Time: O(m × n)
- Auxiliary Space: O(m × n) – Visited set stores coordinates.
- Output Space: O(m × n)

Method 3: Pop and Rotate
Definition
This method removes the first row and rotates the remaining matrix repeatedly.
Code
def spiral_order(matrix):

    result = []

    while matrix:
        result += matrix.pop(0)
        matrix = list(zip(*matrix))[::-1]

    return result


matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]

print(spiral_order(matrix))
Output
[1, 2, 3, 6, 9, 8, 7, 4, 5]
How?
1. Remove the first row.
2. Rotate the remaining matrix using zip().
3. Repeat until the matrix becomes empty.
Dry Run
Initially:
[
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]
After removing the first row:
result = [1, 2, 3]
After rotation:
[
    [6, 9],
    [5, 8],
    [4, 7]
]
Continue removing rows and rotating.

Final output:
[1, 2, 3, 6, 9, 8, 7, 4, 5]
Note: This method modifies the input matrix.
Complexity
- Time: Up to O(m × n × min(m, n)).
- Auxiliary Space: O(m × n) for the rotated matrices.
- Output Space: O(m × n).

Method 4: Recursive Layer Peeling
Definition
Recursion means a function calls itself to solve a smaller version of the same problem.

Here, we process the outer boundary and recursively process the inner matrix.
Code
def spiral_order(matrix, top, bottom, left, right):

    if top > bottom or left > right:
        return []

    result = []

    # Top row
    for col in range(left, right + 1):
        result.append(matrix[top][col])

    # Right column
    for row in range(top + 1, bottom + 1):
        result.append(matrix[row][right])

    # Bottom row
    if top < bottom:
        for col in range(right - 1, left - 1, -1):
            result.append(matrix[bottom][col])

    # Left column
    if left < right:
        for row in range(bottom - 1, top, -1):
            result.append(matrix[row][left])

    return result + spiral_order(
        matrix,
        top + 1,
        bottom - 1,
        left + 1,
        right - 1
    )


matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]

print(spiral_order(matrix, 0, 2, 0, 2))
Output
[1, 2, 3, 6, 9, 8, 7, 4, 5]
How?
1. Process the outer boundary.
2. Move all boundaries inward.
3. Call the same function for the inner matrix.
4. Stop when the boundaries cross.
Complexity
- Time: O(m × n) for traversal, with additional list-concatenation overhead.
- Auxiliary Space: O(min(m, n)) recursion stack.
- Output Space: O(m × n).

6. Method Comparison
Method	Best For	Time	Auxiliary Space
Boundary shrinking	Interviews	O(m × n)	O(1)
Direction simulation	Understanding movement	O(m × n)	O(m × n)
Pop and rotate	Python shortcuts	Up to O(m × n × min(m,n))	O(m × n)
Recursion	Learning recursion	O(m × n) traversal + concatenation	O(min(m,n)) stackNote: Output storage is excluded from auxiliary space.

7. Interview Recommendation
My recommended method is Boundary Shrinking.

Why?
- Easy to understand and explain.
- No visited set required.
- Does not modify the original matrix.
- Works for square and rectangular matrices.
- O(m × n) time complexity.
- O(1) auxiliary space, excluding output.

8. Interviewee Explanation
"First, I initialize four boundaries: top, bottom, left and right. Then I traverse the top row from left to right and move the top boundary inward. Next, I traverse the right column from top to bottom and decrease the right boundary. I repeat the same process for the bottom row and left column. I use conditions to avoid duplicate elements. Finally, I return the result. The time complexity is O(m × n), and the auxiliary space complexity is O(1), excluding the output list."

9. Edge Cases
Single Row
matrix = [[1, 2, 3, 4]]
Output:
[1, 2, 3, 4]
Single Column
matrix = [[1], [2], [3]]
Output:
[1, 2, 3]
Rectangular Matrix
matrix = [
    [1, 2, 3, 4],
    [5, 6, 7, 8]
]
Output:
[1, 2, 3, 4, 8, 7, 6, 5]
Empty Matrix
matrix = []

print(spiral_order(matrix))
Output:
[]

10. Summary
- Spiral traversal visits matrix elements in clockwise order.
- Boundary shrinking uses four boundaries.
- Direction simulation uses a visited set.
- Pop and rotate is a short Python technique.
- Recursion processes the matrix layer by layer.
- Boundary shrinking is the recommended interview solution.
Remember: Understand the boundary approach first. Practice the dry run and explain why each boundary changes after completing a side.




15. Test Your Interview Understanding
Try answering these three questions without looking at the explanation.
Mini Interview Assessment
0/3 answered

1. Why do we use four boundaries in spiral traversal?

To sort the matrix

To track the remaining rows and columns

To reverse the matrix



2. Why do we use `if top <= bottom`?

To prevent duplicate traversal of the bottom row

To sort the rows

To increase the number of columns



3. What is the time complexity of boundary shrinking?

O(n²) for every matrix

O(log n)

O(m × n)


Submit answers
My advice: For your Python fresher interviews, master these three problems in sequence: matrix transpose → spiral traversal → rotate matrix. They build on the same 2D-list indexing and boundary concepts.