### Tags:
#dp #grid
You are given a `rows x cols` matrix `grid` representing a field of cherries where `grid[i][j]` represents the number of cherries that you can collect from the `(i, j)` cell.

You have two robots that can collect cherries for you:

- **Robot #1** is located at the **top-left corner** `(0, 0)`, and
- **Robot #2** is located at the **top-right corner** `(0, cols - 1)`.

Return _the maximum number of cherries collection using both robots by following the rules below_:

- From a cell `(i, j)`, robots can move to cell `(i + 1, j - 1)`, `(i + 1, j)`, or `(i + 1, j + 1)`.
- When any robot passes through a cell, It picks up all cherries, and the cell becomes an empty cell.
- When both robots stay in the same cell, only one takes the cherries.
- Both robots cannot move outside of the grid at any moment.
- Both robots should reach the bottom row in `grid`.

**Example 1:**

![](https://assets.leetcode.com/uploads/2020/04/29/sample_1_1802.png)

```txt
**Input:** grid = [[3,1,1],[2,5,1],[1,5,5],[2,1,1]]
**Output:** 24
**Explanation:** Path of robot #1 and #2 are described in color green and blue respectively.
Cherries taken by Robot #1, (3 + 2 + 5 + 2) = 12.
Cherries taken by Robot #2, (1 + 5 + 5 + 1) = 12.
Total of cherries: 12 + 12 = 24.

```

### Solution
We can have states (i1, j1) and (i2, j2) for the index of both the robots and then we can use simple DP on grids, just making sure that if they both end up on the same square then we'll count the value of that index only once. Now, we can write the function easily.

```cpp[]

class Solution {
    int n, m;
    vector<pair<int, int>> dirs = {{1, -1}, {1, 0}, {1, 1}};
    bool is(int x, int y){
        return x >= 0 && y >= 0 && x < n && y < m;
    }
    int sol(int i1, int j1, int i2, int j2, vector<vector<int>>& matrix, vector<vector<vector<vector<int>>>>& dp){
        if(dp[i1][j1][i2][j2] != -1)return dp[i1][j1][i2][j2];
        int curr = matrix[i1][j1] + matrix[i2][j2];
        if(i1 == i2 && j1 == j2){
            curr = matrix[i1][j1];           
        }
        int ans = 0;
        if(i1 == n-1 && j1 == m-1){
            for(auto& [dx2, dy2]: dirs){
                int x2 = i2 + dx2;
                int y2 = j2 + dy2;
                if(!is(x2, y2))continue;
                ans = max(ans, sol(i1, j1, x2, y2, matrix, dp));
            }
        }else if(i2 == n-1 && j2 == m-1){
            for(auto& [dx1, dy1]: dirs){
                int x1 = i1 + dx1;
                int y1 = j1 + dy1;
                if(!is(x1, y1))continue;
                ans = max(ans, sol(x1, y1, i2, j2, matrix, dp));
            }
        }else{
            for(auto& [dx1, dy1]: dirs){
                int x1 = i1 + dx1;
                int y1 = j1 + dy1;
                if(!is(x1, y1))continue;
                for(auto& [dx2, dy2]: dirs){
                    int x2 = i2 + dx2;
                    int y2 = j2 + dy2;
                    if(!is(x2, y2))continue;
                    ans = max(ans, sol(x1, y1, x2, y2, matrix, dp));
                }
            }
        }
        return dp[i1][j1][i2][j2] = ans + curr;
    }
public:
    int cherryPickup(vector<vector<int>>& matrix) {
        n = matrix.size();
        m = matrix[0].size();
        vector<vector<vector<vector<int>>>> dp(n+1, vector<vector<vector<int>>>(m+1, vector<vector<int>>(n+1, vector<int>(m+1, -1))));
        return sol(0, 0, 0, m-1, matrix, dp);
    }
};
```

Here, as you can see, I had written this complicated maneuver of the robots in the case when one robot is on the last row but other is not, but _this will never happen, as both of the robots must be on the same row since they are starting form top row and every time their row is getting incremented by 1._ Hence, we can optimize the code to remove redundant states and edge-cases.

### Key Observation
Both robots always stay on the **same row**, since every move increases the row by exactly **1**.

---

### Common Mistakes
- Double-counting cherries when `c1 == c2`.
- Forgetting boundary checks for new columns. 
- Using unnecessary **4D DP**.
---

### Optimal Code
```cpp[]
class Solution {
    int n, m;
    vector<pair<int, int>> dirs = {{1, -1}, {1, 0}, {1, 1}};
    bool is(int x, int y){
        return x >= 0 && y >= 0 && x < n && y < m;
    }
    int sol(int i1, int j1, int j2, vector<vector<int>>& matrix, vector<vector<vector<int>>>& dp){
        if(dp[i1][j1][j2] != -1)return dp[i1][j1][j2];
        int i2 = i1;
        int curr = matrix[i1][j1] + matrix[i2][j2];
        if(i1 == i2 && j1 == j2){
            curr = matrix[i1][j1];           
        }
        int ans = 0;
        for(auto& [dx1, dy1]: dirs){
            int x1 = i1 + dx1;
            int y1 = j1 + dy1;
            if(!is(x1, y1))continue;
            for(auto& [dx2, dy2]: dirs){
                int x2 = i2 + dx2;
                int y2 = j2 + dy2;
                if(!is(x2, y2))continue;
                ans = max(ans, sol(x1, y1, y2, matrix, dp));
            }
        }
        return dp[i1][j1][j2] = ans + curr;
    }
public:
    int cherryPickup(vector<vector<int>>& matrix) {
        n = matrix.size();
        m = matrix[0].size();
        vector<vector<vector<int>>> dp(n+1, vector<vector<int>>(m+1, vector<int>(m+1, -1)));
        return sol(0, 0, m-1, matrix, dp);
    }
};
```

