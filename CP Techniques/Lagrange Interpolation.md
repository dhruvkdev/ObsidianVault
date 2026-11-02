---
tags:
  - mathematics
  - interpolation
  - finite-differences
  - algorithms
  - polynomial
aliases:
  - Lagrange Interpolation and Finite Differences
  - Master Polynomial
codeforces tutorial: "[Blog](https://codeforces.com/blog/entry/82953)"
---

# Lagrange Interpolation, Discrete Differentials, and Master Polynomial

## 1. Lagrange Interpolation

### 1.1 Problem Statement
Suppose we are given $K+1$ distinct points:
$$\left(x_0, y_0\right), \left(x_1, y_1\right), \ldots, \left(x_K, y_K\right)$$
We want to find a polynomial $P(x)$ of degree at most $K$ such that
$$P(x_i) = y_i, \qquad 0 \le i \le K$$
The Lagrange interpolation formula constructs this polynomial directly from the given points.

### 1.2 Lagrange Basis Polynomials
For each point $x_i$, define the basis polynomial
$$L_i(x) = \prod_{\substack{j=0 \\ j \ne i}}^K \frac{x - x_j}{x_i - x_j}$$
The key property is
$$L_i(x_j) = \begin{cases} 1 & i = j \\ 0 & i \ne j \end{cases}$$

Why does this work?
* When $x = x_i$, every numerator equals its corresponding denominator, so $L_i(x_i) = 1$.
* When $x = x_j$ for $j \ne i$, one numerator becomes $x_j - x_j = 0$, so $L_i(x_j) = 0$.

Thus, each basis polynomial is $1$ at its own interpolation point and $0$ at every other point.

### 1.3 Lagrange Interpolation Formula
The required polynomial is
$$\boxed{P(x) = \sum_{i=0}^{K} y_i L_i(x)}$$

Equivalently,
$$\boxed{P(x) = \sum_{i=0}^{K} y_i \prod_{\substack{j=0 \\ j \ne i}}^K \frac{x - x_j}{x_i - x_j}}$$

At $x = x_i$, every term vanishes except the $i$-th term. Therefore,
$$P(x_i) = y_i$$
This proves that the formula interpolates all the given points.

### 1.4 Example
Find the polynomial passing through
$$\left(0, 1\right), \quad \left(1, 3\right), \quad \left(2, 7\right)$$

The Lagrange basis polynomials are:
$$L_0(x) = \frac{(x-1)(x-2)}{2}$$
$$L_1(x) = -x(x-2)$$
$$L_2(x) = \frac{x(x-1)}{2}$$

Therefore,
$$P(x) = L_0(x) + 3L_1(x) + 7L_2(x)$$

Expanding and simplifying gives:
$$\boxed{P(x) = x^2 + x + 1}$$

Verification:
$$P(0) = 1, \quad P(1) = 3, \quad P(2) = 7$$

### 1.5 Complexity
The direct formula contains $K+1$ basis polynomials, each involving $O(K)$ factors.
* Evaluating one basis polynomial: $O(K)$.
* Constructing all basis polynomials independently: $O(K^2)$ arithmetic operations.
* Expanding the resulting polynomial into standard coefficients can also require $O(K^2)$ operations using suitable polynomial multiplication strategies for these linear factors.

> **Important:** The complexity depends on the desired output. Evaluating the interpolating polynomial and explicitly computing its coefficients are different tasks.

---

## 2. Discrete Differential (Finite Difference)

### 2.1 Definition
The discrete differential, commonly called the forward finite difference, of a function $f(x)$ is defined by
$$\boxed{\Delta f(x) = f(x+1) - f(x)}$$
It measures how much the function changes when its input increases by one.

Compare this with the ordinary derivative:
$$f'(x) = \lim_{h\to0} \frac{f(x+h) - f(x)}{h}$$
The derivative measures an infinitesimal change, whereas the finite difference measures a change over a fixed step.

