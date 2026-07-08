[TUF+](https://takeuforward.org/plus/dsa/problems/shortest-path-in-dag?subject=dsa&approach=bfs)
#### Tags: #toposort 
Given a Directed Acyclic Graph of N vertices from 0 to N-1 and M edges and a 2D Integer array edges, where there is a directed edge from vertex edge[i][0] to vertex edge[i][1] with a distance of edge[i][2] for all i.

Find the **shortest path** from source vertex to all the vertices and if it is impossible to reach any vertex, then return -1 for that vertex. The source vertex is assumed to be 0.

Example 1

![](https://static.takeuforward.org/content/ProblemSetter-yfJ4sh6m)

**Input:** N = 4, M = 2 edge = [[0,1,2],[0,2,1]]
**Output:** 0 2 1 -1
**Explanation:**
Shortest path from 0 to 1 is 0->1 with edge weight 2. 
Shortest path from 0 to 2 is 0->2 with edge weight 1.
There is no way we can reach 3, so it's -1 for 3.

## Solution
Finding the shortest path to a node is easy if the shortest paths to all the nodes that can precede it are known. Processing the nodes in topological order ensures that by the time a node is reached, all the nodes that can precede it have already been processed, reducing the computation time significantly.  
  
**Note on the Source Node:** The problem specifically asks for shortest paths starting from **Node 0**. While we process nodes in their topological order (popping from the stack), some nodes might appear _before_ Node 0 in that ordering. Since they come before the source, they are unreachable, and their distance will remain infinity. We must skip these nodes to prevent adding edge weights to infinity.

### Code
```cpp[]
class Solution {
    void dfs(int node, vector<vector<pair<int, int>>>& graph, stack<int>& s, vector<int>& vis){
        vis[node] = 1;
        for(auto& [p, q]: graph[node]){
            if(vis[p])continue;
            dfs(p, graph, s, vis);
        }
        s.push(node);
    }
    public:
    vector < int > shortestPath(int N, int M, vector < vector < int >> & edges) {
        vector<int>vis(N, 0);
        vector<vector<pair<int, int>>>graph(N);
        for(auto& i: edges){
            graph[i[0]].push_back({i[1], i[2]});
        }
        stack<int>s;
        for(int i=0; i<N; i++){
            if(vis[i])continue;
            dfs(i, graph, s, vis);
        }
        const int inf = 1e9;
        vector<int>dis(N, inf);
        bool start = 0;
        while(!s.empty()){
            int curr = s.top();
            s.pop();
            if(!start && curr != 0)continue;
            if(!start && curr == 0){
                start = 1;
                dis[curr] = 0;
            }
            for(auto& [p, q]: graph[curr]){
                dis[p] = min(dis[p], dis[curr]+q);
            }
        }
        for(auto& i: dis)if(i == inf)i = -1;
        return dis;
    }
};


```
