***Single Bit Error*** : Only a single bit is changed.
***Burst Error*** : 2 or more bits have changed.

Both error detection and error correction require redundant bits.
More bits are required for error correction than error detection.
An error detecting code can detect only the error for which it is designed. Other errors may go unnoticed.

### Minimum Hamming Distance
The **Hamming Distance** between two strings of equal length is the number of positions where the corresponding characters (or bits) differ. Think of it as the minimum number of substitutions required to change one string into the other.

When we talk about **Minimum Hamming Distance** ($d_{min}$), we are usually looking at an entire _set_ of valid strings (like a dictionary or a set of network codewords) and finding the smallest Hamming distance between _any two distinct strings_ in that set.
#### Why Minimum Distance Matters
In error-detecting and error-correcting codes, $d_{min}$ dictates how resilient a system is to data corruption (like flipped bits during network transmission):

- **To _detect_ $k$ errors:** You need a code with $d_{min} \ge k + 1$. If 2 bits flip, but the closest valid codeword is 3 steps away, the system knows the data is corrupted because the result doesn't match any valid codeword.
    
- **To _correct_ $k$ errors:** You need a code with $d_{min} \ge 2k + 1$. The system can safely assume the corrupted string was originally the valid codeword that requires the fewest bit flips to reach.

![[Pasted image 20260914234943.png]]

### Linear Block Coding
A block code is "linear" if the bitwise XOR (modulo-2 addition) of any two valid codewords produces another valid codeword. Because you work in $C++$ and competitive programming, you can think of it as a vector space over the binary field (GF(2)). If vectors $A$ and $B$ are in the set of valid codewords, then $A \oplus B$ is also in the set.

![[Pasted image 20260914235808.png]]

### Two Dimensional Parity Check Code
