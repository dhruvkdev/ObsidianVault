- Used to find the $K^{th}$ ancestor of a tree-node.
We can jump upwards in powers of 2 (set bits of K).
We need to pre-compute every $2^i$ jump for every node, for this we will make use of dynamic programming.
![[Pasted image 20260824082941.png]]

