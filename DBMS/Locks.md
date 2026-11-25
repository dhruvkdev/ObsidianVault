---
tags:
  - dbms
  - concurrency-control
  - transactions
topic: Locks in DBMS
---


## Why Do We Need Locks?
To check Serializability, all operations of every transaction must be known in advance, which is not practical in real-world systems where transactions arrive dynamically. 

To solve this, a DBMS introduces **locks** on data items (variables, rows, or tables) for every transaction operation to enforce isolation and prevent data inconsistencies.

---

## Types of Locks

### 1. Shared Lock (`Lock-S`)
* **Purpose:** Taken for **Read** operations.
* **Multiple Sharing:** If a transaction holds a Shared Lock on a data item, other transactions can also acquire a Shared Lock on the *same* data item simultaneously. Since none of them are modifying the data, concurrent reads are safe.
* **Restriction:** An Exclusive Lock **cannot** be granted on a data item while any Shared Lock is active on it.

### 2. Exclusive Lock (`Lock-X`)
* **Purpose:** Taken for **Write** (and Read + Write) operations.
* **Restriction:** Only **one** transaction can hold an Exclusive Lock on a data item at a time. No other transaction can acquire either a Shared or an Exclusive Lock on that item until the lock is released.

---

## Lock Compatibility Matrix

When Transaction $T_2$ requests a lock on a data item currently locked by $T_1$:

| Current Lock ($T_1$) \ Requested Lock ($T_2$) | Shared (`Lock-S`) | Exclusive (`Lock-X`) |
| :--- | :---: | :---: |
| **Shared (`Lock-S`)** | ✅ Granted (*Multiple Sharing*) | ❌ Denied (*Wait*) |
| **Exclusive (`Lock-X`)** | ❌ Denied (*Wait*) | ❌ Denied (*Wait*) |

---

## Handling Lock Conflicts

When a transaction requests an incompatible lock, it cannot proceed immediately. DBMSs handle this waiting state in two primary ways:

### Blocked Transactions (Sleeping)
* The requesting transaction is put into a **blocked (waiting) state** and placed in a wait queue for that data item.
* It releases the CPU so other transactions can run.
* Once the lock-holding transaction commits or aborts and releases the lock, the DBMS **Lock Manager** wakes up the next transaction in the queue.
* **Best for:** Longer wait times (standard in most disk-based DBMSs).

### Busy Waiting (Spinlocks)
* Instead of going to sleep, the requesting transaction continuously loops and checks if the lock has been released.
* **Pros:** Avoids the overhead of OS context switching (putting a thread to sleep and waking it up).
* **Cons:** Wastes CPU cycles if the lock is held for a long time.
* **Best for:** Very short-lived locks, typically used for internal DBMS memory structures (latches) rather than long transaction-level locks.

> [!warning] Potential Pitfall
> While locks prevent data inconsistency, improper lock management can lead to Starvation (a transaction waits indefinitely) or Deadlock (two or more transactions wait on each other forever).

---
![[Pasted image 20261126043441.png]]

![[Pasted image 20261126043600.png]]

![[Pasted image 20261126043646.png]]

![[Pasted image 20261126043827.png]]

