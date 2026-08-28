![[Pasted image 20260828144913.png]]
[[Binary Lifting]]
## Problem Idea

We are given a tree and three vertices `a, b, c`.

We need to assign them to:

- `s` = Misha's starting station
- `f` = common destination
- `t` = Grisha's starting station

Misha travels along the shortest path `s → f`.

Grisha travels along the shortest path `t → f`.

We want to **maximize the number of vertices that belong to both paths**.

Since the graph is a tree, there is exactly one path between any two vertices.

---
## Code
```cpp
/* Author: lolzxii */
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

---

# 1. First Observation: What Does Grisha Actually Count?

Suppose we fix:

```text
s → f
t → f
```

Misha paints every vertex on `s → f`.

Grisha visits every vertex on `t → f`.

Therefore, Grisha counts exactly the number of vertices in:

```text
path(s, f) ∩ path(t, f)
```

So the problem becomes:

> For the three given vertices, choose which one is `f` such that the two paths ending at `f` have the largest intersection.

There are only **3 choices for `f`**.

For example:

```text
f = a
s = b
t = c
```

Then we need the intersection of:

```text
path(b, a)
path(c, a)
```

---

# 2. Key Observation: The Common Part Is a Path Ending at `f`

Consider:

```text
		a
		|
		...
		|
        x
       / \
      ... ...
     /       \
    b         c
     \       /
       ...
```

The two paths

```text
b → a
c → a
```

eventually merge at some vertex `x`.

After reaching `x`, both paths are forced to follow the exact same route:

```text
x → ... → a
```

Therefore:

> The intersection of `path(b,a)` and `path(c,a)` is exactly `path(x,a)`.

So the number of common vertices is:

```text
dist(x, a) + 1
```

The `+1` is because we are counting **vertices**, while `dist` counts edges.

The only question is:

> How do we find this merging vertex `x`?

---

# 3. Observation: `x` Is an LCA — But With `f` as the Root

If we temporarily consider `a` to be the root, then:

```text
b
 \
  ...
   \
    x
   /
  ...
 /
c
```

The first common vertex encountered when moving from `b` and `c` towards `a` is precisely:

```text
LCA(b, c)   [when the tree is rooted at a]
```

So:

```text
x = LCA_a(b, c)
```

where the subscript means:

> LCA of `b` and `c` assuming `a` is the root.

This is the important conceptual reason we need **CLCA**.

I think of it as:

```text
CLCA(root, u, v)
    = LCA(u, v) if the tree were rooted at `root`
```

Thus, if `f = a`:

```text
common vertices
    = dist(CLCA(a, b, c), a) + 1
```

Similarly:

```text
f = b:
    dist(CLCA(b, a, c), b) + 1

f = c:
    dist(CLCA(c, a, b), c) + 1
```

Take the maximum of the three.

---

# 4. But How Do We Find LCA With an Arbitrary Root?

This is the second important observation.

We don't actually want to reroot the tree for every query.

The tree can be rooted **once**, say at vertex `1`.

Then we preprocess normal LCA:

```text
LCA(u, v)
```

with respect to root `1`.

Now we need to simulate:

```text
LCA(u, v) assuming r is the root
```

using only LCAs from the original root `1`.

---

# 5. CLCA Observation

Let:

```text
x = LCA(u, r)       // normal LCA, root = 1
y = LCA(v, r)
z = LCA(u, v)
```

There are only a few possibilities.

The rerooted LCA of `u` and `v` with root `r` must be one of:

```text
LCA(u, v)
LCA(u, r)
LCA(v, r)
```

So:

```text
CLCA(r, u, v)
    = deepest among { LCA(u,v), LCA(u,r), LCA(v,r) }
