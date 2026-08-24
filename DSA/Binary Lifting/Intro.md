
> [!summary]  
> **Binary Lifting** is a technique used to efficiently find the **K-th ancestor** of a node in a tree and is commonly used to solve **Lowest Common Ancestor (LCA)** queries.

## 1. Core Idea

Suppose we want to find the `K`-th ancestor of a node `u`.

Instead of moving upward one node at a time, we pre-compute jumps of powers of `2`:

- `2⁰ = 1` step upward
    
- `2¹ = 2` steps upward
    
- `2² = 4` steps upward
    
- `2³ = 8` steps upward
    
- ...
    

Then we can represent `K` in binary and jump using the set bits of `K`.

For example:

```text
K = 13 = 1101₂
```

So:

```text
13 = 8 + 4 + 1
```

Therefore, the 13-th ancestor can be found using:

```text
+8 → +4 → +1
```

This reduces a query from **O(K)** to **O(log K)**.

---

## 2. DP / `up` Table

We maintain:

```cpp
up[u][j]
```

where:

> `up[u][j]` = the `2^j`-th ancestor of node `u`.

For example:

```text
up[u][0] = 1st ancestor
up[u][1] = 2nd ancestor
up[u][2] = 4th ancestor
up[u][3] = 8th ancestor
...
```

### Recurrence

To find the `2^j`-th ancestor, we can make **two jumps of `2^(j-1)`**:

```cpp
up[u][j] = up[up[u][j-1]][j-1];
```

In other words:

```text
u
│
│ 2^(j-1)
▼
up[u][j-1]
│
│ 2^(j-1)
▼
up[up[u][j-1]][j-1]
```

Therefore:

```text
2^j = 2^(j-1) + 2^(j-1)
```

This is essentially **dynamic programming**, because column `j` is computed using the previously computed column `j-1`.

---

## 3. Building the Table

During DFS, we initialize:

```cpp
up[v][0] = p;
```

where `p` is the parent of `v`.

Then:

```cpp
for (int i = 1; i <= l; ++i)
    up[v][i] = up[up[v][i-1]][i-1];
```

So while traversing the tree, we compute all the powers-of-two ancestors for each node.

### Example

Consider:

```text
        1
        │
        2
        │
        3
        │
        4
        │
        5
```

For node `5`:

```text
up[5][0] = 4      // 1 step
up[5][1] = 3      // 2 steps
up[5][2] = 1      // 4 steps
```

So the table lets us jump over multiple ancestors at once.

---

# 4. Finding the K-th Ancestor

Once the `up` table is built, we can find the K-th ancestor by examining the binary representation of `K`.

```cpp
int kth_ancestor(int u, int k)
{
    for (int i = 0; i <= l; ++i)
    {
        if (k & (1 << i))
            u = up[u][i];
    }

    return u;
}
```

### Example

Suppose:

```text
k = 13
```

Binary representation:

```text
13 = 1101₂
```

Set bits are:

```text
8, 4, 1
```

Therefore:

```text
u
 └── +8
      └── +4
           └── +1
```

Total:

```text
8 + 4 + 1 = 13
```

### Complexity

|Operation|Complexity|
|---|--:|
|Preprocessing|`O(N log N)`|
|K-th ancestor query|`O(log N)`|
|Memory|`O(N log N)`|

---

# 5. Binary Lifting for LCA

Binary Lifting can also be used to find the **Lowest Common Ancestor (LCA)** of two nodes.

> [!note]  
> **LCA(u, v)** is the deepest node that is an ancestor of both `u` and `v`.

For example:

```text
          1
        /   \
       2     3
      / \   / \
     4   5 6   7
```

```text
LCA(4, 5) = 2
LCA(4, 6) = 1
LCA(6, 7) = 3
```

---

# 6. `tin` and `tout`

To efficiently check whether one node is an ancestor of another, we use **DFS entry and exit times**.

For every node:

```cpp
tin[v] = ++timer;
```

when DFS enters the node.

And:

```cpp
tout[v] = ++timer;
```

when DFS finishes processing the node.

A node `u` is an ancestor of `v` if:

