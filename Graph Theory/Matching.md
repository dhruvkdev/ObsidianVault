In graph theory, a **matching** (also called an **independent edge set**) in an undirected graph $G = (V, E)$ is a set of edges $M \subseteq E$ in which no two edges share a common vertex.

	Think of vertices as people and edges as compatibility: a matching pairs people up into exclusive partnerships so that no person is assigned to more than one partner. Formally, every vertex $v \in V$ is incident to at most one edge in $M$.

## Core Terminology

- **Matched (Saturated) vs. Unmatched (Exposed) Vertices:** A vertex is _matched_ if it is an endpoint of an edge in $M$; otherwise, it is _unmatched_ or _free_.
    
- **Alternating Path:** A path in the graph whose edges alternate between being in the matching ($M$) and not in the matching ($E \setminus M$).
    
- **Augmenting Path:** An alternating path that starts and ends at **unmatched** vertices. Flipping the status of every edge along an augmenting path (swapping matched edges for unmatched ones) increases the size of the matching by exactly $1$.

## Types of Matchings

A common point of confusion in graph theory is the difference between a _maximal_ matching and a _maximum_ matching:

|**Matching Type**|**Definition**|**Key Property**|**Relationship**|
|---|---|---|---|
|**Maximal Matching**|A matching $M$ to which no more edges from $G$ can be added without violating the sharing rule.|**Local optimum** — adding any remaining edge in $E \setminus M$ would touch an already-matched vertex.|Every maximum matching is maximal, but a maximal matching is **not** necessarily maximum.|
|**Maximum Matching**|A matching that contains the largest possible number of edges among all valid matchings in $G$.|**Global optimum** — its size is denoted as the matching number $\nu(G) = \vert{}M\vert{}$.|Always maximal; a graph may have multiple distinct maximum matchings.|
|**Perfect Matching**|A matching in which **every vertex** of the graph is matched (also called a _1-factor_).|Requires an even number of vertices ($\vert{}V\vert{} = 2\vert{}M\vert{}$) and leaves zero unmatched vertices.|Every perfect matching is automatically both maximum and maximal.|
|**Near-Perfect Matching**|A matching in which only **one** vertex is left unmatched.|Occurs when $\vert{}V\vert{}$ is odd and $2\vert{}M\vert{} = \vert{}V\vert{} - 1$.|Automatically a maximum matching.|

A single graph almost always has **many different valid matching sets**, and all three of those terms (**Matched/Unmatched**, **Alternating Path**, and **Augmenting Path**) are defined **relative to whichever specific matching set $M$ you are currently looking at**.

If you change your chosen matching set $M$, the vertices that are "matched" or "unmatched" change, and the paths that count as "alternating" or "augmenting" change along with them. Think of an **augmenting path** as the bridge that transforms a smaller matching set $M_1$ into a larger matching set $M_2$.

## Concrete Example: A 4-Vertex Path Graph

Imagine a simple line of $4$ vertices connected by $3$ edges:

$$A \text{ --- } B \text{ --- } C \text{ --- } D$$

Here, our full vertex set is $V = \{A, B, C, D\}$ and our full edge set is $E = \{(A,B), (B,C), (C,D)\}$.

### 1. All Possible Matching Sets in This Graph

Even in this tiny graph, there are **$5$ different valid matching sets** (any subset of edges where no two edges touch the same vertex):

|**Matching Set**|**Edges Included**|**Size (∣M∣)**|**Classification**|
|---|---|---|---|
|$M_0$|$\emptyset$ (no edges)|$0$|Empty matching|
|$M_1$|$\{(A,B)\}$|$1$|Simple matching (not maximal)|
|$M_2$|$\{(C,D)\}$|$1$|Simple matching (not maximal)|
|$M_3$|$\{(B,C)\}$|$1$|**Maximal** matching (cannot add $(A,B)$ or $(C,D)$ without touching $B$ or $C$)|
|$M_4$|$\{(A,B), (C,D)\}$|$2$|**Maximum & Perfect** matching|

## How the Definitions Work on a Specific Matching

