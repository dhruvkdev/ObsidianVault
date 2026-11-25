Logical unit of database which include one or more database operations.

**`COMMIT` permanently saves changes made during a database transaction, while `ROLLBACK` undoes uncommitted changes and restores the database to its previous state**.

### ACID Properties of Transaction
A = Atomicity: A transaction is treated as a single indivisible unit of work. Either all operations in a transaction are applied or none is applied. 
C = Consistency: A transaction moves the database from one consistent state to another consistent state. 
I = Isolation: Concurrent transactions run independently without interfering with each other.
D = Durability: Once a transaction commits, its changes are permanently saved.

### Schedule
A collection of multiple transactions on the same database.

### Concurrency
![[Pasted image 20261125202019.png]]

**ADVANTAGES OF CONCURRENCY:**
- Improved throughput
- Resource Utilisation
- Reduced Waiting Time
**PROBLEMS WITH CONCURRENCY:**
- Recoverability Problems
- Deadlock
- Serializability Problems

### Dirty Read / Temporary Update Problem
A **dirty read** in a DBMS ==happens when one transaction reads data that another concurrent transaction has modified but not yet committed==. If the modifying transaction later rolls back, the reading transaction ends up using invalid or non-existent data.

##### How It Happens
- A row starts with a value of `100`.
- **Transaction T1** updates the value to `200` without committing.
- **Transaction T2** reads the uncommitted value (`200`).
- **Transaction T1** fails or rolls back, reverting the database value to `100`.
- **Transaction T2** has already acted on `200`, creating a data inconsistency. 

### Phantom Read Problem
![[Pasted image 20261126005447.png]]

### Unrepeatable Read Problem
![[Pasted image 20261126005926.png]]

### Lost Update Problem
![[Pasted image 20261126010059.png]]

In the lost update problem, an update done to a data item by a transaction is lost as it is overwritten by the update done by another transaction.

### Incorrect Summary Problem
The **incorrect summary problem** (also called the **inconsistent analysis problem**) happens when a transaction calculates an aggregate value (like `SUM` or `AVG`) over data items while another transaction modifies some of those items mid-calculation. As a result, the summary mixes old and new values and produces a wrong result.

Suppose accounts `A` and `B` both have a balance of **500** (total = **1000**).

- **Transaction T1** starts computing the total balance: it reads `A` (**500**).

- **Transaction T2** transfers **100** from `A` to `B`: it updates `A` to **400** and `B` to **600**, then commits.

- **Transaction T1** continues and reads `B` (**600**).

- T1 computes `500 + 600 = 1100`—an incorrect summary because `A` was read before the transfer and `B` after it.


![[Pasted image 20261126010519.png]]


## Good v/s Bad Schedules
Good schedules are the schedules which provides consistent result.

Serializable Schedules: A concurrent schedule which provides result as a serial schedule.

![[Pasted image 20261126012818.png]]

If the given concurrent schedule is equivalent to any one of the possible serial schedules, then the given schedule is serializable.

### Conflict
2 databases statements are said to be conflicting if and only if
1) Both are in different transactions.
2) Both are accessing the same data item.
3) Atleast one of them is write operation.

![[Pasted image 20261126014401.png]]

## Conflict Serializable
Given a concurrent schedule **S**, find a serial schedule $S^{'}$, such that $S \equiv S^{'}$ , then $S^{'}$ is conflict serializable.

![[Pasted image 20261126032402.png]]

![[Pasted image 20261126032745.png]]

## View Serializability
3 points to remember for every data point
1) who reads from database
2) who reads from other's written value
3) who writes last
![[Pasted image 20261126033953.png]]

We can make a graph as well in this case, but it is non standard and don't make the graph in the exam. It's just for ease of myself.

Rules for making the graph for view serializability:
1) If T2 reads the value written by T1, make an edge from T1 to T2, and no transaction with the write operation on the same value should be in between these two transactions.
2) If T3 is writing the value at last, then there will be an edge from every transaction operating write operation on that value and T3. 