### 2.2 Examples
* **Example 1: Constant polynomial**
  Let $f(x) = 5$. Then:
  $$\Delta f(x) = 5 - 5 = 0$$

* **Example 2: Linear polynomial**
  Let $f(x) = x$. Then:
  $$\Delta f(x) = (x+1) - x = 1$$

* **Example 3: Quadratic polynomial**
  Let $f(x) = x^2$. Then:
  $$\begin{aligned}
  \Delta f(x) &= (x+1)^2 - x^2 \\
  &= x^2 + 2x + 1 - x^2 \\
  &= 2x + 1
  \end{aligned}$$
  The degree decreases from $2$ to $1$.

* **Example 4: Cubic polynomial**
  Let $f(x) = x^3$. Then:
  $$\begin{aligned}
  \Delta f(x) &= (x+1)^3 - x^3 \\
  &= 3x^2 + 3x + 1
  \end{aligned}$$
  The degree decreases from $3$ to $2$.

### 2.3 Higher-Order Discrete Differentials
We can repeatedly apply the difference operator. Define $\Delta^0 f(x) = f(x)$ and, recursively,
$$\boxed{\Delta^{r+1}f(x) = \Delta^r f(x+1) - \Delta^r f(x)}$$

The first few differences are:
$$\Delta f(x) = f(x+1) - f(x)$$
$$\Delta^2 f(x) = f(x+2) - 2f(x+1) + f(x)$$
$$\begin{aligned}
\Delta^3 f(x) = {} & f(x+3) - 3f(x+2) \\
& + 3f(x+1) - f(x)
\end{aligned}$$

The general formula is
$$\boxed{\Delta^r f(x) = \sum_{j=0}^{r} (-1)^{r-j}\binom{r}{j}f(x+j)}$$
This formula is useful when we want to calculate a higher-order difference directly from function values.

### 2.4 Finite Difference Table
For a sequence of values, successive differences can be calculated in a table. Consider $f(x) = x^2$:

| $x$ | $f(x)$ | First difference | Second difference |
| :--- | :--- | :--- | :--- |
| 0 | 0 | 1 | 2 |
| 1 | 1 | 3 | 2 |
| 2 | 4 | 5 | — |
| 3 | 9 | — | — |

The first differences are $(1, 3, 5)$. The second differences are $(2, 2)$. The second difference is constant because the original polynomial has degree $2$.

---

## 3. Proof: The $(n+1)$-th Discrete Differential of a Degree-$n$ Polynomial Is Zero

### Theorem
If $P(x)$ is a polynomial of degree $n$, then
$$\boxed{\Delta^{n+1}P(x) = 0}$$
for every $x$. In fact, if the leading coefficient of $P(x)$ is $a_n$, then
$$\boxed{\Delta^nP(x) = n!a_n}$$
which is a constant.

### Proof 1: Degree Reduction
Let $P(x) = a_nx^n + a_{n-1}x^{n-1} + \cdots + a_0$ where $a_n \ne 0$.
Consider the highest-degree term:
$$\Delta(x^n) = (x+1)^n - x^n$$
Using the binomial theorem, $(x+1)^n = x^n + nx^{n-1} + \cdots + 1$. Therefore,
$$\Delta(x^n) = nx^{n-1} + \cdots$$
The $x^n$ terms cancel, leaving a polynomial of degree $n-1$. More generally, for a nonconstant polynomial of degree $d$,
$$\deg(\Delta P) \le d - 1$$
Consequently, every application of $\Delta$ reduces the degree by at least one until the polynomial becomes constant. After $n$ differences, the polynomial is constant:
$$\Delta^nP(x) = n!a_n$$
Taking one more difference gives:
$$\begin{aligned}
\Delta^{n+1}P(x) &= \Delta(n!a_n) \\
&= n!a_n - n!a_n \\
&= 0
\end{aligned}$$
Hence, $\boxed{\Delta^{n+1}P(x) = 0}$. The theorem is proved.

