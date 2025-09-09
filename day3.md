### 🚀 Day 3 of CP Grind (Striver’s 191 Sheet)

**Problem:** [Pascal’s Triangle](https://leetcode.com/problems/pascals-triangle/)

📌 Task: Given `n` → generate first `n` rows of Pascal’s Triangle.  
🎯 Goal: Return list of lists representing the triangle.

---

#### 🔹 Approaches  
- **Time:** `O(n^2)`  
- **Space:** `O(n^2)`  
(Both brute force ways are effectively optimal.)

```python
# Brute Force (1)
class Solution:
    def generate(self, n: int) -> List[List[int]]:
        if n == 1:
            return [[1]]
        if n == 2:
            return [[1], [1, 1]]
        else:
            ans = [[1], [1, 1]]
            for i in range(2, n):
                sub_ans = [1]
                for j in range(i - 1):
                    prev = ans[i - 1][j]
                    cur = ans[i - 1][j + 1]
                    sub_ans.append(prev + cur)
                sub_ans.append(1)
                ans.append(sub_ans)
            return ans

# Brute Force (2) - cleaner
class Solution:
    def generate(self, n: int) -> List[List[int]]:
        ans = [[1]]
        for i in range(1, n):
            sub_ans = [1]
            for j in range(i - 1):
                prev = ans[i - 1][j]
                cur = ans[i - 1][j + 1]
                sub_ans.append(prev + cur)
            sub_ans.append(1)
            ans.append(sub_ans)
        return ans