Suppose we start by picking matching set **$M_3 = \{(B,C)\}$** (where only the middle edge is selected). Let's use `===` for a **matched edge** in $M_3$, and `---` for an **unmatched edge**:`

$$A \text{ --- } \mathbf{B \text{ === } C} \text{ --- } D$$

### Step 1: Identify Matched vs. Unmatched Vertices (Relative to $M_3$)

- **Matched (Saturated) Vertices:** $B$ and $C$ (because they touch the edge $(B,C) \in M_3$).
    
- **Unmatched (Free) Vertices:** $A$ and $D$ (because no edge in $M_3$ touches them).
    

_(Notice: If we had chosen matching $M_1 = \{(A,B)\}$ instead, then $A$ and $B$ would be matched, and $C$ and $D$ would be unmatched!)_

### Step 2: Find Alternating Paths (Relative to $M_3$)

An **alternating path** just has to switch back and forth between unmatched edges (---) and matched edges (===). Relative to $M_3$, here are three valid alternating paths:

1. $A \text{ --- } B \text{ === } C$ _(starts at unmatched $A$, ends at matched $C$: Unmatched $\rightarrow$ Matched)_
    
2. $B \text{ === } C \text{ --- } D$ _(starts at matched $B$, ends at unmatched $D$: Matched $\rightarrow$ Unmatched)_
    
3. $A \text{ --- } B \text{ === } C \text{ --- } D$ _(Unmatched $\rightarrow$ Matched $\rightarrow$ Unmatched)_
    

### Step 3: Spot the Augmenting Path

An **augmenting path** is an alternating path with one extra rule: **both its start vertex and end vertex must be unmatched (free)**.

Look at our three alternating paths above:

- Path 1 ($A \text{ --- } B \text{ === } C$) is **not** augmenting because $C$ is already matched.
    
- Path 2 ($B \text{ === } C \text{ --- } D$) is **not** augmenting because $B$ is already matched.
    
- Path 3 ($A \text{ --- } B \text{ === } C \text{ --- } D$) **IS an augmenting path** because it starts at free vertex $A$ and ends at free vertex $D$!
    

## Step 4: "Flipping" the Augmenting Path to Get a New Matching Set

Because an augmenting path starts and ends at free vertices, its first and last edges are **always unmatched**. That means it always has **one more unmatched edge than matched edges**:

- **Unmatched edges in the path:** $(A,B)$ and $(C,D)$ $\rightarrow$ **$2$ edges**
    
- **Matched edges in the path:** $(B,C)$ $\rightarrow$ **$1$ edge**
    

When we **flip (swap)** the status of every edge along the path $A \text{ --- } B \text{ === } C \text{ --- } D$:

1. $(A,B)$ was unmatched $\rightarrow$ becomes **matched**
    
2. $(B,C)$ was matched $\rightarrow$ becomes **unmatched**
    
3. $(C,D)$ was unmatched $\rightarrow$ becomes **matched**
    

Our graph now looks like this:

$$\mathbf{A \text{ === } B} \text{ --- } \mathbf{C \text{ === } D}$$

By flipping that augmenting path, we just transformed matching set **$M_3 = \{(B,C)\}$** (size $1$) into a completely different matching set: **$M_4 = \{(A,B), (C,D)\}$** (size $2$).

Now, relative to our new matching $M_4$:

- **Matched vertices:** $A, B, C, D$ (all of them!)
    
- **Unmatched vertices:** None ($\emptyset$)
    
- **Augmenting paths:** $0$ (since there are no unmatched vertices left to start or end a path, no augmenting path can exist—proving $M_4$ is a **maximum matching**).


# Relation with Bipartite Graphs
In real-world applications, almost every matching problem is actually a **bipartite matching problem**—and bipartite graphs make finding augmenting paths vastly easier and faster than in general graphs.

A **bipartite graph** splits all vertices into two separate groups, say $U$ (left side) and $W$ (right side), where edges **only** go between $U$ and $W$—never between two vertices in the same group.

## 1. The Natural Real-World Fit

Whenever you are pairing two distinct categories of things, you have a bipartite graph:

