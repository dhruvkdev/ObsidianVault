It is better than [[Fenwick Tree]] as Fenwick Tree can be used only if operation invertible, i.e. no min/max arbitary. 
Segment Tree is super flexible for all Range Query operations.

We can do Range Queries with Update. (Update & Query is not dependent on each other.)

#### Any Associative Operation can be used with Segment Tree
(A+(B+C)) = ((A+B)+C)

#### In case of No overlap, we return the `Identity Element` of the Operation.


We can take a divide-and-conquer approach when it comes to array segments. We compute and store the sum of the elements of the whole array, i.e. the sum of the segment  $a[0 \dots n-1]$ . We then split the array into two halves  $a[0 \dots (n-1)/2]$  and  $a[(n+1)/2 \dots n-1]$  and compute the sum of each halve and store them. Each of these two halves in turn are split in half, and so on until all segments reach size  $1$ .

We can view these segments as forming a binary tree: the root of this tree is the segment  $a[0 \dots n-1]$ , and each vertex (except leaf vertices) has exactly two child vertices. This is why the data structure is called "Segment Tree", even though in most implementations the tree is not constructed explicitly.

![[Pasted image 20260525214705.png]]

Now, for construction of the segment tree, we start at the bottom level (the leaf vertices) and assign them their respective values. On the basis of these values, we can compute the values of the previous level, using the `merge` function. And on the basis of those, we can compute the values of the previous, and repeat the procedure until we reach the root vertex.


### Sum Queries
In other words, the calculation of the query is a traversal of the tree, which spreads through all necessary branches of the tree, and uses the precomputed sum values of the segments in the tree.

Obviously we will start the traversal from the root vertex of the Segment Tree.

The procedure is illustrated in the following image. Again the array  $a = [1, 3, -2, 8, -7]$  is used, and here we want to compute the sum  $\sum_{i=2}^4 a[i]$ . The colored vertices will be visited, and we will use the precomputed values of the green vertices. This gives us the result  $-2 + 1 = -1$ .

### Update Queries (Point Update)
Now we want to modify a specific element in the array, let's say we want to do the assignment  $a[i] = x$ . And we have to rebuild the Segment Tree, such that it corresponds to the new, modified array.

This query is easier than the sum query. Each level of a Segment Tree forms a partition of the array. Therefore an element  $a[i]$  only contributes to one segment from each level. Thus only  $O(\log n)$  vertices need to be updated.


## IMPLEMENTATION

With 1-indexing, conveniently the left child of a vertex at index  $i$  is stored at index  $2i$ , and the right one at index  $2i + 1$ . Equivalently, the parent of a vertex at index  $i$  is stored at  $i/2$  (integer division).

We need to make the array of size $4n$.