```

with the appropriate special case when `r` itself is involved.

A convenient way to understand this is geometrically.

The three vertices:

```text
u, v, r
```

form a Y-shaped structure in the tree.

There is one central branching point. Depending on which vertex is chosen as the root, the LCA of the other two becomes one of the three important vertices around this Y.

Therefore, the rerooted LCA must be among:

```text
LCA(u,v)
LCA(u,r)
LCA(v,r)
```

---

# 6. Why "Deepest"?

We rooted the original tree at `1`.

For vertices on the same ancestor chain, the one with the larger depth is the one farther away from root `1`.

The relevant rerooted LCA is the vertex closest to `u` and `v` in the original rooted representation, which corresponds to the deepest candidate among the three candidates above.

So conceptually:

```text
CLCA(r,u,v)
= deepest(
      LCA(u,v),
      LCA(u,r),
      LCA(v,r)
  )
```

This is the standard **rerooted LCA trick**.

---

# 7. Understanding the `clca` Code

The code computes:

```cpp
int x = lca(a, r);
int y = lca(b, r);
```

and also uses:

```cpp
lca(a, b)
```

So the three candidates are:

```text
x = LCA(a, r)
y = LCA(b, r)
z = LCA(a, b)
```

There are three situations.

### Case 1: Both `a` and `b` are below `r`

If:

```cpp
x == r && y == r
```

then neither `a` nor `b` lies in the same ancestor branch through some node below `r`.

The common ancestor of `a` and `b` is simply:

```cpp
LCA(a, b)
```

So:

```cpp
return lca(a, b);
```

---

### Case 2: Exactly one reaches `r`

If:

```cpp
x == r || y == r
```

then when the tree is rooted at `r`, the path from one vertex to the other passes through `r`.

Therefore their LCA under root `r` is:

```cpp
r
```

So:

```cpp
return r;
```

---

### Case 3: Neither reaches `r`

Then the answer is one of:

```text
LCA(a,r)
LCA(b,r)
LCA(a,b)
```

and we choose the deepest one.

The code does exactly that:

```cpp
vector<int> tmp = {x, y};
tmp.pb(lca(a, b));

sort(tmp, [&](const int& a, const int& b){
    return d[a] > d[b];
});

return tmp[0];
```

So the entire `clca` idea is:

> **Rerooting changes the LCA, but the new LCA can only be one of the three ordinary LCAs formed by the three relevant vertices. Pick the deepest candidate.**

---

# 8. How Do We Calculate Distance?

Once we know the common endpoint `x`, we need:

```text
dist(x, f)
```

We already have depths from the fixed root `1`.

For any two vertices `u, v`:

```text
L = LCA(u,v)
```

Then:

```text
dist(u,v)
    = depth[u] + depth[v] - 2*depth[L]
```

In the code this is written as:

```cpp
int x = lca(a, b);
return abs(d[x] - d[a]) + abs(d[x] - d[b]);
```

Since `x` is an ancestor of both `a` and `b`, this is equivalent to:

```text
(depth[a] - depth[x]) + (depth[b] - depth[x])
```

---

# 9. Putting the Query Together

For every query `(a,b,c)`, there are only three meaningful choices for the final station `f`.

### Choice 1

```text
f = a
s = b
t = c
```

The common path is:

```text
CLCA(a,b,c) → a
```

Number of common vertices:

```text
dist(CLCA(a,b,c), a) + 1
```

### Choice 2

```text
f = b
s = a
t = c
```

Answer:

```text
dist(CLCA(b,a,c), b) + 1
```

### Choice 3

```text
f = c
s = a
t = b
```

Answer:

```text
dist(CLCA(c,a,b), c) + 1
```

Take the maximum.

This is exactly what the code does:

```cpp
int l1 = clca(a, b, c);
int l2 = clca(b, a, c);
int l3 = clca(c, a, b);

