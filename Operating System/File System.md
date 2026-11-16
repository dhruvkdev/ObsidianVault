A file is a named collection of the related information that is recorded on the secondary storage.

#### File Attributes
1) Name
2) Extension
3) Size
4) Date
5) Author
6) Security Details

File System is the module of OS which manages, controls and organises files and related structures.

#### Types of File Systems
1) FAT32
2) NTFS
3) BTRFS
4) ext1/ext2/ext3/ext4
5) HFS+
6) SWAP

#### File Directory Structure
##### 1) Single - Level Directory
Only one root directory. We cannot create two files with same names (even with different extensions). No user level distinction.
##### 2) Two - Level Directory
One centralised root directory which stores the root directory links for multiple users and every user can keep their files in their respective root directories.
##### 3) Tree Structure Directory
One root directory. Then multiple root directories for each user, and then you can have any number of directories or files from there. Many level of directories can be created.

# Magnetic Disc
![[Pasted image 20261117012033.png]]

All the read/write heads move simultaneously in sync. Any two cannot point to different locations on their discs.

**Sector** is the addressable unit of the disk.
It is the smallest unit of disk which can be read/written at once.

![[Pasted image 20261117012713.png]]

Collection of consecutive sectors is called **Clusters**.
![[Pasted image 20261117013138.png]]


# Disc Access Time
### Seek Time
Time taken by the arm to reach to the correct radius of the sector.

### Rotational Time Delay
Time taken by the sector to reach to the r/w head by rotation of the spindle.

![[Pasted image 20261117013831.png]]


# Disk Partitioning
## 1. Low Level  (Physical)
creating the tracks and sectors. Done by manufacturers.

## 2. High Level (Logical)
Creating C, D, E drives, user does this using OS.

_There are **two** types of Logical  Partitioning_:
1) Primary Partitioning: Used to store both OS and the user files.
2) Extended Partitioning: Used to store only user files.

There can be only one OS per Primary Partition. There can be multiple primary partition each having different OS.

## Disc Blocks
Disc Block is the logical representation of the smallest unit of disk.
1 block = 1 to 2 disc sectors.

**A file smaller than a block should occupy entire block. This will cause internal fragmentation.**

# Free Space Management
### 1. Free List
Linked list of all the free blocks.

### 2. Bitmap Method
If there are n - blocks, we'll have n - bit information, each $i^{th}$ bit will store 0 if the $i^{th}$ block is free else it will store 1.

- No searching in free list, but bitmap will search for the first zero.
- Free list is faster in allocating the free block.
- Free list size is variable while the bitmap size is constant.


# File Allocation Methods

## 1. Contiguous Allocation
Each file occupies a set of contiguous blocks on the disk. 
* **Directory Entry Contains:** Starting block address and length (number of blocks).
* **Pros:** Excellent read performance (minimal seek time); supports both sequential and direct access. 
* **Cons:**  **External Fragmentation:** Hard to find contiguous space as files grow and shrink.  (Suffers from both internal and external fragmentation.)
* **File Growth:** Difficult to expand files if adjacent space is occupied.

## 2. Linked Allocation
Each file is a linked list of disk blocks; blocks may be scattered anywhere on the disk.
* **Directory Entry Contains:** Pointer to the **first** block and **last** block. Each block contains a pointer to the next block.
* **Pros:** No external fragmentation; files can grow easily.
* **Cons:**
	* **Slow Direct Access:** To reach block $n$, you must traverse the first $n-1$ pointers. 
	* **Reliability/Overhead:** A corrupted pointer can lose the rest of the file; 4 bytes per block lost to pointers.
* **File Allocation Table (FAT):** A variation where the link pointers are stored in a dedicated table at the beginning of the volume (used by MS-DOS).

## 3. Indexed Allocation
All pointers are brought together into one location: an **index block**.
* **Directory Entry Contains:** Address of the index block.
* **Pros:** Supports direct access without external fragmentation.
* **Cons:** Pointer overhead for small files can waste space.
* **Multi-Level Indexing (UNIX-style inodes):**
  1) **Direct Blocks:** Point straight to data.
  2) **Single Indirect:** Points to a block of pointers.
  3) **Double / Triple Indirect:** Handles massive files efficiently.

![[Pasted image 20261117022948.png]]

![[Pasted image 20261117023340.png]]

# Master Boot Record
A master boot record (MBR) is a special type of boot sector at the very beginning of the partitioned computer mass storage devices.
It contains the information regarding how and where the OS is located in the hard disk so that it can be booted in the RAM.