### Proof 2: Using the Binomial Expansion
The general finite difference formula gives
$$\Delta^{n+1}P(x) = \sum_{j=0}^{n+1} (-1)^{n+1-j} \binom{n+1}{j} P(x+j)$$
Since $P(x)$ has degree $n$, each expression $P(x+j)$, viewed as a polynomial in $j$, also has degree at most $n$. A standard finite-difference identity states that
$$\sum_{j=0}^{r} (-1)^{r-j}\binom{r}{j}j^m = 0 \qquad (m < r)$$
For $r = n+1$, every monomial appearing in $P(x+j)$ has degree less than $r$ in $j$. Therefore, every contribution cancels in the sum, yielding:
$$\boxed{\Delta^{n+1}P(x) = 0}$$

### Useful Corollary
For a degree-$n$ polynomial, $\Delta^nP(x) = n!a_n$. Therefore, the leading coefficient is
$$\boxed{a_n = \frac{\Delta^nP(x)}{n!}}$$
This gives a way to recover the leading coefficient from finite differences.

### Connection to Interpolation
Suppose we know the values $P(0), P(1), \ldots, P(K)$ of a polynomial of degree at most $K$. The finite-difference table contains enough information to recover the polynomial. In particular, the $(K+1)$-th differences vanish:
$$\Delta^{K+1}P(x) = 0$$
This property is closely related to the uniqueness of polynomial interpolation through $K+1$ distinct points.

---

## 4. Master Polynomial Generation — $O(K^2)$

### 4.1 Definition
For interpolation points $0, 1, 2, \ldots, K$, define the master polynomial
$$\boxed{M_K(x) = \prod_{j=0}^{K}(x-j)}$$
Expanding,
$$M_K(x) = x(x-1)(x-2)\cdots(x-K)$$
This polynomial has degree $K+1$. Its key property is
$$\boxed{M_K(i) = 0 \quad \text{for every } i \in \{0, \ldots, K\}}$$
The master polynomial is useful because removing one factor produces the numerator of a Lagrange basis polynomial.

### 4.2 Why We Need the Coefficients
Suppose we want the Lagrange basis polynomial for the point $i$. Its numerator is
$$\prod_{\substack{j=0 \\ j\ne i}}^K(x-j)$$
But the master polynomial already contains all the factors:
$$M_K(x) = (x-i) \prod_{\substack{j=0 \\ j\ne i}}^K(x-j)$$
Therefore,
$$\boxed{Q_i(x) = \frac{M_K(x)}{x-i}}$$
The polynomial $Q_i(x)$ is exactly the numerator we need. If we know the coefficients of $M_K(x)$, we can use synthetic division to obtain all the $Q_i(x)$ efficiently.

### 4.3 Generating the Master Polynomial
We want to compute the coefficients of $M_K(x) = \prod_{j=0}^{K}(x-j)$ in $O(K^2)$ time. We build the polynomial incrementally:
* Initially, $M_0(x) = x$.
* Suppose we have already constructed $M_{k-1}(x) = \prod_{j=0}^{k-1}(x-j)$.
* Then $\boxed{M_k(x) = M_{k-1}(x)(x-k)}$.

### 4.4 Coefficient Recurrence
Represent the current polynomial as $M_{k-1}(x) = \sum_{j=0}^{k} a_j x^j$. Multiplying by $(x-k)$:
$$M_k(x) = (x-k)\sum_{j=0}^{k} a_j x^j = \sum_{j=0}^{k} a_j x^{j+1} - k\sum_{j=0}^{k} a_j x^j$$
Therefore, the new coefficients $b_j$ satisfy $\boxed{b_j = a_{j-1} - ka_j}$ where out-of-range coefficients are treated as zero. In particular:
* $b_0 = -ka_0$
* $b_j = a_{j-1} - ka_j \qquad (1 \le j \le k)$
* $b_{k+1} = a_k$

