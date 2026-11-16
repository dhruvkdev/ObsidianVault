# Process State Models

**Tags:** #operating-systems #process-management #computer-science

**Links:** [[Process Control Block]] | [[Context Switching]] 

A **process** is a program in execution. As a process executes, it changes state. The state of a process is defined in part by the current activity of that process. These models illustrate how an [[Operating System]] manages process lifecycles.

## 2-State Process Model

The simplest model. A process is either executing on the CPU or waiting to execute.

- **Running:** The process is currently being executed by the CPU.
    
- **Not Running:** The process is waiting in a queue to be executed.
    

**Key Insight:** When a process is interrupted (e.g., time slice expires), it is moved from _Running_ back to the _Not Running_ queue. The dispatcher then selects the next process from the queue.

Code snippet

```mermaid
stateDiagram-v2
    direction LR
    [*] --> NotRunning : Enter (New)
    NotRunning --> Running : Dispatch
    Running --> NotRunning : Pause/Preempt
    Running --> [*] : Exit
```

## 5-State Process Model

This model introduces the concept of I/O waiting and process initialisation, breaking the "Not Running" state into more specific categories.

### The States:

1. **New:** The process is being created but has not yet been admitted to the pool of executable processes by the OS.
    
2. **Ready:** The process is prepared to execute and is waiting for CPU time to be allocated by the dispatcher.
    
3. **Running:** Instructions are being executed by the CPU (only one process per core can be in this state).
    
4. **Blocked (Waiting):** The process cannot execute until some event occurs (e.g., an I/O operation completes or a signal is received).
    
5. **Terminated (Exit):** The process has finished execution or was forcefully aborted, and the OS is reclaiming its resources.
    

Code snippet

```mermaid
stateDiagram-v2
    [*] --> New
    New --> Ready : Admitted
    Ready --> Running : Scheduler Dispatch
    Running --> Ready : Interrupt (Time Slice)
    Running --> Blocked : I/O or Event Wait
    Blocked --> Ready : I/O or Event Completion
    Running --> Terminated : Exit
    Terminated --> [*]
```

## 7-State Process Model (Adding Virtual Memory)

When the system's main memory (RAM) is full, the OS must swap processes out to the hard disk (Virtual Memory) to make room for others. The 5-state model is inadequate for this because a "Blocked" process in RAM takes up valuable space while waiting for I/O.

The 7-state model introduces **Suspended** states to handle swapping.

### The New States:

- **Suspend Blocked (or Blocked/Suspend):** The process is waiting for an event (I/O) AND has been swapped out of RAM to secondary storage (disk) to free up memory.
    
- **Suspend Ready (or Ready/Suspend):** The process is ready to execute but is currently swapped out to secondary storage. It must be brought back into RAM before it can be scheduled.
    

### Key Transitions:

- **Blocked $\rightarrow$ Suspend Blocked:** OS swaps a blocked process to disk to free up RAM.
    
- **Suspend Blocked $\rightarrow$ Suspend Ready:** The I/O event the process was waiting for completes, but the process is still on the disk.
    
- **Ready $\rightarrow$ Suspend Ready:** OS needs to free RAM and swaps a Ready process to disk.
    
- **Suspend Ready $\rightarrow$ Ready:** OS brings the process back into RAM so it can be scheduled.
    

Code snippet

```mermaid
stateDiagram-v2
    [*] --> New
    New --> Ready : Admitted
    New --> SuspendReady : Admitted (Memory Full)
    
    SuspendReady --> Ready : Activate (Swap In)
    Ready --> SuspendReady : Suspend (Swap Out)
    
    Ready --> Running : Dispatch
    Running --> Ready : Interrupt
    
    Running --> Blocked : I/O Wait
    
    Blocked --> SuspendBlocked : Suspend (Swap Out)
    SuspendBlocked --> Blocked : Activate (Swap In)
    
    Blocked --> Ready : I/O Completion
    SuspendBlocked --> SuspendReady : I/O Completion
    
    Running --> Terminated : Exit
    Terminated --> [*]
```
