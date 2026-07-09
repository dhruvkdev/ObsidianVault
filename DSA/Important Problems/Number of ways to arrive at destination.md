[LeetCode](https://leetcode.com/problems/number-of-ways-to-arrive-at-destination/)
[TUF+](https://takeuforward.org/plus/dsa/problems/number-of-ways-to-arrive-at-destination?subject=dsa&approach=bfs)

#### Tags: #dp #dijkstra
You are in a city that consists of `n` intersections numbered from `0` to `n - 1` with **bi-directional** roads between some intersections. The inputs are generated such that you can reach any intersection from any other intersection and that there is at most one road between any two intersections.

You are given an integer `n` and a 2D integer array `roads` where `roads[i] = [ui, vi, timei]` means that there is a road between intersections `ui` and `vi` that takes `timei` minutes to travel. You want to know in how many ways you can travel from intersection `0` to intersection `n - 1` in the **shortest amount of time**.

Return _the **number of ways** you can arrive at your destination in the **shortest amount of time**_. Since the answer may be large, return it **modulo** `109 + 7`.

**Example 1:**

![](https://assets.leetcode.com/uploads/2025/02/14/1976_corrected.png)

```txt
Input: n = 7, roads = [[0,6,7],[0,1,2],[1,2,3],[1,3,3],[6,3,3],[3,5,1],[6,5,1],[2,5,1],[0,4,5],[4,6,2]]
Output: 4
Explanation: The shortest amount of time it takes to go from intersection 0 to intersection 6 is 7 minutes.
The four ways to get there in 7 minutes are:
- 0 ➝ 6
- 0 ➝ 4 ➝ 6
- 0 ➝ 1 ➝ 2 ➝ 5 ➝ 6
- 0 ➝ 1 ➝ 3 ➝ 5 ➝ 6

Example 2

Input: n = 2, roads = [[1,0,10]]
Output: 1
Explanation: There is only one way to go from intersection 0 to intersection 1, and it takes 10 minutes.
```


**Constraints:**

- `1 <= n <= 200`
- `n - 1 <= roads.length <= n * (n - 1) / 2`
- `roads[i].length == 3`
- `0 <= ui, vi <= n - 1`
- `1 <= timei <= 109`
- `ui != vi`
- There is at most one road connecting any two intersections.
- You can reach any intersection from any other intersection.


### Approach
The problem is pretty straight forward, we first need to find the shortest distance using [[Dijkstra Algorithm]] and then backtrack to find the number of ways. 
There is just one issue that the standard `backtracking` will fail as it may have a lot of branches.
And if we see that the normal recursion is giving us TLE then we move to `DP`. That's it, just also make sure to use `long long` instead of `int` to avoid overflow.

## Code
```cpp[]
class Solution{
    using ll = long long;
    using pii = pair<ll, ll>;
    const int mod = 1e9 + 7;
    int backtrack(int node, vector<ll>&dis, vector<vector<pii>>& g, vector<ll>& dp){
        if(node == 0){
            return 1;
        }
        if(dp[node] != -1)return dp[node];
        int curr = 0;
        for(auto& [c, wt]: g[node]){
            if(dis[c]+wt == dis[node]){
                curr = (curr + backtrack(c, dis, g, dp))%mod;
            }
        }
        return dp[node] = curr;
    }
public:
    int countPaths(int n, vector<vector<int>> &roads) {
        vector<vector<pii>>g(n);
        for(auto& i: roads){
            g[i[0]].push_back({i[1], i[2]});
            g[i[1]].push_back({i[0], i[2]});
        }
        const ll inf = 1e18;
        vector<ll>dis(n, inf);
        dis[0] = 0;
        priority_queue<pii, vector<pii>, greater<pii>>pq;
        pq.push({0, 0});
        while(!pq.empty()){
            auto [wt, curr] = pq.top();
            pq.pop();
            if (wt > dis[curr]) continue;
            for(auto& [c, cwt]: g[curr]){
                if(dis[c] <= wt+cwt)continue;
                dis[c] = wt + cwt;
                pq.push({wt + cwt, c});
            }
        }
        vector<ll>dp(n, -1);
        int ans = backtrack(n-1, dis, g, dp);
        return ans;
    }
};
```
