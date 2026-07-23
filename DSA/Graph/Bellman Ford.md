## Core Idea

Find the **shortest distance from a single source** in a weighted graph with **negative edge weights**.

Unlike [[Dijkstra Algorithm]], Bellman-Ford also **detects negative weight cycles**.

**Time:** `O(VE)`  
**Space:** `O(V)`

---

## When to Use

- Negative edge weights
- Single source shortest path
- Detect negative weight cycles

Typical keywords:

- Negative weights
- Arbitrage
- Currency exchange
- Wormholes
- Time travel

---

## Key Observation

A shortest path contains **at most `(V-1)` edges**.

So,

- Relax **all edges** exactly **`V-1` times**.
- Run **one extra iteration**.
- If any edge still relaxes → **Negative Weight Cycle**.

---

## Relaxation

```cpp
if(dist[u] != INF && dist[u] + wt < dist[v])
    dist[v] = dist[u] + wt;
```

Always check `dist[u] != INF` to avoid relaxing unreachable nodes.

---

## Standard Template

```cpp
vector<long long> bellmanFord(
    int V,
    vector<vector<int>>& edges,
    int src
){
    const long long INF = 1e18;

    vector<long long> dist(V, INF);
    dist[src] = 0;

    for(int i = 0; i < V - 1; i++){

        bool updated = false;

        for(auto &e : edges){

            int u = e[0];
            int v = e[1];
            int wt = e[2];

            if(dist[u] == INF) continue;

            if(dist[u] + wt < dist[v]){
                dist[v] = dist[u] + wt;
                updated = true;
            }
        }

        if(!updated) break;
    }

    return dist;
}
```

---

## Detecting Negative Cycle

Run one more relaxation.

```cpp
for(auto &e : edges){

    int u = e[0];
    int v = e[1];
    int wt = e[2];

    if(dist[u] != INF &&
       dist[u] + wt < dist[v]){

        // Negative Weight Cycle
    }
}
```

---

## Graph Representation

Uses an **Edge List**.

```cpp
vector<vector<int>> edges;

// {u, v, weight}
```

Unlike Dijkstra, an adjacency list isn't necessary.

---
## Common Mistakes

- Forgetting `dist[u] != INF`
- Running fewer than `V-1` iterations
- Forgetting the extra iteration for cycle detection
- Using `int` instead of `long long`

---

## Bellman-Ford vs Dijkstra

| Bellman-Ford              | Dijkstra         |
| ------------------------- | ---------------- |
| Negative edges ✅          | Negative edges ❌ |
| Detects negative cycles ✅ | Doesn't ❌        |
| `O(VE)`                   | `O((V+E) log V)` |

---

## Pattern Recognition

If the problem says:

- Negative edges
- Detect negative cycle
- Arbitrage
- Currency exchange
- Wormholes

→ Think **Bellman-Ford**

---

## Memory Trick

> **Relax every edge `V-1` times.**
>
> If relaxation is still possible on the `V`th pass, a **negative weight cycle** exists.