## Core Idea

Find the **shortest distance from one source to all vertices** in a graph with **non-negative edge weights**.

It is a greedy algorithm.

Time Complexity:
- Priority Queue (Binary Heap): **O((V + E) log V)**
- Dense Graph (Matrix): **O(V²)**

Space:
- **O(V + E)**

---

# When to Use

Use Dijkstra when:

- Graph has **weighted edges**
- Need **minimum distance**
- Edge weights are **non-negative**
- Single source shortest path

Typical interview keywords:

- Minimum cost
- Shortest route
- Cheapest path
- Network delay
- Minimum effort
- Fastest arrival

---

# When NOT to Use

❌ Negative edge weights

Use:
- [[Bellman Ford]]
- [[Floyd Warshall (all pairs)]]

---

# Greedy Observation

At every step:

Pick the node having the **smallest known distance**.

Once it is removed from the priority queue with its minimum distance, that distance is finalized.

---

# Algorithm

Initialize

dist[source] = 0

All others = INF

Push

(source, 0)

While PQ not empty:

1. Pop minimum distance node
2. Ignore if outdated
3. Relax all neighbors

Relaxation:

if(dist[u] + wt < dist[v]):

    dist[v] = dist[u] + wt
    push(v, dist[v])

---

# Relaxation

The heart of Dijkstra.

Current:

u ----wt----> v

If

dist[u] + wt < dist[v]

then

dist[v] = dist[u] + wt

Push updated value into PQ.

---

# Standard Template (C++)

```cpp[]
vector<int> dijkstra(int V, vector<vector<pair<int,int>>>& adj, int src) {

    priority_queue<pair<int,int>,
                   vector<pair<int,int>>,
                   greater<pair<int,int>>> pq;

    vector<int> dist(V, INT_MAX);

    dist[src] = 0;
    pq.push({0, src});

    while(!pq.empty()) {

        auto [d, node] = pq.top();
        pq.pop();

        if(d > dist[node])
            continue;

        for(auto [adjNode, wt] : adj[node]) {

            if(dist[node] + wt < dist[adjNode]) {

                dist[adjNode] = dist[node] + wt;
                pq.push({dist[adjNode], adjNode});
            }
        }
    }

    return dist;
}
```

---

# Why "if(d > dist[node]) continue;" ?

Priority Queue does **not update keys**.

Whenever a shorter path is found,
a new entry is inserted.

Old entries remain.

Example

```
(10,2)
(5,2)
```

Later,

(10,2)

becomes useless.

So skip it.

This line avoids extra processing.

---

# Why Multiple Entries Work?

Instead of decreasing key,

we simply insert a better distance.

Eventually,

the minimum distance comes out first.

Older entries become invalid.

---

# Priority Queue Stores

```
(distance, node)
```

NOT

```
(node, distance)
```

Because PQ sorts by first element.

---

# Graph Representation

```cpp
vector<vector<pair<int,int>>> adj(V);
```

Meaning

```
adj[u] = {

    {v, weight},
    {v2, weight2}

}
```

---

# Directed Graph

```
adj[u].push_back({v, wt});
```

---

# Undirected Graph

```
adj[u].push_back({v, wt});
adj[v].push_back({u, wt});
```

---

# Complexity

Each edge may cause one push.

Push:
O(log V)

Pop:
O(log V)

Total:

O((V + E) log V)

---

# Common Variations

## 1. Shortest Distance

Normal Dijkstra.

---

## 2. Reconstructing Shortest Paths

There are two common approaches.

### A. Parent Array (Standard Approach)

Maintain a `parent[]` array while relaxing edges.

Whenever a shorter path is found,

```cpp
parent[v] = u;
```

After Dijkstra finishes, start from the destination and keep following the parent until the source is reached.

**Pros**
- Simple to implement.
- Efficient.
- Reconstructs one shortest path.

**Cons**
- Cannot recover all shortest paths.
- Stores only one predecessor for each node.

---

### B. Using Only the Distance Array (Preferred)

The `dist[]` array implicitly defines the **Shortest Path DAG**.

For any node `v`, every neighbor `u` satisfying

```cpp
dist[u] + weight(u, v) == dist[v]
```

is a valid predecessor of `v` on **some shortest path**.

Instead of storing parents during Dijkstra, we can reconstruct paths afterwards by traversing only these valid predecessor edges.

This keeps Dijkstra focused on computing shortest distances, while all path-related operations are handled separately.

**Pros**
- No extra `parent[]` array.
- Can reconstruct **all shortest paths**.
- Useful for DFS/DP on shortest paths.
- Clean separation of concerns.

---

## 3. Counting Shortest Paths

There are two common approaches.

### A. During Dijkstra (Standard)

Maintain a `ways[]` array.

If a shorter path is found,

```cpp
ways[v] = ways[u];
```

If another shortest path is found,

```cpp
ways[v] += ways[u];
```

Apply modulo if required.

This computes distances and path counts simultaneously.

---

### B. After Dijkstra (Distance + DP)

Once `dist[]` is known, every edge satisfying

```cpp
dist[u] + weight(u, v) == dist[v]
```

belongs to the **Shortest Path DAG**.

Now define

```text
ways(v) = Σ ways(u)

for every predecessor u satisfying

dist[u] + w == dist[v]
```

Base case:

```cpp
ways(source) = 1;
```

Use DFS + Memoization (or DP) to compute the answer.

This approach naturally extends to:
- Counting shortest paths.
- Enumerating all shortest paths.
- Performing DP over shortest paths.

---

### Mental Model

```text
Weighted Graph
       │
       ▼
Run Dijkstra
       │
       ▼
Shortest Distance Array (dist[])
       │
       ▼
Implicit Shortest Path DAG
       │
       ├── Reconstruct one path
       ├── Reconstruct all shortest paths
       ├── Count shortest paths
       └── DP on shortest paths
```

> **Key Insight:** Dijkstra only computes the shortest distance to every node. The `dist[]` array itself contains enough information to identify every edge that belongs to a shortest path.