![[Pasted image 20261011231613.png]]

## 1. Problem Overview

In this problem, we are given a parameter $K$ and an unknown polynomial $P(x)$ of degree at most $K$. We can query the oracle for values of the polynomial at various points using `query(x)`. However, we are given $K+3$ total query points ($x = 0, 1, \ldots, K+2$), meaning there is either an extra point, a shifted evaluation, or a single outlier/corrupted value among them.

Our goal is to:

1. Identify the anomaly (the outlier point index).
    
2. Collect $K+1$ valid points belonging to the true degree-$K$ polynomial.
    
3. Reconstruct and output the exact coefficients of the polynomial $P(x)$ using **Lagrange Interpolation**.
    

## Discrete Differential

[[Discrete Differential]]

From our study of discrete differentials, we know that if $P(x)$ is a polynomial of degree at most $K$, then its $(K+1)$-th forward finite difference is identically **zero** everywhere:

$$\Delta^{K+1}P(x) = 0$$

The general formula for the $r$-th finite difference is:

$$\Delta^r P(x) = \sum_{j=0}^{r} (-1)^{r-j}\binom{r}{j}P(x+j)$$

Setting $r = K+1$, any valid window of $K+2$ consecutive evaluations of a degree-$K$ polynomial must satisfy this zero-difference property. If a point is corrupted or if we select a window containing an anomaly, the sum will deviate from zero.

## Only error survives

Remember, the formula destroys the true polynomial perfectly. The true values sum to exactly $0 \pmod M$.

The _only_ thing that survives the formula is the $err$ value.

If the error is at index $p$ (and $p$ is somewhere in the middle, between $1$ and $K+1$):

- In $S_0$, the error hits when the loop variable $j = p$.
    
    $$S_0 = (-1)^{K+1-p} \binom{K+1}{p} \times err$$
    
- In $S_1$, the array accesses $j+1$. So the error hits when $j+1 = p$, meaning $j = p-1$.
    
    $$S_1 = (-1)^{K+1-(p-1)} \binom{K+1}{p-1} \times err$$
### The Ratio Trick

We have two equations, but we don't know $p$ and we don't know $err$.

If we divide $S_0$ by $S_1$, the $err$ cancels out perfectly!

$$R = \frac{S_0}{S_1} = \frac{(-1)^{K+1-p}}{(-1)^{K+2-p}} \times \frac{\binom{K+1}{p}}{\binom{K+1}{p-1}}$$

When you expand the combinations (using $\binom{n}{k} = \frac{n!}{k!(n-k)!}$), everything aggressively cancels out, leaving:

$$R = - \frac{K+2-p}{p}$$

Rearranging this algebraically to solve for $p$:

$$p = \frac{K+2}{1 - R}$$

### 1. The Separation of True Data and Error

Let’s break the Oracle’s array $A$ into two imaginary arrays:

1. **The True Array ($P$):** The perfect values of the polynomial.
    
2. **The Error Array ($E$):** An array of all zeros, except for a single spike at index $p$ where the value is $err$.
    

So, any value in the Oracle's array is actually two values added together:

$$A[i] = P[i] + E[i]$$

Because summation is a linear operation, if we run our $S_0$ formula on $A$, it is mathematically identical to running it on $P$ and $E$ separately and adding the results:

$$S_0(A) = S_0(P) + S_0(E)$$

### 2. The Collapse of $S_0$

We already established the core rule of discrete differences: taking the $(K+1)$-th difference of a degree $K$ polynomial perfectly annihilates it.

This means $S_0(P) = 0$. Every single true value perfectly cancels out with the others.

Therefore:

$$S_0(A) = 0 + S_0(E)$$

Now, let's run the formula on the Error array $E$:

$$S_0(E) = \sum_{j=0}^{K+1} (-1)^{K+1-j} \binom{K+1}{j} E[j]$$

Remember what $E$ looks like: $0, 0, 0, \dots, err, \dots, 0$.

