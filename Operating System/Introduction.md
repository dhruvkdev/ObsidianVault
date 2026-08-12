![[Pasted image 20260811123813.png]]

When we write a C program, it is first compiled into `a.out` or any other file. Then it is loaded into main memory, and CPU starts FDA(Fetch, Decode, Execute) operations infinitely from the main memory. 

### Why does `printf` need OS support?
-> Because CPU does not own the monitor.
-> Monitor is an external device (I/O) and CPU has to take permission to use this device which is done with OS.

## Running two programs without OS.
-> Take a pen and paper to note what is the address of first program and the second one (Memory Management)
-> If any program uses external I/O device, make sure it is free etc. (Resource Management)

## What OS can do?
1) Manage memory
2) Manage resources (I/O devices)
3) Manage filesystem

## Initial idea of UNIX
Initially, UNIX came up with this approach that they had a shell, where you could write the name of the executable file and it will search that file in the secondary memory, load it into the main memory and run that executable file.
Although nowadays, the shell is not a part of OS, it is written separately.

## What should be there in OS?
-> Memory management
-> Security
-> File Management
-> Process Management
*If you have only one CPU, only one program can run at a time.*

![[Pasted image 20260811131112.png]]