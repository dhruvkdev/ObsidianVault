The database tool is loaded in the CPU and it fetches all the relevant table data to be processed from the disk.

Disk is partitioned logically in the Disk Block [[File System]].


**FIXED VS VARIABLE LENGTH RECORDS :**
Now, let's say we take 2.2 MB for every row of the table, and we can also have the row size to be less than 2.2 MB, then there are two possible ways to store this data. One in which we assign 2.2 MB only and allow internal fragmentation and in other case we don't. 

**SPANNED VS UNSPANNES **