```cpp
tin[u] <= tin[v] && tout[u] >= tout[v]
```

So:

```cpp
bool is_ancestor(int u, int v)
{
    return tin[u] <= tin[v] && tout[u] >= tout[v];
}
```

### Why does this work?

DFS completely processes a subtree before leaving it.

Therefore, if `u` is an ancestor of `v`, then:

```text
tin[u] < tin[v]
```

and:

```text
tout[v] < tout[u]
```

So the interval of `v` is completely contained inside the interval of `u`.

```text
u: |-------------------------|
v:      |------------|
```

---

# 7. LCA Algorithm

First handle the easy cases:

```cpp
if (is_ancestor(u, v))
    return u;

if (is_ancestor(v, u))
    return v;
```

If neither node is an ancestor of the other, we try to move `u` upward.

We start from the largest possible jump:

```cpp
for (int i = l; i >= 0; --i)
{
    if (!is_ancestor(up[u][i], v))
        u = up[u][i];
}
```

The idea is:

> Move `u` upward as far as possible while making sure we **do not move above the LCA**.

After the loop, `u` is immediately below the LCA.

Therefore:

```cpp
return up[u][0];
```

gives the LCA.

---

# 8. Complete LCA Implementation

```cpp
int n, l;
vector<vector<int>> adj;

int timer;
vector<int> tin, tout;
vector<vector<int>> up;

void dfs(int v, int p)
{
    tin[v] = ++timer;
    up[v][0] = p;

    for (int i = 1; i <= l; ++i)
        up[v][i] = up[up[v][i - 1]][i - 1];

    for (int u : adj[v])
    {
        if (u != p)
            dfs(u, v);
    }

    tout[v] = ++timer;
}

bool is_ancestor(int u, int v)
{
    return tin[u] <= tin[v] &&
           tout[u] >= tout[v];
}

int lca(int u, int v)
{
    if (is_ancestor(u, v))
        return u;

    if (is_ancestor(v, u))
        return v;

    for (int i = l; i >= 0; --i)
    {
        if (!is_ancestor(up[u][i], v))
            u = up[u][i];
    }

    return up[u][0];
}

void preprocess(int root)
{
    tin.resize(n);
    tout.resize(n);

    timer = 0;

    l = ceil(log2(n));

    up.assign(n, vector<int>(l + 1));

    dfs(root, root);
}
```

---

# 9. Important Details

### Why `l = ceil(log2(n))`?

A tree with `N` nodes has a maximum depth of `N - 1`.

We need enough powers of `2` to cover that depth.

Therefore:

```cpp
l = ceil(log2(n));
```

gives us approximately `log₂(N)` levels.

---

### Why `dfs(root, root)`?

For the root, we don't have a real parent.

We can simply make the root its own parent:

```cpp
dfs(root, root);
```

Therefore:

```cpp
up[root][0] = root;
```

and consequently all higher ancestors of the root are also the root.

This prevents invalid ancestor indices during binary lifting.

---

# 10. Complexity

For a tree with `N` nodes:

### Preprocessing

Each node stores approximately `log₂(N)` ancestors:

```text
N × log N
```

So:

```text
Time:  O(N log N)
Space: O(N log N)
```

### K-th Ancestor

We inspect each bit of `K`:

```text
Time: O(log N)
```

### LCA

We inspect all binary lifting levels:

```text
Time: O(log N)
```

---

# 11. Mental Model

The easiest way to remember Binary Lifting:

> **Don't climb one edge at a time. Pre-compute jumps of size 1, 2, 4, 8, 16, ... and combine them.**

The key recurrence is:

```cpp
up[u][j] = up[up[u][j-1]][j-1];
```

And for LCA:

```text
1. Check if u is already an ancestor of v.
2. Check if v is already an ancestor of u.
3. Otherwise, lift u using the largest jumps possible.
4. Never jump to an ancestor of v.
5. After lifting, the parent of u is the LCA.
```

> [!tip]  
> **Binary Lifting = DP + powers of 2 + ancestor queries.**
> 
> The same `up` table can be used for both **K-th ancestor queries** and **LCA queries**.