## Important Exam Quick-Review

* **Inodes (Index Nodes):** Data structure in UNIX file systems that stores all metadata about a file except its name and actual data.
* **Mounting:** Making a file system available to the operating system by attaching it to an existing directory structure (the mount point).
* **Consistency Checking (fsck):** Utility that compares directory structure with data block allocation to resolve inconsistencies after a system crash.

![[Pasted image 20261117024030.png]]

![[Pasted image 20261117024046.png]]



### Cylinder
Collection of tracks of same radius from all surfaces.
Content in the disk is stored cylinder wise so that the seek time can be saved.


# Disc Scheduling Algorithm

Given a queue of I/O requests for specific disk cylinders, the OS decides the order of servicing to minimize total head movement.

### 2.1 First-Come, First-Served (FCFS)

- **Mechanics:** Requests are serviced in the exact order they arrive in the queue.
    
- **Pros:** Fairest algorithm; simple to program.
    
- **Cons:** Wild head movements. Does not optimize seek time and can result in high average response times.
    

> **Example:**
> 
> - Queue: `98, 183, 37, 122, 14, 124, 65, 67`
>     
> - Initial Head Position: `53`
>     
> - **Path:** $53 \rightarrow 98 \rightarrow 183 \rightarrow 37 \rightarrow 122 \rightarrow 14 \rightarrow 124 \rightarrow 65 \rightarrow 67$  
>     
> - **Total Head Movement:** $\vert{}98-53\vert{} + \vert{}183-98\vert{} + \dots + \vert{}67-65\vert{} = \text{Total cylinders moved}$  
>     

### 2.2 Shortest Seek Time First (SSTF)

- **Mechanics:** Selects the request that is closest to the current head position (minimizes immediate seek time). It is a form of **Shortest Job First (SJF)** scheduling.
    
- **Pros:** Substantially reduces total head movement compared to FCFS; improves average throughput.
    
- **Cons:** **Starvation (Indefinite Blocking)** is possible if continuous requests arrive close to the head, leaving far requests unattended.
    

> **Key Exam Note:** Always calculate SSTF by looking at the _immediate_ closest neighbor from the current position, step-by-step.

### 2.3 SCAN (Elevator Algorithm)

- **Mechanics:** The disk arm starts at one end of the disk and moves toward the other, servicing requests along the way. When it reaches the far end, the direction is reversed, and servicing continues.
    
- **Pros:** Prevents starvation; uniform wait times for requests across the disk.
    
- **Cons:** Even if a request was just passed, the head must travel all the way to the end of the disk and back.
    

### 2.4 C-SCAN (Circular SCAN)

- **Mechanics:** Designed to provide a more uniform wait time than SCAN. The head moves from one end of the disk to the other, servicing requests. **As soon as it reaches the other end, it immediately returns to the beginning of the disk without servicing any requests on the return trip.**
    
- **Pros:** Provides a more uniform waiting time across all cylinders compared to standard SCAN.
    
- **Cons:** Slightly higher average seek time because the head sweeps back empty.
    

### 2.5 LOOK Algorithm

- **Mechanics:** A variation of SCAN. The arm only goes as far as the **last request** in each direction, rather than going all the way to the physical disk edge (cylinder 0 or max cylinder). It then reverses direction immediately.
    
- **Pros:** Saves unnecessary head movement to the physical edges when no requests are pending there.
    

### 2.6 C-LOOK Algorithm

- **Mechanics:** A version of C-SCAN where the head only goes as far as the last request in each direction before jumping back to the lowest-numbered request in the opposite direction.
    
- **Pros:** More efficient than C-SCAN because it avoids dead zones past the final requests.
    

## 3. Comparison Summary Table

|               |                                    |                                           |                      |
| ------------- | ---------------------------------- | ----------------------------------------- | -------------------- |
| **Algorithm** | **Strengths**                      | **Weaknesses**                            | **Starvation Risk?** |
| **FCFS**      | Simple, fair                       | Poor performance, high seek time          | No                   |
| **SSTF**      | Low average seek time              | High variance, potential starvation       | **Yes**              |
| **SCAN**      | Good performance, no starvation    | Long wait times for cylinders just passed | No                   |
| **C-SCAN**    | More uniform wait time than SCAN   | Unproductive return trip                  | No                   |
| **LOOK**      | Better than SCAN (avoids edges)    | Requires checking request limits          | No                   |
| **C-LOOK**    | Efficient circular variant of LOOK | Requires checking request limits          | No                   |
