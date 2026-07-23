Given an array of integers `arr`, you are initially positioned at the first index of the array.

In one step you can jump from index `i` to index:

- `i + 1` where: `i + 1 < arr.length`.
- `i - 1` where: `i - 1 >= 0`.
- `j` where: `arr[i] == arr[j]` and `i != j`.

Return _the minimum number of steps_ to reach the **last index** of the array.

Notice that you can not jump outside of the array at any time.


## Idea: 
The standard BFS right??
Actually yes, this is the standard BFS, but with only one INSANE issue and optimization. For normal BFS, I'll make the map for storing indexes and eventually add them in queue, right.

Normie Solution:

```cpp[]
class Solution {
public:
    int minJumps(vector<int>& arr) {
        map<int, vector<int>>mp;
        int n = arr.size();
        for(int i=0; i<n; i++){
            mp[arr[i]].push_back(i);
        }
        vector<bool>vis(n, 0);
        queue<pair<int, int>>q;
        q.push({0, 0});
        vis[0] = 0;
        while(!q.empty()){
            auto [idx, cost] = q.front();
            q.pop();
            if(idx == n-1)return cost;
            if(idx+1 < n && !vis[idx+1]){
                q.push({idx+1, cost+1});
                vis[idx+1] = 1;
            }
            if(idx-1 >= 0 && !vis[idx-1]){
                q.push({idx-1, cost+1});
                vis[idx-1] = 1;
            }
            for(auto& p: mp[arr[idx]]){
                if(!vis[p]){
                    q.push({p, cost+1});
                    vis[p] = 1;
                }
            }
        }
        return n;
    }
};
```
The problem with this approach is:

```
for(auto& p: mp[arr[idx]]){
    if(!vis[p]){ ... }
}
```

Imagine an array where all elements are the same: `[7, 7, 7, 7, ..., 7, 11]`.

-  When you pop the first `7` (at index 0), you iterate through all $n-1$ other `7`s. You add them to the queue and mark them visited.
    
- When you pop the next `7` (at index 1), you iterate through all $n-1$ other `7`s _again_. Because of your `!vis[p]` check, you won't add them to the queue, but **the `for` loop still runs**.
    
- If you pop $n$ sevens, you run a loop of size $n$ every single time. This results in $O(n^2)$ time complexity.

**The Fix:** Once you process a specific value (like `7`), you have already found the absolute shortest path to every other `7` via the "value jump." You never need to check that value group again. You must clear the vector from the map immediately after iterating through it:


OG Code:

```cpp[]
class Solution {
public:
    int minJumps(vector<int>& arr) {
        unordered_map<int, vector<int>>mp;
        int n = arr.size();
        for(int i=0; i<n; i++){
            mp[arr[i]].push_back(i);
        }
        vector<bool>vis(n, 0);
        queue<pair<int, int>>q;
        q.push({0, 0});
        vis[0] = 1;
        while(!q.empty()){
            auto [idx, cost] = q.front();
            q.pop();
            if(idx == n-1)return cost;
            if(idx+1 < n && !vis[idx+1]){
                q.push({idx+1, cost+1});
                vis[idx+1] = 1;
            }
            if(idx-1 >= 0 && !vis[idx-1]){
                q.push({idx-1, cost+1});
                vis[idx-1] = 1;
            }
            for(auto& p: mp[arr[idx]]){
                if(!vis[p]){
                    q.push({p, cost+1});
                    vis[p] = 1;
                }
            }
            mp[arr[idx]].clear();
        }
        return n;
    }
};
```

- Just clearing the map every time results in performance enhancement from O(n^2) -> O(n). 