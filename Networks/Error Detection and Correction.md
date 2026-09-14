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
A two-dimensional parity check code (also known as a matrix parity code) organizes a block of data into a matrix and applies simple one-dimensional parity checks to both the rows and the columns simultaneously. This structure allows the system not only to detect errors but to pinpoint and correct single-bit errors without needing complex matrices like the Generator or Parity-Check matrices used in Hamming codes.

Here is how the encoding process works step-by-step:

1. **Grid Formation:** The original data stream is divided into equal-sized segments and arranged into a 2D grid (rows and columns).
    
2. **Row Parity:** A parity bit is calculated for each individual row and appended to the end of that row.
    
3. **Column Parity:** A parity bit is calculated for each individual column and appended to the bottom of that column.
    
4. **Intersection Parity:** A final parity bit is calculated at the bottom-right corner. This bit represents the parity of the row parity bits (which will mathematically equal the parity of the column parity bits).
    

### Worked Example

Let's encode the 16-bit data stream `1011 0100 1101 0011` using **even parity** (meaning the total number of 1s in any row or column, including the parity bit, must be an even number).

|**Data Matrix**|**Col 1**|**Col 2**|**Col 3**|**Col 4**|**Row Parity**|
|---|---|---|---|---|---|
|**Row 1**|1|0|1|1|**1**|
|**Row 2**|0|1|0|0|**1**|
|**Row 3**|1|1|0|1|**1**|
|**Row 4**|0|0|1|1|**0**|
|**Col Parity**|**0**|**0**|**0**|**1**|**1** (Corner)|

The final transmitted codeword is the entire block read out (usually row by row), including all the bolded parity bits.

### Error Detection and Correction Capability

The two-dimensional structure significantly improves upon a simple 1D parity check:

- **Single-Bit Error Correction:** If exactly one bit flips during transmission, it will cause exactly one row parity check and one column parity check to fail. The receiver can intersect that row and column to pinpoint the exact $(i, j)$ coordinate of the corrupted bit and automatically flip it back.
    
- **Multi-Bit Error Detection:** It can successfully detect any combination of 2 or 3 bit errors, as they will leave a trail of invalid row or column parities.
    
- **The Rectangular Blind Spot:** The primary weakness of a 2D parity code is that it cannot detect 4-bit errors if the four corrupted bits form a perfect rectangle in the grid. In this specific scenario, each affected row and column has exactly two bits flipped, which perfectly cancels out the error and leaves the parity bits mathematically valid.
    

If a transmission arrives and Row 2 and Column 3 show invalid parities, the receiver instantly knows the bit at `Row 2, Col 3` flipped from a `0` to a `1`, or vice versa, and corrects it in place.

### Hamming Code
