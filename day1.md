### 🚀 Day 2 of CP Grind (Striver’s 191 Sheet)

**Problem:** [Set Matrix Zeroes](https://leetcode.com/problems/set-matrix-zeroes/)

📌 Task: If an element is `0`, set its entire row & column to `0` (in-place).  
🎯 Goal: From brute force → optimal.

---

#### 🔹 Brute Force (1)

- **Time:** `O(m*n + len(zerosAt)*(m+n))`
- **Space:** `O(len(zerosAt))`

```python
class Solution:
    def setZeroes(self, matrix: List[List[int]]) -> None:
        rowLen, colLen = len(matrix), len(matrix[0])
        zerosAt = [(i, j) for i in range(rowLen) for j in range(colLen) if matrix[i][j] == 0]

        for x, y in zerosAt:
            for j in range(colLen): matrix[x][j] = 0
            for i in range(rowLen): matrix[i][y] = 0
```

---

#### 🔹 Brute Force (2)

- **Time:** `O(m*n*(m+n))`
- **Space:** `O(m*n)`

```python
class Solution:
    def setZeroes(self, matrix: List[List[int]]) -> None:
        rowLen, colLen = len(matrix), len(matrix[0])
        copy = [row[:] for row in matrix]

        for i in range(rowLen):
            for j in range(colLen):
                if copy[i][j] == 0:
                    for jj in range(colLen): matrix[i][jj] = 0
                    for ii in range(rowLen): matrix[ii][j] = 0
```

---

#### 🔹 Optimal Approach

- **Time:** `O(m*n)`
- **Space:** `O(1)` (using 1st row & col as markers)

```python
class Solution:
    def setZeroes(self, matrix: List[List[int]]) -> None:
        rowLen, colLen = len(matrix), len(matrix[0])
        first_row_zero = any(matrix[0][j] == 0 for j in range(colLen))
        first_col_zero = any(matrix[i][0] == 0 for i in range(rowLen))

        for i in range(1, rowLen):
            for j in range(1, colLen):
                if matrix[i][j] == 0:
                    matrix[i][0] = matrix[0][j] = 0

        for i in range(1, rowLen):
            for j in range(1, colLen):
                if matrix[i][0] == 0 or matrix[0][j] == 0:
                    matrix[i][j] = 0

        if first_row_zero:
            for j in range(colLen): matrix[0][j] = 0
        if first_col_zero:
            for i in range(rowLen): matrix[i][0] = 0
```

---

💡 **Key takeaway:** Use the **first row & column as markers** → save space, keep it optimal.
