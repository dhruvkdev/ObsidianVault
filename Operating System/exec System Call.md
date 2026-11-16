---
tags: [operating-systems, syscalls, c-programming, processes, linux]
aliases: [exec, execve, exec-family]
---

# The `exec()` System Call

> [!summary] Concept
> The `exec` family of system calls replaces the current running process image with a completely new process image. It loads a new program into the current process's memory space and starts executing it. 

**Key Characteristics:**
* **Same Process, New Brain:** The Process ID (PID) remains exactly the same. The process is not creating a new child; it is transforming into a different program.
* **No Return:** A successful `exec` call **never returns** to the calling program. The original program's memory (text, data, heap, and stack) is overwritten. It only returns `-1` if the call fails.
* **Retained Attributes:** Open file descriptors, the PID, and the Parent Process ID (PPID) are preserved across an `exec` (unless file descriptors are explicitly set with `O_CLOEXEC`).

---

## 1. The Fork-Exec Pattern

In Unix-like OS', creating a new running program is a two-step process using `[[fork()]]` and `exec()`:
1. **Fork:** Clones the current process to create a child.
2. **Exec:** The child process calls `exec()` to replace its cloned memory with the new program it is supposed to run.

> [!note] Why separate them?
> Separating process creation (`fork`) from program loading (`exec`) allows the shell to intervene in between. This is exactly how the OS handles **I/O redirection** (`>`) and **pipes** (`|`). The shell forks, changes file descriptors in the child, and *then* execs the new program.

![[Pasted image 20260920200133.png]]

---

## 2. The `exec` Family Variations

There is no single `exec()` function in C. Instead, there is a family of functions built around the core `execve` system call. 

The suffix of the function name tells you how it accepts arguments:

| Suffix  | Meaning         | Description                                                                                                             |
| :------ | :-------------- | :---------------------------------------------------------------------------------------------------------------------- |
| **`l`** | **List**        | Arguments are passed as a comma-separated list, terminated by a `NULL` pointer.                                         |
| **`v`** | **Vector**      | Arguments are passed as an array of string pointers (a vector), terminated by a `NULL` pointer.                         |
| **`p`** | **Path**        | The OS automatically searches the `$PATH` environment variable to find the executable. You don't need an absolute path. |
| **`e`** | **Environment** | Allows you to pass a custom array of environment variables to the new program.                                          |

### Common Functions:
* `execl(path, arg0, arg1, ..., NULL)`
* `execv(path, argv[])`
* `execlp(file, arg0, arg1, ..., NULL)`
* `execvp(file, argv[])`
* `execve(path, argv[], envp[])` ➔ *The actual underlying system call in Linux.*

---

## 3. Code Example (C Language)

