To solve the maximum subarray sum using a [[Segment Tree]], you need to maintain four specific values for every segment (node) in the tree. Because a maximum subarray can span across the left and right halves of a segment, you cannot just store the maximum sum itself; you need prefix and suffix sums to correctly combine segments.

Here is the breakdown of how the Segment Tree approach works and how it applies to this specific problem.

## 1. The Node Structure

Every node in the segment tree representing a range `[L, R]` must store:

1. **`sum`**: The total sum of the segment.
    
2. **`pref`**: The maximum prefix sum of the segment (must start at `L`).
    
3. **`suff`**: The maximum suffix sum of the segment (must end at `R`).
    
4. **`ans`**: The maximum contiguous subarray sum entirely contained within this segment.
    

To reconstruct the answer for the problem, you also need to store the indices associated with these values (e.g., `ans_l`, `ans_r`, `pref_r`, `suff_l`).

## 2. The Merge Logic

When you combine a left child (`lc`) and a right child (`rc`) to form a parent node, you calculate the parent's properties as follows:

- **`sum`**: `lc.sum + rc.sum`
    
- **`pref`**: `max(lc.pref, lc.sum + rc.pref)`
    
    _(The max prefix either stays entirely in the left child, or spans the whole left child and continues into the right child)._
    
- **`suff`**: `max(rc.suff, rc.sum + lc.suff)`
    
    _(Similarly, the max suffix is either entirely in the right child, or covers the right child and extends into the left child)._
    
- **`ans`**: `max({lc.ans, rc.ans, lc.suff + rc.pref})`
    
    _(The overall max subarray is either entirely in the left child, entirely in the right child, or it crosses the middle by combining the left's max suffix and the right's max prefix)._
    

## Code
```cpp
struct Node {
    long long sum, pref, suff, ans;
    int pref_r, suff_l, ans_l, ans_r; 
};

Node merge(Node L, Node R) {
    Node res;
    res.sum = L.sum + R.sum;
    
    // Calculate max prefix
    if (L.pref >= L.sum + R.pref) {
        res.pref = L.pref;
        res.pref_r = L.pref_r;
    } else {
        res.pref = L.sum + R.pref;
        res.pref_r = R.pref_r;
    }
    
    // Calculate max suffix
    if (R.suff > R.sum + L.suff) {
        res.suff = R.suff;
        res.suff_l = R.suff_l;
    } else {
        res.suff = R.sum + L.suff;
        res.suff_l = L.suff_l;
    }
    
    // Calculate max subarray (ans)
    res.ans = L.ans;
    res.ans_l = L.ans_l;
    res.ans_r = L.ans_r;
    
    if (R.ans > res.ans) {
        res.ans = R.ans;
        res.ans_l = R.ans_l;
        res.ans_r = R.ans_r;
    }
    
    // Check if crossing the middle is better
    if (L.suff + R.pref > res.ans) {
        res.ans = L.suff + R.pref;
        res.ans_l = L.suff_l;
        res.ans_r = R.pref_r;
    }
    
    return res;
}
```
