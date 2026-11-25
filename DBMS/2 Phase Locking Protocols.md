Also known as Basic 2 Phase Locking Protocol.
It is a systematic locking protocol.
Once unlock done, transaction is not allowed to lock any database item.

![[Pasted image 20261126044713.png]]

Every schedule which is allowed under basic 2PL, is conflict serializable also.
Suffers from starvation.
Suffers from deadlock.
![[Pasted image 20261126045511.png]]