- **Applicants ($U$) $\leftrightarrow$ Jobs ($W$):** Edges represent which jobs an applicant is qualified for. A matching assigns at most one job per applicant and one applicant per job.
    
- **Students ($U$) $\leftrightarrow$ Dorm Rooms ($W$)**
    
- **Organ Donors ($U$) $\leftrightarrow$ Patients ($W$)**
    
- **Riders ($U$) $\leftrightarrow$ Drivers ($W$)**
    

## 2. How Augmenting Paths Become "Zig-Zags"

In a bipartite graph, any path has to bounce back and forth between the Left side ($U$) and the Right side ($W$). Because of this, **alternating and augmenting paths follow a strict directional rule**:

Suppose we always start searching from an **unmatched vertex on the Left ($U$)**:

1. **Left $\rightarrow$ Right ($U \to W$):** You **must** travel along an **unmatched edge** (looking for a potential new partner).
    
2. **Right $\rightarrow$ Left ($W \to U$):** If the vertex you landed on in $W$ is already matched, you **must** travel back along its **existing matched edge** (to see if its current partner in $U$ can switch to someone else).
    
3. **Stopping Condition:** The moment a Left $\rightarrow$ Right step lands on an **unmatched vertex in $W$**, you have found an **augmenting path**!
    

### Why Flipping an Augmenting Path is Just "Reassigning Partners"

Look at how an augmenting path works in a job-matching scenario with $3$ applicants ($A_1, A_2, A_3$) and $3$ jobs ($J_1, J_2, J_3$).

Suppose initially:

- $A_1$ is matched to $J_1$ ($A_1 \text{ === } J_1$)
    
- $A_2$ is matched to $J_2$ ($A_2 \text{ === } J_2$)
    
- $A_3$ and $J_3$ are **unmatched**.
    

Now $A_3$ comes along, and the only job $A_3$ is qualified for is $J_1$. Can everyone get a job? Let's trace the augmenting path starting from free vertex $A_3$:

$$A_3 \xrightarrow{\text{unmatched}} J_1 \xrightarrow{\text{matched}} A_1 \xrightarrow{\text{unmatched}} J_2 \xrightarrow{\text{matched}} A_2 \xrightarrow{\text{unmatched}} J_3$$

In plain English, flipping this augmenting path is a chain reaction of polite reassignments:

1. $A_3$ wants $J_1$ (unmatched edge $\rightarrow$ **matched**).
    
2. That bumps $A_1$ off $J_1$ (matched edge $\rightarrow$ **unmatched**), so $A_1$ takes $J_2$ instead (unmatched edge $\rightarrow$ **matched**).
    
3. That bumps $A_2$ off $J_2$ (matched edge $\rightarrow$ **unmatched**), so $A_2$ takes the open job $J_3$ (unmatched edge $\rightarrow$ **matched**).
    

Result: The matching grows from $2$ pairs to $3$ pairs!


# Hall Marriage Theorem

**Hall's Marriage Theorem** (proved by Philip Hall in 1935) is a foundational rule in graph theory that tells you **when it is possible to match every single vertex on one side of a bipartite graph** with a unique partner on the other side.

In short: a complete matching is possible **if and only if there are no "bottlenecks"** where a subgroup of vertices on the left collectively competes for a smaller number of available partners on the right.

## 1. The Formal Statement (Hall's Condition)

Let $G = (X \cup Y, E)$ be a bipartite graph with left vertices $X$ (say, **Applicants**) and right vertices $Y$ (say, **Jobs**).

For any subset of applicants $W \subseteq X$, let **$N(W)$** (the **neighborhood** of $W$) be the set of all jobs in $Y$ that at least one applicant in $W$ is connected to.

**Hall's Marriage Theorem states:**

There exists a matching that covers (saturates) **every vertex in $X$** if and only if for **every** possible subset $W \subseteq X$:

$$\vert{}N(W)\vert{} \ge \vert{}W\vert{}$$

In plain words:

- Pick **any $1$ applicant** $\rightarrow$ they must be qualified for **at least $1$ job**.
    
- Pick **any $2$ applicants** $\rightarrow$ together, they must be qualified for **at least $2$ distinct jobs**.
    
