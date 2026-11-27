## Timestamp
Timestamp is a unique identifier created by the DBMS to identify the relative starting time of a transaction.
Transaction with the smaller value of the timestamp is the older one. 

**Read Timestamp(A):** Youngest timestamp who reads A.
**Write Timestamp(A):** Youngest timestamp who writes A.

![[Pasted image 20261126054126.png]]


## Timestamp based Algorithm

Unlike lock-based protocols (which determine serializability order dynamically at runtime as conflicts occur), **Timestamp-Based Protocols** fix the serializability order *in advance* using timestamps assigned when transactions enter the system.

---

## Core Components

### 1. Transaction Timestamp: $TS(T_i)$
* Every transaction $T_i$ is assigned a unique, strictly increasing timestamp upon entering the system (via a system clock or a logical counter).
* If $T_i$ enters before $T_j$, then $TS(T_i) < TS(T_j)$.
* **Goal:** Ensure the resulting schedule is equivalent to a serial schedule where $T_i$ executes before $T_j$ whenever $TS(T_i) < TS(T_j)$.

### 2. Data Item Timestamps
Each data item $Q$ maintains two timestamp values:
* **$W\text{-TS}(Q)$:** The largest timestamp of any transaction that successfully executed $\text{write}(Q)$.
* **$R\text{-TS}(Q)$:** The largest timestamp of any transaction that successfully executed $\text{read}(Q)$.

---

## Basic Timestamp Ordering (BTO) Protocol

Whenever a transaction $T_i$ issues a read or write on $Q$, the DBMS checks if the operation violates the timestamp order.

### Case 1: $T_i$ issues $\text{read}(Q)$
1. **If $TS(T_i) < W\text{-TS}(Q)$:**
   * $T_i$ is trying to read a value that was already overwritten by a younger transaction.
   * **Action:** Reject read, **abort & rollback** $T_i$, and restart it with a new timestamp.
2. **If $TS(T_i) \ge W\text{-TS}(Q)$:**
   * **Action:** Execute $\text{read}(Q)$ and update:
     $$R\text{-TS}(Q) = \max(R\text{-TS}(Q), TS(T_i))$$

### Case 2: $T_i$ issues $\text{write}(Q)$
1. **If $TS(T_i) < R\text{-TS}(Q)$:**
   * A younger transaction has already read the old value of $Q$. Writing now invalidates that read.
   * **Action:** Reject write, **abort & rollback** $T_i$, and restart it with a new timestamp.
2. **If $TS(T_i) < W\text{-TS}(Q)$:**
   * A younger transaction has already written a newer value to $Q$.
   * **Action:** Reject write, **abort & rollback** $T_i$, and restart it with a new timestamp.
3. **Otherwise ($TS(T_i) \ge R\text{-TS}(Q)$ and $TS(T_i) \ge W\text{-TS}(Q)$):**
   * **Action:** Execute $\text{write}(Q)$ and update:
     $$W\text{-TS}(Q) = TS(T_i)$$
![[Pasted image 20261126055906.png]]


### Quick Reference Table


| Operation by $T_i$ | Condition                                                     | Action                                                             |
| :----------------- | :------------------------------------------------------------ | :----------------------------------------------------------------- |
| $\text{read}(Q)$   | $TS(T_i) < W\text{-TS}(Q)$                                    | **Rollback $T_i$**                                                 |
| $\text{read}(Q)$   | $TS(T_i) \ge W\text{-TS}(Q)$                                  | Execute; $R\text{-TS}(Q) \leftarrow \max(R\text{-TS}(Q), TS(T_i))$ |
| $\text{write}(Q)$  | $TS(T_i) < R\text{-TS}(Q)$                                    | **Rollback $T_i$**                                                 |
| $\text{write}(Q)$  | $TS(T_i) < W\text{-TS}(Q)$                                    | **Rollback $T_i$** *(or Ignore in Thomas' Write Rule)*             |

---

## Thomas' Write Rule

An optimization of Basic TSO that avoids unnecessary rollbacks on obsolete writes.

* In **Case 2** ($\text{write}(Q)$), if $TS(T_i) \ge R\text{-TS}(Q)$ but **$TS(T_i) < W\text{-TS}(Q)$**:
  * Instead of rolling back $T_i$, simply **ignore the $\text{write}(Q)$ operation** and let $T_i$ continue.
* **Why it works:** No younger transaction read the value $T_i$ was supposed to write, and a younger transaction has already overwritten $Q$ anyway.
* **Trade-off:** Allows schedules that are **[[View Serializability|View Serializable]]** even if they are not Conflict Serializable, increasing concurrency.


	![[Pasted image 20261127195930.png]]

---

## Properties & Trade-offs

* **Serializability:** Guarantees [[Conflict Serializability]] (Basic TSO) or [[View Serializability]] (Thomas' Write Rule).
* **Deadlock-Free:** Guaranteed. Because no transaction ever waits for another (conflicting operations cause immediate aborts), cycles in a wait-for graph cannot form.
* **Starvation:** **Possible.** A long transaction can be repeatedly aborted and restarted if a stream of conflicting younger transactions keeps updating the required data items.
* **Recoverability & Cascading Rollbacks:** Basic TSO does **not** guarantee [[Recoverable Schedules]] or cascadeless schedules (a younger transaction may read an uncommitted write from an older transaction that later aborts).

> [!tip] Ensuring Recoverability (Strict TSO)
> To prevent cascading rollbacks, **Strict Timestamp Ordering** buffers writes or blocks any transaction $T_j$ attempting to read/write $Q$ if $TS(T_j) > W\text{-TS}(Q)$ until the transaction that last wrote $Q$ commits or aborts.