Every term in this massive sum is being multiplied by $0$, **except** for the one moment when $j = p$. At that exact moment, $E[j]$ is $err$.

The entire summation collapses into a single surviving term:

$$S_0 = (-1)^{K+1-p} \binom{K+1}{p} \times err$$

### 3. The Collapse of $S_1$

$S_1$ works the exact same way, but the formula looks one index ahead:

$$S_1(E) = \sum_{j=0}^{K+1} (-1)^{K+1-j} \binom{K+1}{j} E[j+1]$$

Again, $E[j+1]$ is $0$ everywhere except when the index inside the bracket hits $p$.

We need $j + 1 = p$, which means the loop variable is at $j = p - 1$.

The sum collapses to the term where $j = p - 1$:

$$S_1 = (-1)^{K+1-(p-1)} \binom{K+1}{p-1} \times err$$

### 4. Proving the Ratio (The Factorial Expansion)

Now we divide $S_0$ by $S_1$.

$$R = \frac{(-1)^{K+1-p} \binom{K+1}{p} \times err}{(-1)^{K+2-p} \binom{K+1}{p-1} \times err}$$

First, cancel the $err$:

$$R = \frac{(-1)^{K+1-p}}{(-1)^{K+2-p}} \times \frac{\binom{K+1}{p}}{\binom{K+1}{p-1}}$$

Next, divide the signs. The bottom has exactly one more negative sign than the top, leaving a $-1$:

$$R = - \frac{\binom{K+1}{p}}{\binom{K+1}{p-1}}$$

Now, expand the binomial coefficients using the definition $\binom{n}{k} = \frac{n!}{k!(n-k)!}$:

$$R = - \frac{\frac{(K+1)!}{p!(K+1-p)!}}{\frac{(K+1)!}{(p-1)!(K+1-(p-1))!}}$$

Simplify the bottom right factorial $(K+1-(p-1))!$ to $(K+2-p)!$:

$$R = - \frac{\frac{(K+1)!}{p!(K+1-p)!}}{\frac{(K+1)!}{(p-1)!(K+2-p)!}}$$

To divide fractions, multiply by the reciprocal:

$$R = - \left( \frac{(K+1)!}{p!(K+1-p)!} \right) \times \left( \frac{(p-1)!(K+2-p)!}{(K+1)!} \right)$$

Cancel the $(K+1)!$ from the top and bottom:

$$R = - \frac{(p-1)!(K+2-p)!}{p!(K+1-p)!}$$

Now, use the definition of factorials ($x! = x \times (x-1)!$) to cancel the remaining terms:

- $p! = p \times (p-1)!$, so $\frac{(p-1)!}{p!} = \frac{1}{p}$
    
- $(K+2-p)! = (K+2-p) \times (K+1-p)!$, so $\frac{(K+2-p)!}{(K+1-p)!} = K+2-p$
    

Putting those two pieces together yields the final, perfectly clean formula:

$$R = - \frac{K+2-p}{p}$$
---

### Handling the Edges (The 0 cases)

What if the lie was at index $0$?

$S_0$ scans indices $0$ to $K+1$, so it catches the lie. ($S_0 \neq 0$).

$S_1$ scans indices $1$ to $K+2$. It completely misses the lie! Because it only scans clean data, $S_1 = 0$.

So, if $S_1 = 0$, the error is at index $0$. By the same logic, if $S_0 = 0$, the error is at index $K+2$.

---

##  Polynomial Reconstruction via Lagrange Interpolation

Once the outlier index `id` is identified and excluded, we are left with a clean set of $K+1$ distinct points:

$$(x_0, y_0), (x_1, y_1), \ldots, (x_K, y_K)$$

We use the **Lagrange Interpolation Formula** to construct the polynomial:

$$P(x) = \sum_{i=0}^{K} y_i L_i(x)$$

where the Lagrange basis polynomials are defined as:

$$L_i(x) = \prod_{\substack{j=0 \\ j \ne i}}^K \frac{x - x_j}{x_i - x_j}$$
---
## Building the polynomial

