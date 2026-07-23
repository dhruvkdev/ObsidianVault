[LeetCode](https://leetcode.com/problems/maximum-sum-queries/description/?envType=problem-list-v2&envId=binary-indexed-tree)

You are given two **0-indexed** integer arrays `nums1` and `nums2`, each of length `n`, and a **1-indexed 2D array** `queries` where `queries[i] = [xi, yi]`.

For the `ith` query, find the **maximum value** of `nums1[j] + nums2[j]` among all indices `j` `(0 <= j < n)`, where `nums1[j] >= xi` and `nums2[j] >= yi`, or **-1** if there is no `j` satisfying the constraints.

Return _an array_ `answer` _where_ `answer[i]` _is the answer to the_ `ith` _query._


## Idea
[Full Video Solution](https://www.youtube.com/watch?v=NoEtwEeLGNI)

The main idea is to firstly find the `dominator points` which are the points which dominates other points in their presence.

Once the `dominator points` are found, by using monotonically decreasing stacks. We can build an array such that the x-values are in sorted order and vice versa for y-values. We can then proceed to find the index of the search region using binary search and then finally use [[Segment Tree]] for finding the max answer in that region.

```cpp[]
class SegTree{
public:
    int n;
    vector<int> t;
    SegTree(int n){
        this->n = n;
        t.assign(4*n, 0);
    }
    void build(vector<vector<int>>& a, int v, int tl, int tr){
        if(tl == tr){
            t[v] = a[tl][2];
            return;
        }
        int tm = (tl + tr) >> 1;
        build(a, v << 1, tl, tm);
        build(a, v << 1 | 1, tm+1, tr);
        t[v] = max(t[v << 1], t[v << 1 | 1]);
    }
    int query(int v, int tl, int tr, int l, int r){
        if(l > tr || r < tl)return -1;
        if(l <= tl && r >= tr)return t[v];
        int tm = (tl + tr) >> 1;
        int left = query(v << 1, tl, tm, l, r);
        int right = query(v << 1 | 1, tm+1, tr, l, r);
        return max(left, right);
    }
};
class Solution {
public:
    vector<int> maximumSumQueries(vector<int>& nums1, vector<int>& nums2, vector<vector<int>>& queries) {
        int n = nums1.size();
        vector<pair<int, int>>a1;
        a1.reserve(n);
        for(int i=0; i<n; i++){
            a1.push_back({nums1[i], nums2[i]});
        }
        sort(a1.begin(), a1.end(), [](pair<int, int>& a, pair<int, int>& b){
            if(a.first == b.first)return a.second < b.second;
            return a.first < b.first;
        });
        stack<pair<int, int>>s;
        for(int i=0; i<n; i++){
            if(s.empty()){
                s.push(a1[i]);
            }else{
                if(s.top().first >= a1[i].first && s.top().second >= a1[i].second){
                    continue;
                }else{
                    while(!s.empty() && s.top().first <= a1[i].first && s.top().second <= a1[i].second)s.pop();
                    s.push(a1[i]);
                }
            }
        }
        vector<vector<int>> dom;
        dom.reserve(s.size());
        while(!s.empty()){
            dom.push_back({s.top().first, s.top().second, s.top().first+s.top().second});
            s.pop();
        }
        SegTree sg(dom.size());
        sg.build(dom, 1, 0, dom.size()-1);
        auto f = [&](int tar){
            int low = 0, high = dom.size()-1, ans = -1;
            while(low <= high){
                int mid = (low + high) >> 1;
                if(dom[mid][0] >= tar){
                    ans = mid;
                    low = mid+1;
                }else high = mid-1;
            }
            return ans;
        };
        auto g = [&](int tar){
            int low = 0, high = dom.size()-1, ans = -1;
            while(low <= high){
                int mid = (low + high) >> 1;
                if(dom[mid][1] >= tar){
                    ans = mid;
                    high = mid-1;
                }else low = mid+1;
            }
            return ans;
        };
        vector<int>ans;
        ans.reserve(queries.size());
        for(auto& q: queries){
            int x = f(q[0]);
            int y = g(q[1]);
            if(x == -1 || y == -1){
                ans.push_back(-1);
                cout<<"\n";
            }else{
                ans.push_back(sg.query(1, 0, dom.size()-1, y, x));
            }
        }
        return ans;
    }
};
```
