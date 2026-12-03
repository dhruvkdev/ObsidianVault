In graph theory, traversal structures form a strict hierarchy based on whether vertices and edges can be repeated, and whether the traversal ends where it began. Let $G = (V, E)$ be a finite undirected graph.

## 1. Walks, Trails, Paths, and Circuits

A **walk** of length $k$ is an alternating sequence of vertices and edges:

$$W = (v_0, e_1, v_1, e_2, v_2, \dots, e_k, v_k)$$

where each edge $e_i$ is incident to $v_{i-1}$ and $v_i$. In a simple graph, a walk is uniquely specified by its vertex sequence $(v_0, v_1, \dots, v_k)$. A walk is **closed** if $v_0 = v_k$ and **open** otherwise.

| **Structure** | **Repeated Vertices?** | **Repeated Edges?** | **Open or Closed?**             |
| ------------- | ---------------------- | ------------------- | ------------------------------- |
| **Walk**      | Allowed                | **Not Allowed**     | Either                          |
| **Path**      | **Not allowed**        | **Not allowed**     | Open                            |
| **Circuit**   | **Only** $v_0 = v_k$   | **Not allowed**     | Closed ($v_0 = v_k$, $k \ge 1$) |

| Term        | Repeated vertices allowed? | Repeated edges allowed? | Start = end?        |
| ----------- | -------------------------- | ----------------------- | ------------------- |
| **Walk**    | Yes                        | Yes                     | Possible            |
| **Trail**   | Yes                        | No                      | Possible            |
| **Path**    | No*                        | No                      | Only if length is 0 |
| **Circuit** | Yes                        | No                      | Yes                 |
| **Cycle**   | No*, except start = end    | No                      | Yes                 |

### Fundamental Lemma: Walks Contain Paths

**Theorem:** If there exists a $u$-$v$ walk in $G$, then there exists a $u$-$v$ path in $G$.

**Proof:**

Let $W = (v_0, v_1, \dots, v_k)$ with $v_0 = u$ and $v_k = v$ be a $u$-$v$ walk of **minimum length** (guaranteed to exist by the Well-Ordering Principle on $\mathbb{N}$).

Suppose for contradiction that $W$ is not a path. Then some vertex is repeated: there exist indices $i \lt j$ such that $v_i = v_j$. Removing the closed sub walk $(v_i, \dots, v_j)$ yields a new sequence:

$$W' = (v_0, \dots, v_i, v_{j+1}, \dots, v_k)$$

Since $v_i = v_j$ is adjacent to $v_{j+1}$, $W'$ is a valid $u$-$v$ walk of length $k - (j - i) \lt k$, contradicting the minimility of $W$. Therefore, $W$ has no repeated vertices and is a $u$-$v$ path.


## 2. Eulerian Graphs

Eulerian structures focus on **edge coverage**.

- **Eulerian Walk (Euler Path):** A walk that traverses every edge of $G$ **exactly once**.
    
- **Eulerian Circuit (Euler Tour):** A closed walk that traverses every edge of $G$ **exactly once**.
    
- **Eulerian Graph:** A graph that contains an Eulerian circuit.
    
- **Semi-Eulerian Graph:** A graph that contains an open Eulerian trail, but no Eulerian circuit.

### Theorem 1: Euler's Theorem (1736)

A connected graph $G$ is **Eulerian** if and only if every vertex in $G$ has **even degree**.

**Proof:**

**($\Rightarrow$) Necessity:**

Suppose $G$ has an Eulerian circuit $C$. Trace $C$ from start to finish:

- Every time $C$ passes through an intermediate vertex $v$, it enters via one unused edge and exits via another, contributing $2$ to $\deg(v)$.
    
- For the starting vertex $v_0$, the first edge exits $v_0$ and the final edge enters $v_0$ (contributing $2$), and any intermediate visits also contribute $2$ each.
    

Because $C$ uses every edge of $G$ exactly once, $\deg(v)$ must be a multiple of $2$ (even) for every $v \in V(G)$.

**($\Leftarrow$) Sufficiency:**

Suppose $G$ is connected and every vertex has even degree. (If $\vert{}E(G)\vert{} = 0$, the trivial walk is an Eulerian circuit; assume $\vert{}E(G)\vert{} \ge 1$.)

1. **Existence of a closed trail:** Start at any vertex $v_0$ and construct a trail greedily by following unused edges until no further extension is possible. Since $G$ is finite, this process terminates at some vertex $u$. If $u \neq v_0$, we have entered $u$ one more time than we exited it, meaning an odd number of edges incident to $u$ have been used. Since $\deg(u)$ is even, at least one unused edge remains at $u$—contradicting that the trail cannot be extended. Hence $u = v_0$, forming a closed trail.
    