### Step 1: Pick $K+1$ Clean Points

You have $K+3$ points in total. You know index $p$ is a lie, so you throw it away. You now have $K+2$ clean points.

To define a polynomial of degree $K$, you only need $K+1$ points. So, just pick the first $K+1$ clean points and store their $x$ and $y$ values in two arrays, `X` and `Y`.

### Step 2: Build the Master Polynomial

### The Math: Multiplying by $(x - c)$

Imagine you already have an intermediate polynomial built from previous steps:

$P(x) = M_0 + M_1 x + M_2 x^2 + M_3 x^3$

Now, you want to multiply this entire polynomial by a new term $(x - c)$.

$P_{new}(x) = P(x) \cdot (x - c)$

Distribute the two parts of the binomial:

$P_{new}(x) = \big[x \cdot P(x)\big] - \big[c \cdot P(x)\big]$

Let's look at what each part does to the coefficients:

1. **$x \cdot P(x)$:** Multiplying by $x$ just increases the power of every term by 1. The old $x^2$ becomes $x^3$. In an array, this is just shifting every element exactly one position to the right.
    
2. **$-c \cdot P(x)$:** This just multiplies every existing coefficient by $-c$.
    

To find the new coefficient for any specific power, say $x^3$, you just combine these two effects:

$$New\_M_3 = (Old\_M_2 \times 1) + (Old\_M_3 \times -c)$$



We want to expand the polynomial $M(x) = (x - X_0)(x - X_1) \dots (x - X_K)$.

We can do this in $O(K^2)$ time by maintaining an array of coefficients and multiplying by $(x - X_i)$ one by one.


```cpp
vector<int> M(K + 2, 0);
M[0] = 1; // Start with the constant 1

for(int i = 0; i <= K; i++) {
    // Multiply current polynomial by (x - X[i])
    // We iterate backwards to avoid overwriting values we need
    for(int j = K + 1; j >= 1; j--) {
        M[j] = (M[j - 1] - X[i] * M[j]) % mod;
        if(M[j] < 0) M[j] += mod;
    }
    M[0] = (M[0] * -X[i]) % mod;
    if(M[0] < 0) M[0] += mod;
}
```


### Step 4: Synthetic Division and Summation

Synthetic division is simply a mathematical shortcut for doing polynomial long division. It strips away all the $x$'s and long-form writing, and just manipulates the raw coefficients in a single, fast loop.

In our specific problem, it is the magic trick that lets us divide the Master Polynomial $M(x)$ by the linear binomial $(x - X_i)$ in exactly $O(K)$ time.

Here is exactly how the math translates into that fast loop.

### The Algebraic Puzzle

Let’s say we want to find the quotient polynomial, which we will call $Q(x)$.

We know that if we multiply the quotient by our binomial, we get the Master Polynomial back perfectly:

$$Q(x) \cdot (x - c) = M(x)$$

Let’s look at the coefficients of these polynomials.

- Let the coefficients of our known Master Polynomial be $M_0, M_1, \dots, M_{K+1}$.
    
- Let the coefficients of our unknown Quotient be $Q_0, Q_1, \dots, Q_K$.
    

If you were to manually multiply $Q(x) \cdot (x - c)$, how would you build a specific coefficient of $M$, say $M_j$?

It comes from two pieces added together:

1. Multiplying $x$ by the previous term $Q_{j-1}$ (which shifts its power up to $j$).
    
2. Multiplying $-c$ by the current term $Q_j$.
    

So, the algebraic rule linking them is:

$$M_j = Q_{j-1} - c \cdot Q_j$$

### The Synthetic Division Trick

We already know $M_j$ (it's our Master array) and we know $c$ (it's our $X_i$ coordinate). We need to find the $Q$ values.

Let's rearrange that formula to solve for the unknown $Q_{j-1}$:

$$Q_{j-1} = M_j + c \cdot Q_j$$