- Pick **any $k$ applicants** $\rightarrow$ together, they must be qualified for **at least $k$ distinct jobs**.
## 2. Why It Works: The Two Directions

Hall's Theorem is an **"if and only if"** statement, meaning it works both ways:

1. **The Easy Direction ("Only If" — Why bottlenecks break matchings):**
    
    Suppose you find a subgroup of **$3$ applicants** ($W = \{A_1, A_2, A_3\}$) who, combined, are only qualified for **$2$ jobs** ($N(W) = \{J_1, J_2\}$). By the Pigeonhole Principle, you cannot fit $3$ people into $2$ exclusive jobs! Here, $\vert{}N(W)\vert{} = 2$ and $\vert{}W\vert{} = 3$, violating $\vert{}N(W)\vert{} \ge \vert{}W\vert{}$. That single subset $W$ is called a **Hall Violator (or Witness)**—it immediately proves a complete matching is impossible.
    
2. **The Deep Direction ("If" — Why no bottleneck guarantees success):**
    
    What makes Hall's theorem remarkable is that **checking for bottlenecks is the _only_ thing you ever need to worry about**. If no subgroup $W \subseteq X$ violates $\vert{}N(W)\vert{} \ge \vert{}W\vert{}$, then an augmenting path is guaranteed to exist whenever someone is left unmatched—meaning you can _always_ rearrange partners until everyone in $X$ is matched.

## 3. Concrete Example: Spotting a Hidden Bottleneck

Imagine $4$ Applicants ($X = \{A_1, A_2, A_3, A_4\}$) and $4$ Jobs ($Y = \{J_1, J_2, J_3, J_4\}$) with these connections:

|**Applicant**|**Qualified Jobs (Neighbors in Y)**|**Individual Degree**|
|---|---|---|
|**$A_1$**|$J_1, J_2$|$2$|
|**$A_2$**|$J_1, J_2$|$2$|
|**$A_3$**|$J_1, J_2$|$2$|
|**$A_4$**|$J_1, J_2, J_3, J_4$|$4$|

At first glance, this looks great: every single applicant is qualified for at least $2$ jobs, and every single job has at least $1$ qualified applicant!

**Does a Perfect Matching exist? No!**

Look at the subset $W = \{A_1, A_2, A_3\}$:

- **Size of subset:** $\vert{}W\vert{} = 3$ applicants.
    
- **Combined neighborhood:** $N(W) = \{J_1, J_2\} \implies \vert{}N(W)\vert{} = 2$ jobs.
    
- **Hall Check:** $\vert{}N(W)\vert{} = 2$ is less than $\vert{}W\vert{} = 3$ (**Fails Hall's Condition!**).
    

Because $A_1, A_2,$ and $A_3$ only know how to do $J_1$ and $J_2$, at most $2$ of them can ever be hired, leaving $1$ of them guaranteed to be unmatched (even though $J_3$ and $J_4$ are sitting open for $A_4$).

## 4. Two Useful Extensions of Hall's Theorem

1. **Every Regular Bipartite Graph Has a Perfect Matching:**
    
    If a bipartite graph is **$k$-regular** (meaning every single vertex in both $X$ and $Y$ has the exact same degree $k \ge 1$), it **always** satisfies Hall's Marriage Theorem and is guaranteed to have a perfect matching.
    
2. **Hall's Deficiency Formula (When Hall's Condition Fails):**
    
    What if a bottleneck _does_ exist? You can still calculate the exact size of the **maximum matching** using the worst bottleneck! If the maximum "deficiency" across all subsets $W \subseteq X$ is $d = \max_{W \subseteq X} (\vert{}W\vert{} - \vert{}N(W)\vert{})$, then the maximum matching size is:
    
    $$\nu(G) = \vert{}X\vert{} - d$$
    
    _(In our example above, the worst bottleneck was $W = \{A_1, A_2, A_3\}$ where $\vert{}W\vert{} - \vert{}N(W)\vert{} = 3 - 2 = 1$. So the maximum matching size is $\vert{}X\vert{} - 1 = 4 - 1 = 3$ edges!)_
