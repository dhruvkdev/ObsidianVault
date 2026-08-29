It is used to solve the problems of the type where we are asked to find the sum of all nodes in the simple path between u and v while we have to handle node updates.

In this technique, we try to simulate stack.


![[Pasted image 20260829131730.png]]

Now Sum of root to u node is simply the prefix sum of the root to the u-th node.

Limitation: Can be used only when the property we are dealing with is invertible.

![[Pasted image 20260829132244.png]]

For random u and v,
If u is the ancestor of v, then we simply can use pf[v] - pf[u-1]..
else


If we go from the node u to lca, we use out times, and the values we get is negative, while if we go down the tree, we use in times and the values we get are positive values. Also, if we go from out[u] to in[v], lca is not counted so we manually count the lca.

![[Pasted image 20260829133038.png]]

To solve the sum of edge weights of a path, where the edge weights can be updated, this can be solved as if we make the node's value = the edge weight, since every node has only one parent, so the value of node represents the edge weight between the node and the parent of that node, then we use simple euler tour.


##### Application 1: Mo's Algorithm on Trees (The Crown Jewel)
This is by far the most important reason why 2N Path tour exists in modern competitive programming.
Problem: Find the distinct colors in the path of u to v.
Why is it hard? There is no easy way to merge two distinct colors in segment tree.

Convert the tree queries into array queries, 
- If u is the ancestor of v, the query is `in[u], in[v]`
- If not, the query is `out[u], in[v]`. And remember to manually check the LCA.
Sort these array intervals using Mo's Algorithm (grouping by $\sqrt N$ blocks.)

##### Application 2: Dynamic Path XOR Queries
path(u, v) = query(u) $\oplus$ query(v) $\oplus$ w(lca)

##### 