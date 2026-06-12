[LeetCode](https://leetcode.com/problems/maximum-total-subarray-value-ii/description/)
[[Segment Tree]]

You are given an integer array `nums` of length `n` and an integer `k`.

You must select **exactly** `k` **distinct** subarrays `nums[l..r]` of `nums`. Subarrays may overlap, but the exact same subarray (same `l` and `r`) **cannot** be chosen more than once.

The **value** of a subarray `nums[l..r]` is defined as: `max(nums[l..r]) - min(nums[l..r])`.

The **total value** is the sum of the **values** of all chosen subarrays.

Return the **maximum** possible total value you can achieve.

#### Idea:
This problem is very interesting as we obviously cannot check for all possible pairs as that will take $O(N^2 \space logN)$ time complexity. We need to check for only the most important pairs sort of, here helps the [[Merge k Sorted Arrays Using Min Heap]]
Using the idea used in the above algorithm, we can first take the best answer and then add the next best from that array, meaning same $i$ AND $j-1$ and then again pop the pq, and so on. 
This will result in $O((n+k) \space log K)$ time complexity.

### Detailed Explaination
Let's fix a starting index `l`.

Consider all subarrays starting from `l`:

```text
[l..n-1]
[l..n-2]
[l..n-3]
...
[l..l]
```

Let:

```text
v(l,r) = max(nums[l..r]) - min(nums[l..r])
```

Now what happens when we shrink the subarray?

```text
[l..r]
→
[l..r-1]
```

We remove exactly one element.

For every starting index `l`, we have a sorted list:

```text
L0 = {v(0,n-1), v(0,n-2), ...}

L1 = {v(1,n-1), v(1,n-2), ...}

L2 = {v(2,n-1), v(2,n-2), ...}

...
```

Every list is already sorted in decreasing order.

Now the problem becomes:

> Find the largest `k` values among multiple sorted lists.

This is a classic **K-way merge using a max heap**.

#### CODE:
```
#define ll long long
class PQNode{
public:
    int i;
    int j;
    int val;
    PQNode(int i=0, int j=0, int val=0){
        this->i = i;
        this->j = j;
        this->val = val;
    }
};
struct compare{
    bool operator()(const PQNode& a, PQNode& b) const {
        return a.val < b.val;
    }
};
class Node{
public:
    int val;
    int mi;
    int ma;
    Node(int val = -1, int mi = INT_MAX, int ma = INT_MIN){
        this->val = val;
        this->mi = mi;
        this->ma = ma;
    }
};
class SegTree{
public:
    int n;
    vector<Node> t;
    Node iden = Node();
    SegTree(int n){
        this->n = n;
        t.assign(4*n, iden);
    }
    void build(int v, int tl, int tr, vector<int>& a){
        if(tl == tr){
            t[v] = Node(a[tl], a[tl], a[tl]);
            return;
        }
        int tm = (tl + tr)>>1;
        build(v<<1, tl, tm, a);
        build(v<<1|1, tm+1, tr, a);
        t[v].mi = min(t[v<<1].mi, t[v<<1|1].mi);
        t[v].ma = max(t[v<<1].ma, t[v<<1|1].ma);
    }
    Node query(int v, int tl, int tr, int l, int r){
        if(l > tr || r < tl)return iden;
        if(l <= tl && r >= tr)return t[v];
        int tm = (tl + tr)>>1;
        Node ans = iden;
        Node left = query(v<<1, tl, tm, l, r);
        Node right = query(v<<1|1, tm+1, tr, l, r);
        ans.mi = min(left.mi, right.mi);
        ans.ma = max(left.ma, right.ma);
        return ans;
    }
};
class Solution {
public:
    long long maxTotalValue(vector<int>& nums, int k) {
        int n = nums.size();
        SegTree sg(n);
        sg.build(1, 0, n-1, nums);
        priority_queue<PQNode, vector<PQNode>, compare>pq;
        for(int i=0; i<n; i++){
            int j = n-1;
            Node curr = sg.query(1, 0, n-1, i, j);
            int val = curr.ma - curr.mi;
            pq.push(PQNode(i, j, val));
        }
        ll ans = 0;
        while(k--){
            auto curr = pq.top();
            pq.pop();
            ans += curr.val;
            int i = curr.i;
            int j = curr.j-1;
            if(i <= j){
                Node tmp = sg.query(1, 0, n-1, i, j);
                pq.push(PQNode(i, j, tmp.ma-tmp.mi));
            }
        }
        return ans;
    }
};
```
