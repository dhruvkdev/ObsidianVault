## [LeetCode ](https://leetcode.com/problems/count-number-of-teams/description/?envType=problem-list-v2&envId=binary-indexed-tree)

There are `n` soldiers standing in a line. Each soldier is assigned a **unique** `rating` value.

You have to form a team of 3 soldiers amongst them under the following rules:

- Choose 3 soldiers with index (`i`, `j`, `k`) with rating (`rating[i]`, `rating[j]`, `rating[k]`).
- A team is valid if: (`rating[i] < rating[j] < rating[k]`) or (`rating[i] > rating[j] > rating[k]`) where (`0 <= i < j < k < n`).

Return the number of teams you can form given the conditions. (soldiers can be part of multiple teams).

**Input:** rating = (2,5,3,4,1)
**Output:** 3
**Explanation:** We can form three teams given the conditions. (2,3,4), (5,4,1), (5,3,1).

arr: 2 5 3 4 1
leftGreater: 0 0 1 1 4
leftSmaller: 0 1 1 2 0
rightGreater: 3 0 1 0 0
rightSmaller: 1 3 1 1 0

Now, to make a decreasing sequence, we can select from leftGreater and rightSmaller, and to make an increasing sequence, we can select from leftSmaller and rightGreater. 

To implement these leftGreater and rightGreater, we'll use two Fenwick Trees.

## Code [[Fenwick Tree]]


```cpp[]
class FenwickTree{
    int n;
    vector<int> bits;
    public:
    FenwickTree(int n){
        this->n = n;
        bits.assign(n+1, 0);
    }
    void update(int id, int val){
        id++;
        while(id <= n){
            bits[id] += val;
            id += (id & -id);
        }
    }
    int query(int id){
        id++;
        int ans = 0;
        while(id > 0){
            ans += bits[id];
            id -= (id & -id);
        }
        return ans;
    }
};

class Solution {
public:
    int numTeams(vector<int>& rating) {
        int n = rating.size();
        int m = *max_element(rating.begin(), rating.end());
        FenwickTree* fwl = new FenwickTree(m+1);
        FenwickTree* fwr = new FenwickTree(m+1);
        vector<int>ls(n), lg(n), rs(n), rg(n);
        for(int i=0; i<n; i++){
            ls[i] = fwl->query(rating[i]-1);
            lg[i] = fwl->query(m)-fwl->query(rating[i]);
            fwl->update(rating[i], 1);
        }
        for(int i=n-1; i >= 0; i--){
            rs[i] = fwr->query(rating[i]-1);
            rg[i] = fwr->query(m)-fwr->query(rating[i]);
            fwr->update(rating[i], 1);
        }
        int ans = 0;
        for(int i=0; i<n; i++){
            ans += ls[i]*rg[i];
            ans += lg[i]*rs[i];
        }
        return ans;
    }
};
```
