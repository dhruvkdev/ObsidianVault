[LeetCode](https://leetcode.com/problems/smallest-palindromic-rearrangement-ii/)

You are given a **palindromic** string `s` and an integer `k`.

Return the **$k^{th}$** **lexicographically smallest** palindromic permutation of `s`. If there are fewer than `k` distinct palindromic permutations, return an empty string.

**Note:** Different rearrangements that yield the same palindromic string are considered identical and are counted once.

**Example 1:**

**Input:** s = "abba", k = 2

**Output:** "baab"

**Explanation:**

- The two distinct palindromic rearrangements of `"abba"` are `"abba"` and `"baab"`.
- Lexicographically, `"abba"` comes before `"baab"`. Since `k = 2`, the output is `"baab"`.

**Example 2:**

**Input:** s = "aa", k = 2

**Output:** ""

**Explanation:**

- There is only one palindromic rearrangement: `"aa"`.
- The output is an empty string since `k = 2` exceeds the number of possible rearrangements.

**Example 3:**

**Input:** s = "bacab", k = 1

**Output:** "abcba"

**Explanation:**

- The two distinct palindromic rearrangements of `"bacab"` are `"abcba"` and `"bacab"`.
- Lexicographically, `"abcba"` comes before `"bacab"`. Since `k = 1`, the output is `"abcba"`.

**Constraints:**

- `1 <= s.length <= 104`
- `s` consists of lowercase English letters.
- `s` is guaranteed to be palindromic.
- `1 <= k <= 106`

## Solution

It is fairly simple to see that the problem boils down to finding the $k^{th}$ sorted string for the left half portion, as the right half will be forced from the right part.

#### Pre-requisite
If we have $m$ items, with $a_1$, $a_2$, ..., $a_n$ of similar  types, then the number of permutations for this is: $$\frac{m!}{a_1! \cdot a_2! \cdot ... \cdot a_n!}$$
Now, if we consider the left half of the string to be $aabbbcc$, then the number of permutations by fixing the first $i$ characters in order to find $k^{th}$ string is:

aabbbcc, k = 10

a a b b b c c
0 1 2 3 4 5 6
at pos 0: {a:2, b:3, c:2}

    start with a: {1, 3, 2} = 6!/(1! * 3! * 2!) = 60 >= 10 => is index pe a.

at pos 1: {1, 3, 2}

    start with a: {0, 3, 2} = 5!/(3! * 2!) = 10 >= 10 => is index pe a.

at pos 2: {0, 3, 2}

    start with b: {2, 2} = 4!/(2! * 2!) = 6 => it does not start with b => 10 - 6 = 4.

    start with c: {3, 1} = 4!/(3! * 1!) = 4 >= 4 => is index pe c

at pos 3: {0, 3, 1}

    start with b: {2, 1} = 3!/(2! * 1!) = 3 < 4 => k(4) -= 3 => k = 1.

    start with c: {3, 0} = 3!/(3! * 0!) = 1 >= 1 => is index pe c

at pos 4: {0, 3, 0}

    start with b: {0, 2, 0} = 2!/(2!) = 1 >= 1 => is index pe b

at pos 5: {0, 2, 0} => b

at pos 6: {0, 1, 0} => b

=>string is aaccbbb.


Now, the problem is fairly simple to implement in python but in C++, it is really difficult to implement without integer overflow.

So, we use a strategy, we use nCr in order to calculate the number of permutations, also, if we look carefully we just need to find if the number of permutations is more than k, or if it is less than k, we need the count of permutations, else we do not. 

##### Observation/Property
$$\frac{m!}{a_1! \cdot a_2! \cdot ... \cdot a_n!} = \binom{m}{a_1} \cdot \binom{m-a_1}{a_2} \cdot ... \cdot \binom{m - a_1 - .. - a_{n-1}}{a_n}$$
#### nCr implementation

```cpp[]
__int128 nCr(int n, int r, int k) {
        if(r < 0 || r > n)return 0;
        if(r == 0 || r == n)return 1;
        r = min(r, n-r);
        __int128 res = 1;
        for(int i=1; i<=r; i++){
            res = res * (n - r + i) / i;
            if(res > k)return k+1; // this is the optimization of prevent overflow :)
        }
        return res;
    }
```

Now, to implement this Permutation we can use this nCr function,

```cpp[]
__int128 pnc(vector<int>& fq, int k){
    int total = 0;
    for(auto& x : fq) total += x;
    if(total == 0) return 1;
    __int128 ways = 1;
    for(auto& x: fq){
        if(x == 0)continue;
        ways *= nCr(total, x, k);
        total -= x;
        if(ways > k)return k+1;
    }
    return ways;
}
```

Now, to implement this recursive solution which determines the $K^{th}$ string, we can use these both functions as:
```cpp[]
string sol(vector<int>& fq, int k){
    int total = 0;
    for(auto& x : fq) total += x;
    if(total == 0) return "";
    for(int i=0; i<26; i++){
        if(fq[i] == 0)continue;
        fq[i]--;
        __int128 ways = pnc(fq, k);
        if(ways >= k){
            string cu = " ";
            cu[0] = i + 'a';
            return cu + sol(fq, k);
        }else{
            fq[i]++;
            k -= ways;
        }
    }
    return "";
}
```

Hence, the whole solution boils down like this,
```cpp[]

class Solution {
    __int128 nCr(int n, int r, int k) {
        if(r < 0 || r > n)return 0;
        if(r == 0 || r == n)return 1;
        r = min(r, n-r);
        __int128 res = 1;
        for(int i=1; i<=r; i++){
            res = res * (n - r + i) / i;
            if(res > k)return k+1; // this is the optimization of prevent overflow :)
        }
        return res;
    }

    __int128 pnc(vector<int>& fq, int k){
        int total = 0;
        for(auto& x : fq) total += x;
        if(total == 0) return 1;
        __int128 ways = 1;
        for(auto& x: fq){
            if(x == 0)continue;
            ways *= nCr(total, x, k);
            total -= x;
            if(ways > k)return k+1;
        }
        return ways;
    }
    string sol(vector<int>& fq, int k){
        int total = 0;
        for(auto& x : fq) total += x;
        if(total == 0) return "";
        for(int i=0; i<26; i++){
            if(fq[i] == 0)continue;
            fq[i]--;
            __int128 ways = pnc(fq, k);
            if(ways >= k){
                string cu = " ";
                cu[0] = i + 'a';
                return cu + sol(fq, k);
            }else{
                fq[i]++;
                k -= ways;
            }
        }
        return "";
    }
public:
    string smallestPalindrome(string s, int k) {
        int n = s.length();
        vector<int> fq(26, 0);
        for(auto& x: s)fq[x-'a']++;
        char odd = ' ';
        for(int i=0; i<26; i++)if(fq[i] & 1){
            odd = i+'a';
            break;
        }
        for(auto& x: fq)x >>= 1;
        if(odd == ' '){
            string ans = sol(fq, k);
            if(ans == "")return "";
            string rev = ans;
            reverse(rev.begin(), rev.end());
            return ans + rev;
        }else{
            string ans = sol(fq, k);
            if(ans == "" && k > 1)return "";
            string rev = ans;
            reverse(rev.begin(), rev.end());
            return ans + odd + rev;
        }
        return "";
    }
};
```
