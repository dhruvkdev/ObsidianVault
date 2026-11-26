Also known as Basic 2 Phase Locking Protocol.
It is a systematic locking protocol.
Once unlock done, transaction is not allowed to lock any database item.

![[Pasted image 20261126044713.png]]

Every schedule which is allowed under basic 2PL, is conflict serializable also.
Suffers from starvation.
Suffers from deadlock.
Can allow non recoverable schedules.
![[Pasted image 20261126045511.png]]


==**Strict Schedule:** Every write operation should be ended with commit before any other transaction perform read or write on the same db item.==

==🟠**Strict 2 Phase Locking Protocol:** Exclusive lock should be released after the commit.==
Strict 2PL only allows Strict schedules.

==🟠**Rigorous Locking Protocol:** Every lock should be released after the commit.==

![[Pasted image 20261126052227.png]]


- Strict and rigorous 2PL schedules don't have dirty read.
- Basic 2PL may allow non recoverable schedules.
- Strict & Rigorous schedules allow only recoverable schedules (Cascadeless).

**Conservative 2PL Locking Protocol:** Lock all the items before the items begin its execution, by pre-declaring its read set and write set.

![[Pasted image 20261126052953.png]]

