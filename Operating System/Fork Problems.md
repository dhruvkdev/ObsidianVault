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

Ans) 