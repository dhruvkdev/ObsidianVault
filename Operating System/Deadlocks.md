---
aliases: [Deadlocks, Deadlock Prevention, Banker's Algorithm, Ostrich Algorithm]
tags: [operating-systems, concurrency, deadlocks, computer-science]
---
# Deadlocks in Operating Systems

A **deadlock** occurs in a concurrent system when a set of processes are blocked because each process is holding a resource and waiting for another resource acquired by some other process. In this state, no process can proceed, resulting in a permanent freeze.

## The 4 Necessary Conditions (Coffman Conditions)

For a deadlock to occur, **all four** of these conditions must hold simultaneously:

1. **Mutual Exclusion:** At least one resource must be held in a non-shareable mode. If another process requests that resource, it must wait.
    
2. **Hold and Wait:** A process is currently holding at least one resource and is waiting to acquire additional resources held by other processes.
    
3. **No Preemption:** Resources cannot be forcibly taken away from a process. They must be released voluntarily by the process holding them.
    
4. **Circular Wait:** A set of processes $\{P_0, P_1, \dots, P_n\}$ exists such that $P_0$ is waiting for $P_1$, $P_1$ is waiting for $P_2$, and $P_n$ is waiting for $P_0$.
    

## Resource Allocation Graph (RAG)

Deadlocks can be modeled visually using a directed graph.

- **Circles** represent processes.
    
- **Rectangles** represent resource types (dots inside represent instances).
    
- **Request Edge ($P \rightarrow R$):** Process requests a resource.
    
- **Assignment Edge ($R \rightarrow P$):** Resource is assigned to a process.
    
![[Pasted image 20260923161248.png]]

> If a RAG contains **no cycles**, there is no deadlock. If it contains a cycle and each resource has only a single instance, a deadlock exists.

![[Pasted image 20260923161357.png]]

![[Pasted image 20260923161636.png]]

![[Pasted image 20260923162623.png]]
## Deadlock Handling Strategies

Operating systems generally use one of four strategies to handle deadlocks.

### 1. Deadlock Prevention

Prevention aims to ensure that at least one of the 4 Coffman conditions **never** occurs. This is a strict approach that often reduces system concurrency.

|**Condition to Break**|**Prevention Strategy**|**Drawback**|
|---|---|---|
|**Mutual Exclusion**|Spool everything (e.g., a print spooler) so resources are virtually shareable.|Not all resources can be spooled (e.g., a mutex lock).|
|**Hold and Wait**|Require processes to request all resources at once before execution begins.|Resource under-utilization and starvation.|
|**No Preemption**|If a process asks for a resource and it's not available, it must release all its current resources and try again.|High overhead; losing progress.|
|**Circular Wait**|Assign a numerical order to all resources. A process can only request resources in an increasing numerical order.|Inflexible; difficult to number resources perfectly in advance.|


![[Pasted image 20260923164233.png]]

![[Pasted image 20260923164441.png]]

![[Pasted image 20260923164626.png]]


### 2. Deadlock Avoidance (Banker's Algorithm)


#### Deadlock Avoidance (Resource Allocation)
We use this algorithm only when there is one instance of each Resource, otherwise we use Banker's Algorithm.

![[Pasted image 20260923191623.png]]
![[Pasted image 20260923191650.png]]

![[Pasted image 20260923192005.png]]

Avoidance doesn't impose strict rules on how requests are made. Instead, the OS dynamically analyzes every resource request to ensure it keeps the system in a **Safe State**. If granting a request could potentially lead to a deadlock (an Unsafe State), the OS makes the process wait.

**The Banker's Algorithm**

![[Pasted image 20260923193225.png]]

![[Pasted image 20260923194216.png]]

To grant any request, the system would change the allocation, need and avail. matrix once, and apply banker's algorithm, and if it leads to a safe seq. then it will grant that request, otherwise it won't.

![[Pasted image 20260923194737.png]]

Developed by Edsger Dijkstra, it mimics a bank evaluating loan limits. The system relies on several data structures:

- **Max:** The maximum demand of each process.
    
- **Allocation:** The resources currently assigned to each process.
    
- **Available:** The total unallocated resources currently available.
    
- **Need:** The remaining resources each process might ask for. Calculated as:
    
    $$Need[i,j] = Max[i,j] - Allocation[i,j]$$


### 3. Deadlock Detection & Recovery

![[Pasted image 20260923200138.png]]

![[Pasted image 20260923200342.png]]

The system allows deadlocks to occur, runs a detection algorithm periodically (like checking for cycles in the RAG), and recovers if a deadlock is found.

- **Recovery via Preemption:** Forcibly take a resource from a deadlocked process.
    
- **Recovery via Termination:** Kill one or more processes in the circular wait. (Usually prioritize killing the youngest process or the one with the least progress).
    

### 4. Deadlock Ignorance (The Ostrich Algorithm)

The OS assumes deadlocks are incredibly rare and ignores them entirely. If a deadlock occurs, the system simply freezes, and the user must manually intervene (e.g., rebooting or using Task Manager to kill a process).

- **Used by:** Most modern general-purpose operating systems, including **Windows and Linux**, because the overhead of prevention or avoidance algorithms is far costlier than dealing with a rare crash.