> **Implementation detail:** When using an array, update coefficients from high degree to low degree, or use a separate array for the new coefficients to avoid overwriting values that are still needed.

### 4.5 Example
Construct $M_3(x) = x(x-1)(x-2)(x-3)$.
* Start with $M_0(x) = x$.
* $M_1(x) = x(x-1) = x^2 - x$
* $M_2(x) = (x^2-x)(x-2) = x^3 - 3x^2 + 2x$
* $M_3(x) = (x^3 - 3x^2 + 2x)(x - 3) = x^4 - 6x^3 + 11x^2 - 6x$

Hence, $\boxed{M_3(x) = x^4 - 6x^3 + 11x^2 - 6x}$. The coefficients in ascending order are $[0, -6, 11, -6, 1]$.

### 4.6 Complexity Analysis
At iteration $k$, we multiply a degree-$k$ polynomial by a linear factor, requiring $O(k)$ operations. Therefore, the total work is:
$$\begin{aligned}
T(K) &= O(1) + O(2) + \cdots + O(K) \\
&= O\left(\sum_{k=1}^{K} k\right) \\
&= O(K^2)
\end{aligned}$$
$$\boxed{\text{Time complexity} = O(K^2)}, \qquad \boxed{\text{Space complexity} = O(K)}$$

---

## 5. Synthetic Division: Computing $M_K(x) / (x-i)$

### 5.1 Objective
Given the master polynomial $M_K(x) = a_{K+1}x^{K+1} + a_Kx^K + \cdots + a_1x + a_0$, we want to compute $\boxed{Q_i(x) = \frac{M_K(x)}{x-i}}$ for every $i = 0, 1, \ldots, K$. Because $M_K(i) = 0$, each division has zero remainder.

### 5.2 Synthetic Division Recurrence
Write $M_K(x) = a_{K+1}x^{K+1} + a_Kx^K + \cdots + a_1x + a_0$. Suppose $Q_i(x) = b_Kx^K + b_{K-1}x^{K-1} + \cdots + b_1x + b_0$. Since $M_K(x) = (x-i)Q_i(x)$, expansion gives:
$$\begin{aligned}
M_K(x) = {} & b_K x^{K+1} \\
& + (b_{K-1} - ib_K)x^K \\
& + (b_{K-2} - ib_{K-1})x^{K-1} \\
& + \cdots \\
& + (b_0 - ib_1)x - ib_0
\end{aligned}$$
Comparing coefficients yields the recurrence $\boxed{b_K = a_{K+1}}$ and $\boxed{b_j = a_{j+1} + ib_{j+1}} \quad (j = K-1, K-2, \ldots, 0)$. The remainder is $\boxed{r = a_0 + ib_0}$. Since $M_K(i) = 0$, $r = 0$.

> **Note:** This assumes coefficients are stored in descending powers.

### 5.3 Example
Use $M_3(x) = x^4 - 6x^3 + 11x^2 - 6x$ and divide by $x-1$. The coefficients are $[1, -6, 11, -6, 0]$.
1. Bring down the leading coefficient ($1$).
2. Multiply ($1 \cdot 1 = 1$), then add to $-6$, giving $-5$.
3. Multiply ($-5 \cdot 1 = -5$), then add to $11$, giving $6$.
4. Multiply ($6 \cdot 1 = 6$), then add to $-6$, giving $0$.
5. Multiply ($0 \cdot 1 = 0$), then add to $0$, giving remainder $0$.

Thus, $\boxed{\frac{M_3(x)}{x-1} = x^3 - 5x^2 + 6x}$.

### 5.4 Complexity
Synthetic division processes each coefficient once ($O(K)$ per division). For $K+1$ values of $i$, all quotients take $(K+1)O(K) = O(K^2)$ time.

---

## 6. Combining the Master Polynomial and Lagrange Interpolation

