## Tags: #graphs #toposort 

Given a **directed** graph with V vertices labeled from 0 to V-1. The graph is represented using an adjacency list where adj[i] lists all nodes connected to node. Determine if the graph contains any **cycles**.

## Solution using DFS
In cycle detection using DFS as in Acyclic graphs, we can move to-and-fro of any node, but the movement is restricted in Cyclic graphs, so to have the cycle in DAG(Directed Acyclic Graphs), the same node must be reached from the same path, implies that while backtracking, we need to reset the visited array.

###### Understanding:

- In undirected graphs, detecting cycles involves checking if a visited node is not the parent of the current node. On the other hand, in directed graphs, simply finding a previously visited node isn't enough because it might have been visited via a different path.
- To accurately detect cycles in a directed graph, we need to track nodes within the current path of the DFS traversal. This means maintaining a path array to keep track of nodes in the current DFS path.
- If we encounter a node that is already in the current DFS path (recursion stack), it indicates a cycle. If a node is visited but not in the current DFS path, it doesn’t necessarily indicate a cycle.
### Code:
```cpp[]
class Solution{
    bool dfs(int node, int par, vector<int> adj[], vector<int>& vis, vector<int>& path){
        vis[node] = 1;
        path[node] = 1;
        bool ans = false;
        for(auto& v: adj[node]){
            if(path[v]){
                ans = true;
                break;
            }
            else if(!vis[v]) ans |= dfs(v, node, adj, vis, path);
        }
        path[node] = 0;
        return ans;
    }
public:
    bool isCyclic(int N, vector<int> adj[]) {
        vector<int> vis(N, 0), path(N, 0);
        for(int i=0; i<N; i++){
            if(vis[i])continue;
            if(dfs(i, -1, adj, vis, path))return true;
        }
        return false;
    }
};
```

## Solution using BFS (Kahn's Algorithm)
We can use [[Topological Sort]] to find if there is a cycle or not, if the topological sorted array has less than $N$ nodes, then there must be cycle present, else there cannot be any cycle.