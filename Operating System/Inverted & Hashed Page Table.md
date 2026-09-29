There are three types of Page Tables:
1) Hierarchical Page Table (Multilevel Paging)
2) Inverted Page Table
3) Hashed Page Table

# Inverted Page Table

> [!abstract] Core Concept
> An **Inverted Page Table (IPT)** flips traditional paging upside down: instead of having one page table per process indexed by *Virtual Page Number*, the operating system maintains **one global page table for the entire system**, indexed by **Physical Frame Number**.

---

## Why We Need It
Even if a system runs 1,000 processes with 64-bit virtual address spaces, the **physical RAM** is strictly finite. If physical RAM has $M$ frames, at most $M$ virtual pages can be in RAM simultaneously across all processes. An Inverted Page Table guarantees a fixed memory footprint directly proportional to physical RAM size:

$$\text{Number of IPT Entries} = \frac{\text{Total Physical Memory Size}}{\text{Frame Size}} = 2^m \text{ frames}$$

---

## Structure & Components

A virtual address in an IPT system is interpreted as a 3-tuple:
* **$\text{PID}$ (Process ID):** Identifies which process owns the virtual address.
* **$p$ (Page #):** The virtual page number within that process.
* **$d$ (Offset):** Byte offset within the page/frame.

The $i\text{-th}$ entry of the Inverted Page Table corresponds to **Physical Frame $i$** and stores:
1. **Process ID ($\text{PID}$):** The process currently occupying frame $i$.
2. **Virtual Page Number ($p$):** The virtual page stored in frame $i$.
3. **Control Bits:** Valid/invalid, protection (R/W/X), dirty, and reference bits.

> [!info] Notice What Is Missing!
> The physical frame number is **not stored** inside the table entry—the **array index $i$ itself** is the physical frame number!

```mermaid
flowchart LR
    subgraph Virtual Address
        PID[PID]
        P[Page #]
        D[Offset]
    end
    PID & P -->|Search for match| IPT["Inverted Page Table (0 to 2^m - 1)"]
    IPT -->|Found at index i| I[Frame: i]
    D --> Offset[Offset]
    subgraph Physical Address
        I
        Offset
    end
```

---

## Address Translation Algorithm

1. Extract $(\text{PID}, \text{Page \#}, \text{Offset})$ from the current process context and virtual address.
2. Search the Inverted Page Table for an entry matching $(\text{PID}, \text{Page \#})$.
3. **If found at index $i$:**
   * The physical frame number is $i$.
   * Combine index $i$ with $\text{Offset}$ to form the **Physical Address** $(i, \text{Offset})$.
1. **If not found:** Trigger a [[Page Fault]].
![[Pasted image 20260926210555.png]]

---

## Critical Challenges & Solutions

### 1. The Slow Lookup Problem ($O(N)$ Search)
Because the table is indexed by *Physical Frame* rather than *Virtual Page*, you cannot directly index into the table using a virtual address. A naive linear scan of all $2^m$ entries on every memory access is prohibitively slow.

> [!success] Solution: Hash Anchor Table + [[Translation Lookaside Buffer (TLB)]]
> Real-world implementations (PowerPC, UltraSPARC, IA-64) combine an **Inverted Page Table with a Hash Table** (often called a *Hash Anchor Table*):
> * Hash $(\text{PID}, p)$ to get an index that points to the starting IPT entry, turning an $O(N)$ scan into an $O(1)$ average lookup.
> * Cache frequent translations in the hardware **TLB**.

### 2. The Shared Memory Problem
> [!warning] Hard to Share Physical Memory
> In traditional page tables, two processes share memory by pointing their separate page table entries to the same physical frame.
> In an **Inverted Page Table**, there is only **one entry per physical frame**, so it can only store **one** $(\text{PID}, \text{Page \#})$ pair at a time! Shared memory requires either page aliasing (only one mapping active at a time, causing soft page faults) or secondary shared-segment tables.

---

## Pros & Cons

| Advantages | Disadvantages |
| :--- | :--- |
| **Fixed, predictable memory footprint:** Size depends only on physical RAM, never on virtual address space or number of processes. | **Slow unassisted lookup:** Indexed by physical address, requiring a hash table or TLB to avoid linear search. |
| **No per-process table allocation:** Spawning new processes does not allocate new page tables. | **Complicated shared memory:** One physical frame entry cannot natively store multiple $(\text{PID}, \text{VPN})$ pairs. |



![[Pasted image 20260926210813.png]]

# Hashed Page Table

> [!abstract] Core Concept
> A **Hashed Page Table** is used in [[Virtual Memory]] systems with address spaces larger than 32 bits (such as 64-bit architectures). Instead of indexing a massive contiguous array by the Virtual Page Number (VPN), the VPN is hashed into a [[Hash Table]] where collisions are resolved via chaining (linked lists).

---

## Why We Need It
In a 64-bit system with $4\text{ KB}$ ($2^{12}$ bytes) pages, a full virtual address space contains $2^{52}$ pages. Even [[Multilevel Paging|Hierarchical Page Tables]] require too many memory accesses (4 to 5 levels of indirection) or consume excessive memory for sparse address spaces. Hashed page tables keep table size proportional to the **actual used virtual pages** or chosen hash bucket count.

---

## Structure & Components

A logical (virtual) address is split into two parts:
* **$p$ (Virtual Page Number):** Input to the hash function.
* **$d$ (Page Offset):** Passed directly to the physical address unchanged.

Each entry in the chained linked list at a hash bucket contains **three fields**:
1. **Virtual Page Number ($p$):** Needed to verify a match in case of hash collisions.
2. **Mapped Frame Number ($r$):** The physical memory frame where the page resides.
3. **Next Pointer:** Pointer to the next node in the linked list.

```mermaid
flowchart LR
    subgraph Logical Address
        p[VPN: p]
        d[Offset: d]
    end
    p --> HF((Hash Function))
    HF --> HT[Hash Table Bucket]
    HT --> N1["[q | s | next]"]
    N1 --> N2["[p | r | null]"]
    N2 -->|Match: Frame r| PA_R[Frame: r]
    d --> PA_D[Offset: d]
    subgraph Physical Address
        PA_R
        PA_D
    end
```

---

## Address Translation Algorithm

1. Extract the **Virtual Page Number ($p$)** and **Offset ($d$)** from the logical address.
2. Compute the bucket index: $\text{Index} = h(p)$.
3. Traverse the linked list starting at `HashTable[Index]`:
   * Compare the node's stored VPN with $p$.
   * **If matched:** Extract the corresponding physical frame number $r$.
   * **If not matched:** Follow the `next` pointer to the subsequent node.
   * **If list ends (`NULL`):** Trigger a [[Page Fault]].
4. Concatenate the physical frame $r$ and the offset $d$ to form the final **Physical Address**.

---

## Variant: Clustered Page Tables

> [!tip] Clustered Page Tables (64-bit Optimization)
> A **Clustered Page Table** is a variation of a hashed page table where each node in the hash chain stores mappings for **multiple pages** (e.g., 16 or 32 contiguous virtual pages) rather than a single page.
> * **Benefit:** Drastically reduces linked-list length and pointer overhead in sparse 64-bit address spaces.

---

## Pros & Cons

| Advantages | Disadvantages |
| :--- | :--- |
| **Compact for sparse spaces:** Only allocates nodes for pages actually in use. | **Collision overhead:** Poor hash distribution leads to $O(k)$ linked-list traversal time. |
| **Fewer levels than hierarchical:** Avoids 4–5 sequential page table walks when chains are short. | **Pointer storage:** Every entry requires extra bytes for the `next` pointer and full VPN tag. |
| **Per-process isolation:** Can still be maintained per-process, simplifying [[Shared Memory]]. | **Cache locality:** Linked list traversal across non-contiguous memory hurts CPU cache performance. |
