### Tags:
#trees #virtual_tree #dfs #greedy #constructive

[Codeforces](https://codeforces.com/problemset/problem/2244/F)
![[Pasted image 20260926151333.png]]
![[Pasted image 20260926151400.png]]

---
### Approach 1: My Solution (Virtual Tree + Subtree Leaf Aggregation)

> [!lightbulb] Core Intuition & Thought Process
> 1. **What makes a node valid?** At any internal node $u$, the values of the leaves across its children's subtrees must be sortable via a cyclic shift of $u$'s children. If we flatten the children's subtrees into a single array `tmp` (where each child's subtree is already internally sorted), `tmp` is valid if and only if it is a **cyclic shift of a sorted array** (i.e., at most one drop where `tmp[i] < tmp[i - 1]`, and if a drop exists, `tmp[0] >= tmp.back()`).
> 2. **Why Naive DFS TLEs ($O(N^2 \log N)$):** We don't need the whole tree! In the original tree, there can be long unary chains of internal nodes ($a[u] = 0$) where each node has only a single child. Passing and re-sorting the entire `tmp` vector step-by-step up a chain of length $O(N)$ does redundant work and triggers TLE.
> 3. **Compressing to the Minimum Needed Vertices (Virtual Tree):** A cyclic shift only matters at **branching points** (LCAs of leaves). By building a **Virtual Tree** using only the non-zero leaf nodes (`a[i] > 0`) and their pairwise LCAs:
>    - Every degree-2 chain is collapsed into a single direct edge.
>    - We only store and process the **minimum vertices needed** (at most $2K - 1$ nodes for $K$ leaves, where every internal node branches).
>    - Combined with fail-fast pruning (`if (f != 0) return;`), we immediately abort as soon as any subtree violates the cyclic sorted property.

### Implementation (Virtual Tree)
```cpp
void solve() {
    int n;
    cin >> n;
    vector<vector<int>> g(n);
    for (int i = 1; i < n; i++) {
        int p;
        cin >> p;
        p--;
        g[i].pb(p);
        g[p].pb(i);
    }
    vector<int> a(n);
    cin >> a;
    vector<int> l;
    for (int i = 1; i < n; i++) {
        if (a[i]) l.pb(i);
    }

    // 1. Preprocess LCA via Binary Lifting & Euler Tour (tin/tout)
    vector<vector<int>> vt(n);
    vector<int> tin(n), tout(n), d(n, 0);
    int timer = 0;
    vector<vector<int>> up(n, vector<int>(21, -1));
    auto dfs1 = [&](const auto& self, int u, int p) -> void {
        tin[u] = timer++;
        up[u][0] = p;
        for (auto& v : g[u]) {
            if (v == p) continue;
            d[v] = d[u] + 1;
            self(self, v, u);
        }
        tout[u] = timer++;
    };
    dfs1(dfs1, 0, -1);

    for (int j = 1; j < 21; j++) {
        for (int i = 0; i < n; i++) {
            if (up[i][j - 1] == -1) continue;
            up[i][j] = up[up[i][j - 1]][j - 1];
        }
    }

    auto lca = [&](int u, int v) {
        if (d[u] < d[v]) swap(u, v);
        int diff = d[u] - d[v];
        for (int j = 20; j >= 0; j--) {
            if ((diff >> j) & 1) u = up[u][j];
        }
        for (int j = 20; j >= 0; j--) {
            int x = up[u][j], y = up[v][j];
            if (x == -1 || y == -1 || x == y) continue;
            u = x; v = y;
        }
        return (u == v ? u : up[u][0]);
    };

    // 2. Construct Virtual Tree over non-zero nodes
    sort(all(l), [&](int& x, int& y) { return tin[x] < tin[y]; });
    vector<int> res = l;
    for (int i = 1; i < sz(l); i++) {
        res.pb(lca(res[i], res[i - 1]));
    }
    res.pb(0);
    sort(all(res), [&](int& x, int& y) { return tin[x] < tin[y]; });
    res.erase(unique(all(res)), res.end());
    for (int i = 1; i < sz(res); i++) {
        vt[lca(res[i], res[i - 1])].pb(res[i]);
    }

    // 3. Check if array is a valid cyclic shift of a sorted array
    auto is = [&](vector<int>& vec) {
        if (vec.size() <= 2) return true;
        int cnt = 0;
        for (int i = 1; i < sz(vec); i++) {
            cnt += (vec[i] < vec[i - 1]);
        }
        if (cnt == 0) return true;
        if (cnt > 1) return false;
        return vec[0] >= vec.back();
    };

    // 4. Bottom-up validation on Virtual Tree
    bool f = 0;
    vector<int> vec;
    auto dfs = [&](const auto& self, int u, int p, vector<int>& par) -> void {
        if (f != 0) return;
        vector<int> tmp;
        for (auto& v : vt[u]) {
            if (v == p) continue;
            if (a[v]) tmp.pb(a[v]);
            self(self, v, u, tmp);
        }
        if (!is(tmp)) {
            f = 1;
            return;
        }
        sort(all(tmp));
        for (auto& x : tmp) par.pb(x);
    };
    dfs(dfs, 0, -1, vec);
    f |= !is(vec);

    cout << (f ? "NO\n" : "YES\n");
}
```

