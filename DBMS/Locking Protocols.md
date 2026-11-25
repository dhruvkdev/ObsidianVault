To check serializability all the operations of the transactions must be known in advance, which is not practical.

Database management system introduces locks with every transaction's operation to prevent inconsistencies.

There are two types of locks:
1) Shared Locks: Taken for read so that multiple read operations can be allowed.
2) Exclusive Locks: Taken for write operations.

If there is already a shared lock on the data variable, then only shared locks can be taken by another transactions on the same variable, exclusive locks cannot be taken.

