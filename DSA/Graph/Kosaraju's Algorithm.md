Used to find **Strongly Connected Components (SCCs)** in a **Directed Graph**.

> **SCC:** A maximal group of vertices where every vertex is reachable from every other vertex.

![[Pasted image 20260710222317.png]]

---

## Intuition

Think of each SCC as a **single node**.

- In the original graph, DFS from a source SCC may keep moving to other SCCs, visiting many components at once.
- If **all edges are reversed (Transpose Graph)**, the SCCs remain the same, but the direction between SCCs reverses.
- Now, if DFS starts from the **correct SCC**, it stays within that SCC and cannot reach previously processed SCCs.

### How do we find the correct starting SCC?

Run DFS on the **original graph** and store vertices in a stack according to their **finishing time** (postorder).

- Vertex finishing **last** → on **top of the stack**.
- Process vertices from the stack on the **transpose graph**.
- Every DFS in the transpose graph discovers **exactly one SCC**.

---

## Algorithm

1. Run DFS on the original graph and push nodes into a stack after DFS finishes.
2. Reverse all edges to create the **transpose graph**.
3. Reset `visited`.
4. Pop nodes from the stack.
5. If a node is unvisited, run DFS on the transpose graph.
6. Each such DFS gives **one SCC**.

---

## Code
```cpp[]
class Solution{
    void dfs(int u, vector<int> adj[], vector<int>& vis, stack<int>& s){
        vis[u] = 1;
        for(auto& it: adj[u]){
            if(!vis[it]){
                dfs(it, adj, vis, s);
            }
        }
        s.push(u);
    }
    void dfs(int u, vector<int> adj[], vector<int>& vis){
        vis[u] = 1;
        for(auto& it: adj[u]){
            if(!vis[it]){
                dfs(it, adj, vis);
            }
        }
    }
public:
    int kosaraju(int V, vector<int> adj[]){
        stack<int>s;
        vector<int> vis(V, 0);
        for(int i=0; i<V; i++){
            if(!vis[i]){
                dfs(i, adj, vis, s);
            }
        }
        vector<int> adjT[V];
        for(int i=0; i<V; i++){
            vis[i] = 0;
            for(auto& it: adj[i]){
                adjT[it].push_back(i);
            }
        }
        int scc = 0;
        while(!s.empty()){
            int curr = s.top();
            s.pop();
            if(vis[curr])continue;
            scc++;
            dfs(curr, adjT, vis);
        }
        return scc;
    }
};

```

---
## Complexity

- **Time:** `O(V + E)`
- **Space:** `O(V + E)`