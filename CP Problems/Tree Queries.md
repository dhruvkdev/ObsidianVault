---
tags:
  - trees
  - dfs
  - euler_tour
  - binary_lifting
  - lca
---

## 📌 Problem Statement
![[Pasted image 20260827020416.png]]
## 🔑 Crucial Observation & Reduction

If a node $x$ is at distance $1$ from a path starting at the root, its immediate parent $p[x]$ **must lie directly on that path**.

Therefore:

$$\text{Node } x \text{ satisfies the condition } \iff p[x] \text{ lies on the root-to-}u \text{ path}$$

> [!tip] The Core Transformation
> 
> Replace every query vertex $v$ (except the root) with its parent $p[v]$. Now, the problem simplifies to:
> 
> **"Does there exist a path from the root to some vertex $u$ containing all modified vertices?"**
> 
> Since all paths start at the root, the path must end at the **deepest** modified vertex (let's call it $fv$). Thus, all modified vertices must simply be **ancestors of $fv$**.

## 🛠️ Re-Evaluation of Your AC Solution (Level-by-Level Binary Lifting)

### My Core Intuition

You processed the query vertices level-by-level, starting from the maximum depth down to the root:

1. Group nodes by depth: `dpt[depth]`.
    
2. Sort the unique depths present in the query in descending order: `ds = {d1, d2, d3, ...}`.
    
3. For consecutive depths $d_{i-1}$ and $d_i$ (where $d_{i-1} > d_i$), calculate the depth difference `diff = d_{i-1} - d_i`.
    
4. Lift every node at depth $d_{i-1}$ up by `diff` levels using [[Binary Lifting]].
    
5. **Key Validation:**
    
    - Check if all direct parents at the current level merge into **at most 1 unique parent** (`st2.size() <= 1`).
        
    - Check if all nodes, after lifting `diff` levels, merge into **at most 1 unique node** (`st.size() <= 1`).
        
    - Insert these lifted nodes into the lower depth bucket `dpt[d_i]`.
        

### Why Your Solution Works

- **Spine Convergence:** On a valid single path from the root, every query node's parent lies along a single trunk. If you lift all nodes at level $d_{i-1}$ up to level $d_i$, they **must** all land on the exact same vertex (the single ancestor at depth $d_i$).
    
- If at any point nodes at the same depth lift to two different parents, the tree has branched into two distinct paths, making a single root-to-leaf path impossible (hence `f = 0`).
    

### Complexity of Your AC Solution

- **Preprocessing:** $O(N \log N)$ for binary lifting table (`up[N][21]`).
    
- **Per Query:** $O(K \log K + K \log N)$ due to sorting unique depths, set insertions, and binary lifting jumps.
    
- **Overall Time:** $O(N \log N + \sum K \log N)$ — comfortably passes within 2.0s limit.
    

## 📚 Standard Editorial Approach (Euler Tour / Entry & Exit Times)

Instead of explicitly jumping nodes up the tree using binary lifting, we can check ancestor relationships in **$O(1)$ constant time** using DFS entry (`tin`) and exit (`tout`) timestamps.

```
Tree DFS Traversal Visualization:
       1 [1, 12]
      / \
 [2,7] 2   3 [8,11]
      / \     \
 [3,4]4  5[5,6] 6 [9,10]
```

### Property of Subtree Intervals

When DFS visits vertex $u$, we assign `tin[u] = ++timer`. When DFS finishes visiting $u$'s subtree, we assign `tout[u] = ++timer`.

> [!note] Subtree Inclusion Property
> 
> Node $u$ is an ancestor of node $v$ if and only if the execution time interval of $v$ is completely nested inside $u$:
> 
> $$\text{is\_ancestor}(u, v) \iff \text{tin}[u] \le \text{tin}[v] \text{ AND } \text{tout}[v] \le \text{tout}[u]$$

### Editorial Query Algorithm

1. Replace every query vertex $v \neq 1$ with its parent $p[v]$.
    
2. Find the deepest vertex in the query, $fv$.
    
3. For every vertex $v$ in the modified query set:
    
    - Check if `is_ancestor(v, fv)` is `true`.
        
4. If all modified vertices are ancestors of $fv$, output `YES`, else `NO`.
    

- **Time Complexity:** $O(N + \sum K)$ linear time!
    
- **Space Complexity:** $O(N)$
    

## 🎨 Deep Dive: Understanding `tin` and `tout` (Euler Tour Technique)

If you've found `tin` and `tout` confusing, here is an intuitive breakdown.

### 1. The Call-Stack Analogy

Imagine walking through a maze with a pencil, writing a timestamp on every door:

- `tin[u]`: The timestamp when you **enter** node $u$ for the first time.
    
- `tout[u]`: The timestamp when you **leave** node $u$ for the last time (after exploring all its children).
    

Because DFS fully explores subtrees before backtracking:

- Any node $v$ inside $u$'s subtree will be entered **after** $u$ is entered (`tin[u] < tin[v]`).
    
- Node $v$ will also be exited **before** $u$ is exited (`tout[v] < tout[u]`).
    

```
Time Timeline ->  1----------------------------------12
                  |   Enter 1                         | Exit 1
                  +-- 2------7 -----------------------+
                      | Enter | Exit
                      + 3--4 + 5--6
```

### 2. Applications of Entry/Exit Timestamps

1. **$O(1)$ Ancestor Check:** Replacing $O(\log N)$ binary lifting LCA checks.
    
2. **Subtree Queries to Range Queries:** The entire subtree of $u$ corresponds to the contiguous array range `[tin[u], tout[u]]`. This allows using **Segment Trees** or **Fenwick Trees** to perform subtree updates/queries.
    
3. **Euler Tour / Tree Flattening:** Converting complex tree paths and subtrees into 1D array problems.
    

## 🔗 Learning Resources & External Links

### Tutorials & Articles

- [CP-Algorithms: Tree Traversal & Euler Tour](https://cp-algorithms.com/graph/lca_binary_lifting.html) — Comprehensive guide on LCA, binary lifting, and entry/exit times.
    
- [USACO Guide: Euler Tour Technique](https://usaco.guide/gold/tree-euler) — Problem set and detailed visual explanation of flattening trees into 1D arrays using `tin`/`tout`.
    
- [Codeforces 1328E Problem Page](https://codeforces.com/contest/1328/problem/E)
    

### Quick Code Reference: `tin` / `tout` Pattern

C++

```
int timer = 0;
vector<int> tin, tout;
vector<vector<int>> g;

void dfs(int u, int p) {
    tin[u] = ++timer;
    for (int v : g[u]) {
        if (v != p) dfs(v, u);
    }
    tout[u] = ++timer; // Or tout[u] = timer depending on convention
}

bool is_ancestor(int u, int v) {
    // Returns true if u is an ancestor of v (or u == v)
    return tin[u] <= tin[v] && tout[u] >= tout[v];
}
```