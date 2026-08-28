**Tags:** #codeforces #trees #lca #binary-lifting
**Link:**  [Codeforces 832D](https://codeforces.com/problemset/problem/832/D)

---

## Problem Statement

Misha and Grisha are funny boys, so they like to use new underground. The underground has $n$ stations connected with $n-1$ routes so that each route connects two stations, and it is possible to reach every station from any other.

The boys decided to have fun and came up with a plan. Namely, in some day in the morning Misha will ride the underground from station $s$ to station $f$ by the shortest path, and will draw with aerosol an ugly text "Misha was here" on every station he will pass through (including $s$ and $f$). After that on the same day at evening Grisha will ride from station $t$ to station $f$ by the shortest path and will count stations with Misha's text. After that at night the underground workers will wash the texts out, because the underground should be clean.

The boys have already chosen three stations $a$, $b$ and $c$ for each of several following days, one of them should be station $s$ on that day, another should be station $f$, and the remaining should be station $t$. They became interested how they should choose these stations $s$, $f$, $t$ so that the number Grisha will count is as large as possible. They asked you for help.

**Input**
The first line contains two integers $n$ and $q$ ($2 \le n \le 10^5, 1 \le q \le 10^5$) — the number of stations and the number of days.
The second line contains $n-1$ integers $p_2, p_3, \dots, p_n$ ($1 \le p_i \le n$). The integer $p_i$ means that there is a route between stations $p_i$ and $i$. It is guaranteed that it's possible to reach every station from any other.
The next $q$ lines contains three integers $a$, $b$ and $c$ each ($1 \le a, b, c \le n$) — the ids of stations chosen by boys for some day. Note that some of these ids could be same.

**Output**
Print $q$ lines. In the $i$-th of these lines print the maximum possible number Grisha can get counting when the stations $s$, $t$ and $f$ are chosen optimally from the three stations on the $i$-th day.

---

## My Solution

```cpp
/* Author: dhrv */
#include <bits/stdc++.h>
using namespace std;

#define fastio ios_base::sync_with_stdio(false); cin.tie(NULL);
#define all(x) (x).begin(), (x).end()
#define rall(x) (x).rbegin(), (x).rend()
#define sz(x) (int)(x).size()
#define pb push_back
#define f first
#define s second
#define pii pair<int, int>

#define int long long

const int inf = 1e18;
const int mod = 1e9 + 7;

template<typename T> bool chmin(T &a, T b) { if (a > b) { a = b; return true; } return false; }
template<typename T> bool chmax(T &a, T b) { if (a < b) { a = b; return true; } return false; }

template<typename T1, typename T2>
istream& operator>>(istream &is, pair<T1, T2> &p) { return is >> p.f >> p.s; }
template<typename T1, typename T2>
ostream& operator<<(ostream &os, const pair<T1, T2> &p) { return os << p.f << " " << p.s; }

template<typename T>
istream& operator>>(istream &is, vector<T> &v) { for (auto &x : v) is >> x; return is; }
template<typename T>
ostream& operator<<(ostream &os, const vector<T> &v) { for (auto &x : v) os << x << " "; return os; }

#ifdef LOCAL
#define dbg(x) cerr << #x << " = " << x << '\n'
#else
#define dbg(x)
#endif

void solve() {
    int n, m;
    cin>>n>>m;
    vector<vector<int>> g(n+1);
    for(int i=2; i<=n; i++){
        int x;
        cin>>x;
        g[i].pb(x);
        g[x].pb(i);
    }
    vector<vector<int>> up(n+1, vector<int> (21, 0));
    vector<int> d(n+1, 0);
    
    auto dfs = [&](const auto& self, int u, int p) -> void{
        d[u] = d[p] + 1;
        up[u][0] = p;
        for(auto& v: g[u]){
            if(v == p)continue;
            self(self, v, u);
        }
    };
    dfs(dfs, 1, 0);
    
    for(int j = 1; j < 21; j++){
        for(int i = 1; i <= n; i++){
            if(up[i][j-1] == 0)continue;
            up[i][j] = up[up[i][j-1]][j-1];
        }
    }
    
    auto lca = [&](int a, int b)->int{
        if(d[a] > d[b]){
            int diff = d[a] - d[b];
            for(int j = 20; j >= 0; j--){
                if((diff >> j) & 1){
                    a = up[a][ j];
                }
            }
        }else{
            int diff = d[b] - d[a];
            for(int j = 20; j >= 0; j--){
                if((diff >> j) & 1){
                    b = up[b][j];
                }
            }
        }
        for(int j = 20; j >= 0; j--){
            int u = up[a][j];
            int v = up[b][j];
            if(u == 0 || v == 0 || u == v){
                continue;
            }
            a = u;
            b = v;
        }
        return (a == b ? a : up[a][0]);
    };
    
    auto clca = [&](int r, int a, int b) -> int{
        int x = lca(a, r);
        int y = lca(b, r);
        if(x == r && y == r){
            return lca(a, b);
        }else if(x == r || y == r){
            return r;
        }else{
            vector<int> tmp = {x, y};
            tmp.pb(lca(a, b));
            sort(all(tmp), [&](const int& a, const int& b){
                return d[a] > d[b];
            });
            return tmp[0];
        }
    };
    
    auto dis = [&](int a, int b){
        int x = lca(a, b);
        return abs(d[x] - d[a]) + abs(d[x] - d[b]);
    };
    
    while(m--){
        int a, b, c;
        cin>>a>>b>>c;
        int ans = 0;
        int l1 = clca(a, b, c);
        int l2 = clca(b, a, c);
        int l3 = clca(c, a, b);
        chmax(ans, dis(l1, a)+1);
        chmax(ans, dis(l2, b)+1);
        chmax(ans, dis(l3, c)+1);
        cout<<ans<<"\n";
    }
}

int32_t main() {
    fastio;
    int tt = 1;
    // cin >> tt;
    while (tt--) {
        solve();
    }
    return 0;
}
```

## The Core Intuition: Dynamic Rooting

The problem asks us to find the maximum overlapping path for two people starting at nodes $s$ and $t$ and walking to a common destination $f$.

### 1. Translating Overlap to LCA

If two people start at $s$ and $t$ and walk to $f$, their paths will eventually merge at a specific junction and then continue together to $f$. The common overlap is exactly the path from this **meeting point** to $f$.

**The Insight:** If you imagine picking up the tree and dangling it by node $f$ (treating $f$ as the new root), the point where $s$ and $t$'s paths merge is exactly the **Lowest Common Ancestor of $s$ and $t$** in this new $f$-rooted tree.

Let's call this $\text{LCA}_f(s, t)$.

### 2. Finding $\text{LCA}_r(a, b)$ with a Fixed Root (The `clca` observation)

We precomputed binary lifting for a fixed root (node 1). We cannot afford to run DFS to re-root the tree for every query. We need a way to find $\text{LCA}_r(a, b)$ using only our standard 1-rooted `lca()` function.

**The Observation:**

Think about the geometry of the paths from $a \to 1$, $b \to 1$, and $r \to 1$.

The meeting point of $a$, $b$, and $r$ (which is exactly $\text{LCA}_r(a, b)$) acts as the central "hub" connecting these three nodes.

If we calculate the standard 1-rooted LCAs for all three pairs:

1. $x = \text{LCA}_1(a, r)$
    
2. $y = \text{LCA}_1(b, r)$
    
3. $z = \text{LCA}_1(a, b)$
    

Due to how trees branch, exactly two of these values will always be the same node, and the third will be deeper (further from root 1). **The central hub connecting $a, b,$ and $r$ is ALWAYS the deepest of these three LCAs.**

In my `clca` function, I initially handled the edge cases explicitly:

- `if (x == r && y == r)`: If $r$ is an ancestor of both $a$ and $b$ (in the 1-rooted tree), then rooting at $r$ doesn't change their relative structures. The answer is just $\text{LCA}_1(a, b)$.
    
- `else if (x == r || y == r)`: If $r$ is on the path between $a$ and root, or $b$ and root, then $r$ itself is the junction point.
    

But the final `else` block captures the universal mathematical truth: by pushing $x$, $y$, and $\text{LCA}_1(a, b)$ into an array and sorting by depth (`d[a] > d[b]`), we find the exact meeting point. This deepest-node logic actually handles _all_ cases universally.

_(Note for future revision: Because exactly two of the three LCAs are always identical, this central hub can be found in $O(1)$ without sorting using bitwise XOR: `return lca(a,b) ^ lca(a,r) ^ lca(b,r);`)_

### 3. Answering the Query

Since we are given $a, b, c$ but don't know which one should be the destination $f$ to maximize the overlap, we simply try all three possibilities:

1. Assume $a$ is the root/destination. Find $\text{LCA}_a(b, c)$. The overlap is `dist(LCA, a) + 1`.
    
2. Assume $b$ is the root/destination. Find $\text{LCA}_b(a, c)$. The overlap is `dist(LCA, b) + 1`.
    
3. Assume $c$ is the root/destination. Find $\text{LCA}_c(a, b)$. The overlap is `dist(LCA, c) + 1`.
    

The maximum of these three values is the answer.

## Editorial Solution

Let vertex $1$ be the root of the tree. For each vertex $i$ we calculate value $h_i$ — the distance to the root.

Now we can represent path $v_1 \to v_2$ as two paths: $v_1 \to \text{lca}(v_1, v_2)$ and $\text{lca}(v_1, v_2) \to v_2$.

Note that the number of edges in the intersection of two such paths $v_1 \to v_2$ and $u_1 \to u_2$ (where $h_{v_1} \le h_{v_2}$ and $h_{u_1} \le h_{u_2}$) is:

$\max(0, h_{\text{lca}(u_2, v_2)} - \max(h_{v_1}, h_{u_1}))$

We can calculate the LCA in $O(\log n)$ using binary lifting, or in $O(1)$ using RMQ.

Using the formula, we can easily calculate the answer for fixed $s$, $f$ and $t$. To answer the query, we consider all possible permutations of $a$, $b$ and $c$; there are only $3! = 6$ permutations.

Final asymptotics is $O(n \log n + q \log n)$ or $O(n + q)$, depending on the LCA search algorithm used.