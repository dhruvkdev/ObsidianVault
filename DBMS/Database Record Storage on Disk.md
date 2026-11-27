The database tool is loaded in the CPU and it fetches all the relevant table data to be processed from the disk.

Disk is partitioned logically in the Disk Block [[File System]].


**FIXED VS VARIABLE LENGTH RECORDS :**
Now, let's say we take 2.2 MB for every row of the table, and we can also have the row size to be less than 2.2 MB, then there are two possible ways to store this data. One in which we assign 2.2 MB only and allow internal fragmentation and in other case we don't. 

**SPANNED VS UNSPANNED STORAGE :**
==**Spanned records** can be split across two or more disk blocks, while **unspanned records** must fit entirely within a single disk block==.

| Feature                | Spanned Records                                | Unspanned Records                                      |
| ---------------------- | ---------------------------------------------- | ------------------------------------------------------ |
| **Block boundary**     | Can cross block boundaries                     | Cannot cross block boundaries                          |
| **Record size limit**  | Can be larger than a single block              | Must be smaller than or equal to block size            |
| **Storage efficiency** | Higher space utilization; minimal wasted space | Lower space utilization; causes internal fragmentation |
| **I/O & access speed** | Slower; may require multiple block reads       | Faster; typically reads a single block per record      |
| **Implementation**     | More complex; often uses continuation pointers | Simpler; predictable record offsets                    |


