---
tags:
  - combinatorics
  - stars-and-bars
  - strings
Link: "[Codeforces](https://codeforces.com/contest/2256/problem/D)"
---
**Key Concepts:** String Invariants, Positive Compositions, Stars and Bars, Fast Combinatorics

> [!abstract] Problem Statement
> 
> Given a binary string $s$ of length $n$, you can perform the following operation any number of times:
> 
> - Pick indices $l, r$ ($1 \le l \le r \le n$) such that $s_l = s_r$, and reverse the substring $s[l \dots r]$.
>     
> 
> Find the number of **distinct** binary strings achievable, modulo $998244353$.

## 💡 Key Observations & Invariants

To determine which strings are reachable, analyze what properties of $s$ remain unchanged under the allowed reversal operation.

### 1. Invariants

- **Total Character Counts ($\text{cnt}_0, \text{cnt}_1$):** Reversing a substring rearranges characters but does not change the total counts of `0`s or `1`s.
    
- **Number of Runs ($\text{seg}_0, \text{seg}_1$):** An operation is valid only if $s_l = s_r$.
    
    - Endpoints maintain their character state.
        
    - Internal adjacencies between equal adjacent characters stay equal, and boundaries flip consistently.
        
    - Thus, the total number of maximal contiguous blocks (runs) of `0`s and `1`s **never changes**.
        
- **Starting Character ($s_1$):**
    
    - If an operation includes index $1$ ($l = 1$), $s_r$ must equal $s_1$, keeping $s_1$ unchanged after reversal.
        
    - If $l > 1$, $s_1$ is untouched.
        
    - Therefore, **$s_1$ is invariant**, which uniquely fixes the alternating order of all runs.
        

### 2. Reachability (Sufficiency)

Consider a pattern like $x^a y^b x^c$. Reversing a substring extending between two separate $x$-runs allows shifting characters between the two $x$-runs while leaving the intermediate $y$-run intact.

By repeating this across adjacent runs of the same character:

- The lengths of all `0`-runs can be set to **any sequence of positive integers** summing to $\text{cnt}_0$.
    
- The lengths of all `1`-runs can be set **independently** to **any sequence of positive integers** summing to $\text{cnt}_1$.
    

## 🧮 Combinatorics Breakdown (Stars & Bars)

Since run order and count are fixed, the problem reduces to:

> In how many ways can we distribute $\text{cnt}_x$ identical items into $\text{seg}_x$ **non-empty** distinct groups?

### Derivation

Line up $\text{cnt}_x$ items in a row:

$$\underbrace{* \quad * \quad * \dots *}_{\text{cnt}_x \text{ items}}$$

1. **Gaps available:** Between $\text{cnt}_x$ items, there are $\text{cnt}_x - 1$ spaces.
    
2. **Dividers needed:** To split into $\text{seg}_x$ groups, we place $\text{seg}_x - 1$ dividers.
    
3. **No empty groups:** Placing at most one divider per gap guarantees each group receives $\ge 1$ item.
    

$$\text{Ways}(x) = \binom{\text{cnt}_x - 1}{\text{seg}_x - 1}$$

Because `0`-runs and `1`-runs are manipulated independently, the total number of unique valid strings is:

$$\text{Total} = \binom{\text{cnt}_0 - 1}{\text{seg}_0 - 1} \times \binom{\text{cnt}_1 - 1}{\text{seg}_1 - 1}$$

> [!note] Edge Cases
> 
> - If a character does not exist in the string ($\text{cnt}_x = 0$), its contribution factor is $1$.

## Code
```cpp
void solve() {
    int n;
    cin>>n;
    string s;
    cin>>s;
    int cx = 0, sx = 0, cy = 0, sy = 0;
    int curr = -1;
    if(s[0] == '0'){
        cx++;
        sx++;
        curr = 0;
    }else{
        cy++;
        sy++;
        curr = 1;
    }
    int i = 1;
    while(i < n){
        if(s[i] != curr+'0'){
            curr = 1 - curr;
            if(curr == 0)sx++;
            else sy++;
        }
        if(s[i] == '0')cx++;
        else cy++;
        i++;
    }
    // cout<<cx<<" "<<sx<<" "<<cy<<" "<<sy<<"\n";
    int ans = (ncr(cx-1, sx-1) * ncr(cy-1, sy-1)) % mod;
    chmax(ans, 1ll);
    cout<<ans<<"\n";
}
```
