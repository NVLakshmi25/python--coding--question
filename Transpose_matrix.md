1. Problem Statement
Question: Given a matrix, convert its rows into columns and columns into rows.
Input
matrix = [    [1, 2, 3],    [4, 5, 6]]



This is a 2 × 3 matrix (2 rows and 3 columns).
Output
[    [1, 4],    [2, 5],    [3, 6]]



Now it becomes a 3 × 2 matrix (3 rows and 2 columns).
Matrix Transpose
Original
1


2


3


4


5


6



2 rows × 3 columns

Transpose
1


4


2


5


3


6



3 rows × 2 columns



Remember: The first row becomes the first column, the second row becomes the second column, and so on.

2. Definition
Transpose means swapping the rows and columns of a matrix.
3. Why & Purpose?
- To understand 2D lists and matrix indexing.
- To practice nested loops.
- To understand row and column positions.
- It is used in mathematics, data processing, machine learning and image processing.
4. Syntax
transposed[j][i] = matrix[i][j]



Here, we swap the row index i and column index j.

5. Method 1 – Using zip() ⭐ Recommended
Definition
zip() groups elements from different rows based on their positions.

The * operator unpacks the rows, and zip() combines elements from the same column.
Code
matrix = [    [1, 2, 3],    [4, 5, 6]]transposed = [list(row) for row in zip(*matrix)]print(transposed)



Output
[[1, 4], [2, 5], [3, 6]]


Syntax
[list(row) for row in zip(*matrix)]



How?
1. *matrix unpacks the rows.
2. zip() groups elements by column.
3. list(row) converts tuples into lists.
4. List comprehension creates the new matrix.
Dry Run
Original matrix:
[1, 2, 3][4, 5, 6]



After zip(*matrix):
(1, 4)(2, 5)(3, 6)



After converting tuples into lists:
[[1, 4], [2, 5], [3, 6]]



Complexity
- Time: O(rows × columns) – Every matrix element is processed.
- Space: O(rows × columns) – A new transposed matrix is created.

6. Method 2 – Using List Comprehension
Definition
List comprehension is a shorter way to create a list using loops in one line.
Code
matrix = [    [1, 2, 3],    [4, 5, 6]]transposed = [    [matrix[j][i] for j in range(len(matrix))]    for i in range(len(matrix[0]))]print(transposed)



Output
[[1, 4], [2, 5], [3, 6]]


Syntax
[    [matrix[j][i] for j in range(rows)]    for i in range(columns)]



How?
- Outer loop i moves through the original columns.
- Inner loop j moves through the original rows.
- matrix[j][i] accesses an element by swapping indices.
Dry Run
Original:
matrix[0][0] = 1matrix[1][0] = 4



First transposed row:
[ matrix[0][0], matrix[1][0] ][1, 4]



Second transposed row:
[ matrix[0][1], matrix[1][1] ][2, 5]



Third transposed row:
[ matrix[0][2], matrix[1][2] ][3, 6]



Final output:
[[1, 4], [2, 5], [3, 6]]



Complexity
- Time: O(rows × columns) – Accesses each element once.
- Space: O(rows × columns) – Creates a new matrix.

7. Method 3 – Using Nested for Loops ⭐ Best for Interviews
This method helps you understand the actual logic behind matrix transposition.
Code
matrix = [    [1, 2, 3],    [4, 5, 6]]rows = len(matrix)cols = len(matrix[0])transposed = [[0 for _ in range(rows)] for _ in range(cols)]for i in range(rows):    for j in range(cols):        transposed[j][i] = matrix[i][j]print(transposed)



Output
[[1, 4], [2, 5], [3, 6]]


Syntax
transposed[j][i] = matrix[i][j]



How?
1. rows = len(matrix) finds the number of rows.
2. cols = len(matrix[0]) finds the number of columns.
3. Create a new matrix with reversed dimensions.
4. Use nested loops to visit each element.
5. Swap the row and column indices while assigning.
Dry Run
Original matrix:
	Column 0	Column 1	Column 2
