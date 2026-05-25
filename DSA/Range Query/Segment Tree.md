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

