**Tags:** `#trees` `#euler-tour` `#data-structures` `#competitive-programming`

**Prerequisites:** [[DFS]], [[Prefix Sums]], [[LCA]]

**Leads to:** [[HLD]], [[Mo's Algorithm on Trees]], [[Virtual Trees]]

## Overview

The $2N$ Euler Path Tour (Stack Simulation) flattens a tree into an array of size $2N$ to answer path queries (like the sum of all nodes on a simple path between $u$ and $v$) while supporting point updates.

It works by simulating a recursion stack: we add a node's value when we enter it (push) and subtract it when we leave (pop).

![[Pasted image 20260829131730.png]]

## Core Mechanics

For every node $u$, we record two times during the DFS:

- `in[u]`: The entry time (value is positive `$w[u]$`).
    
- `out[u]`: The exit time (value is negative `$-w[u]$`).
    

**Root to Node Queries:**

The sum of a path from the `root` to any node $u$ is simply the prefix sum of the flattened array up to `in[u]`. Any fully explored subtrees along the way will cancel out to $0$ because we add them at `in` and subtract them at `out`.

## Querying Path($u, v$)

To find the sum of nodes on a path between two arbitrary nodes $u$ and $v$ (assuming $in[u] \le in[v]$):

### Case 1: $u$ is an ancestor of $v$

The path is a direct descent. Any subtrees explored between $u$ and $v$ are fully entered and exited, canceling themselves out.

- **Query Range:** `in[u]` to `in[v]`
    
- **Formula:** $pf[in[v]] - pf[in[u]-1]$

![[Pasted image 20260829132244.png]]

### Case 2: $u$ and $v$ are on different branches

We must travel up from $u$ to their Lowest Common Ancestor (LCA), and then down to $v$.

- **Going up (from $u$ to LCA):** We use `out` times (negative values).
    
- **Going down (from LCA to $v$):** We use `in` times (positive values).
    
- **Query Range:** `out[u]` to `in[v]`
    
- **The LCA Exception:** Because we start at `out[u]` and end at `in[v]`, the `in` time of the LCA is _not_ included in this range. We must manually add the LCA's value back into the result.

![[Pasted image 20260829133038.png]]

## Handling Edge Weights

If the problem asks for the sum of **edge weights** instead of node weights, we can easily adapt this technique:

1. Every node in a tree has exactly one parent (except the root).
    
2. Assign the weight of the edge to the deeper node (the child).
    
3. The root gets a value of $0$.
    
4. Run the standard Euler Tour. The value of a node now represents the edge connecting it to its parent.
    

> [!warning] Limitation: Invertibility
> 
> The 2N Euler Tour relies on elements canceling each other out. Therefore, it **can only be used when the operation is invertible** (e.g., Addition/Subtraction, XOR). It **cannot** be used for non-invertible properties like Min, Max, Matrix Multiplication, or String Concatenation.


## Applications

### Application 1: Mo's Algorithm on Trees (The Crown Jewel)

This is by far the most important reason why the $2N$ path tour exists in modern competitive programming. It allows us to convert tree path queries into flat array queries.

**Problem:** Find the number of distinct colors on the path from $u$ to $v$.

_(Why is this hard? There is no easy way to merge two distinct colors in a standard segment tree)._

**Solution:** Flatten the tree and use Mo's Algorithm to process offline queries grouped by $\sqrt{N}$ blocks.

- **If $u$ is ancestor of $v$:** Query the array interval `[in[u], in[v]]`.
    
- **Else:** Query the array interval `[out[u], in[v]]`.
    
- **Crucial Step:** When adding/removing nodes in Mo's state, if a node's frequency becomes $2$ (we've seen both its `in` and `out`), we toggle its contribution off. Manually check and add the LCA for the second case.
    

### Application 2: Dynamic Path XOR Queries

Because XOR is its own inverse ($A \oplus A = 0$), the exit time simply XORs the value again to cancel it out.

$$Path(u, v) = Query(u) \oplus Query(v) \oplus W(lca)$$

_(Note: If using standard prefix XORs from root, $Query(u)$ is just the prefix XOR up to $in[u]$)._

### Application 3: Is node X on the path between $u$ and $v$?

By flattening the tree and checking `in` and `out` times, we can determine structural relationships in $O(1)$ time to see if $X$ falls within the active segments of the path $u \to v$.

## When to Abandon Euler Tour?

Whenever you face a path query involving **non-invertible operations** ($\min, \max$, etc.), you must abandon the $2N$ Euler path tour and build a **Heavy-Light Decomposition ([[HLD]])**.

_Note: A standard (not 2N) Euler Tour is a structural prerequisite for building HLD and Virtual/Auxiliary Trees._