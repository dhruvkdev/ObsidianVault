1) First In First Out (FIFO) :Replace the page which was first brought.
2) Optimal Policy: Replace the page which is not (never) going to be referred in a near future.
3) Least Recently used: Replace the page which the CPU has not referred in the longest time.
4) Least Frequently Used: Replace the one with least frequency in the past.
5) Most Frequently Used: Replace the one with maximum frequency in the past.
6) Last In First Out
7) Second Chance

## Belady's Anomaly
For some page reference sequence, increasing the number of frames also increases the page faults. This is called Belady's Anomaly.
Only FIFO suffers from Belady's Anomaly.

![[Pasted image 20260926202024.png]]


## Counting Algorithms
Counting algorithms look at the number of occurrences of a particular page and use this  as a criteria of the replacement.
- LFU
- MFU

![[Pasted image 20260926203127.png]]

![[Pasted image 20260926203435.png]]