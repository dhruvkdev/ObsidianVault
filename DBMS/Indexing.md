---
tags: [dbms, indexing, storage-engine]
---
An index is an auxiliary data structure mapping search-key values to physical disk addresses (block pointers or record pointers) to minimize disk I/O.

## 1. Storage & Cost Model
Let:
- $N$: total number of records
- $B$: block (page) size in bytes
- $R$: record size in bytes
- $K$: search key size, $P$: block pointer size, $P_r$: record pointer size

$$\text{Blocking Factor (data): } bfr = \left\lfloor \frac{B}{R} \right\rfloor \qquad \text{Data Blocks: } b = \left\lceil \frac{N}{bfr} \right\rceil$$

$$\text{Index Entry Size: } R_i = K + P \qquad \text{Index Blocking Factor: } bfr_i = \left\lfloor \frac{B}{R_i} \right\rfloor$$

- **Unordered file (linear scan):** Average $\frac{b}{2}$, Worst $b$ block accesses.
- **Ordered file (binary search):** $\lceil \log_2 b \rceil$ block accesses.

---

## 2. Single-Level Ordered Indexes

| Index Type | Data File Ordering | Search Key | Density | # of Index Entries |
| :--- | :--- | :--- | :--- | :--- |
| **Primary** | Ordered on index field | Candidate Key (unique) | Sparse | $b$ (1 per data block) |
| **Clustering** | Ordered on index field | Non-Key (duplicates) | Sparse | # of distinct key values |
| **Secondary (Key)** | Unordered (or diff. field) | Candidate Key | Dense | $N$ (1 per record) |
| **Secondary (Non-Key)** | Unordered (or diff. field) | Non-Key | Dense | $N$ (or indirection via pointer buckets) |

> [!important] Dense vs. Sparse
> - **Dense:** One index entry for every search-key value (or record). Faster existence checks without touching data blocks; higher space/maintenance overhead.
> - **Sparse:** Index entries only for *some* search-key values (typically the first record of each block, called the **anchor record**). Requires the data file to be physically sorted on the search key.

**Access Cost (Single-Level):**
$$\text{Index Blocks: } b_i = \left\lceil \frac{\text{Entries}}{bfr_i} \right\rceil \implies \text{Search Cost} = \lceil \log_2 b_i \rceil + 1$$
*(The $+1$ is the final data block fetch. For clustering/secondary non-key indexes, add the cost of scanning overflow/contiguous blocks.)*

---

## 3. Multilevel Indexing
Treats the first-level index ($b_1$ blocks) as an ordered file and builds a sparse index on top of it, repeating until the top level fits in 1 block.

- **Fanout ($fo$):** $fo = bfr_i = \left\lfloor \frac{B}{K + P} \right\rfloor$
- **Number of levels ($t$):** $t = \lceil \log_{fo} b_1 \rceil$
- **Search Cost:** $t + 1$ block accesses.
- **Limitation:** Static structure; insertions/deletions cause cascading shifts or overflow chains.

---

## 4. Dynamic Multilevel Indexes: B-Trees & B+ Trees

Self-balancing $m$-way search trees optimized for block-oriented storage (all leaf nodes at the exact same depth).

### B-Tree (Order $p$)
Every node (internal and leaf) stores **keys, block pointers, and record pointers**.

- **Node capacity constraint:**
  $$p \cdot P + (p - 1)(K + P_r) \le B$$
- **Occupancy invariants:**
  - Root: $[1, p - 1]$ keys, $[2, p]$ children (unless root is a leaf).
  - Non-root internal/leaf: $\left[\lceil p/2 \rceil - 1,\ p - 1\right]$ keys, $\left[\lceil p/2 \rceil,\ p\right]$ children.

![[Pasted image 20261128041752.png]]

![[Pasted image 20261128035437.png]]

![[Pasted image 20261128041306.png]]


### B+ Tree (Order $p$ internal, $p_{\text{leaf}}$ leaf)
Standard in modern RDBMS (InnoDB, PostgreSQL). Decouples routing from data pointers.

- **Internal Nodes:** Store *only* keys and child block pointers ($P$). No record pointers ($P_r$).
  $$p \cdot P + (p - 1)K \le B$$
  - Higher $p$ (fanout) than B-Tree $\implies$ shallower tree $\implies$ fewer disk I/Os.
- **Leaf Nodes:** Store *all* keys, their record pointers ($P_r$), and a sibling pointer ($P_{\text{next}}$) forming a linked list.
  $$p_{\text{leaf}}(K + P_r) + P \le B$$
  - Min keys in non-root leaf: $\left\lceil \frac{p_{\text{leaf}}}{2} \right\rceil$ (or $\lfloor p_{\text{leaf}}/2 \rfloor$ depending on textbook convention).

![[Pasted image 20261128043510.png]]

![[Pasted image 20261128043542.png]]

![[Pasted image 20261128043723.png]]

### B-Tree vs. B+ Tree
| Feature | B-Tree | B+ Tree |
| :--- | :--- | :--- |
| **Record Pointers** | Internal & Leaf nodes | Leaf nodes only |
| **Fanout ($p$)** | Lower | Higher (fewer levels) |
| **Point Query** | Can terminate early at internal node | Always traverses to leaf ($O(\log_p N)$) |
| **Range Query** | Expensive (in-order tree traversal) | Fast (find start leaf, follow $P_{\text{next}}$) |
| **Redundancy** | Keys appear once | Internal keys are duplicated in leaves |

---

## 5. Hash-Based Indexing
Provides $O(1)$ average point lookups (`=`), but **cannot** support range queries (`<`, `>`, `BETWEEN`) or prefix matching.

- **Static Hashing:** $h(k) = k \bmod M$. Fixed $M$ buckets; degrades via overflow chains as data grows.
- **Extendible Hashing (Dynamic):**
  - Uses a directory of size $2^d$ (**Global Depth** $d$) pointing to buckets.
  - Each bucket tracks its **Local Depth** $d' \le d$.
  - On bucket overflow:
    - If $d' < d$: split bucket, increment $d'$, redistribute pointers.
    - If $d' = d$: double directory ($d \leftarrow d + 1$), then split.
- **Linear Hashing (Dynamic):**
  - No directory. Splits buckets sequentially using a split pointer $n$ and two hash functions: $h_i(k) = k \bmod (2^i M)$ and $h_{i+1}(k) = k \bmod (2^{i+1} M)$.

---

## 6. Practical Trade-offs
- **Write Amplification:** Every `INSERT`/`UPDATE`/`DELETE` must update all indexes on the table.
- **Covering Index:** An index containing all columns required by a query $\implies$ **Index-Only Scan** (0 data-block fetches).
- **Composite Index `(A, B, C)`:** Follows the **Leftmost Prefix Rule**—usable for `(A)`, `(A, B)`, `(A, B, C)`, but not `(B)` or `(C)` alone.