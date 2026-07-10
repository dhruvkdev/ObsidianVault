[TUF+](https://takeuforward.org/plus/dsa/problems/number-of-islands-ii?subject=dsa&approach=bfs)

#### Tags: #dsu #graph #dynamic-connectivity

Given n, m denoting the row and column of the 2D matrix, and an array A of size k denoting the number of operations. Matrix elements are 0 if there is water or 1 if there is land. Originally, the 2D matrix is all 0 which means there is no land in the matrix.

  

The array has **k** operator(s) and each operator has two integers A[i][0], A[i][1] means that you can change the cell `matrix[A[i][0]][A[i][1]]` from sea to island. Return how many **islands** are there in the matrix after each operation.

  

The directions to check for the island are up, down, right, left. The answer array will be of size k.

```txt
Example 1

Input: n = 4, m = 5, k = 4, A = [[1,1],[0,1],[3,3],[3,4]] 

Output: [1, 1, 2, 2]

Explanation: following illustration is the representation of the operation:
```

![](https://static.takeuforward.org/content/ProblemSetter-LfUoJCTR)

### Idea 
This is a really nice problem. The main idea to solve this problem is to observe how are number of components changing overtime. Let's say all the valid neighbors are in different components then by making the current row, column `1` we are decreasing the number of components to `1` in total, if there are no valid neighbors, we are increasing the number of components. If you observe carefully then it is fairly simple to find out the number of different components in the neighbor. 


## Solution

Maintain the number of connected components (islands) as land is added.

For every new land cell:

- Initially, it forms a new component.
  ```cpp
  components++;
  ```
- Find the **distinct DSU roots** among its valid land neighbors.
- Union the current cell with each neighboring component.
- If there are `k` distinct neighboring components, they merge into one.
  ```cpp
  components -= k;
  ```

Hence,

> **components = components + 1 - (number of distinct neighboring components)**

The only subtlety is counting **distinct components**, not neighboring cells. Multiple neighbors may already belong to the same island, so store their roots in a `set`.

### Code
```cpp[]
class dsu{
public:
    vector<int>par, sz;
    dsu(int n){
        par.resize(n);
        sz.assign(n, 1);
        for(int i=0; i<n; i++)par[i] = i;
    }
    int find(int u){
        if(par[u] == u)return u;
        return par[u] = find(par[u]);
    }
    void unite(int u, int v){
        u = find(u);
        v = find(v);
        if(u == v)return;
        if(sz[u] < sz[v])swap(u, v);
        par[v] = u;
        sz[u] += sz[v];
    }
};
class Solution{
public:
    vector<int> numOfIslands(int n, int m, vector<vector<int>> &A){
        int sz = A.size();
        dsu d(sz);
        vector<pair<int, int>> directions = {{-1, 0}, {1, 0}, {0, -1}, {0, 1}};
        auto isPossible = [&](int x, int y)->bool{
            return x >= 0 && y >= 0 && x < n && y < m;
        };
        map<pair<int, int>, int>islands;
        vector<int> ans(sz);
        int components = 0;
        for(int i=0; i<sz; i++){
            if(islands.find({A[i][0], A[i][1]}) != islands.end()){
                ans[i] = ans[islands[{A[i][0], A[i][1]}]];
                continue;
            }
            components++;
            unordered_set<int>st;
            for(auto& [dx, dy]: directions){
                int x = A[i][0] + dx;
                int y = A[i][1] + dy;
                if(!isPossible(x, y) || islands.find({x, y}) == islands.end())continue;
                st.insert(d.find(islands[{x, y}]));
                d.unite(islands[{x, y}], i);
            }
            components -= st.size();
            islands[make_pair(A[i][0], A[i][1])] = i;
            ans[i] = components;
        }
        return ans;
    }
};
```
## Implementation Notes

- Use the operation index as the DSU node.
- `map<pair<int,int>, int>` maps a land cell to its DSU index.
- We can surely use `unordered_map<>` with `custom hash` to reduce time complexity.
- Ignore duplicate operations (cell already marked as land).

## Complexity

- **Time:** `O(k α(k))`
- **Space:** `O(k)`

where `k` is the number of operations.