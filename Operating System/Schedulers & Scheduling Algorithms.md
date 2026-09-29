---
tags: [operating-systems, scheduling, exam-prep, computer-science]
aliases: [CPU Scheduling, Process Scheduling]
date: 2026-09-22
---
> [!summary] Core Concept
> In a multiprogramming environment, multiple processes are loaded into memory. **CPU Scheduling** is the process of deciding which process gets to use the CPU while another is on hold. The goal is to maximize CPU utilization and throughput.

---

## 1. The Three Types of Schedulers (Theory)

Schedulers move processes through various states (New $\rightarrow$ Ready $\rightarrow$ Running $\rightarrow$ Waiting $\rightarrow$ Terminated). 

*   **Long-Term Scheduler (Job Scheduler):**
    *   **Role:** Selects processes from the storage pool and loads them into the Ready Queue in main memory.
    *   **Key Metric:** Controls the **Degree of Multiprogramming** (how many processes are in memory).
    *   **Speed:** Slowest. It makes careful decisions to balance CPU-bound and I/O-bound processes.
*   **Short-Term Scheduler (CPU Scheduler):**
    *   **Role:** Selects which process in the Ready Queue gets the CPU next.
    *   **Key Metric:** Directly impacts CPU utilization and process response time.
    *   **Speed:** Fastest. Executes every few milliseconds (e.g., after an interrupt or time slice).
*   **Medium-Term Scheduler:**
    *   **Role:** Temporarily removes processes from main memory (swapping them to disk) if memory is full or the process is blocked.
    *   **Key Metric:** Manages memory space and prevents **Thrashing**.

> [!note] The Dispatcher
> The scheduler *selects* the process, but the **Dispatcher** is the module that actually gives control of the CPU to that process (performs the context switch, switches to user mode, jumps to the correct instruction).

---

## 2. Preemptive vs. Non-Preemptive

*   **Non-Preemptive:** Once a process gets the CPU, it holds it until it voluntarily terminates or blocks for I/O. The OS cannot force it out.
*   **Preemptive:** The OS can forcefully interrupt a running process and move it back to the Ready Queue (usually based on priority or time limits).

---

## 3. Exam Numerical: Master the Metrics

To solve any scheduling numerical, you must calculate these times. Memorize these formulas:

1.  **Arrival Time (AT):** When the process arrives in the ready queue.
2.  **Burst Time (BT):** How much CPU time the process needs to finish execution.
3.  **Completion Time (CT):** The exact time the process finishes its execution.
4.  **Turnaround Time (TAT):** Total time spent in the system.
    *   **Formula:** `TAT = CT - AT`
5.  **Waiting Time (WT):** Time spent waiting in the ready queue.
    *   **Formula:** `WT = TAT - BT`
6.  **Response Time (RT):** Time from arrival to the *first* time it gets the CPU.
    *   **Formula:** `RT = First CPU Allocation Time - AT`

---

## 4. The Scheduling Algorithms

### A. First-Come, First-Served (FCFS)
*   **Rule:** The process that arrives first gets the CPU first.
*   **Type:** Non-Preemptive.
*   **Pros:** Simple to implement (uses a FIFO queue).
*   **Cons/Theory Question:** Suffers from the **Convoy Effect** — short processes get stuck waiting behind a massive CPU-bound process, tanking average waiting time.

