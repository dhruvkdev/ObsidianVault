_SQL_ is a declarative programming language, meaning we do not need to mention each and every step on what the program has to do (imperative programming), but rather we say what do we want and magic is done by software beneath.

### Where does the Database store data?
- It stores the data persistently on disk, SSD as files.
- Inside the DB, data is stored in form of pages/blocks.
- _Block_ is the smallest unit of data, that is transferred to the main memory for doing operations.
- _Pages_ store multiple rows. 
- Frequently used pages are cached in RAM.
- DB uses B-Tree/B+ Tree internally to search faster.
	- Sometimes DB uses hash structures for lookups.
	- Buffer Cache to avoid disk reads.
	- B Tree/ B+ Tree for indexes.
### Types of Databases
1) _Relational Databases_: MySQL, PostgreSQL, Oracle
2) _NoSQL_: MongoDB
3) _Hierarchical Database_
4) _Network Database_
5) _Object Oriented Databases_
6) _Cloud Databases_
7) _Time Relational Databases_

## Workloads: OLTP vs OLAP
A workload describes the pattern of how a database is used, who is using it, what kind of queries they run, how often they run them, and how fast results are needed. Different systems are built for different workloads. The two most common types are OLTP and OLAP.

##### OLTP (Online Transaction Processing)
OLTP systems handle day-to-day operations. They are built for:
- Many users working at the same time
- Very small but frequent queries
- Fast response time
- High accuracy and consistency

Example: Paying college fees, Marking attendance, Booking a cab, Placing an order on Amazon

##### OLAP (Online Analytical Processing)
OLAP systems are used for analysis and decision-making. They are built for:
- Fewer users (mostly analysts, managers, leadership)
- Large and complex queries
- Scanning huge amounts of data
- Finding patterns and trends

### Transactional Databases
If one transactions has 3 steps, and for some reason, two of them executed and the last query failed, then the above steps will be rolled back as well.
_All or Nothing_

>It maintains the transaction logs, just in case if during the execution of last operation power went off, when the power comes up, earlier steps will also be reverted back or executed.

### What happens when we run a transaction?
Starts -> reads the rows -> applies changes -> ensures isolation -> writes to transaction logs -> commit

To ensure isolation *Locks and MVCC (Multi-version concurrency control)* is used


### What are *ACID* Properties
- *Atomicity*: All or Nothing
- *Consistency*: Rules are never broken (uniqueness, etc.)
- *Isolation*: Users don't interfere (Locks).
- *Durability*: Committed changes are never lost.