Here is a typical implementation showing how `fork()` and `execlp()` are used together to run the `ls -l` command.

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int main() {
    pid_t pid = fork();

    if (pid < 0) {
        perror("Fork failed");
        return 1;
    } 
    else if (pid == 0) {
        // Child Process: Execute 'ls -l'
        printf("Child: Executing ls...\n");
        
        // args: file, arg0 (program name), arg1, NULL
        execlp("ls", "ls", "-l", NULL);
        
        // --- THIS CODE IS ONLY REACHED IF EXEC FAILS ---
        perror("Exec failed");
        return 1; 
    } 
    else {
        // Parent Process: Wait for child to finish
        wait(NULL);
        printf("Parent: Child process finished executing.\n");
    }

    return 0;
}
```

![[Pasted image 20260920200318.png]]

Yes, the command will execute, but the shell will break and fail to process any subsequent commands.

In a standard functioning shell, `fork()` is called first to create a child process, and then the child calls `exec()` to run the command while the parent shell waits. By reversing this and placing `exec(cmd, args)` before `fork()`, the operating system completely replaces the shell's existing memory space, code, and data with the new command's process image.

Because a successful `exec()` call overwrites the calling program entirely, it never returns. Therefore, the `fork()` instruction and any code following it will never be executed. Once the new command finishes its execution, the process simply terminates. Since the original shell process was overwritten rather than preserved in the background, there is no shell remaining to return to, effectively destroying the user's session.



## System Calls

![[Pasted image 20260920201800.png|700]]


The kernel provides the system calls. Basically, they are some of the functions which can be used by the user in a program, and these functions are defined in the kernel of the Operating System. 

The entry points of the Kernel:
- System Calls
- Interrupts
- Exceptions
![[Pasted image 20260920202428.png]]

## Dual Modes of Operation
Modern operating systems use a dual-mode architecture—divided into **User Mode** and **Kernel Mode**—to protect the system from erratic or malicious software.

A system call acts as the controlled bridge between these two modes, allowing a restricted user application to request a privileged action from the operating system core.

### 1. User Mode (Restricted Execution)

When you run a standard application (like a web browser, text editor, or a basic C program), it executes in User Mode.

- **Limited Privileges:** Code running here cannot directly access hardware, memory outside its allocated space, or vital system resources.
    
- **Safety Isolation:** If an application crashes or encounters an error (like a segmentation fault), only that specific process dies. The rest of the operating system remains stable.
    
- **Execution Ring:** Often referred to as "Ring 3" in x86 CPU architecture.
    

### 2. Kernel Mode (Unrestricted Execution)

The kernel is the core of the operating system. When code runs in Kernel Mode, it has absolute control over the system.

- **Full Privileges:** Code can execute any CPU instruction, access any memory address, and interact directly with all hardware devices (disks, network cards, memory controllers).
    
- **System-Wide Impact:** Because it has unrestricted access, a bug or crash in Kernel Mode (like a faulty device driver) will cause the entire system to crash (e.g., the Windows "Blue Screen of Death" or a Linux "Kernel Panic").
    
- **Execution Ring:** Referred to as "Ring 0".
    

### 3. The System Call Transition (The Bridge)

Applications inevitably need to do things they don't have permission to do, such as reading a file, sending data over a network, or creating a new process (like `fork()` or `exec()`). They achieve this by making a **system call**, which triggers a safe mode switch.

Here is the step-by-step mechanism of a system call:

1. **The Request:** The user program calls a library function (like `printf()` in C). This library function prepares the necessary arguments and invokes the actual system call (like `write()`).
    
2. **The Trap (Software Interrupt):** The system call triggers a special hardware instruction known as a **trap** or software interrupt.
    
3. **Mode Switch:** The CPU catches this trap, suspends the user process, and instantly switches the CPU's hardware execution state from User Mode to Kernel Mode.
    
4. **Validation and Execution:** The OS kernel takes over, checks the system call number, validates the arguments (ensuring the user isn't trying to do something illegal), and executes the requested privileged operation.
    
5. **Return:** Once the operation is complete, the kernel switches the CPU back to User Mode and returns control (along with any results or error codes) to the user application just after the point where the system call was made.
![[Pasted image 20260920203342.png]]

![[Pasted image 20260920203428.png]]

User cannot directly write system calls in their code, they write the fork(), printf(), etc. which makes use of the library, and in the library, system call is called and the mapping of system calls is done using system call table.

In short, system call is a request to kernel to perform a service.

### System Call Execution
When a user-space program requests a service from the kernel, the execution follows a specific mapping mechanism:

- **Numeric Identifiers:** Every system call is assigned a unique, dedicated number.
    
- **System Call Table:** The operating system maintains an internal dispatch table. This table maps the numeric identifiers to the actual memory addresses of the kernel functions requested.
    
If kernel requires some arguments, then we check specific locations for the arguments.
### Example: The `fork()` Call

When you write a high-level function like `fork()` in C, the standard library (like glibc) acts as a wrapper. It translates the function into low-level assembly instructions to trigger the OS.

> [!example]- Assembly Translation for `fork()` On an x86-64 Linux architecture, calling `fork()` in C is functionally equivalent to the following assembly code:
> 
> Code snippet
> 
> ```
> MOV rax, 57      ; 57 is the unique numeric ID for sys_fork. Loads into the rax register.
> syscall          ; Triggers the software interrupt, handing control to the OS kern
> reti             ; Makes the mode bit back to 1 from 0, signifying the shift to user mode.
> ```


![[Pasted image 20260921141912.png]]

False, System calls are slower because they transfer to kernel and many other overheads.


![[Pasted image 20260921142117.png]]




