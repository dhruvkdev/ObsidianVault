[[Process Control Block]]


![[Pasted image 20260816181348.png]]![[Pasted image 20260816181505.png]]

 Q) How many child process will be created?
 ```c
 for(int i=1; i<=3; i++){
	 fork();
 }
 ```
Ans) In total 8 processes are created and out of them, 7 are child processes.
![[Pasted image 20260818104851.png]]


Q) How many processes are created with these fork() statements?
```c

#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
int main(){
	pid_t pid = fork();
	pid = fork();
	pid = fork();
	if(pid == 0){
		fork();
	}
	fork();
	return 0;
}
```

#### Count

```text
Start              → 1
1st fork()         → 2
2nd fork()         → 4
3rd fork()         → 8

if (pid == 0):
  Only 4 children → fork() → +4
                     Total → 12

Final fork()       → 24
```

#### Answer

**Total processes = 24**

**New child processes = 23**

> `2^5 = 32` is **not** correct because the `fork()` inside `if (pid == 0)` is executed by only half of the processes.


Q) ![[Pasted image 20260818111526.png]]

Sol.)
![[Pasted image 20260818111754.png]]