Row 0	1	2	3
Row 1	4	5	6

Initially, the new matrix is:
[    [0, 0],    [0, 0],    [0, 0]]



i	j	matrix[i][j]	Assignment	Updated value
0	0	1	transposed[0][0]	1
0	1	2	transposed[1][0]	2
0	2	3	transposed[2][0]	3
1	0	4	transposed[0][1]	4
1	1	5	transposed[1][1]	5
1	2	6	transposed[2][1]	6

Final matrix:
[    [1, 4],    [2, 5],    [3, 6]]



Complexity
- Time: O(rows × columns) – Both loops visit every element once.
- Space: O(rows × columns) – We create another matrix to store the result.
Why this is best for interviews: You demonstrate indexing, nested loops, creating a matrix and swapping positions without depending on built-in shortcuts.

8. Method 4 – In-place Transpose (Square Matrix Only)
Definition
In-place means changing the original matrix without creating another matrix.
Code
matrix = [    [1, 2, 3],    [4, 5, 6],    [7, 8, 9]]n = len(matrix)for i in range(n):    for j in range(i + 1, n):        matrix[i][j], matrix[j][i] = matrix[j][i], matrix[i][j]print(matrix)



Output
[[1, 4, 7], [2, 5, 8], [3, 6, 9]]


How?
We swap elements across the main diagonal.

For example:
matrix[0][1], matrix[1][0] = matrix[1][0], matrix[0][1]



This swaps 2 and 4.
Dry Run
Original:
1 2 3
4 5 6
7 8 9


Swap:
2 ↔ 4
3 ↔ 7
6 ↔ 8


Final:
1 4 7
2 5 8
3 6 9


Complexity
- Time: O(n²) – We swap elements in the upper triangle.
- Space: O(1) – We modify the original matrix without creating another matrix.
When to use: When the matrix is square and you want to save extra memory.

Important: This method doesn't directly work for rectangular matrices because the row and column dimensions are different.

9. Method 5 – Using NumPy .T
Definition
NumPy is a Python library used for numerical calculations and working with arrays.

.T is an attribute that transposes a NumPy array.
Code
import numpy as npmatrix = [    [1, 2, 3],    [4, 5, 6]]np_matrix = np.array(matrix)transposed = np_matrix.Tprint(transposed)



Output
[[1 4]
 [2 5]
 [3 6]]


How?
1. Convert the Python list into a NumPy array.
2. Use .T to swap the axes.
3. Display the transposed array.
Complexity
- Time: Usually O(1) for the transpose operation itself because NumPy generally creates a view by changing array metadata/strides.
- Space: O(1) additional space for the transpose view, excluding the original NumPy array. If you explicitly make a copy, space becomes O(rows × columns).
When to use: Data science, numerical calculations, machine learning, and large matrices.

10. Comparison – Which Method Should You Choose?
Method	Best For	Time Complexity	Extra Space
zip(*matrix)	Simple everyday Python	O(r × c)	O(r × c)
List comprehension	Concise interview solution	O(r × c)	O(r × c)
Nested loops	Beginner logic & interviews	O(r × c)	O(r × c)
In-place transpose	Square matrix, memory saving	O(n²)	O(1)
NumPy .T	Data science & large arrays	Usually O(1) transpose operation	O(1) view

r = rows, c = columns.
Recruiter / Interviewer Point of View
My recommendation is to follow this order in coding interviews:
1. Nested loops: Explain your logic and demonstrate your problem-solving skills.
2. zip(*matrix): Mention the Python shortcut after explaining your logic.
3. In-place transpose: Explain this if the interviewer asks about memory optimization or square matrices.