Recall that $M_K(x) = \prod_{j=0}^{K}(x-j)$ and $Q_i(x) = \frac{M_K(x)}{x-i}$. The Lagrange basis polynomial becomes:
$$L_i(x) = \frac{Q_i(x)}{\displaystyle\prod_{\substack{j=0 \\ j\ne i}}^K(i-j)}$$
For the integer interpolation points $0, 1, \ldots, K$, the denominator evaluates to:
$$\prod_{\substack{j=0 \\ j\ne i}}^K(i-j) = i!(-1)^{K-i}(K-i)!$$
Therefore:
$$\boxed{L_i(x) = \frac{Q_i(x)}{(-1)^{K-i}i!(K-i)!}}$$
And the final interpolation formula is:
$$\boxed{P(x) = \sum_{i=0}^{K} \frac{y_i Q_i(x)}{(-1)^{K-i}i!(K-i)!}}$$

Once coefficients of $M_K(x)$ are generated in $O(K^2)$ time, synthetic division computes each $Q_i(x)$ in $O(K)$ time. Total construction takes $\boxed{O(K^2) \text{ time}}$.

---

## 7. Algorithm Summary

* **Algorithm A: Master Polynomial Generation**
  * *Input:* Integer $K \ge 0$
  * *Output:* Coefficients of $M_K(x)$
  * *Complexity:* Time $O(K^2)$, Space $O(K)$

* **Algorithm B: All Quotients by Synthetic Division**
  * *Input:* Coefficients of $M_K(x)$
  * *Output:* Quotients $Q_i(x)$ for $i = 0, \ldots, K$
  * *Complexity:* Time $O(K^2)$, Space $O(K^2)$ (or $O(K)$ if kept one at a time)

* **Algorithm C: Lagrange Polynomial Coefficients**
  * *Input:* Values $y_0, y_1, \ldots, y_K$
  * *Output:* Coefficients of $P(x)$
  * *Steps:*
    1. Generate master polynomial $M_K(x)$.
    2. Compute $Q_i(x)$ via synthetic division for each $i$.
    3. Calculate denominator $d_i = (-1)^{K-i}i!(K-i)!$.
    4. Accumulate coefficients $P(x) = \sum_{i=0}^{K} \frac{y_i}{d_i} Q_i(x)$.
  * *Complexity:* $\boxed{\text{Time} = O(K^2)}$

---

## 8. Key Results to Remember

| Concept | Main formula | Complexity or result |
| :--- | :--- | :--- |
| **Lagrange interpolation** | $P(x) = \sum_i y_i L_i(x)$ | $K+1$ points determine a degree $\le K$ polynomial |
| **First discrete differential** | $\Delta f(x) = f(x+1) - f(x)$ | Lowers polynomial degree by at least one |
| **Higher differences** | $\Delta^{r+1} f = \Delta(\Delta^r f)$ | Repeated degree reduction |
| **Vanishing difference** | $\Delta^{n+1} P(x) = 0$ | True for degree $n$ polynomials |
| **Master polynomial** | $M_K(x) = \prod_{j=0}^{K}(x-j)$ | Degree $K+1$ |
| **Master polynomial generation** | $M_k(x) = (x-k)M_{k-1}(x)$ | $O(K^2)$ time |
| **Synthetic division** | $Q_i(x) = \frac{M_K(x)}{x-i}$ | $O(K)$ per quotient |
| **All synthetic divisions** | Compute all $Q_i$ | $O(K^2)$ time |
| **Integer-node denominator** | $d_i = (-1)^{K-i}i!(K-i)!$ | Avoids recomputing the product |

---

## 9. Final Intuition
The three central ideas are connected:
* Finite differences reveal the degree of a polynomial because each difference reduces its degree.
* Lagrange interpolation reconstructs a polynomial from its values at known points.
* The master polynomial shares the numerator factors of all Lagrange basis polynomials, while synthetic division extracts each numerator efficiently.