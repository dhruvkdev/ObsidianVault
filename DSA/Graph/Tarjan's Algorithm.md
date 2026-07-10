
Used to find **Strongly Connected Components (SCCs)** in a **Directed Graph** using **one DFS traversal**.

> **Idea:** Nodes in the same SCC form a cycle. During DFS, we detect whether a node can reach one of its ancestors.

---

## Key Concepts

- **`tin[u]`** → Discovery time of `u`.
    
- **`low[u]`** → Earliest discovery time reachable from `u` (using tree edges + at most one back edge).    

---

## Intuition

While performing DFS:

- Assign each node a **discovery time**.
    
- Compute its **low-link value**.
    
- If a node can reach an ancestor, update its `low`.
    
- If `tin[u] == low[u]`, then `u` is the **root of an SCC**.
    
    

---

## Updating `low`

For every neighbor `v`:

- **Unvisited:** DFS(v), then  
    `low[u] = min(low[u], low[v])`
    
- **Visited & in stack (Back Edge):**  
    `low[u] = min(low[u], disc[v])`
    
- **Visited but not in stack:** Ignore (already belongs to another SCC).
    

---

## Algorithm

1. Initialize `disc[] = -1`, `low[]`, `inStack[]`.
    
2. Run DFS from every unvisited node.
    
3. Push nodes onto the stack during DFS.
    
4. Update `low` values.
    
5. Whenever `disc[u] == low[u]`, pop nodes until `u` is reached → one SCC.
    

---

## Complexity

- **Time:** `O(V + E)`
    
- **Space:** `O(V)` (excluding graph)