11. Interviewee Explanation (Natural English)
"First, I find the number of rows and columns in the original matrix. Then I create a new matrix with reversed dimensions. Using nested loops, I visit every element in the original matrix and place it in the new matrix by swapping the row and column indices. Finally, I return the transposed matrix. The time complexity is O(rows × columns), and the space complexity is also O(rows × columns), because I create a new matrix."

Short 20-second answer
"Transpose means converting rows into columns and columns into rows. I use nested loops and swap the row and column indices while assigning elements to a new matrix. The time and space complexity are both O(rows × columns)."


12. Complete README.md File
Copy this into your README.md file for your Python interview preparation.
Transpose a Matrix in Python
1. Problem Statement
Given a matrix, convert its rows into columns and columns into rows.
Input
matrix = [
    [1, 2, 3],
    [4, 5, 6]
]
Output
[
    [1, 4],
    [2, 5],
    [3, 6]
]
The original matrix has 2 rows and 3 columns. After transposing, it has 3 rows and 2 columns.

2. Definition
Transpose means swapping the rows and columns of a matrix.
3. Why?
- To understand 2D lists and matrix indexing.
- To practice nested loops.
- To learn how row and column positions work.
- To solve coding interview problems.
4. Purpose
The purpose is to convert rows into columns and columns into rows.
5. Syntax
transposed[j][i] = matrix[i][j]
Here, we swap the row index i and column index j.

Method 1: Using zip()
Definition
zip() groups elements from different rows based on their positions.
Why?
It is a simple built-in method to transpose a matrix without manually writing nested loops.
Code
matrix = [
    [1, 2, 3],
    [4, 5, 6]
]

transposed = [list(row) for row in zip(*matrix)]

print(transposed)
Output
[[1, 4], [2, 5], [3, 6]]
How?
1. *matrix unpacks the rows.
2. zip() groups elements from the same column.
3. list(row) converts tuples into lists.
4. List comprehension creates the new matrix.
Dry Run
Original:
1 2 3
4 5 6
After zip(*matrix):
(1, 4)
(2, 5)
(3, 6)
After converting to lists:
[[1, 4], [2, 5], [3, 6]]
Complexity
- Time: O(rows × columns)
- Space: O(rows × columns)

Method 2: Using List Comprehension
Definition
List comprehension is a short way to create a list using loops.
Code
matrix = [
    [1, 2, 3],
    [4, 5, 6]
]

transposed = [
    [matrix[j][i] for j in range(len(matrix))]
    for i in range(len(matrix[0]))
]

print(transposed)
Output
[[1, 4], [2, 5], [3, 6]]
Syntax
[
    [matrix[j][i] for j in range(rows)]
    for i in range(columns)
]
How?
- Outer loop moves through the columns.
- Inner loop moves through the rows.
- matrix[j][i] accesses elements using swapped indices.
Dry Run
First row:
[matrix[0][0], matrix[1][0]]
Output:
[1, 4]
Second row:
[matrix[0][1], matrix[1][1]]
Output:
[2, 5]
Third row:
[matrix[0][2], matrix[1][2]]
Output:
[3, 6]
Final result:
[[1, 4], [2, 5], [3, 6]]
Complexity
- Time: O(rows × columns)
- Space: O(rows × columns)

Method 3: Using Nested for Loops
Definition
Nested loops mean using one loop inside another loop.
Why?
This method helps us understand how matrix indexing works.
Code
matrix = [
    [1, 2, 3],
    [4, 5, 6]
]

rows = len(matrix)
cols = len(matrix[0])

transposed = [[0 for _ in range(rows)] for _ in range(cols)]

for i in range(rows):
    for j in range(cols):
        transposed[j][i] = matrix[i][j]

print(transposed)
Output
[[1, 4], [2, 5], [3, 6]]
How?
1. Find the number of rows.
2. Find the number of columns.
3. Create a new matrix with reversed dimensions.
4. Visit every element using nested loops.
5. Swap row and column indices.
6. Return the new matrix.
Dry Run
Original matrix:
	Column 0	Column 1	Column 2