2. **Maximality and cycle splicing:** Let $C$ be a closed trail in $G$ of **maximum length**. Suppose for contradiction that $C$ does not contain all edges of $G$. Consider the subgraph $G' = G - E(C)$ obtained by deleting the edges of $C$.
    
    - Because $G$ is connected and $E(G') \neq \emptyset$, there must be at least one vertex $w$ lying on $C$ that has a non-zero degree in $G'$.
        
    - Every vertex in $G'$ still has even degree, because $C$ used an even number of edges at every vertex.
        
    - Applying Step 1 to $G'$ starting at $w$ produces a non-empty closed trail $C'$ in $G'$ starting and ending at $w$, completely edge-disjoint from $C$.
        
3. **Contradiction:** Splicing $C'$ into $C$ at vertex $w$ creates a single closed trail in $G$ strictly longer than $C$, contradicting the maximality of $C$.
    

Thus $C$ must contain every edge of $G$, so $G$ is Eulerian.
### Corollary: Semi-Eulerian Graphs

A connected graph $G$ has an open **Eulerian walk** if and only if it has **exactly two vertices of odd degree**. Furthermore, any Eulerian trail must start at one odd-degree vertex and end at the other.

**Proof:**

- **($\Rightarrow$):** Suppose $G$ has an open Eulerian trail $T$ from $u$ to $v$ ($u \neq v$). Add a new edge $e = uv$ to form $G + e$. Then $T$ followed by $e$ is an Eulerian circuit in $G + e$. By Euler's Theorem, every vertex in $G + e$ has even degree. Removing $e$ reduces $\deg(u)$ and $\deg(v)$ by $1$, leaving $u$ and $v$ with odd degree and all other vertices with even degree.
    
- **($\Leftarrow$):** Suppose $u$ and $v$ are the only two vertices of odd degree in $G$. Form $G + e$ by adding an edge $e = uv$. Now $G + e$ is connected and every vertex has even degree, so by Euler's Theorem it contains an Eulerian circuit $C$. Deleting $e$ from $C$ yields an open Eulerian trail in $G$ between $u$ and $v$.

## 3. Hamiltonian Graphs

Hamiltonian structures focus on **vertex coverage**.

- **Hamiltonian Path:** A path that visits every vertex of $G$ **exactly once**.
    
- **Hamiltonian Cycle (Circuit):** A cycle that visits every vertex of $G$ **exactly once** (returning to the start vertex).
    
- **Hamiltonian Graph:** A graph that contains a Hamiltonian cycle.

Unlike Eulerian graphs, there is **no known simple necessary and sufficient condition** for a graph to be Hamiltonian—deciding whether an arbitrary graph is Hamiltonian is an **NP-complete** problem. Instead, graph theory provides strong _necessary_ conditions (to prove a graph is non-Hamiltonian) and _sufficient_ conditions (to guarantee a Hamiltonian cycle exists).

### Theorem 2: Necessary Condition (Component Bound)

If $G$ is a Hamiltonian graph, then for every non-empty proper subset $S \subset V(G)$, the number of connected components $c(G - S)$ satisfies:

$$c(G - S) \le \vert{}S\vert{}$$

**Proof:**

Let $C$ be a Hamiltonian cycle of $G$. Removing any $\vert{}S\vert{}$ vertices from the cycle $C$ splits $C$ into at most $\vert{}S\vert{}$ disconnected path segments, so $c(C - S) \le \vert{}S\vert{}$. Because $C$ is a spanning subgraph of $G$, $C - S$ is a spanning subgraph of $G - S$. Adding back the remaining edges of $G - S$ can only merge components, never increase them. Therefore:

$$c(G - S) \le c(C - S) \le \vert{}S\vert{} \quad \blacksquare$$

_(Practical use: To prove a graph is not Hamiltonian, find a cut-set $S$ whose removal leaves strictly more than $\vert{}S\vert{}$ components. For example, any graph with a cut-vertex $v$ where $c(G - \{v\}) \ge 2$ cannot be Hamiltonian.)_

### Theorem 3: Ore's Theorem (1960)

Let $G$ be a simple graph with $n \ge 3$ vertices. If for every pair of **non-adjacent** vertices $u, v \in V(G)$:

$$\deg(u) + \deg(v) \ge n$$

then $G$ is Hamiltonian.


### Theorem 4: Dirac's Theorem (1952)

Let $G$ be a simple graph with $n \ge 3$ vertices. If every vertex $v \in V(G)$ satisfies:

$$\deg(v) \ge \frac{n}{2}$$

then $G$ is Hamiltonian.

**Proof:**

For any pair of non-adjacent vertices $u, v \in V(G)$:

$$\deg(u) + \deg(v) \ge \frac{n}{2} + \frac{n}{2} = n$$

By Ore's Theorem, $G$ is Hamiltonian. $\blacksquare$

### Quick Comparison: Eulerian vs. Hamiltonian

|**Property**|**Eulerian Graph**|**Hamiltonian Graph**|
|---|---|---|
|**Core Constraint**|Visits every **edge** once|Visits every **vertex** once|
|**Characterization**|Necessary & sufficient (even degrees + connected)|Only necessary _or_ sufficient conditions known|
|**Decision Complexity**|Polynomial time: $O(V + E)$|**NP-complete**|
|**Classic Algorithm**|Hierholzer's / Fleury's Algorithm|Held-Karp DP ($O(n^2 2^n)$) / Backtracking|

# Extra Corollaries
1) **In a complete graph, with $n$ vertices, there are $\frac{n - 1}{2}$ edge -disjoint Hamiltonian Circuit.**   