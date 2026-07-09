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

## 2. Shortest Path

1) Maintain parent array.

		```cpp[]
		```

	Reconstruct by backtracking.

---

## 3. Count Number of Shortest Paths

Maintain

```
ways[]
```

If shorter path found:

```
ways[v] = ways[u]
```

If equal distance:

```
ways[v] += ways[u]
```

(Mod if required.)

---

## 4. Multi Source Dijkstra

Push all sources initially.

```
for(auto s : sources){

    dist[s]=0;
    pq.push({0,s});

}
```

Everything else remains identical.

---

## 5. Grid Dijkstra

Treat every cell as a node.

Directions:

```
up
down
left
right
```

Common problems:

- Minimum Effort Path
- Swim in Rising Water
- Path With Minimum Cost

---

## 6. State Dijkstra

Sometimes node alone isn't enough.

State may include:

```
(node, fuel)

(node, mask)

(node, stops)

(node, color)

(node, direction)
```

Distance becomes multidimensional.

---

# Recognizing Dijkstra

Ask:

Is graph weighted?

↓

Need minimum cost?

↓

Weights non-negative?

↓

Use Dijkstra.

---

# Common Mistakes

❌ Using BFS on weighted graph

---

❌ Forgetting

```
if(d > dist[node])
continue;
```

---

❌ Wrong PQ ordering

Should be

```
(distance,node)
```

---

❌ Using max heap

Need

```
greater<pair<int,int>>
```

---

❌ Overflow

Sometimes use

```cpp
long long
```

instead of int.

---

❌ Negative weights

Dijkstra becomes incorrect.

---

# Difference

| Algorithm | Weights | Complexity |
|-----------|----------|------------|
| BFS | Equal | O(V+E) |
| Dijkstra | Non-negative | O((V+E) log V) |
| Bellman Ford | Negative allowed | O(VE) |
| Floyd Warshall | All pairs | O(V³) |

---

# Interview Checklist

Before coding:

- Source node?
- Weighted graph?
- Negative edges?
- Directed or undirected?
- Need only distance?
- Need actual path?
- Need number of shortest paths?
- Large weights? Use long long.
- Grid or graph?
- Single source or multi-source?

---

# Pattern Recognition

If problem says:

- Minimum time
- Cheapest flight
- Minimum distance
- Network delay
- Transmission time
- Lowest cost
- Weighted graph

Think:

**Dijkstra**

---

# Memory Trick

Dijkstra =

"Always expand the currently cheapest possible node."

Everything else follows from this single greedy rule.