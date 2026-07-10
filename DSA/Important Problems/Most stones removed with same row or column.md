[TUF+](https://takeuforward.org/plus/dsa/problems/most-stones-removed-with-same-row-or-column?subject=dsa&approach=bfs)

#### Tags
#dsu #graph 

On a 2D plane, we place `n` stones at some integer coordinate points. Each coordinate point may have at most one stone.

A stone can be removed if it shares either **the same row or the same column** as another stone that has not been removed.

Given an array `stones` of length `n` where `stones[i] = [xi, yi]` represents the location of the `ith` stone, return _the largest possible number of stones that can be removed_.

```txt
**Example 1:**

**Input:** stones = [[0,0],[0,1],[1,0],[1,2],[2,1],[2,2]]
**Output:** 5
**Explanation:** One way to remove 5 stones is as follows:
1. Remove stone [2,2] because it shares the same row as [2,1].
2. Remove stone [2,1] because it shares the same column as [0,1].
3. Remove stone [1,2] because it shares the same row as [1,0].
4. Remove stone [1,0] because it shares the same column as [0,0].
5. Remove stone [0,1] because it shares the same row as [0,0].
Stone [0,0] cannot be removed since it does not share a row/column with another stone still on the plane.
```

## Key Observation

Instead of thinking about **removing stones**, think about **groups of connected stones**

Two stones belong to the same group if they are connected directly or indirectly through the same row or column.

For a connected component with `k` stones:

- We can remove `k - 1` stones.
- One stone must remain because the last stone will have no other stone in its row or column.

So,

> **Each connected component leaves exactly one stone.**

Therefore,

```text
Stones Left = Number of Connected Components

Stones Removed = Total Stones - Connected Components
```

---

## DSU Trick

Instead of making every **stone** a DSU node, make every **row** and every **column** a DSU node.

Each stone simply connects its row and column.

For a stone `(r, c)`,

```text
row r  --------  column c
```

If multiple stones share a row or column, these row/column nodes automatically become part of the same connected component.

---

## Implementation

Rows and columns must have different DSU indices.

Let

```cpp
offset = maxRow + 1;
```

Then map them as

```text
Row r      -> r
Column c   -> c + offset
```

For every stone,

```cpp
dsu.unite(row, col + offset);
```

---

## Counting Components

Only count the rows and columns that actually appear in the input.

```cpp
unordered_set<int> comp;

for (auto &stone : stones) {
    comp.insert(dsu.find(stone[0]));
    comp.insert(dsu.find(stone[1] + offset));
}
```

Answer:

```cpp
stones.size() - comp.size();
```

---

## Important

The DSU size **cannot** be `2 * n`.

`n` is the number of stones, **not** the maximum row or column.

Correct:

```cpp
maxRow = maximum row index
maxCol = maximum column index

offset = maxRow + 1

DSU size = offset + maxCol + 1
```

Otherwise, row/column indices can go out of bounds.

---

## Complexity

- **Time:** `O(n α(n))`
- **Space:** `O(maxRow + maxCol)`

---
### Code
```cpp[]
class DisjointSet {
public:
    /* To store the ranks, parents and 
    sizes of different set of vertices */
    vector<int> rank, parent, size;

    // Constructor
    DisjointSet(int n) {
        rank.resize(n + 1, 0);
        parent.resize(n + 1);
        size.resize(n + 1);
        for (int i = 0; i <= n; i++) {
            parent[i] = i;
            size[i] = 1;
        }
    }
    
    // Function to find ultimate parent
    int findUPar(int node) {
        if (node == parent[node])
            return node;
        return parent[node] = findUPar(parent[node]);
    }
    
    // Function to implement union by size
    void unionBySize(int u, int v) {
        int ulp_u = findUPar(u);
        int ulp_v = findUPar(v);
        if (ulp_u == ulp_v) return;
        if (size[ulp_u] < size[ulp_v]) {
            parent[ulp_u] = ulp_v;
            size[ulp_v] += size[ulp_u];
        }
        else {
            parent[ulp_v] = ulp_u;
            size[ulp_u] += size[ulp_v];
        }
    }
};

// Solution class
class Solution{
public:

    // Function to remove maximum stones 
    int maxRemove(vector<vector<int>>& stones, int n) {
        
        /* To store the maximum row 
        and column having a stone */
        int maxRow = 0;
        int maxCol = 0;
        
        // Iterate on all the nodes
        for (auto it : stones) {
            maxRow = max(maxRow, it[0]);
            maxCol = max(maxCol, it[1]);
        }
        
        // Disjoint Set data structure
        DisjointSet ds(maxRow + maxCol + 1);
        
        // To store the nodes having a stone in Disjoint Set
        unordered_map<int, int> stoneNodes;
        
        // Iterate on all stones
        for (auto it : stones) {
            
            // Row number
            int nodeRow = it[0];
            
            // Converted column number
            int nodeCol = it[1] + maxRow + 1;
            
            // United two nodes
            ds.unionBySize(nodeRow, nodeCol);
            
            // Add the nodes to the map
            stoneNodes[nodeRow] = 1;
            stoneNodes[nodeCol] = 1;
        }
        
        // To store the number of connected components
        int k = 0;
        
        // Iterate on the set
        for (auto it : stoneNodes) {
            
            /* Increment the count if 
            a new component is found */
            if (ds.findUPar(it.first) == it.first) {
                k++;
            }
        }
        
        // Return the answer
        return n - k;
    }
};
```

---
## Pattern

Whenever an element connects **two different types of nodes**, think of building a DSU on those two types instead of on the elements themselves.

Examples:
- Rows ↔ Columns
- Accounts ↔ Emails
- People ↔ Languages
- Cities ↔ Roads