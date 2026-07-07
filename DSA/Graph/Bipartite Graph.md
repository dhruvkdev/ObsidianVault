# Same as finding even cycle lengths in a graph.

A bipartite graph is a graph that can be colored using 2 colors such that no adjacent nodes have the same color. ==Any linear graph with no cycle is always a bipartite graph. With a cycle, any graph with an even cycle length can also be a bipartite graph.== So, any graph with an odd cycle length can never be a bipartite graph.

To check if the graph is bipartite, it can check if the nodes can be colored alternatingly. If alternate coloring of nodes is possible, the graph is bipartite, else not.

### Approach:

1. Initialize a color array with all nodes initially uncolored represented by -1. Green and Yellow colors will be represented as integer value 0 and 1 respectively.
2. Start the BFS traversal from an unvisited node and perform the following steps:
    - If a node is uncolored, color it with alternating colors.
    - If a node is previously colored, check if it follows alternate colors. If not, the graph can be said as not bipartite.
3. If all the nodes can be colored with alternating colors, the graph can be classified as bipartite.

## Code:
```cpp[]
class Solution{
public:
    bool isBipartite(int V, vector<vector<int>> edges)  {
        vector<int>col(V, -1);
        vector<int> g[V];
        for(auto&i: edges){
            g[i[0]].push_back(i[1]);
            g[i[1]].push_back(i[0]);
        }
        // We need this as a function because it otherwise will fail if we have more than one components in the graph, we need to process each component independently in that case.
        auto bfs = [&](int node)->bool{
            queue<int>q;
            q.push(node);
            col[node] = 0;
            while(!q.empty()){
                int curr= q.front();
                int color = col[curr];
                q.pop();
                for(auto& v: g[curr]){
                    if(col[v] != -1){
                        if(col[v] == color)return false;
                        else continue;
                    }
                    col[v] = 1-color;
                    q.push(v);
                }
            }
            return true;
        };
        for(int i=0; i<V; i++){
            if(col[i] != -1)continue;
            if(!bfs(i))return false;
        }
        return true;
    }
};

```
