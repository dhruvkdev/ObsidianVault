## Memory Management
Functions of memory management:
1) Memory Allocation
2) Memory Deallocation
3) Memory Protection

### Memory Management Techniques
1) Contiguous: Entire process should be stored in the main memory in consecutive locations
	1) Fixed Partition: Main memory is divided into fixed partition, and each partition can have at most one process. 
	2) Variable Partition: Each partition can be of different sizes.
2) Non Contiguous: May not be in consecutive locations. Process is scattered in memory.
	1) Paging: Scattered in same size of the memory areas.
	2) Segmentation: Scattered in variable size of the memory areas.


### Fixed Partition

![[Pasted image 20260925191340.png]]

***Internal Fragmentation***: If extra space is allocated to the process, more than the required space. Hence, the wastage of the extra space is called internal fragmentation.

### Variable Partitioning
MM is not partitioned into partitions initially, when a new process arrives, a new partition is created of same size as process size and the partition is allocated into that partition.

Hence, no any internal fragmentation.
![[Pasted image 20260925194420.png]]

***External Fragmentation***: If enough space is available to store a process but not consecutive hence, wastage of space is known as External Fragmentation.

***Compaction*** : Collect entire allocated processes into one side of memory, so that the other side of memory can have other free space. 
It is a time consuming process.

Maximum degree of multiprogramming (number of processes) is limited by the number of partitions.

### Paging
- Process is divided into equal sizes of pages.
- Physical memory is divided in same equal size of frames.
- Pages are scattered in frames.
![[Pasted image 20260925195924.png]]

- Numbers of entries in page table is equal to the number of pages in the process.
- Each entry of the page table contains frame number + some extra bits.

![[Pasted image 20260925200546.png]]

Page table is also stored into the main memory in form of pages.


###### Whenever the CPU requests a specific content
1) find out the content in which page.
2) search the page table and find the frame number
3) go to that frame number and get the content.

Two times the physical memory is being accessed:
1) for the page table
2) for the content

![[Pasted image 20260925202653.png]]

![[Pasted image 20260925203157.png]]

![[Pasted image 20260925211832.png]]

Byte number is also called line number or displacement number or page offset.
![[Pasted image 20260925212348.png]]


![[Pasted image 20260926102953.png]]

![[Pasted image 20260926103013.png]]

![[Pasted image 20260926103117.png]]


![[Pasted image 20260926103501.png]]


![[Pasted image 20260926103741.png]]

![[Pasted image 20260926104415.png]]

![[Pasted image 20260926105001.png]]


![[Pasted image 20260926105945.png]]

![[Pasted image 20260926110002.png]]


## Performance Improvement & TLB
![[Pasted image 20260926160125.png]]


***TLB*** : A translation lookaside buffer is a memory hardware that is used to reduce the time taken to access a user memory location. 
It stores few frequently accessed page table entries so that CPU can get physical address without accessing the main memory in less time.

![[Pasted image 20260926160731.png]]

![[Pasted image 20260926160857.png]]

![[Pasted image 20260926161059.png]]

![[Pasted image 20260926161755.png]]

![[Pasted image 20260926162054.png]]

![[Pasted image 20260926162549.png]]

Bits for TLB entry number = $\log_2(number \space of \space entries \space in \space TLB)$.
Total tag directory size = Number of entries in TLB $\times$ Tag Bits.

![[Pasted image 20260926164259.png]]


![[Pasted image 20260926164929.png]]

![[Pasted image 20260926165311.png]]

![[Pasted image 20260926165522.png]]


## Multi Level Paging
![[Pasted image 20260926171049.png]]

![[Pasted image 20260926171542.png]]

![[Pasted image 20260926171845.png]]

![[Pasted image 20260926172223.png]]

![[Pasted image 20260926172346.png]]


