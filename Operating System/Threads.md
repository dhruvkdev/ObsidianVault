**Tags:** `#operating-systems` `#threads` `#concurrency` `#cpu-scheduling`
## Core Concept

A **thread** is the fundamental unit of CPU utilization and execution. It is often referred to as a "lightweight process." While a traditional process has a single thread of control, modern operating systems allow a process to contain multiple threads that execute concurrently.

We can run different threads in parallel if we have more than one cores of CPU.

![[Pasted image 20260921143108.png]]
All the threads in a process share heap.

![[Pasted image 20260921143830.png]]


> [!abstract] Anatomy of a Thread
> 
> **Each thread exclusively owns its own:**
> 
> - Thread ID
>     
> - Program Counter (PC)
>     
> - Register set
>     
> - Stack (local variables and function calls)
>     
> 
> **Threads within the same process SHARE:**
> 
> - Code section (executable instructions)
>     
> - Data section (global variables)
>     
> - Operating system resources (open files, signals)
>     

## Process vs. Thread

| **Feature**       | **Process**                                                                     | **Thread**                                                              |
| ----------------- | ------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| **Isolation**     | Fully isolated; independent memory space.                                       | Shares memory and resources with sibling threads.                       |
| **Overhead**      | "Heavyweight" - creation and context switching are slow and resource-intensive. | "Lightweight" - creation and context switching are fast and economical. |
| **Communication** | Requires Inter-Process Communication (IPC) like pipes or shared memory.         | Communicates natively through shared variables in the data section.     |
| **Crash Impact**  | If a process crashes, it usually doesn't affect other processes.                | If a thread crashes (e.g., segfault), it takes down the entire process. |

## Types of Threads

### 1. User-Level Threads (ULT)
When we make threads using function calls.
We can have our own scheduler in user level code for these threads.

- Managed entirely by a user-level thread library (e.g., POSIX Pthreads).
    
- The kernel is completely unaware of them; it only sees the single process.
    
- **Pros:** Extremely fast to create and context-switch (no system calls required).
    
- **Cons:** If one ULT makes a blocking system call (like I/O), the kernel blocks the entire process, halting all other threads.
    

### 2. Kernel-Level Threads (KLT)
When we make threads using system calls.

- Supported and managed directly by the OS kernel.
    
- **Pros:** If one thread blocks, the kernel can schedule another thread from the same process. They can run in parallel on a multiprocessor system.
    
- **Cons:** Slower to create and manage because thread operations require system calls (transitioning from user mode to kernel mode).

![[Pasted image 20260921150213.png]]


## Multithreading Models

How user threads are mapped to kernel threads:

1. **Many-to-One:** Many user threads map to a single kernel thread. (Efficient, but cannot run in parallel on multicore, and one blocking call blocks all).
    
2. **One-to-One:** Each user thread maps to a unique kernel thread. (True concurrency, but high overhead from creating too many kernel threads. Used by Windows and Linux).
    
3. **Many-to-Many:** Multiplexes many user threads onto an equal or smaller number of kernel threads. (Best of both worlds, but highly complex to implement).
    

## Benefits of Multithreading

- **Responsiveness:** A program can continue running even if part of it is blocked or performing a lengthy operation (e.g., UI thread stays active while a background thread fetches data).
    
- **Resource Sharing:** Threads naturally share memory, avoiding the setup complexity of IPC.
    
- **Economy:** Allocating memory and resources for process creation is costly. It is much cheaper to create and context-switch threads.
    
- **Scalability:** Threads can run in parallel on different processing cores in a multiprocessor architecture.