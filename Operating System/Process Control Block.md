###  How a program is run on machine?
 - User writes a program.
 - Compiler converts the program into executable code (byte code).
 - User requests OS to run the byte code.
 - OS `loads` the program into the memory.
 - OS sets registers properly and starts running the code.

> OS is always in main memory (loaded by bootloader at the start of computer) but that does not mean that it is always running.

For example: `printf()` cannot be executed without interference of operating system (Using the system call we can do this.)


 We run the compiled program with `./a.out`, which is supposed to stop running shell and execute this command instead.
1) Create space for `a.out`
2) Load `a.out` in main memory.

### Process
- Informally, program in execution
	- This is informal because, after loading, it is not necessary that you will get chance to immediately run it. Some authors say if it runs at least one time then it is called process. 
- A process contests for resources
- Context of a process
- Multiple processes at same time

##### Context
OS needs to keep track of everything about the process. It is done using a special data structure called struct.

```c
struct pcb{
	pid_t pid; // Process identifier
	long state; // state of the process
	unsigned int time_slice; // scheduling information
	struct task struct* parent; // this process's parent
	struct list head children; // this process's children
	...
};
```

#### Process Control Block (PCB)
It is the data structure which keeps track of this context information.

It contains information about:
- Program State
- Program Counter
- CPU Registers
- Scheduling Information
- Memory management
- and so on...

### Creating a new process: fork() system call
Creates the exact same replica of the calling process.
![[Pasted image 20260816165610.png]]

After executing the fork(), we now have two processes in the main memory. Which one is going to run first depends on the scheduling.

##### fork()
1) Creates the exact same copy.
2) Parent and the Child both will start executing after the line which had the line fork().
3) fork() will return some integers to both processes.

![[Pasted image 20260816170612.png]]

Whenever we print the address of any variable, we always print the logical address of that variable.

The address of any local or global variable is also copied exactly, meaning both the function if is changing the value of that variable, they are going to change that variable, no deep copy is created.
![[Pasted image 20260816171416.png]]

*fork() returns 0 to child and non-zero (process id) to parent.*
![[Pasted image 20260816173000.png]]

```cpp
int main(){
	printf("GATE\n");
	int pid = fork();
	if(pid == 0){
		printf("GATEOverflow\n");
	}else{
		printf("Go Classes\n");
	}
	printf("IISc\n");
}
```
In this program, 
`GATE` is going to get printed 1 time.
`GATEOverflow` will be printed 1 time.
`Go Classes` will be printed 1 time.
`IISc` will be printed 2  times.

Because, when the process is created with fork, it will be executed after the fork() calling line. (Execution line also gets copied)

Let us say, that a = 50 in the beginning, and we run this code.
![[Pasted image 20260816174804.png]]

So, you might think that since the logical addresses are same so which process is executed first makes the effect for the change in value of a. If child is executed first a changes like (50 -> 55 -> 50), if parent is executed first a changes like (50 -> 45 -> 50).
But, even though both the process have the same logical address for the variable `a`, the physical address still differs, and hence, the order of execution does not matter at all. The parent will always print 45, and the child will always print 55.

**In fork(), one execution does not impact the other execution.**

>[!summary]
>fork() creates exact same copies so the logical address is same, but physically they (both process) are  completely different and independent.

![[Pasted image 20260816180623.png]]

![[Pasted image 20260816180815.png]]

![[Pasted image 20260816181348.png]]![[Pasted image 20260816181505.png]]

 Q) How many child process will be created?
 ```c
 for(int i=1; i<=3; i++){
	 fork();
 }
 ```
Ans) In total 8 processes are created and out of them, 7 are child processes.


