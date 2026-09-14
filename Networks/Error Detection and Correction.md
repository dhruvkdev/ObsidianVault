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
Hamming codes are a family of linear block codes that not only detect errors but pinpoint exactly which bit flipped so the system can correct it automatically. Instead of a simple row-and-column grid like a 2D parity check, a Hamming code strategically scatters "parity bits" throughout the data.

You can think of these parity bits as a system of overlapping security cameras. Each camera (parity bit) monitors a specific, overlapping subset of the data bits. When a bit flips, a unique combination of cameras will sound the alarm, and that specific combination points directly to the exact location of the error.

Here is the step-by-step breakdown of how it is constructed, using **even parity** (meaning the total number of 1s in any checked group must be even).

### Step 1: Positioning the Bits

The positions in a Hamming code are numbered starting from 1.

- **Parity Bits** are placed at positions that are powers of 2 (Positions 1, 2, 4, 8, 16, etc.).
    
- **Data Bits** fill in all the remaining gaps (Positions 3, 5, 6, 7, 9, 10, etc.).
    

If we want to send the 4-bit message `1011`, we need 3 parity bits. We lay them out in a 7-bit block:

|**Position**|**1**|**2**|**3**|**4**|**5**|**6**|**7**|
|---|---|---|---|---|---|---|---|
|**Type**|$P_1$|$P_2$|Data|$P_4$|Data|Data|Data|
|**Value**|?|?|**1**|?|**0**|**1**|**1**|

### Step 2: The Overlapping Coverage

Each parity bit is responsible for checking a specific pattern of positions. The rule is based on the binary representation of the position numbers.

- **$P_1$ (Position 1):** Checks alternating single bits. (Checks 1, skips 1). It covers positions 1, 3, 5, 7, 9, 11...
    
- **$P_2$ (Position 2):** Checks alternating pairs of bits. (Checks 2, skips 2). It covers positions 2, 3, 6, 7, 10, 11...
    
- **$P_4$ (Position 4):** Checks alternating groups of 4. (Checks 4, skips 4). It covers positions 4, 5, 6, 7, 12, 13...
    

Let's calculate the parity bits for our message `1011` to ensure each group has an even number of 1s:

- **Calculate $P_1$:** Looks at positions 1, 3, 5, 7. The data bits at 3, 5, 7 are `1`, `0`, `1`. This gives us two 1s (an even number). So, $P_1$ becomes `0`.
    
- **Calculate $P_2$:** Looks at positions 2, 3, 6, 7. The data bits at 3, 6, 7 are `1`, `1`, `1`. This gives us three 1s (an odd number). To make it even, $P_2$ becomes `1`.
    
- **Calculate $P_4$:** Looks at positions 4, 5, 6, 7. The data bits at 5, 6, 7 are `0`, `1`, `1`. This gives us two 1s (an even number). So, $P_4$ becomes `0`.
    

Our final encoded transmission is **`0 1 1 0 0 1 1`**.

### Step 3: Detecting and Correcting an Error

Imagine the transmission is corrupted by noise, and the bit at Position 6 flips from a `1` to a `0`. The receiver gets **`0 1 1 0 0 0 1`**.

The receiver doesn't know where the error is, so it simply checks the parity rules again:

- **Check $P_1$ (1, 3, 5, 7):** Values are `0`, `1`, `0`, `1`. There are two 1s. Parity is even. **PASS (0)**.
    
- **Check $P_2$ (2, 3, 6, 7):** Values are `1`, `1`, `0`, `1`. There are three 1s. Parity is odd. **FAIL (1)**.
    
- **Check $P_4$ (4, 5, 6, 7):** Values are `0`, `0`, `0`, `1`. There is one 1. Parity is odd. **FAIL (1)**.
    

To find the error, the receiver takes the pass/fail results (0 for pass, 1 for fail) and writes them in reverse order from largest to smallest ($P_4, P_2, P_1$).

