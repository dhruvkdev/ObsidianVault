**Tags:** 
`#problem-solving` `#cp` `#strings` `#prefix-sums` `#math` `#invariant` `#potential-function` 
**Difficulty:** Medium-Hard
## Problem Overview
[Codeforces](https://codeforces.com/contest/2248/problem/D)

Given two binary strings $s$ and $t$ of length $n$, and $q$ independent range queries $[l, r]$.

A pair of substrings $(s[l..r], t[l..r])$ is **good** if we can make both strings empty by repeatedly applying the following operation zero or more times:

1. Select a set of matching indices $i_1, i_2, \dots, i_k$.
2. Pick a character $c \in \{0, 1\}$.
3. $c$ **must be a mode** (occurs $\ge \lceil k/2 \rceil$ times) in the selected subsequence of **both** strings.
4. Delete these characters from both strings.
    
Answer `YES` if the range $[l, r]$ is good, else `NO`.

## Key Structural Insight

Since characters are always selected at matching indices across both strings, we can treat the problem as operating on **independent columns**:

$$\begin{pmatrix} s_i \\ t_i \end{pmatrix}$$

There are only **4 possible column types**:

|**Column Type**|**Label**|**Count in Range**|**Behavior**|
|---|---|---|---|
|$\begin{pmatrix} 0 \\ 0 \end{pmatrix}$|$u$|Pure ($0$)|**Helper**: Naturally has mode $0$.|
|$\begin{pmatrix} 1 \\ 1 \end{pmatrix}$|$v$|Pure ($1$)|**Helper**: Naturally has mode $1$.|
|$\begin{pmatrix} 0 \\ 1 \end{pmatrix}$|$x$|Mixed|**Troublemaker**: Imbalanced.|
|$\begin{pmatrix} 1 \\ 0 \end{pmatrix}$|$y$|Mixed|**Troublemaker**: Imbalanced.|

### The Pairing Logic (Intuition)

1. **Pairing Mixed Columns:** A $\begin{pmatrix} 0 \\ 1 \end{pmatrix}$ column and a $\begin{pmatrix} 1 \\ 0 \end{pmatrix}$ column cancel each other out in a group of size $2$.
    
    - String $s$ gets `0 1` (mode can be $0$ or $1$).
        
    - String $t$ gets `1 0` (mode can be $0$ or $1$).
        
    - We can eliminate $\min(x, y)$ such pairs easily.
        
2. **Absorbing Unmatched Mixed Columns:** The remaining $\vert{}x - y\vert{}$ mixed columns **cannot** pair with each other. Each unmatched mixed column **must be paired with a helper column** ($\begin{pmatrix}0\\0\end{pmatrix}$ or $\begin{pmatrix}1\\1\end{pmatrix}$) to be safely deleted.
    

Therefore, the main condition for a range to be good is:

$$\text{Helper Columns } (u + v) \ge \text{Unmatched Mixed Columns } \vert{}x - y\vert{}$$

> [!important] Core Invariant Condition
> 
> A range $[l, r]$ is good **if and only if**:
> 
> $$\vert{}x - y\vert{} \le u + v$$

## Mathematical Proof (Editorial Highlights)

### Necessity Proof (Why $u_0 \ge v_0$ for $c=0$)

For any valid operation deleting $k = u_0 + v_0 + x_0 + y_0$ columns choosing mode $c = 0$:

1. String $s$ mode condition: $u_0 + x_0 \ge \lceil k / 2 \rceil \ge \frac{u_0 + v_0 + x_0 + y_0}{2}$
    
2. String $t$ mode condition: $u_0 + y_0 \ge \lceil k / 2 \rceil \ge \frac{u_0 + v_0 + x_0 + y_0}{2}$
    

#### Algebraic Derivation

Multiplying both by $2$ and rearranging:

- From (1): $2u_0 + 2x_0 \ge u_0 + v_0 + x_0 + y_0 \implies x_0 - y_0 \ge v_0 - u_0 \implies x_0 - y_0 \ge -(u_0 - v_0)$
    
- From (2): $2u_0 + 2y_0 \ge u_0 + v_0 + x_0 + y_0 \implies u_0 - v_0 \ge x_0 - y_0 \implies x_0 - y_0 \le u_0 - v_0$
    

Combining both bounds:

$$-(u_0 - v_0) \le x_0 - y_0 \le u_0 - v_0 \iff \vert{}x_0 - y_0\vert{} \le u_0 - v_0$$

Since $\vert{}x_0 - y_0\vert{} \ge 0$, this implies $u_0 \ge v_0$.

### Potential Function ($\Phi$)

To prove that a valid configuration never gets trapped into an invalid state, define the potential:

$$\Phi = \vert{}x - y\vert{} - (u + v)$$

- A valid range requires initial $\Phi \le 0$.
    
- For any deletion operation, using the Triangle Inequality shows $\Delta \Phi = \Phi' - \Phi \ge 0$.
    
- Since an empty string pair has $\Phi = 0$, and $\Phi$ is non-decreasing over all steps, the starting state **must** have satisfied $\Phi \le 0$.

```cpp
void solve() {
    int n, q;
    cin>>n>>q;
    string a, b;
    cin>>a>>b;
    vector<int> zz(n+1, 0), oo(n+1, 0), zo(n+1, 0), oz(n+1, 0);
    for(int i=0; i<n; i++){
        zz[i+1] = zz[i];
        zo[i+1] = zo[i];
        oz[i+1] = oz[i];
        oo[i+1] = oo[i];
        if(a[i] == '0' && b[i] == '0')zz[i+1]++;
        else if(a[i] == '0' && b[i] == '1')zo[i+1]++;
        else if(a[i] == '1' && b[i] == '0')oz[i+1]++;
        else oo[i+1]++;
    }
    for(int i=0; i<q; i++){
        int l, r;
        cin>>l>>r;
        int u = zz[r] - zz[l-1];
        int v = oo[r] - oo[l-1];
        int x = zo[r] - zo[l-1];
        int y = oz[r] - oz[l-1];
        if(abs(x - y) <= u + v)cout<<"YES\n";
        else cout<<"NO\n";
    }
}
```
