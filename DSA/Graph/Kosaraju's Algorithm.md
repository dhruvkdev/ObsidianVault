This algorithm helps to find the `strongly connected components` in a `Directed Graph`.

**Strongly Connected Components** are only valid for `Directed Graphs` and means a component such that each node is reachable to-and-from any other node of that component.
![[Pasted image 20260710222317.png]]
Here, in this image, we can see, there are these 4 SCCs.

### Intuition:

###### Example:

Consider starting a DFS traversal from node 0 for the following graph, it will end up visiting all nodes making it impossible to differentiate between different SCCs:

![](https://static.takeuforward.org/content/ProblemSetter-D_9a6TOG)

  
Another way to represent the graph is in the following way:  

![](https://static.takeuforward.org/premium/Graphs/Additional%20Algorithms/Kosaraju's%20algorithm/Image_3-kk6sDOho)

  
By definition, within each SCC, every node is reachable. So, DFS traversal is started from a node of SCC1, all the nodes in SCC1 can be visited and via edge e1 the SCC2 can be reached. Similarly, traversal can be done from SCC2 to SCC3 via edge e2 and from SCC3 to SCC4 via edge e3. Thus all the nodes of the graph become reachable.  
  
But, if the edges e1, e2, e3 and e4 are reversed, the graph will be:

![](https://static.takeuforward.org/premium/Graphs/Additional%20Algorithms/Kosaraju's%20algorithm/Image_4-Lg1fvvSV)

  
Now, in this graph, if a DFS is started from node 0, it will only visit nodes in SSC1. It is true for all other nodes in Strongly Connected Components. Hence, it is clear that in one DFS call, all the nodes in one SCC will be visited. **Thus, the number of DFS calls will represent the number of strongly connected components.**

###### How to identify the edges that must be reversed?

To find the edges that must be reversed, the strongly connected components must be known prior. To solve this problem, all the edges in the graph can be reversed, this will not affect the strongly connected components as already all nodes are reachable to each other. Thus, the graph will look like this:

![](https://static.takeuforward.org/premium/Graphs/Additional%20Algorithms/Kosaraju's%20algorithm/Image_5-AzznYXJB)

###### How to identify the starting node for DFS traversal?

Consider if instead of node 0, node 7 is used as the starting node for DFS traversal. In such a case, even after reversing the edges, all the nodes will be visited. Thus, it is important to identify the node from where the DFS can be started so that the SCCs can be identified.  
  
This can be solved by identifying the order of visiting the nodes when a DFS traversal is made on the original graph. The node that will be visited later will have a **greater** finishing time, and the node that will be visited before will have a **smaller** finishing time.  
  
Using this, the order in which the nodes must be visited to determine the number of SCCs can be determined based on their finishing time. The DFS calls for the node that was visited first(having the smallest finishing time) must be made first and for the node that was visited last(having the greatest finishing time) must be made last.  
  
**Note:** Since the node visited **last** in the original DFS call must be visited **first** in the later DFS call, a **Stack** data structure can be used to store the nodes based on their finishing times.