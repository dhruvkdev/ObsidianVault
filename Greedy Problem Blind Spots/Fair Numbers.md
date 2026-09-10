---
tags:
  - competitive-programming
  - number-theory
  - math
  - brute-force
  - bounds
---
# Fair Numbers - Divisibility & LCM Bounding

## 📝 Problem Statement
A number is "fair" if it is divisible by all of its non-zero digits. Given $n$ (up to $10^{18}$), find the smallest fair number $x \ge n$.

## 💡 The "Aha!" Moment
Initially, a greedy approach (jumping to the next multiple of the current digits' LCM) seems logical but fails. The solution is actually a simple **brute force** ($O(1)$ effectively), proven by a mathematical upper bound.

## The Proof (Why Brute Force Works)
To prove brute force won't Time Out (TLE), we need to find the maximum possible distance between *any* integer and the next fair number.

1. A number is fair if it is divisible by the Least Common Multiple (LCM) of its non-zero digits.
2. The set of all possible digits is `{1, 2, 3, 4, 5, 6, 7, 8, 9}`.
3. The LCM of all these digits is **2520**.
4. Because 2520 is a multiple of every possible digit, **every multiple of 2520 is mathematically guaranteed to be a fair number**, regardless of what its actual digits are.
5. Therefore, starting from any number $n$, you will hit a multiple of 2520 in **at most 2520 steps**. 

> **Conclusion:** The maximum gap between $n$ and the next fair number is $\le 2520$. For 1,000 test cases, worst-case operations = $2520 \times 1000 \approx 2.5 \times 10^6$, which easily passes the $10^8$ operations/second limit.


## My Greedy Solution
```cpp
int is(int n){
    int tmp = n;
    int l = 1;
    while(tmp){
        int curr = tmp % 10;
        if(!curr)curr = 1;
        l = lcm(l, curr);
        tmp /= 10;
    }
    return n % l == 0;
}
int next(int n){
    int tmp = n;
    int l = 1;
    while(tmp){
        int curr = tmp % 10;
        if(!curr)curr = 1;
        l = lcm(l, curr);
        tmp /= 10;
    }
    // cout<<l<<"\n";
    int x = n / l;
    // cout<<x<<"\n";
    if(n % l)return (x + 1) * l;
    else return n;
}

void solve() {
    int n;
    cin>>n;
    string curr = to_string(n);
    int sz = curr.length();
    if(is(n)){
        cout<<n<<"\n";
        return;
    }
    int ans = inf;
    for(int i = sz - 1; i >= 0; i--){
        if(curr[i] == '9'){
            curr[i] = '0';
            continue;
        }
        curr[i]++;
        int tmp = stoll(curr);
        int nxt = next(tmp);
        if(is(nxt)){
            chmin(ans, nxt);
        }
        curr[i] = '0';
    }
    cout<<ans<<"\n";
}
```
## Why Greedy Fails
When you calculate the LCM of a number's digits and "jump" to the next multiple, **the digits change**. 
* e.g., $n = 28 \rightarrow$ LCM is 8.
* Jump to next multiple of 8 $\rightarrow 32$.
* But for 32, the digits are 3 and 2 $\rightarrow$ new LCM is 6. 
* 32 is not divisible by 6! 
You cannot safely jump forward because changing the number inherently changes the rules of divisibility.

##  Code (The Brute Force)
```cpp
int is(int n){
    int tmp = n;
    int l = 1;
    while(tmp){
        int curr = tmp % 10;
        if(!curr)curr = 1;
        l = lcm(l, curr);
        tmp /= 10;
    }
    return n % l == 0;
}

void solve() {
    long long n;
    cin >> n;
    while (!is(n)) {
        n++;
    }
    cout << n << "\n";
}
```

