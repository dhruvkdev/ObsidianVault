It is used where we are storing the information about the subtree of some tree and we are having point or range update queries on the subtree of a tree.
 We generally use Segment Tree or Fenwick Tree to deal with range updates etc. but these Data Structures only work with linear structures.

We cannot use these data structures as these are for contiguous memory location, and tree has this reachability problem.

Euler's Tour Technique helps to flatten our tree in an array.

![[Pasted image 20260829005747.png]]

![[Pasted image 20260829010009.png]]

