[LeetCode](https://leetcode.com/problems/number-of-zigzag-arrays-i/)
[Solution](https://leetcode.com/problems/number-of-zigzag-arrays-i/solutions/8352571/solution-by-la_castille-35kr/?envType=daily-question&envId=2026-06-23)

You are given three integers `n`, `l`, and `r`.
A **ZigZag** array of length `n` is defined as follows:

- Each element lies in the range `[l, r]`.
- No **two** adjacent elements are equal.
- No **three** consecutive elements form a **strictly increasing** or **strictly decreasing** sequence.

Return the total number of valid **ZigZag** arrays.
Since the answer may be large, return it **modulo** `109 + 7`.
A **sequence** is said to be **strictly increasing** if each element is strictly greater than its previous one (if exists).
A **sequence** is said to be **strictly decreasing** if each element is strictly smaller than its previous one (if exists).
**Example 1:**
**Input:** n = 3, l = 4, r = 5
**Output:** 2
**Explanation:**
There are only 2 valid ZigZag arrays of length `n = 3` using values in the range `[4, 5]`:
- `[4, 5, 4]`
- `[5, 4, 5]`

## Solution

The most important idea to solve this problem is how does current state depend on the previous state. 
Also first of all, the range l to r, can be equated to 0 to r-l, since we just want to have an idea of the relative ranking instead of actual values.

Now, let's take the example of `0, 1, 2, 3` be the new elements.
For n = 3.

(1, 0)

(2,0), (2, 1)

(3,0)(3,1)(3,2)



(1, 0, 1) (1, 0, 2) (1, 0, 3)

(2, 0, 1) (2, 0, 2) (2, 0, 3)
(2, 1, 2) (2, 1, 3)

(3, 0, 1) (3, 0, 2) (3, 0, 3)
(3, 1, 2) (3, 1, 3)
(3, 2, 3)


Now, let's see the computation of this using dp.
		0   1   2   3
n = 1:       1   1   1   1
n = 2:       0   1   2   3
n = 3:       0   3   5   6 (reverse the dp(i-1) and make the prefix sum. )

Since adjacent elements must be different, the first pair can only form either an increasing or a decreasing relation:

[↑,↓]⟺[↓,↑]​

For the third element, we cannot have three consecutive elements forming a strictly increasing or strictly decreasing sequence.

Therefore, the direction must switch:

[↑,↓,↑]⟺[↓,↑,↓]​

We continue alternating the direction for evey new element as the accumulated length increases..

[↑,↓,↑,↓,↑…]⟺[↓,↑,↓,↑,↓…]​

---

### Symmetry

- Reversing all values flips every increasing step into a decreasing step and vice versa.
    
- Every valid sequence starting with an increase has a mirrored counterpart starting with a decrease.
    

Hence, the two cases contribute equally, so we only need to process half of the configurations and multiply the result by 2.


Example for m = 5 and n = 7.

![[Pasted image 20260623181722.png]]
### Code
```cpp[]
const int mod = 1e9+7;
class Solution {
public:
    int zigZagArrays(int n, int l, int r) {
        int m = r-l+1;
        vector<int>dp(m, 1);
        for(int i=2; i<=n; i++){
            reverse(dp.begin(), dp.end());
            int sum = 0;
            for(int j=0; j<m; j++){
                int curr = dp[j];
                dp[j] = sum;
                sum = (sum + curr)%mod;
            }
        }
        int ans = 0;
        for(auto& i: dp)ans = (ans + i)%mod;
        ans = (ans << 1)%mod;
        return ans;
    }
};
```
