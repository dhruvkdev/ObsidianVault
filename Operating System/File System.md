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
