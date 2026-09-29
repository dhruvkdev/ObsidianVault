 ## Race Condition
When final value of the variable depends upon the order of execution of the processes, then there is a race condition.
![[Pasted image 20260924033942.png]]

## Critical Section
The critical section is the code section where the shared values can be accessed.

### Solution for Critical Section Problem
1) Mutual Exclusion: If one process is executing critical section, the other process is not allowed to enter into the critical section.
2) Progress: If no any process is in the critical section, and any process wants to enter the critical section, then process must be allowed.
3) Bounded Waiting: The process which just entered critical section, just after that next process should be given the chance to enter the critical section rather than the earlier process entering critical section again.
![[Pasted image 20260924035703.png]]

![[Pasted image 20260924035932.png]]

![[Pasted image 20260924040213.png]]

## Synchronization Hardware
CPU instructions for synchronization
1) `TestAndSwap()`
		Returns the current value flag and sets it to `true`.
2) `Swap()` 
		

![[Pasted image 20260924040520.png]]
![[Pasted image 20260924040712.png]]

![[Pasted image 20260924040810.png]]

## Semaphores
Non negative integer value which can be accessed using the following functions only:
1) `wait() / P() / Degrade()`
		It decrements the value of the semaphore only when the value is positive.
2) `signal() / v() / Upgrade()`
		It increments the value of the semaphore.

- Binary Semaphores: Can take the value 0 / 1.
- Counting Semaphores: Can take the whole number range.
![[Pasted image 20260924041703.png]]

![[Pasted image 20260924042012.png]]

## 🧩 Classic Problems of Synchronization

These are standard problems used to test newly proposed synchronization schemes.

### 1. The Bounded-Buffer Problem (Producer-Consumer)

- **Setup:** A pool of $n$ buffers, each capable of holding one item. A Producer creates items, a Consumer takes them.
    
- **Constraint:** Producer must wait if the buffer is full; Consumer must wait if the buffer is empty.
    
- **Solution uses:** Mutex lock (for buffer access), `empty` semaphore (counts empty slots), `full` semaphore (counts filled slots).
![[Pasted image 20260924152408.png]]

![[Pasted image 20260924152617.png]]

### 2. The Readers-Writers Problem

- **Setup:** A data set is shared among concurrent processes. _Readers_ only read data; _Writers_ can read and write.
    
- **Constraint:** Multiple readers can read simultaneously. Only **one** writer can access the shared data at a time. If a writer is writing, no readers may read.
    
- **Variations:** First readers-writers problem (no reader kept waiting unless writer has permission), Second readers-writers problem (once writer is ready, it performs write ASAP).
    
![[Pasted image 20260924153102.png]]

![[Pasted image 20260924153122.png]]

![[Pasted image 20260924153441.png]]
### 3. The Dining-Philosophers Problem

- **Setup:** 5 philosophers sit at a round table with 5 chopsticks. A philosopher needs **two** chopsticks to eat.
    
- **Problem:** Needs an algorithm to allocate chopsticks so no one starves, while preventing [[Deadlocks]] (e.g., if everyone picks up their left chopstick simultaneously, they all wait forever for the right one).
    
- **Solutions:** Allow at most 4 philosophers at the table, make philosophers pick up both chopsticks only if both are available (using Monitors), or introduce an asymmetric solution (odd picks left first, even picks right first).
![[Pasted image 20260924154042.png]]

![[Pasted image 20260924154156.png]]

This solution can lead to the deadlock in the system.

![[Pasted image 20260924154519.png]]

![[Pasted image 20260924154615.png]]