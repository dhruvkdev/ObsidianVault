***Single Bit Error*** : Only a single bit is changed.
***Burst Error*** : 2 or more bits have changed.

Both error detection and error correction require redundant bits.
More bits are required for error correction than error detection.
An error detecting code can detect only the error for which it is designed. Other errors may go unnoticed.

### Minimum Hamming Distance
The **Hamming Distance** between two strings of equal length is the number of positions where the corresponding characters (or bits) differ. Think of it as the minimum number of substitutions required to change one string into the other.

When we talk about **Minimum Hamming Distance** ($d_{min}$), we are usually looking at an entire _set_ of valid strings (like a dictionary or a set of network codewords) and finding the smallest Hamming distance between _any two distinct strings_ in that set.