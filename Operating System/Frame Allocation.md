***Minimum Number of Frames***: Every process must have enough number of frames to complete an instruction.

![[Pasted image 20260926203924.png]]

***Local Allocation*** : If a new page comes, it can only replace the current process's page.
***Global Allocation*** : If a new page comes, it can replace another process's page as well.
![[Pasted image 20260926204154.png]]

![[Pasted image 20260926204211.png]]

## Thrashing
![[Pasted image 20260926204524.png]]

After a limit, when there are a lot of page faults, then CPU spends most of its time in resolving page faults, which causes the CPU utilization to reduce eventually.


> [!abstract] Definition
> **Thrashing** occurs when a process spends more time **paging** (swapping pages between Main Memory and Secondary Storage) than **executing** actual instructions. This leads to severe performance degradation and near-zero CPU Utilization.

---

## 1. How Thrashing Happens (The Vicious Cycle)

When the **Degree of Multiprogramming** increases beyond an optimal threshold, processes no longer have enough frames to hold their active pages:

```mermaid
flowchart TD
    A[High Degree of Multiprogramming] --> B[Insufficient Frames per Process]
    B --> C[Frequent Page Faults via Global Replacement]
    C --> D[Processes Queue for Disk I/O]
    D --> E[CPU Utilization Drops Sharply]
    E --> F[CPU Scheduler Sees Idle CPU & Adds More Processes]
    F --> B
```


### The CPU Utilization vs. Multiprogramming Curve

1. **Initial Phase:** As the degree of multiprogramming increases, [[CPU Utilization]] rises steadily.
    
2. **Peak Utilization:** Memory frames are optimally utilized by active processes.
    
3. **Thrashing Point:** Adding more processes forces processes to steal frames from one another (under a **Global Replacement Policy**), causing a sudden cliff-drop in CPU utilization.
    

## 2. Underlying Concept: The Locality Model

As a process executes, it moves from one **locality** to another. A locality is a subset of pages actively used together (e.g., a function call with its local variables and loop instructions).

- **Normal Execution:** Allocated frames $\ge$ current locality size.
    
- **Thrashing Trigger:**
    
    $$\sum \text{Size of Active Localities} > \text{Total Available Memory Frames}$$
    

## 3. Solutions to Thrashing

To recover from or prevent thrashing, the operating system must provide each active process with enough frames to cover its current locality.

### A. Local (Priority) Page Replacement

Instead of a **Global Replacement Algorithm** (where a process can steal frames from any other process), use a **Local Replacement Algorithm**.

- **Mechanism:** If Process $P_1$ page faults, it can only replace one of its _own_ allocated frames.
    
- **Pros:** Prevents one thrashing process from dragging other processes into thrashing.
    
- **Cons:** Only _limits_ the spread. If $P_1$ is thrashing, it still hogs the paging disk queue, increasing average service time for every other process's legitimate [[Page Fault|page faults]].
    

### B. The Working-Set Model

Proposed by Peter Denning, this model is based on the assumption of **locality**.

- **Working-Set Window ($\Delta$):** A fixed number of recent page references (e.g., 10,000 instructions).
    
- **Working Set ($WS$):** The set of unique pages referenced in the most recent $\Delta$ references.
    
- **Working-Set Size ($WSS_i$):** The number of pages in the working set of process $P_i$.
    

#### Mathematical Formulation

The total demand for frames across all processes is $D$:

$$D = \sum_{i} WSS_i$$

Let $m$ be the total number of available frames in physical memory:

- If $D \le m$: The OS allocates $WSS_i$ frames to each process. If extra frames remain, another process can be launched.
    
- If $D > m$: **Thrashing is imminent.** The OS selects a process to suspend (swap out to disk) and reallocates its frames to the remaining active processes.
    

> [!warning] Choosing $\Delta$ is Critical
> 
> - **If $\Delta$ is too small:** It will not encompass the entire current locality.
>     
> - **If $\Delta$ is too large:** It may overlap multiple localities, overestimating memory needs.
>     
> - **If $\Delta = \infty$:** The working set becomes the total set of pages touched during the entire execution.
>     

### C. Page-Fault Frequency (PFF) Strategy

The Working-Set Model is heavy to track continuously. **Page-Fault Frequency (PFF)** is a more direct method that regulates frame allocation by monitoring the actual rate of [[Page Fault|page faults]].

Code snippet

```
flowchart LR
    PF[Monitor Page Fault Rate of Process] --> High{Rate > Upper Bound U?}
    PF --> Low{Rate < Lower Bound L?}
    High -- Yes --> Add[Allocate Another Frame]
    Add --> NoFrames{Free Frame Available?}
    NoFrames -- No --> Suspend[Suspend Process & Free Its Frames]
    Low -- Yes --> Remove[Deallocate a Frame from Process]
```

- **Upper Bound ($U$) Exceeded:** Process needs more memory $\rightarrow$ allocate an additional frame. If no free frames exist, suspend the process.
    
- **Below Lower Bound ($L$):** Process has too much memory $\rightarrow$ take away a frame and return it to the free-frame pool.
    
- **Between $L$ and $U$:** System is stable; keep frame allocation unchanged.
    

## 4. Comparison of Prevention Techniques

| **Technique**                    | **Approach**                                  | **Overhead**                            | **Effectiveness**                        |
| -------------------------------- | --------------------------------------------- | --------------------------------------- | ---------------------------------------- |
| **Local Replacement**            | Isolates frame tables per process             | Low                                     | Partial (disk I/O still bottlenecks)     |
| **Working-Set Model**            | Pre-calculates locality via window $\Delta$   | High (requires reference bits + timers) | High (prevents thrashing proactively)    |
| **Page-Fault Frequency**         | Reacts directly to fault rate bounds ($L, U$) | Low (counts page faults per time unit)  | High (direct, lightweight control)       |
| **Swapper / Mid-Term Scheduler** | Swaps entire processes to disk                | Medium                                  | High (directly reduces multiprogramming) |