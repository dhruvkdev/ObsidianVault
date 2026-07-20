[Codeforces](https://codeforces.com/contest/2246/problem/C)
### Tags
#combinatorics 
Define the alternating sum of an array $b$ of length $k$ to be $\Sigma_{i=1}^k (−1)^{i+1}b_i$.

You are given a non-decreasing∗ array $a$ of length $n$ such that for all 1≤i≤n, either $a_i$=−1 or $a_i$ is a positive integer. Find the number of sequences $1≤i_1<i_2<…<i_k≤n$ such that the alternating sum of the sequence $a_{i1},a_{i2},…,a_{ik}$ is 0. Since this number may be large, output it modulo $10^9+7$.

Two sets $i_1,…,i_{k1}$ and $i^{′}_1,…,i^{′}_{k2}$ of indices are considered different if k1≠k2 or there exists a $j$ such that $i_j$≠$i^{'}_j$.


## Solution
In this problem, we can make 0's using two ways:
1) Take even number of every different digits into consideration.
2) Take odd number of -1's and take odd number of the sequences $v$ and $v+1$ in the array.
For first case, we need to take every possible even combination of a particular number.
$${}^{n}C_{0} + {}^{n}C_{2} + ... + {}^{n}C_{n} = 2^{n-1}$$
So let's say the array is:
1 1 1 1 2 2 2 3 3
4 1's => $2^3$ = 8
3 2's => $2^2$ = 4
2 3's => $2^1$ = 2
Hence, final answer = $8 \cdot 4 \cdot 2$ 
Now, this equation can be reimagined as: $2^{4 - 1} \cdot 2^{3-1} \cdot 2^{2-1}$  = $2^{(4 + 3 + 2) - 3}$ = $2^{n - d}$,
where, n = no. of unique elements, 
and d = no. of distinct elements.

Now, for second, we need to take odd number of -1's,  v's and (v+1)'s, and even number of everything else.

Odd number of -1's : $2^{c-1}$, where c = no. of -1s.
Odd number of v's: $2^{g_v -1}$
Odd number of (v+1)'s: $2^{g_{v+1} -1}$ 
Even number of everything else: $2^{g_i -1}$

Again on summing it up, we get: $2^{(c+ g_v + g_{v+1} + g_i) - d}$ = $2^{n - d}$, now for every v and v+1 pair, we now know the total no. of odd -1's combinations, so if there are $l$ such pairs, Total combinations are $2^{n-d} \cdot l$


Hence, if -1 is present, the final solution will be: $2^{n-d} \cdot (l + 1)$
else, $2^{n-d}$

### Code
```cpp
int power(int a, int b){
    int ans = 1;
    while(b){
        if(b&1)ans = (ans * a)%mod;
        a = (a * a)%mod;
        b >>= 1;
    }
    return ans;
}

void solve() {
   int n;
   cin>>n;
   vector<int> a(n);
   cin>>a;
  unordered_map<int, int> mp;
  int l = 0;
  for(int i=0; i<n; i++){
    mp[a[i]]++;
  }
  for(auto& [p, q]: mp){
      if(mp.find(p+1) != mp.end())l++;
  }
  int d = mp.size();
  int zeroes = power(2, n-d);
  if(a[0] == -1)cout<<(zeroes * (l + 1))%mod<<"\n";
  else cout<<zeroes<<"\n";
}
```