chmax(ans, dis(l1, a)+1);
chmax(ans, dis(l2, b)+1);
chmax(ans, dis(l3, c)+1);
```

---

# 10. Why Only 3 Cases Instead of 6 Permutations?

At first glance there are:

```text
3! = 6
```

ways to assign `(a,b,c)` to `(s,f,t)`.

But `s` and `t` are symmetric.

For example:

```text
s = a, f = b, t = c
```

and

```text
s = c, f = b, t = a
```

produce the same two paths:

```text
path(a,b)
path(c,b)
```

Their intersection is identical.

So we only need to choose the destination `f`.

There are exactly:

```text
3 choices for f
```

and the other two vertices automatically become `s` and `t`.

---

# 11. Binary Lifting / Normal LCA

We root the tree at `1`.

For every vertex `u` store:

```text
depth[u]
up[u][j]
```

where:

```text
up[u][j] = 2^j-th ancestor of u
```

We preprocess these values with:

```text
up[u][0] = parent[u]

up[u][j] = up[ up[u][j-1] ][j-1]
```

Then `LCA(u,v)` works in `O(log n)`:

1. Bring the deeper vertex up until both have the same depth.
2. Starting from the largest jump, move both vertices upward whenever their `2^j`-th ancestors are different.
3. Once they are directly below their LCA, return their parent.

Therefore:

```text
LCA = O(log n)
```

and consequently:

```text
CLCA = O(log n)
distance = O(log n)
```

---

# 12. Editorial's Alternative View: Intersection of Two Paths

The editorial gives a slightly more general way to look at the same problem.

Root the tree at `1` and define:

```text
h[v] = depth[v] = distance from root to v
```

Any path:

```text
v1 → v2
```

can be represented as:

```text
v1 → LCA(v1,v2) → v2
```

Now consider two paths:

```text
v1 → v2
u1 → u2
```

where:

```text
h[v1] ≤ h[v2]
h[u1] ≤ h[u2]
```

The number of **edges** in their intersection is:

```text
max(
    0,
    h[LCA(u2,v2)] - max(h[v1], h[u1])
)
```

Therefore the number of **vertices** in the intersection is:

```text
max(
    0,
    h[LCA(u2,v2)] - max(h[v1],h[u1]) + 1
)
```

The editorial then says we can simply try all `3! = 6` permutations of `(a,b,c)` as `(s,f,t)`.

Since `s` and `t` are symmetric, the six cases effectively reduce to three unique cases, which is the approach used in this solution.

---

# 13. The Big Mental Model

The problem initially looks like:

> "Three stations, choose `s,f,t`, then calculate how many stations two paths have in common."

The useful chain of observations is:

```text
Two routes
    ↓
Need their intersection
    ↓
Both routes end at f
    ↓
Their intersection is one continuous path ending at f
    ↓
Find where the two routes merge
    ↓
That merging point is LCA(s,t) when f is the root
    ↓
Need LCA with an arbitrary root
    ↓
Use the rerooted-LCA / CLCA trick
    ↓
CLCA(r,u,v) is among:
    LCA(u,v), LCA(u,r), LCA(v,r)
    ↓
Choose the deepest relevant candidate
    ↓
Common vertices = distance(CLCA, f) + 1
    ↓
Try f = a, b, c
    ↓
Take maximum
```

This is the core intuition I would remember from the problem.

---

# 14. Complexity

Preprocessing:

```text
DFS:              O(n)
Binary lifting:   O(n log n)
```

Each query:

```text
3 CLCA computations
+ distance calculations
= O(log n)
```

Therefore:

```text
Total: O(n log n + q log n)
Memory: O(n log n)
```

With an `O(1)` LCA algorithm such as Euler Tour + RMQ, the editorial notes that this can be reduced to:

```text
O(n + q)
```

but binary lifting is simpler and easily fast enough for:

```text
n, q ≤ 10^5
```

---

# 15. One-Line Takeaway

> **For each possible destination `f`, the common part of the paths `s→f` and `t→f` is the path from `f` to `LCA(s,t)` when the tree is rooted at `f`; compute this rerooted LCA using the three ordinary LCAs under a fixed root.**