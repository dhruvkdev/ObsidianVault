+-## Core Idea

Find the **shortest distance from a single source** in a graph with **non-negative edge weights**.

Greedy Algorithm.

**Time**
- PQ (Binary Heap): `O((V + E) log V)`
- Dense Graph: `O(V²)`

**Space:** `O(V + E)`

---

## When to Use

- Weighted graph
- Non-negative edge weights
- Single source shortest path

Typical keywords:

- Minimum cost
- Shortest path
- Network delay
- Cheapest route
- Minimum effort

Use [[Bellman Ford]] if negative edges exist.

---

## Greedy Observation

Always expand the **closest unprocessed node**.

Once a node is popped with its minimum distance, its shortest distance is finalized.

---

## Standard Template

```cpp
vector<long long> dijkstra(
    int V,
    vector<vector<pair<int,int>>>& adj,
    int src
){
    const long long INF = 1e18;
    vector<long long> dist(V, INF);
    priority_queue<
        pair<long long,int>,
        vector<pair<long long,int>>,
        greater<pair<long long,int>>
    > pq;
    
    dist[src] = 0;
    pq.push({0, src});

    while(!pq.empty()){

        auto [d, u] = pq.top();
        pq.pop();

        if(d > dist[u]) continue;

        for(auto &[v, wt] : adj[u]){

            if(dist[u] + wt < dist[v]){

                dist[v] = dist[u] + wt;
                pq.push({dist[v], v});
            }
        }
    }

    return dist;
}
```

---

## Important Notes

- PQ stores **`(distance, node)`**
- No decrease-key → multiple entries are allowed.
- Ignore outdated entries using

```cpp
if(d > dist[node]) continue;
```

- Relaxation:

```cpp
if(dist[u] + wt < dist[v]){
    dist[v] = dist[u] + wt;
    pq.push({dist[v], v});
}
```

---

## Graph Representation

```cpp
vector<vector<pair<int,int>>> adj(V);
```

Directed

```cpp
adj[u].push_back({v, wt});
```

Undirected

```cpp
adj[u].push_back({v, wt});
adj[v].push_back({u, wt});
```

---

## Reconstructing Shortest Paths

### Parent Array

Store

```cpp
parent[v] = u;
```

Reconstruct one shortest path by backtracking.

---

### Distance Array (Preferred)

The distance array forms an implicit **Shortest Path DAG**.

A predecessor `u` of `v` satisfies

```cpp
dist[u] + wt == dist[v]
```

This allows:

- Reconstruct one shortest path
- Enumerate all shortest paths
- Count shortest paths
- DP on shortest-path DAG

No `parent[]` is required.

---

## Counting Shortest Paths

### During Dijkstra

Maintain `ways[]`.

```cpp
if(newDist < dist[v])
    ways[v] = ways[u];

else if(newDist == dist[v])
    ways[v] += ways[u];
```

---

### After Dijkstra (Preferred)

DFS + Memoization on the Shortest Path DAG.

Transition

```cpp
ways(v) =
Σ ways(u)

where

dist[u] + wt == dist[v]
```

Base case

```cpp
ways(source) = 1;
```

---

## Common Mistakes

- Using BFS on weighted graphs.
- Using Dijkstra with negative edges.
- Forgetting

```cpp
if(d > dist[node]) continue;
```

- Storing `(node, distance)` instead of `(distance, node)`.
- Using `int` when `long long` is needed.

---

## Pattern Recognition

If the problem says:

- Minimum cost
- Shortest distance
- Cheapest route
- Network delay
- Minimum effort

→ Think **Dijkstra**

---

## Memory Trick

> **Expand the currently cheapest node.**
>
> The resulting `dist[]` defines the **Shortest Path DAG**, from which paths, counts, and DP can all be derived.