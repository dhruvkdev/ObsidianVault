### Tags: 
#graphs #toposort

The topological sorting of a directed acyclic graph is nothing but the linear ordering of vertices such that if there is an edge between node u and v(u -> v), node u appears before v in that ordering.

## DFS
We can use DFS to solve this problem as once the DFS completes then all its children are sure to be processed then after all the children I can process the current node.

- During the DFS traversal, when a node is fully processed (i.e., all nodes it points to are visited), we push it onto a stack.
- This stack helps us reverse the order of processing, as nodes deeper in the graph (dependent nodes) are pushed onto the stack first. When we later pop from the stack, we get the nodes in the correct topological order.
### Code:
```cpp[]
class Solution {
private:

    // Function to perform DFS traversal
    void dfs(int node, vector<int> adj[], 
            vector<int> &vis, 
            stack <int> &st) {
                
        // Mark the node as visited
        vis[node] = 1;
        
        // Traverse all the neighbors
        for(auto it : adj[node]) {
            
            // If not visited, recursively perform DFS.
            if(vis[it] == 0) dfs(it, adj, vis, st);
        }
        
        /* Add the current node to stack 
        once all the nodes connected to it 
        have been processed */
        st.push(node);
    }
    
public:

	/* Function to return list containing 
	vertices in Topological order */
	vector<int> topoSort(int V, vector<int> adj[]) 
	{
	    // To store the result
	    vector <int> ans;
	    
	    /* Stack to store processed 
	    nodes in reverse order */
	    stack <int> st;
	    
	    // Visited array
	    vector<int> vis(V, 0);
	    
	    // Traverse the graph
	    for(int i=0; i<V; i++) {
	        
	        // Start DFS traversal for unvisited node
	        if(!vis[i]) {
	            dfs(i, adj, vis, st);
	        }
	    }
	    
	    // Until the stack is empty
	    while(!st.empty()) {
	        
	        // Add the top of stack to result
	        ans.push_back(st.top());
	        
	        // Pop the top node
	        st.pop();
	    }
	    
	    // Return the result
        return ans;
	}
};
```


## BFS (Kahn's Algorithm)
We'll maintain the `in-degree` for each node, and if the in-degree for that node is 0, that means we can process that node, then we can traverse to all it's children decreasing their in-degrees by 1, and if the in-degree of that node turns 0, that means we can now place that node in queue.



The algorithm suggests that there will always be at least one node having in-degree as zero, which means all such nodes can be put before any other node in the ordering as there is no node pointing to any of these nodes.  
  
After such nodes are added to the ordering, the edges from these nodes can be removed, updating the in-degree of other nodes and exposing more nodes having an in-degree of zero. This process can be repeated till there are nodes left in the graph to get the required linear ordering.

### Code:
```cpp[]
class Solution{
public:
    vector<int> topoSort(int V, vector<int> adj[]){
        vector<int>ind(V, 0);
        for(int i=0; i<V; i++){
            for(auto& x: adj[i])ind[x]++;
        }
        queue<int>q;
        for(int i=0; i<V; i++)if(ind[i] == 0){
            q.push(i);
        }
        vector<int>vec;
        vec.reserve(V);
        while(!q.empty()){
            int u = q.front();
            q.pop();
            vec.push_back(u);
            for(auto& i: adj[u]){
                if(ind[i] == 0)continue;
                ind[i]--;
                if(ind[i] == 0)q.push(i);
            }
        }
        return vec;
    }
};

```