For each point $i$, we need to divide the Master polynomial $M(x)$ by $(x - X_i)$ to get the numerator polynomial. Then we multiply that polynomial by $Y_i \times den_i^{-1}$ and add it to our final answer.

Synthetic division takes $O(K)$ time per point, so doing it for all points is $O(K^2)$.

```cpp
vector<int> final_poly(K + 1, 0);

for(int i = 0; i <= K; i++) {
    int multiplier = (Y[i] * power(den[i], mod - 2)) % mod;
    
    // Synthetic division: Temp = M(x) / (x - X[i])
    vector<int> temp(K + 1, 0);
    temp[K] = M[K + 1]; 
    for(int j = K - 1; j >= 0; j--) {
        temp[j] = (M[j + 1] + X[i] * temp[j + 1]) % mod;
    }
    
    // Add to final polynomial
    for(int j = 0; j <= K; j++) {
        long long add = (1LL * temp[j] * multiplier) % mod;
        final_poly[j] = (final_poly[j] + add) % mod;
    }
}
```



---

### Implementation Breakdown in the Code:

1. **Basis Normalization (`iden`)**: For each point $i$, the code computes the denominator product $\prod_{j \neq i} (x_i - x_j)$ modular inverse, combining it with $y_i$ to store `iden[i] = y_i / denominator`.
    
2. **Master Polynomial Expansion (`tot`)**: The code incrementally builds the expanded product terms $\prod_{j=0}^{K}(x - x_j)$ in $O(K^2)$ time using nested loops.
    
3. **Quotient Extraction (`tmp`)**: For each basis polynomial, it effectively extracts the numerator $Q_i(x) = \frac{M(x)}{x - x_i}$ and accumulates the final polynomial coefficients into `ans`.
    

## 5. Complexity Analysis

- **Finding the Outlier (`idx`)**: Computing the binomial coefficients and linear combinations takes $O(K)$ time.
    
- **Lagrange Coefficient Expansion**: Building the master product and evaluating the final polynomial coefficients requires nested loops up to $K$, taking **$O(K^2)$** time.
    
- **Space Complexity**: **$O(K)$** auxiliary space to store factorials, modular inverses, and polynomial coefficient arrays.


