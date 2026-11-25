![[Pasted image 20261126035910.png]]

Recoverability ensures that after a failure, the database can restore a consistent state by keeping committed changes and undoing uncommitted ones.

> If a transaction $T_i$ reads dirty value from another transaction $T_j$, then do commit $T_j$ after committing $T_i$.

## Recoverable Schedules
**CASCADE LESS SCHEDULE:**
A [cascade-less schedule](https://www.geeksforgeeks.org/dbms/cascadeless-in-dbms/) ensures that if one transaction fails, it does not cause multiple other transactions to roll back.  
A transaction is not allowed to use (read) uncommitted data from another transaction until that transaction is fully committed.

![[Pasted image 20261126041234.png]]

**CASCADING SCHEDULE**:
==A **cascading schedule** allows transactions to read uncommitted data so one failure can trigger chain-reaction rollbacks==
If because of rollback of transaction $T_i$, transaction $T_j$ is also rolled back, then it is cascading schedule.

![[Pasted image 20261126041155.png]]