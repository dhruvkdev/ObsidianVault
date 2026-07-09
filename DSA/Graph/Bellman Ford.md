## Core Idea

Find the **shortest distance from a single source to all vertices** in a weighted graph.

Unlike Dijkstra, **Bellman-Ford supports negative edge weights**.

It is based on the idea of repeatedly **relaxing every edge** until no shorter paths can be found.

Time Complexity:
- **O(V × E)**

Space Complexity:
- **O(V)**

---

# When to Use

Use Bellman-Ford when:

- Graph has **negative edge weights**.
- Need **single source shortest paths**.
- Need to **detect negative weight cycles**.
- Edge weights can be both positive and negative.

Typical interview keywords:

- Negative edges
- Currency exchange
- Arbitrage
- Detect negative cycle
- Wormholes
- Time travel
- Profit/Loss graph

---

# When NOT to Use

❌ Graph has only non-negative weights and efficiency matters.

Prefer:

- [[Dijkstra Algorithm]]

---

# Key Observation

A shortest path can contain **at most (V - 1) edges**.

Therefore,

if we relax **every edge** exactly **V - 1** times,

all shortest distances will be computed.

---

# Relaxation

For every edge

```
u ----wt----> v
```

If

```cpp
dist[u] + wt < dist[v]
```

then

```cpp
dist[v] = dist[u] + wt;
```

---

# Algorithm

Initialize

```cpp
dist[source] = 0;
```

All others

```cpp
INF
```

Repeat

```
(V - 1) times
```

For every edge,

perform relaxation.

Finally,

perform **one extra iteration**.

If any distance still decreases,

a **negative weight cycle** exists.

---

# Why (V - 1) Iterations?

The longest possible shortest path contains

```
V - 1
```

edges.

Each iteration guarantees shortest paths using one more edge.

Example

```
Iteration 1
Shortest paths using 1 edge

Iteration 2
Shortest paths using 2 edges

...

Iteration (V-1)
Shortest paths using at most (V-1) edges
```

---

# Why One Extra Iteration?

If a shortest path is already finalized,

no edge should relax anymore.

If relaxation still happens,

the distance keeps decreasing forever.

That is only possible when a **negative weight cycle** is reachable from the source.

---

# Standard Template (C++)

```cpp
vector<long long> bellmanFord(
    int V,
    vector<vector<int>>& edges,
    int src
) {
    const long long INF = 1e18;

    vector<long long> dist(V, INF);
    dist[src] = 0;

    for (int i = 0; i < V - 1; i++) {

        bool updated = false;

        for (auto &e : edges) {

            int u = e[0];
            int v = e[1];
            int wt = e[2];

            if (dist[u] == INF)
                continue;

            if (dist[u] + wt < dist[v]) {

                dist[v] = dist[u] + wt;
                updated = true;
            }
        }

        if (!updated)
            break;
    }

    return dist;
}
```

---

# Detecting a Negative Cycle

Run one more relaxation.

```cpp
for(auto &e : edges){

    int u = e[0];
    int v = e[1];
    int wt = e[2];

    if(dist[u] != INF &&
       dist[u] + wt < dist[v]){

        // Negative cycle exists
    }
}
```

---

# Why Check `dist[u] != INF`?

Suppose

```
Source ----> Component A

Component B (Disconnected)
```

A negative cycle inside a disconnected component

should **not** be detected,

because it is unreachable from the source.

Hence,

```cpp
dist[u] != INF
```

---

# Early Termination

If during an iteration,

no edge is relaxed,

the algorithm can stop early.

```cpp
if(!updated)
    break;
```

This significantly improves performance on many practical graphs.

---

# Edge List Representation

Bellman-Ford works most naturally with an **edge list**.

```cpp
vector<vector<int>> edges;
```

Each edge stores

```text
[u, v, weight]
```

Example

```cpp
edges.push_back({0,1,5});
edges.push_back({1,2,-3});
edges.push_back({2,3,4});
```

Unlike Dijkstra,

an adjacency list is **not required**.

---

# Directed Graph

Simply add

```cpp
edges.push_back({u,v,wt});
```

---

# Undirected Graph

Store both directions.

```cpp
edges.push_back({u,v,wt});
edges.push_back({v,u,wt});
```

---

# Complexity

Iterations

```
V - 1
```

Each iteration processes

```
E
```

edges.

Overall

```
O(V × E)
```

Space

```
O(V)
```

---

# Common Variations

## 1. Shortest Distance

Standard Bellman-Ford.

---

## 2. Detect Negative Cycle

Run one additional relaxation.

If any distance improves,

a negative cycle exists.

---

## 3. Find Nodes Affected by a Negative Cycle

After detecting a relaxing edge,

perform DFS/BFS from that node.

Every reachable node has an undefined shortest distance.

---

## 4. Arbitrage Problems

Convert exchange rates

```
rate
```

into

```
-weight = -log(rate)
```

Then detecting a negative cycle

becomes equivalent to detecting arbitrage.

---

# Recognizing Bellman-Ford

Ask:

Graph has negative edges?

↓

Need shortest path?

↓

Need negative cycle detection?

↓

Use Bellman-Ford.

---

# Common Mistakes

❌ Forgetting

```cpp
dist[u] != INF
```

before relaxation.

---

❌ Running only one iteration.

Need

```
V - 1
```

iterations.

---

❌ Forgetting the extra iteration for negative cycle detection.

---

❌ Using Dijkstra on negative edges.

---

❌ Integer overflow.

Prefer

```cpp
long long
```

for distances.

---

# Bellman-Ford vs Dijkstra

| Feature | Bellman-Ford | Dijkstra |
|----------|--------------|-----------|
| Negative edges | ✅ | ❌ |
| Negative cycle detection | ✅ | ❌ |
| Greedy | ❌ | ✅ |
| Uses Priority Queue | ❌ | ✅ |
| Time Complexity | O(VE) | O((V+E) log V) |

---

# Interview Checklist

Before coding:

- Single source?
- Any negative edge?
- Need shortest distance?
- Need to detect a negative cycle?
- Directed or undirected?
- Use `long long`?
- Store graph as an edge list?

---

# Pattern Recognition

If the problem mentions:

- Negative weights
- Arbitrage
- Wormholes
- Profit/Loss
- Time travel
- Detect negative cycle
- Currency conversion

Think:

**Bellman-Ford**

---

# Memory Trick

> **Bellman-Ford = Relax every edge repeatedly.**

Each iteration allows shortest paths with one more edge.

After **V - 1** iterations, all shortest paths are known.

If another relaxation is still possible, a **negative weight cycle** exists.