This forms the binary number **`1 1 0`**.

When you convert the binary number `110` to decimal, it equals **6**. The system has mathematically identified that the error is exactly at Position 6. It flips the bit at Position 6 back to a `1`, successfully correcting the error.

##### Burst Error Correction using Hamming Code
Standard Hamming codes fundamentally cannot correct burst errors—they max out at fixing single-bit errors per block—but we can mathematically trick them into fixing long, contiguous bursts of errors using a structural technique called **interleaving**.

Interleaving reshuffles the data before transmission so that a massive, continuous blast of network noise gets chopped up and distributed as harmless single-bit errors across multiple different blocks.

Here is how the interleaving process works to defeat burst errors:

1. **Stacking the Blocks (Row Generation):** Instead of sending one codeword immediately, the sender generates multiple standard Hamming codewords (e.g., let's say we have $N = 5$ different 7-bit Hamming blocks). The sender stacks these 5 blocks row by row to form a matrix.
    
2. **Transmitting by Column:** Instead of sending the data sequentially (Row 1, then Row 2), the sender transmits the data column by column. It sends the first bit of Block 1, then the first bit of Block 2, down to Block 5, before moving to the second column.
    
3. **The Burst Strike:** A massive burst of interference hits the transmission, corrupting 5 consecutive bits in transit. In a normal system, this would destroy a single block beyond repair.
    
4. **Reassembly and Scattering:** The receiver gets the data and rebuilds the original matrix row by row. Because the 5 corrupted bits arrived sequentially during the column-based transmission, placing them back into the row-based matrix mathematically scatters them.
    
5. **The Final Correction:** The massive 5-bit burst error is now distributed so that exactly _one_ corrupted bit lands in each of the 5 individual Hamming blocks. Because each block now contains only a single-bit error, the standard Hamming decoder kicks in and flawlessly corrects every single one of them.
    

The rule of thumb for this technique is a 1:1 ratio: if you need to protect your system against a burst error of $N$ bits, you must interleave at least $N$ Hamming codewords together.


### Cyclic Redundancy Code (CRC)

Cyclic Redundancy Check (CRC) is a robust error-detecting code used heavily in networking (like Ethernet and Wi-Fi). Instead of matrix multiplications or simple parity grids, CRC treats binary data streams as mathematical polynomials.

**Using Polynomials to Represent Data**

In CRC, a binary string is converted into a polynomial where the bits act as coefficients (either 0 or 1), and the powers of $x$ represent the bit positions (starting with $x^0$ on the far right).

For example, the 8-bit dataword `10110011` translates to:

$$1 \cdot x^7 + 0 \cdot x^6 + 1 \cdot x^5 + 1 \cdot x^4 + 0 \cdot x^3 + 0 \cdot x^2 + 1 \cdot x^1 + 1 \cdot x^0$$

Which simplifies to the polynomial: $x^7 + x^5 + x^4 + x + 1$.

**Operations with Polynomials in Modulo-2**

Because the coefficients are strictly binary (Galois Field of 2), all arithmetic is done modulo-2. This means addition and subtraction are identical, and both are executed as a simple bitwise XOR operation. There are no carries and no borrows.

- **Addition:** $(x^3 + x) + (x^2 + x) = x^3 + x^2 + 2x$. Since the coefficients must be modulo-2, $2 \bmod 2 = 0$. The $x$ terms cancel out, leaving $x^3 + x^2$.
    
- **Multiplication:** Multiplying by a power of $x$ simply shifts the binary string to the left. Multiplying $D(x)$ by $x^3$ is mathematically identical to appending three zeros to the right of the binary string.
    

## CRC Division Using Polynomials

The encoding process requires the sender and receiver to agree on a predefined Generator Polynomial, $G(x)$, of degree $r$. The original dataword is $D(x)$.

1. **Shift:** Multiply the dataword $D(x)$ by $x^r$. In binary, you simply append $r$ zeros to the right end of the dataword. Let's call this shifted polynomial $S(x)$.
    
2. **Divide:** Perform modulo-2 polynomial long division, dividing $S(x)$ by the generator $G(x)$. Because it is modulo-2, you use XOR for all subtraction steps during the long division.
    
3. **Find the Remainder:** Discard the quotient entirely. The remainder of this division, $R(x)$, is the actual CRC parity data.
    
4. **Create Codeword:** Subtract (XOR) the remainder $R(x)$ from the shifted data $S(x)$ to form the final transmitted codeword: $C(x) = S(x) \oplus R(x)$.
    

Because the codeword is constructed this way, $C(x)$ is perfectly divisible by $G(x)$. When the receiver divides the incoming bits by $G(x)$, a remainder of exactly 0 means the data arrived intact.

## Representing Two Single-Bit Errors

During transmission, network noise acts as an error polynomial $E(x)$ added to the codeword: $Received(x) = C(x) + E(x)$.

When the receiver divides $Received(x)$ by $G(x)$, the $C(x)$ portion divides perfectly to 0. Therefore, the receiver's division is effectively just dividing the error $E(x)$ by $G(x)$. **If $G(x)$ divides $E(x)$ evenly (remainder 0), the error goes completely undetected.**

If exactly two bits flip in transit at positions $i$ and $j$ (where $i > j$), the error polynomial is:

$$E(x) = x^i + x^j = x^j(x^{i-j} + 1)$$

To catch this 2-bit error, the generator $G(x)$ must _not_ divide $x^j(x^{i-j} + 1)$.

- $G(x)$ is designed to always have a $+ 1$ term at the end, meaning it is not divisible by $x$. Therefore, it cannot divide the $x^j$ portion.
    
- To prevent dividing the $(x^{i-j} + 1)$ portion, engineers carefully select a $G(x)$ that does not divide $x^k + 1$ for any value of $k$ up to the maximum expected block length. As long as the data block size respects this limit, a 2-bit error will always produce a non-zero remainder and trigger a failure.
    

## Connection to Checksums

While CRC and Checksums both append redundant data to the end of a message to verify integrity, they rely on entirely different mathematical engines.

- **CRC** uses polynomial division (XOR logic). It is highly structural, easily implemented in network hardware (like network interface cards), and explicitly designed to catch burst errors and complex bit-flip patterns.
    
- **Checksum** (like the one used in TCP/IP software headers) uses standard binary addition. It groups data into fixed-size blocks (e.g., 16-bit words) and adds them together using 1's complement arithmetic. It then takes the 1's complement of the total sum and appends it.
    

Checksums are computationally simpler and faster to execute in software without specialized hardware, but they are significantly weaker at detecting errors. For example, a checksum cannot detect if two independent 16-bit data blocks are swapped in transit, nor can it detect an error if matching bit-flips occur in the exact same column of two different data blocks (because the bits would sum to the same total, passing the check).
![[Pasted image 20260915003700.png]]

![[Pasted image 20260915003849.png]]

![[Pasted image 20260915004143.png]]

The calculation is based on binary representation and 1's complement arithmetic, where any overflow beyond the allowed bit size is wrapped around and added back to the base value.

First, convert 36 into binary: `100100`.

Because the system is restricted to 4 bits, you split this binary string into chunks starting from the right:

- **Rightmost 4 bits:** `0100` (which equals 4 in decimal).
    
- **The extra bits (overflow):** `10` (which equals 2 in decimal).
    

The slide's instruction to wrap the "extra two bits" means taking that binary overflow value (`10`) and adding it back to the 4-bit base (`0100`).

- `0100` + `0010` = `0110`
    
- In decimal: 4 + 2 = 6.
    

You can also calculate this entirely in decimal. A 4-bit block represents values up to 15, wrapping over at 16. If you divide 36 by 16, the remainder is 4, and the quotient (the carry/overflow) is 2. Adding the remainder and the quotient together yields the wrapped sum of 6.