## Code
```cpp
/* Author: lolzxii */
#include <bits/stdc++.h>
using namespace std;

#define fastio ios_base::sync_with_stdio(false); cin.tie(NULL);
#define all(x) (x).begin(), (x).end()
#define rall(x) (x).rbegin(), (x).rend()
#define sz(x) (int)(x).size()
#define pb push_back
#define f first
#define s second
#define pii pair<int, int>

#define int long long

const int inf = 1e18;
const int mod = 1e9 + 7;

struct custom_hash {
    static uint64_t splitmix64(uint64_t x) {
        x += 0x9e3779b97f4a7c15;
        x = (x ^ (x >> 30)) * 0xbf58476d1ce4e5b9;
        x = (x ^ (x >> 27)) * 0x94d049bb133111eb;
        return x ^ (x >> 31);
    }
    size_t operator()(uint64_t x) const {
        static const uint64_t FIXED_RANDOM = chrono::steady_clock::now().time_since_epoch().count();
        return splitmix64(x + FIXED_RANDOM);
    }
};

template<typename T> bool chmin(T &a, T b) { if (a > b) { a = b; return true; } return false; }
template<typename T> bool chmax(T &a, T b) { if (a < b) { a = b; return true; } return false; }

template<typename T1, typename T2>
istream& operator>>(istream &is, pair<T1, T2> &p) { return is >> p.f >> p.s; }
template<typename T1, typename T2>
ostream& operator<<(ostream &os, const pair<T1, T2> &p) { return os << p.f << " " << p.s; }

template<typename T>
istream& operator>>(istream &is, vector<T> &v) { for (auto &x : v) is >> x; return is; }
template<typename T>
ostream& operator<<(ostream &os, const vector<T> &v) { for (auto &x : v) os << x << " "; return os; }

#ifdef LOCAL
#define dbg(x) cerr << #x << " = " << x << '\n'
#else
#define dbg(x)
#endif

const int N = 1e3 + 5;
vector<int> fact(N, 1), invf(N, 1);

int power(int a, int b){
    int ans = 1;
    while(b){
        if(b & 1){
            ans = (ans * a) % mod;
        }
        a = (a * a) % mod;
        b >>= 1;
    }
    return ans;
}

int nCr(int n, int r){
    if(r < 0 || r > n)return 0;
    if(r == 0 || r == n)return 1;
    int num = fact[n];
    int den = (invf[n - r] * invf[r]) % mod;
    return (num * den) % mod;
}

int query(int x){
    cout<<"? "<<x<<endl;
    int y;
    cin>>y;
    // return y;
    y %= mod;
    return (y + mod) % mod;
}
void print(vector<int>& ans){
    cout<<"! "<<ans<<endl;
}

void solve() {
    int k;
    cin>>k;
    vector<int> a(k + 3);
    for(int i = 0; i < k + 3; i++){
        a[i] = query(i);
    }
    // cout<<a<<"\n";
    auto idx = [&]() -> int{
        int x = 0, y = 0;
        for(int j = 0; j <= k + 1; j++){
            int temp = nCr(k + 1, j);
            int tmp = (temp * a[j]) % mod;
            if((k + 1 - j) & 1)tmp = mod - tmp;
            x = (x + tmp) % mod;

            tmp = (temp * a[j + 1]) % mod;
            if((k + 1 - j) & 1)tmp = mod - tmp;
            y = (y + tmp) % mod;
        }
        // cout<<x<<" "<<y<<"\n";
        if(!x && !y)return -1;
        if(x == 0)return k + 2;
        if(y == 0)return 0;

        int r = (x * power(y, mod - 2)) % mod;
        // cout<<r<<"\n";
        int den = (1 - r + mod) % mod;
        // cout<<den<<"\n";
        return ((k + 2) * power(den, mod - 2)) % mod;
    };
    // cout<<"idx: "<<idx()<<"\n";

    int id = idx();

    vector<int> x(k + 1), y(k + 1);
    int cnt = 0;
    for(int i = 0; i < k + 3; i++){
        if(cnt == k + 1 || i == id)continue;
        x[cnt] = i;
        y[cnt] = a[i];
        cnt++;
    }
    vector<int> iden(k+1);
    for(int i = 0; i <= k; i++){
        int tmp = 1;
        for(int j = 0; j <= k; j++){
            if(j == i)continue;
            tmp = (tmp * (x[i] - x[j] + mod)) % mod;
        }
        iden[i] = (y[i] * power(tmp, mod - 2)) % mod;
    }
    vector<int> tot(k+2, 0);
    tot[0] = 1;
    for(int i = 0; i <= k; i++){
        for(int j = k + 1; j >= 1; j--){
            tot[j] = (tot[j - 1] - ((x[i] * tot[j]) % mod) + mod) % mod;
        }
        tot[0] = (((tot[0] * -x[i]) % mod) + mod) % mod;
    }
    vector<int> ans(k + 1, 0);
    for(int i = 0; i <= k; i++){
        vector<int> tmp(k + 1, 0);
        tmp[k] = tot[k + 1];
        for(int j = k - 1; j >= 0; j--){
            tmp[j] = (tot[j + 1] + (x[i] * tmp[j + 1])) % mod;
        }
        for(int j = 0; j <= k; j++){
            ans[j] = (ans[j] + (tmp[j] * iden[i]) % mod) % mod;
        }
    }
    print(ans);
}

int32_t main() {
    // fastio;
    for(int i = 1; i < N; i++){
        fact[i] = (fact[i - 1] * i) % mod;
        invf[i] = power(fact[i], mod - 2);
    }
    int tt = 1;
    // cin >> tt;
    while (tt--) {
        solve();
    }
    return 0;
}
```
