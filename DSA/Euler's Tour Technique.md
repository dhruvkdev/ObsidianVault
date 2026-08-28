**Tags:** `#trees` `#segment-tree` `#fenwick-tree` `#data-structures`

## 📌 Overview

Euler's Tour Technique (ETT) is an algorithm used to **flatten a non-linear tree into a 1D linear array**. It is essential for solving problems that require point updates or range queries on the **subtrees** of a directed or undirected tree.

## ❓ The Problem: Memory Continuity

Advanced query data structures like **Segment Trees** and **Fenwick Trees (BIT)** provide $O(\log N)$ range updates and queries, but they strictly require linear, contiguous arrays.

- Trees do not map to contiguous memory. A parent node and its children are scattered.
    
- Without flattening, you cannot tell a Segment Tree to "query the subtree of node X" because that subtree isn't neatly packaged into a single `[L, R]` range.
    

## 💡 The Solution: DFS Entry & Exit Times

ETT solves this by running a Depth First Search (DFS) and keeping a running `timer`. We record exactly when we enter a node and when we finish exploring its descendants.

1. **`in[u]` (Entry Time):** Recorded the moment we arrive at node `u`.
    
2. **`out[u]` (Exit Time):** Recorded the moment we are done exploring all children of `u` and are about to backtrack.
    

**The Subtree Property:**

Because DFS explores a branch completely before returning, every single node inside the subtree of `u` is visited _after_ we enter `u` and _before_ we exit `u`.

Therefore, the entire subtree of node `u` maps perfectly to the contiguous subarray range: **`[in[u], out[u]]`**.

## 🛠️ How to Handle Queries

Once the tree is flattened into an array of size $N$:

- **Point Update on Node `u`:** Update index `in[u]` in your Segment Tree/BIT.
    
- **Subtree Sum/Max Query on Node `u`:** Perform a range query from `in[u]` to `out[u]`.
    
- **Subtree Range Update on Node `u`:** Perform a range update from `in[u]` to `out[u]`.
    

## 💻 C++ Implementation

C++

```
const int MAXN = 200005;
vector<int> adj[MAXN];
int in[MAXN], out[MAXN];
int timer = 0;

void dfs(int node, int parent) {
    // 1. Record entry time
    in[node] = ++timer;
    
    // 2. Visit all children
    for (int child : adj[node]) {
        if (child != parent) {
            dfs(child, node);
        }
    }
    
    // 3. Record exit time
    out[node] = timer; 
    // Note: out[node] can also be ++timer depending on the variation, 
    // but using the same timer value keeps the array size exactly N.
}
```

## 🖼️ Visualizations & Examples

_(Reference diagrams for tree reachability and flattened array mappings)_

![[Pasted image 20260829005747.png]]

![[Pasted image 20260829010009.png]]

![[Pasted image 20260829010459.png]]

