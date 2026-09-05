>[!aim]
>We want to prove that the number of ways to generate a single tree from the cluster of $l$ forest is $n^{L-2} \cdot (c_1 \cdot c_2 \dots c_l)$.

## Proof by Double Counting
[Reference Paper](https://gyu.people.wm.edu/Fall2009/math490/MATH490-jsoosiah.pdf)
[YT Reference](https://www.youtube.com/watch?v=g-QyzzPM4rU)

The number of *oriented trees* on *n* vertices that have a root and some numbering of edges (denoted by $\tau (n)$ ).
![[Pasted image 20260905175539.png]]

The thing we are proving, let's say that is $\kappa (n)$.
$$\tau (n) = \kappa (n) \cdot n \cdot (l-1)!$$
First, let's just count the number of trees without root and edge numbering ($\kappa (n)$.)
Since, the root can be any of the n-vertices => *n*
Since, the edge numbers can be any permutations from 0 to the number of edges (l - 1) => (l-1)!

Now, let's build the tree constructively,
we'll build the tree by adding the oriented edges between the vertices, with numbers depending on when they were added.

Looking at the example graph, we can make two observations about the edges we're about to add.
1) it has to start in the root of a component, because otherwise some edges wouldn't be pointing towards the root.
2) it can't be between two vertices of a single component, otherwise it would create a cycle.

Now let's build the tree from scratch, starting with the $L$ disconnected clusters (which have sizes $c_1, c_2, \dots, c_L$).

First, we must pick a local root for every single cluster. Cluster 1 has $c_1$ nodes, so there are $c_1$ ways to pick its root. Cluster 2 has $c_2$ ways, and so on. All edges already existing inside the clusters are directed _away_ from these local roots. _Ways to pick local roots:_ $c_1 \times c_2 \times \dots \times c_L$

We now have $L$ independent rooted clusters. We need to add a directed edge to merge two clusters. To keep everything flowing away from the roots, our rule for drawing a new edge is strict: **The edge must start at ANY node in the entire graph, and must point TO the root of a DIFFERENT cluster.**
When an edge points to a root, that root gets an incoming arrow. It is no longer a root! The two clusters merge into one, which is now governed entirely by the root of the cluster where the edge started.

Let's count the choices for each edge addition:

- **Edge 1:** Start at _any_ of the $n$ nodes ($n$ choices). Point to the root of any _other_ cluster (there are $L$ clusters, so $L-1$ other roots available).
    
    Ways to place Edge 1: $n \times (L-1)$
    
- **Edge 2:** We now have $L-1$ clusters left. Start at _any_ of the $n$ nodes ($n$ choices). Point to the root of any _other_ cluster ($L-2$ roots available).
    
    Ways to place Edge 2: $n \times (L-2)$
    
- **...**
    
- **Edge $L-1$:** Only 2 clusters left. Start at _any_ node ($n$ choices). Point to the one remaining other root ($1$ choice).
    
    Ways to place Edge $L-1$: $n \times 1$
    

If we multiply all the edge choices together, we get:

$n(L-1) \times n(L-2) \times \dots \times n(1)$

Which perfectly simplifies to: **$n^{L-1} \times (L-1)!$**

Now, multiply this by the choices we made for the local roots in Step 1 to get our second count:

**Total = $(c_1 \times c_2 \times \dots \times c_L) \times n^{L-1} \times (L-1)!$**

$$=> \kappa (n) \cdot n \cdot (l-1)! = (c_1 \times c_2 \times \dots \times c_L) \times n^{L-1} \times (L-1)!$$
$$=> \kappa (n) = n^{l-2} \times (c_1 \times c_2 \times \dots \times c_L)$$



# Formally:

### Proof by Double Counting (Pitman's Proof)

Let $\kappa(n)$ be the unknown number of ways to form the final undirected tree.

Let $\tau(n)$ be the number of ways to construct a **rooted, edge-ordered, directed tree** from the $L$ components. We will calculate $\tau(n)$ in two different ways and equate them.

#### Method 1: Counting from the Completed Tree (Top-Down)

Assume the final tree is already formed. We count the ways to root and order it:

1. **Choose the tree:** $\kappa(n)$ ways.
    
2. **Choose a global root:** $n$ ways (this directs all edges outward, away from the root).
    
3. **Order the new edges:** $(L-1)!$ ways to sequence the $L-1$ added edges.
    

$$\tau(n) = \kappa(n) \cdot n \cdot (L-1)!$$

#### Method 2: Counting Constructively (Bottom-Up)

We build the tree from scratch starting with the $L$ disconnected components.

1. **Assign Local Roots:**
    
    Select one local root for each of the $L$ components (directing all internal edges away from these roots).
    
    - Ways to pick local roots: $c_1 \cdot c_2 \dots c_L$
        
2. **Add $L-1$ Directed Edges:**
    
    To maintain a valid tree structure without cycles, every new edge must follow a strict rule: **It must start at ANY of the $n$ vertices, and point TO the root of a DIFFERENT component.** (This merges two components and consumes one root).
    
    - **Edge 1:** $n$ starting vertices $\times$ $(L-1)$ available roots $= n(L-1)$ choices.
        
    - **Edge 2:** $n$ starting vertices $\times$ $(L-2)$ available roots $= n(L-2)$ choices.
        
    - ...
        
    - **Edge $L-1$:** $n$ starting vertices $\times$ $1$ available root $= n(1)$ choice.
        
    
    _Product of edge choices:_ $n^{L-1} \cdot (L-1)!$
    

$$\tau(n) = (c_1 \cdot c_2 \dots c_L) \cdot n^{L-1} \cdot (L-1)!$$

#### Equating the Counts

Since both methods count the exact same set of constructed trees ($\tau(n)$), we set them equal:

$$\kappa(n) \cdot n \cdot (L-1)! = (c_1 \cdot c_2 \dots c_L) \cdot n^{L-1} \cdot (L-1)!$$

Dividing both sides by $n \cdot (L-1)!$ yields the final formula:

$$\kappa(n) = n^{L-2} (c_1 \cdot c_2 \dots c_L)$$

