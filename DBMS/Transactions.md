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




