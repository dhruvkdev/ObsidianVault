A **context switch** is the procedure of storing the state (context) of a currently running process or thread so that it can be paused, and then restoring the state of another process/thread so it can resume execution. This mechanism is what enables a single CPU core to be shared among multiple processes, creating the illusion of parallel execution (multitasking).

## The Process Control Block (PCB)

The operating system maintains a specialized data structure for each process called the Process Control Block (or Thread Control Block for threads). During a context switch, the OS saves the active state into the current process's PCB and loads the saved state from the incoming process's PCB.

> [!info] What exactly is saved during a switch?
> 
> - **Program Counter (PC):** The exact memory address of the next instruction to execute.
>     
> - **CPU Registers:** General-purpose registers, stack pointers, and condition codes.
>     
> - **Memory Management Information:** Page tables, base/limit registers.
>     
> - **Accounting & Scheduling Data:** Process priority, process state (ready, blocked, etc.), and CPU time consumed.
>     

## When Does a Context Switch Occur?

1. **Time Slicing (Timer Interrupt):** The current process exhausts its allocated CPU time quantum, and the scheduler cycles to the next process in the ready queue.
    
2. **Hardware Interrupts:** A hardware device (e.g., a disk drive or network card) signals the CPU that it requires immediate attention, forcing the OS to pause the current process and run an Interrupt Service Routine (ISR).
    
3. **Blocking System Calls:** A process requests a resource that isn't immediately available (like reading a file from disk or waiting for network data) and transitions from a `Running` state to a `Blocked/Waiting` state.
    
4. **Preemption:** A higher-priority process enters the `Ready` queue, and the OS preempts the currently running process to run the more urgent one.
    

## The Overhead Penalty

Context switching is **pure overhead**. The CPU is executing kernel code to manage the system, meaning no useful user-level computational work is being done.

- **Cache Invalidation:** The most significant hidden cost is memory. When switching between processes, the CPU caches (L1/L2) and the Translation Lookaside Buffer (TLB) often contain data from the old process. These must be flushed and repopulated, causing a temporary performance hit (cache misses) when the new process starts.
    
- **Threads vs. Processes:** Context switching between _threads_ belonging to the same process is significantly faster than switching between different _processes_. Because threads share the same memory space, the OS does not need to swap out page tables or flush the TLB.
    
- **Hardware Support:** Some advanced architectures provide multiple sets of physical CPU registers. On these machines, a context switch might simply involve changing a pointer to the active register set, drastically reducing the switch time.

![[Pasted image 20260921160829.png]]