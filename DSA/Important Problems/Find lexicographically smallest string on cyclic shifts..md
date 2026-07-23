## Problem

You are given a string, and you may cyclically rotate it any number of times. Find a **canonical representation** of the string so that every cyclic rotation maps to the same representation. This can then be used to efficiently check whether two strings are cyclic rotations of each other.

#### Tags
#rolling-hash #booth-algo #string

### Solution

Duplicate the string (`s += s`), so every cyclic rotation becomes a contiguous substring of length `n`.

Use a rolling hash to compute the hash of every rotation in `O(n)`. Since each rotation has a unique hash (with high probability), choose a fixed representative (e.g. the minimum hash) as the canonical representation of the rotation class.

Two strings are cyclic rotations of each other **iff** their canonical representations are equal.

> **Note:** If the problem specifically asks for the **lexicographically smallest rotation**, use **Booth's Algorithm**, which finds it in `O(n)`.


#### Question based on this
[LeetCode](https://leetcode.com/problems/minimum-number-of-string-groups-through-transformations/description/)

```cpp[]
#define ll long long
const ll mod = 53;
const ll mod1 = 2624385857;
ll power(ll a, ll b){
    ll ans = 1;
    a %= mod1;
    while(b){
        if(b&1)ans = (ans * a)%mod1;
        a = (a * a)%mod1;
        b >>= 1;
    }
    return ans;
}
const int N = 5e5 + 5;
ll modPowers[N];
bool pcd = 0;
void pc(){
    if(pcd)return;
    for(int i=0; i<N; i++){
        modPowers[i] = power(mod, i);
    }
    pcd = 1;
}
auto minCost = [&](string& curr)->ll{
	ll cost = 0;
	ll mini = LLONG_MAX;
	int len = curr.length();
	for(int i=len-1; i>=0; i--){
		cost += (curr[i]-'a')*modPowers[len-1-i];
	}
	mini = cost;
	ll ma = modPowers[len];
	curr += curr;
	int n = curr.length();
	for(int i=len; i<n; i++){
		cost = (cost * mod)%mod1;
		cost = ((cost - ((curr[i-len]-'a')*ma) + mod1)%mod1 + mod1)%mod1;
		cost = (cost + curr[i]-'a')%mod1;
		mini = min(cost, mini);
	}
	return mini;
};
```
