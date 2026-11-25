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