### B. Shortest Job First (SJF)
*   **Rule:** The process with the shortest Burst Time gets the CPU next. (If tied, use FCFS).
*   **Type:** Non-Preemptive.
*   **Pros:** Gives the **mathematically optimal (minimum) average waiting time**.
*   **Cons/Theory Question:** Causes **Starvation** — long processes may never execute if short processes keep arriving. (Solution: *Aging* - gradually increasing a process's priority the longer it waits).

### C. Shortest Remaining Time First (SRTF)
*   **Rule:** The preemptive version of SJF. If a new process arrives with a burst time shorter than what is *left* for the currently running process, the current process is kicked out.
*   **Type:** Preemptive.
*   **Exam Trap:** You must check the queue *every time a new process arrives*.

### D. Round Robin (RR)
*   **Rule:** Every process gets a fixed time slice (**Time Quantum**). Once the time is up, it is preempted and pushed to the back of the queue.
*   **Type:** Preemptive.
*   **Pros:** Excellent response time; fair. Standard for time-sharing systems.
*   **Cons:** If the time quantum is too large, it degrades into FCFS. If too small, context switching overhead ruins performance.

### E. Priority Scheduling
*   **Rule:** Each process has a priority number. Highest priority gets the CPU.
*   **Type:** Can be Preemptive or Non-Preemptive.
*   **Exam Trap:** Watch out for the priority scale (sometimes lower number = higher priority, sometimes vice versa. Read the question carefully).

---

## 5. How to Solve Numerical (Step-by-Step Guide)

**Step 1: Draw a Gantt Chart**
A Gantt chart is a timeline showing which process runs at what time. You *cannot* skip this step.

**Step 2: Fill in Completion Time (CT)**
Look at the *rightmost* side of your Gantt chart for each process to find when it fully completed.

**Step 3: Apply the Formulas**
Calculate TAT, then WT. Sum them up and divide by $n$ to find the averages.

### Example Problem: SRTF (Preemptive SJF)

| Process | Arrival Time (AT) | Burst Time (BT) |
| :--- | :--- | :--- |
| P1 | 0 | 8 |
| P2 | 1 | 4 |
| P3 | 2 | 9 |
| P4 | 3 | 5 |

**Gantt Chart Construction:**
*   **Time 0:** Only P1 is here. P1 runs. `[P1 remaining: 8]`
*   **Time 1:** P2 arrives (BT=4). P1 has 7 left. P2 is shorter. P1 is preempted. P2 runs. `[P2 remaining: 4]`
*   **Time 2:** P3 arrives (BT=9). P2 has 3 left. P2 is still shorter. P2 continues.
*   **Time 3:** P4 arrives (BT=5). P2 has 2 left. P2 is still shorter. P2 continues.
*   **Time 5:** P2 completes! Available processes: P1(7), P3(9), P4(5). P4 is shortest. P4 runs for 5 units.
*   **Time 10:** P4 completes! Available: P1(7), P3(9). P1 is shortest. P1 runs for 7 units.
*   **Time 17:** P1 completes! Available: P3(9). P3 runs for 9 units.
*   **Time 26:** P3 completes!

**Gantt Chart Visualization:**
`| P1 | P2 | P4 | P1 | P3 |`
`0    1    5    10   17   26`

**Final Calculation Table:**

| Process | AT | BT | CT (from chart) | TAT = CT - AT | WT = TAT - BT |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **P1** | 0 | 8 | 17 | 17 - 0 = **17** | 17 - 8 = **9** |
| **P2** | 1 | 4 | 5 | 5 - 1 = **4** | 4 - 4 = **0** |
| **P3** | 2 | 9 | 26 | 26 - 2 = **24** | 24 - 9 = **15** |
| **P4** | 3 | 5 | 10 | 10 - 3 = **7** | 7 - 5 = **2** |

*   **Average TAT:** $(17 + 4 + 24 + 7) / 4 = 13.0$
*   **Average WT:** $(9 + 0 + 15 + 2) / 4 = 6.5$

---

## 6. High-Yield Exam Theory Questions

1.  **What is the Convoy Effect?**
    *   Occurs in FCFS when a long, CPU-heavy process hogs the CPU, causing many short I/O-bound processes to wait behind it, lowering CPU and device utilization.
2.  **What is Priority Inversion?**
    *   When a lower-priority process holds a lock/resource needed by a higher-priority process, effectively forcing the high-priority process to wait for the low-priority one.
3.  **How do you prevent Starvation?**
    *   **Aging:** A technique where the OS gradually increases the priority of processes that wait in the system for a long time, ensuring they eventually execute.
4.  **Why is Round Robin better for time-sharing systems than SJF?**
    *   SJF optimizes average waiting time but has terrible *response time* for long processes. RR ensures every process gets a slice of CPU quickly, making the system feel responsive to the user.
![[Pasted image 20260922164506.png]]