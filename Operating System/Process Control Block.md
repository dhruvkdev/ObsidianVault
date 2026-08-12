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

