[LeetCode](https://leetcode.com/problems/queries-on-a-permutation-with-key/description/?envType=problem-list-v2&envId=binary-indexed-tree)

Given the array `queries` of positive integers between `1` and `m`, you have to process all `queries[i]` (from `i=0` to `i=queries.length-1`) according to the following rules:

- In the beginning, you have the permutation `P=[1,2,3,...,m]`.
- For the current `i`, find the position of `queries[i]` in the permutation `P` (**indexing from 0**) and then move this at the beginning of the permutation `P`. Notice that the position of `queries[i]` in `P` is the result for `queries[i]`.

Return an array containing the result for the given `queries`.

**Example 1:**

```
**Input:** queries = [3,1,2,1], m = 5
**Output:** [2,1,2,1] 
**Explanation:** The queries are processed as follow: 
For i=0: queries[i]=3, P=[1,2,3,4,5], position of 3 in P is **2**, then we move 3 to the beginning of P resulting in P=[3,1,2,4,5]. 
For i=1: queries[i]=1, P=[3,1,2,4,5], position of 1 in P is **1**, then we move 1 to the beginning of P resulting in P=[1,3,2,4,5]. 
For i=2: queries[i]=2, P=[1,3,2,4,5], position of 2 in P is **2**, then we move 2 to the beginning of P resulting in P=[2,1,3,4,5]. 
For i=3: queries[i]=1, P=[2,1,3,4,5], position of 1 in P is **1**, then we move 1 to the beginning of P resulting in P=[1,2,3,4,5]. 
Therefore, the array containing the result is [2,1,2,1].

```


### Idea & Acknowledgement

You might think that the original problem statement mentions the m <= 1e3, so brute force would pass, that is in-fact correct but not optimal and will fail for m <= 1e5 or 1e6.
You should think of some sort of Fenwick Tree, how can we implement that??

#### HINT: 
If you know the fenwick tree, the hardest thing is to find an idea to create a tree with a length of 2n.

### IDEA

We can have a [[Fenwick Tree]] of size 2m, and initially place all the values to the last half, then after processing each value, remove it from it's current place and place it in this half. This is the major idea of solving this problem (GEM of a problem indeed)

### CODE
```
class FenwickTree{
    int n;
    vector<int> bit;
    public:
    FenwickTree(int n){
        this->n = n;
        bit.assign(n+1, 0);
    }
    void update(int id, int val){
        id++;
        while(id <= n){
            bit[id] += val;
            id += (id & -id);
        }
    }
    int query(int id){
        id++;
        int ans = 0;
        while(id > 0){
            ans += bit[id];
            id -= (id & -id);
        }
        return ans;
    }
};
class Solution {
public:
    vector<int> processQueries(vector<int>& queries, int m) {
        int n = queries.size();
        FenwickTree* fw = new FenwickTree(2*m);
        int dope = m-1; //since 1..m will make it 1-based indexed but I want it to be zero-indexed as I have handled it in the function.
        for(int i=1; i<=m; i++){
            fw->update(dope+i, 1);
        }
        vector<int> ans(n);
        vector<int>pos(m+1);
        for(int i=1; i<=m; i++){
            pos[i] = dope+i;
        }
        for(int i=0; i<n; i++){
            int x = queries[i];
            ans[i] = fw->query(pos[x]-1);
            fw->update(pos[x], -1);
            pos[x] = dope-i;
            fw->update(pos[x], 1);
        }
        return ans;
    }
};
```