## Approach 2: Editorial Solution (Bottom-Up Range Summary in $O(N)$)

> [!tip] Why Virtual Tree Was Overkill
> 
> In My Solution, we passed the **entire vector of leaves** up to the parent to verify that adjacent children fit together without inversions.
> 
> However, once a child's subtree is internally sorted, we don't need every element inside it—we only care about its **minimum value** ($mn$) and **maximum value** ($mx$)!
> 
> - In any valid arrangement, the leaves of a subtree must form a **contiguous segment** of values $[mn_u, mx_u]$.
>     
> - When checking an internal node $u$, we look at its children in cyclic order. A cyclic neighbor pair `(prev_child, next_child)` forms a **gap** if:
>     
>     $$mn_{\text{next}} \neq mx_{\text{prev}} + 1$$
>     
> - For $u$'s children to be cyclically shiftable into a single contiguous sorted segment, **all children must be valid** and there can be **at most $1$ gap** around the cycle (which corresponds to the break between the maximum element of $u$'s subtree and the minimum element of $u$'s subtree).
>     

### Clean $O(N)$ Implementation
```cpp
void solve() {
    int n;
    cin >> n;
    vector<vector<int>> g(n);
    for (int i = 1; i < n; i++) {
        int p;
        cin >> p;
        p--;
        g[p].pb(i); // Keep directed edges in given child order
    }
    vector<int> a(n);
    cin >> a;

    vector<int> mn(n, inf), mx(n, -inf);
    bool ok = true;

    auto dfs = [&](const auto& self, int u) -> void {
        if (g[u].empty()) {
            // Leaf node
            mn[u] = mx[u] = a[u];
            return;
        }

        for (int v : g[u]) {
            self(self, v);
            chmin(mn[u], mn[v]);
            chmax(mx[u], mx[v]);
        }

        int k = sz(g[u]);
        int gaps = 0;
        for (int i = 0; i < k; i++) {
            int curr = g[u][i];
            int nxt = g[u][(i + 1) % k]; // Cyclic neighbor
            if (mn[nxt] != mx[curr] + 1) {
                gaps++;
            }
        }

        if (gaps > 1) ok = false;
    };

    dfs(dfs, 0);
    cout << (ok ? "YES\n" : "NO\n");
}
```

## Key Takeaway & Reflection

> [!summary] Compressing the Tree vs. Compressing the State
> - **My instinct:** The bottleneck is the _tree topology_ (long chains copying large vectors), so compress the tree using a **Virtual Tree**.
>     
> - **Editorial instinct:** The bottleneck is the _state size_ (storing all leaves in `vector<int> tmp`), so compress the state of each subtree into an $O(1)$ interval `[mn, mx]`.
>     
> - **Rule of Thumb:** Whenever you find yourself passing sorted vectors up a tree to check adjacency/sortedness, ask: _"Can a sorted subtree be completely represented by just its `(min, max, size)`?"_ If yes, you can drop the complexity to pure $O(N)$ without heavy machinery.

