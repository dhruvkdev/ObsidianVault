Feature of OS which enables us to run larger processes with smaller available memory.

## Demand Paging
Brings the pages in memory when the CPU demands it.
If CPU demands a page which is not available in main memory, then it is known as Page Fault.
In case of page fault, OS brings the faulted page from the secondary memory to main memory by replacing a page (if needed) and updates the page table.

>**Page Fault Service by Operating System**: While execution of an instruction, CPU generates a logical address, from that logical address, we will generate the page number, CPU will check for the page table, if it is not found in the page table, CPU will generate an internal interrupt, the service of that interrupt will be done by operating system using system call.

We might require DMA for this service.

Pure Demand Paging: No page is initially in main memory, every page is initially stored in the secondary memory.

Demand Paging: Some pages are kept in the main memory only initially.
![[Pasted image 20260926195807.png]]

![[Pasted image 20260926195827.png]]

![[Pasted image 20260926200039.png]]

![[Pasted image 20260926200304.png]]