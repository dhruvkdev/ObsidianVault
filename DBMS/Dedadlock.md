Happens when we have exclusive locks.

**DEADLOCK PREVENTION METHODS:**
1) WAIT_DIE
2) WAIT_YOUNG


#### 1) WAIT_DIE
Let's say we have two transaction $T_i$ and $T_j$, where $T_j$ has the lock already and now the $T_i$ also requests for the same lock. Then:
- if $T_i$ is the older transaction, then it is put to wait. => $T_i$ waits.
- if $T_i$ is the younger transaction, it is aborted and restarted with ==🟡*same timestamp*==. => $T_i$ dies.


#### 2) WAIT_WOUND
Let's say we have two transaction $T_i$ and $T_j$, where $T_j$ has the lock already and now the $T_i$ also requests for the same lock. Then:

A younger transaction is allowed to wait for an older one, whereas if an older transaction requests an item held by the younger transaction, we preempt the younger transaction by aborting it and restarting the younger transaction with the ==🟡*same timestamp*==.

> There will be no starvation in wait_die and wait_wound.