Row 0	1	2	3
Row 1	4	5	6Initially:
transposed = [
    [0, 0],
    [0, 0],
    [0, 0]
]
i	j	Value	Assignment
0	0	1	transposed[0][0] = 1
0	1	2	transposed[1][0] = 2
0	2	3	transposed[2][0] = 3
1	0	4	transposed[0][1] = 4
1	1	5	transposed[1][1] = 5
1	2	6	transposed[2][1] = 6Final matrix:
[
    [1, 4],
    [2, 5],
    [3, 6]
]
Complexity
- Time: O(rows × columns)
- Space: O(rows × columns)

Method 4: In-place Transpose
Definition
In-place means modifying the original matrix without creating a new matrix.
Code
matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]

n = len(matrix)

for i in range(n):
    for j in range(i + 1, n):
        matrix[i][j], matrix[j][i] = matrix[j][i], matrix[i][j]

print(matrix)
Output
[[1, 4, 7], [2, 5, 8], [3, 6, 9]]
How?
We swap the elements above the main diagonal with the corresponding elements below it.

For example:
matrix[0][1], matrix[1][0] = matrix[1][0], matrix[0][1]
This swaps 2 and 4.
Dry Run
Original:
1 2 3
4 5 6
7 8 9
Swaps:
2 ↔ 4
3 ↔ 7
6 ↔ 8
Final:
1 4 7
2 5 8
3 6 9
Complexity
- Time: O(n²)
- Space: O(1)
Note: This method works only for square matrices.

Method 5: Using NumPy .T
Definition
NumPy is a Python library used for numerical calculations and working with arrays.

.T transposes a NumPy array.
Code
import numpy as np

matrix = [
    [1, 2, 3],
    [4, 5, 6]
]

np_matrix = np.array(matrix)

transposed = np_matrix.T

print(transposed)
Output
[[1 4]
 [2 5]
 [3 6]]
How?
1. Convert the list into a NumPy array.
2. Use .T to transpose the array.
3. Print the result.
Complexity
- Time: Usually O(1) for the transpose view operation.
- Space: O(1) additional space for the view.
If you create a copy of the transposed array, the additional space becomes O(rows × columns).

6. Method Comparison
Method	Best For	Time	Space
zip(*matrix)	Simple Python code	O(r × c)	O(r × c)
List comprehension	Concise code	O(r × c)	O(r × c)
Nested loops	Interviews and learning	O(r × c)	O(r × c)
In-place transpose	Square matrices	O(n²)	O(1)
NumPy .T	Large numerical arrays	Usually O(1)	O(1) viewr = rows, c = columns.

7. Interview Recommendation
For coding interviews, I recommend the nested loop method first.

It demonstrates:
- Logical thinking
- Matrix indexing
- Looping
- Creating a new matrix
- Understanding time and space complexity
After explaining your solution, mention that zip(*matrix) provides a shorter Python solution.

8. Interviewee Explanation
"First, I find the number of rows and columns in the original matrix. Then I create a new matrix with reversed dimensions. Using nested loops, I visit every element and place it in the new matrix by swapping the row and column indices. Finally, I return the transposed matrix. The time complexity is O(rows × columns), and the space complexity is also O(rows × columns), because I create a new matrix."
Short Answer
"Transpose means converting rows into columns and columns into rows. I use nested loops and swap the row and column indices while assigning elements to a new matrix."

9. Summary
- Transpose swaps rows and columns.
- zip(*matrix) is the easiest built-in method.
- List comprehension provides a concise solution.
- Nested loops are best for understanding the logic and interviews.
- In-place transpose saves memory but works only for square matrices.
- NumPy .T is useful for numerical and data science applications.
Interview Tip: First understand and explain the nested loop solution. Then learn zip() as a Python shortcut.




Practice explaining the nested-loop dry run aloud in 30 seconds; it will help you answer matrix questions confidently in interviews.