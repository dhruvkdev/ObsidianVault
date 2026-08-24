> **Binary Lifting:** Precompute ancestors at powers of 2 to answer ancestor/LCA queries in `O(log N)`.

## 1. `up` Table

```
up[u][j] = 2^j-th ancestor of u
```

Recurrence:

```
up[u][j] = up[up[u][j-1]][j-1];
```

Build:

```
up[v][0] = parent;

for (int j = 1; j <= LOG; j++)
    up[v][j] = up[up[v][j-1]][j-1];
```

---

## 2. K-th Ancestor

Use the set bits of `k`:

```
int kthAncestor(int u, int k) {
    for (int j = LOG; j >= 0; j--) {
        if ((k >> j) & 1) {
            u = up[u][j];
            if (u == -1) return -1;
        }
    }
    return u;
}
```

Example:

```
k = 13 = 1101₂ = 8 + 4 + 1
```

So jump `+8`, `+4`, `+1`.

---

## 3. LCA

Use DFS entry/exit times:

```
tin[v] = ++timer;
// DFS subtree
tout[v] = ++timer;
```

Ancestor check:

```
bool isAncestor(int u, int v) {
    return tin[u] <= tin[v] &&
           tout[u] >= tout[v];
}
```

LCA:

```
int lca(int u, int v) {
    if (isAncestor(u, v)) return u;
    if (isAncestor(v, u)) return v;

    for (int j = LOG; j >= 0; j--) {
        if (!isAncestor(up[u][j], v))
            u = up[u][j];
    }

    return up[u][0];
}
```

### Idea

```
1. If u is ancestor of v → u
2. If v is ancestor of u → v
3. Otherwise lift u with largest safe jumps
4. parent(u) = LCA
```

---

## Complexity

```
Preprocessing : O(N log N)
K-th ancestor : O(log N)
LCA            : O(log N)
Memory         : O(N log N)
```

> **Remember:** Binary Lifting = **DP + powers of 2 + ancestor jumps**.