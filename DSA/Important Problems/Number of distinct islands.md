[TUF+](https://takeuforward.org/plus/dsa/problems/number-of-distinct-islands?subject=dsa&approach=optimal)
[[Graphs]]

## Tags
#graphs #dfs 

You are given a 2D matrix grid of size N × M, where each cell contains either 0 or 1. Find the **number** of **distinct islands** where a group of connected 1s (horizontally or vertically) forms an island. Two islands are considered to be same if and only if one island is equal to another (not rotated or reflected).

Example 1

**Input:** grid = {[1, 1, 0, 0, 0], [1, 1, 0, 0, 0], [0, 0, 0, 1, 1],[0, 0, 0, 1, 1]}

**Output:** 1

**Explanation:**

![](https://static.takeuforward.org/content/ProblemSetter-uZ6QFTmg)

  
Same colored islands are equal. We have 2 equal islands, so we have only 1 distinct island.

Constraints

-   1 <= N, M <= 500
-   grid(i)(j) == 0 or 1

## Solution Idea:
The whole problem is to identify and match the shapes..
To solve this problem we can introduce the string which stores the path traversed for that particular island. 
There is just one more thing to take care of with this approach. We need to store when did the dfs backtracked as well, because if there are two exact same shapes, and we are traversing from left to right in every case, dfs will be exact same in both the cases.

### Why is Backtracking Necessary?

If we only record the forward movements,

```
U D L R
```

then different island shapes can generate the **same traversal string**.

This happens because a DFS traversal only records the preorder traversal of the recursion tree.

Adding a special character (`'B'`) whenever recursion returns records the complete DFS tree structure.

This makes the serialization unique.

Pseudo:

```
move to child
DFS(child)
append 'B'
```

Think of `'B'` as a closing bracket for recursion.

## Code
```cpp[]
class Solution{
    int n, m;
    vector<pair<int, int>> all = {{-1, 0}, {1, 0}, {0, -1}, {0, 1}};
    string dirs = "UDLR";
    bool is(int x, int y){
        return x >= 0 && y >= 0 && x<n && y<m;
    }
    void dfs(int i, int j, vector<vector<int>>& grid, vector<vector<bool>>& vis, string& s){
        vis[i][j] = 1;
        for(int idx=0; idx<4; idx++){
            int x = i+all[idx].first;
            int y = j+all[idx].second;
            if(!is(x, y) || grid[x][y] == 0 || vis[x][y])continue;
            s += dirs[idx];
            dfs(x, y, grid, vis, s);
            s += 'B'; 
        }
    }
public:
    int countDistinctIslands(vector<vector<int>> &grid){
        n = grid.size();
        m = grid[0].size();
        vector<vector<bool>> vis(n, vector<bool>(m, false));
        unordered_set<string>st;
        for(int i=0; i<n; i++){
            for(int j=0; j<m; j++){
                if(grid[i][j] == 0 || vis[i][j])continue;
                string curr = "";
                dfs(i, j, grid, vis, curr);
                // cout<<i<<" "<<j<<" "<<curr<<"\n";
                st.insert(curr);
            }
        }
        // for(auto& i: st)cout<<i<<" ";
        return st.size();
    }
};

```

