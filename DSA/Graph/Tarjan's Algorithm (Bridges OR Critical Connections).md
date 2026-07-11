
Finds all **Bridges** in an **Undirected Graph**.

> **Bridge:** An edge whose removal increases the number of connected components.

---

## Intuition

Suppose we're doing a DFS.

When we visit a node, we assign it a **discovery time** (`tin`).

Now imagine we're exploring one of its children.

The important question is:

> **Can this child's subtree reach any ancestor of the current node without using the current edge?**

If **yes**, then removing the edge doesn't disconnect the graph because another path exists.

If **no**, then the only way for that subtree to reach the rest of the graph is through this edge, making it a **bridge**.

This is exactly what the **low[]** array tells us.

---

## Meaning of `tin[]` and `low[]`

### `tin[u]`

The time when node `u` is first visited.

```
tin[u] = DFS discovery time
```

---

### `low[u]`

The earliest (minimum) discovery time reachable from `u` or any node in its subtree.

A node can reach an earlier vertex by:

- staying in its DFS subtree
    
- using one back edge
    

```
low[u] = min(
    tin[u],
    tin[ancestor reachable by back edge],
    low[children]
)
```

So,

- small `low` ⇒ subtree has another path upward
    
- large `low` ⇒ subtree depends on its parent edge
    

---

## Updating `low`

For every neighbour `v`:

### 1. Tree Edge (Unvisited)

```
DFS(v)

low[u] = min(low[u], low[v])
```

The child's subtree might reach an earlier ancestor.

---

### 2. Back Edge (Already visited and not parent)

```
low[u] = min(low[u], tin[v])
```

A back edge directly reaches an ancestor.

We use **`tin[v]`**, not `low[v]`, because only the ancestor's discovery time matters.

---

### 3. Parent Edge

Ignore it.

```
if(v == parent) continue;
```

Otherwise every node would immediately "reach" its parent, making `low` incorrect.

---

## Bridge Condition

After returning from child `v`:

```
if(low[v] > tin[u])
```

then

```
(u, v) is a Bridge
```

### Why?

If

```
low[v] > tin[u]
```

then the subtree rooted at `v` cannot reach:

- `u`, or
    
- any ancestor of `u`
    

without using edge `(u, v)`.

Removing this edge disconnects the subtree.

---

## Algorithm

1. Start DFS.
    
2. Assign every node:
    
    - `tin`
        
    - `low`
        
3. Ignore the parent edge.
    
4. For tree edges:
    
    - DFS child
        
    - update `low`
        
    - check bridge condition
        
5. For back edges:
    
    - update `low` using ancestor's `tin`.
        
6. All detected edges are bridges.
    

---
## Code

```cpp[]
class Solution {
    int timer = 0;
    void dfs(int node, int parent, vector<int> adj[], vector<int>& tin, vector<int>& low, vector<int>& vis, vector<vector<int>>& bridges){
        vis[node] = 1;
        tin[node] = low[node] = timer++;
        for(auto& it: adj[node]){
            if(it == parent)continue;
            if(vis[it] == 0){
                dfs(it, node, adj, tin, low, vis, bridges);
                low[node] = min(low[node], low[it]);
                if(low[it] > tin[node]){
                    bridges.push_back({node, it});
                }
            }else{
                low[node] = min(low[node], low[it]);
            }
        }
    }
public:
    vector<vector<int>> criticalConnections(int n, vector<vector<int>>& connections) {
        vector<int> adj[n];
        for(auto& it: connections){
            adj[it[0]].push_back(it[1]);
            adj[it[1]].push_back(it[0]);
        }
        vector<int> tin(n), low(n), vis(n, false);
        vector<vector<int>> bridges;
        dfs(0, -1, adj, tin, low, vis, bridges);
        return bridges;
    }
};
```

---
## Complexity

- **Time:** `O(V + E)`
	
- **Space:** `O(V)`
    

---

## Remember

```
tin[]  -> When was this node discovered?

low[]  -> How far back can this subtree reach?
```

If a subtree **cannot reach above its parent**, then the connecting edge is a **Bridge**.