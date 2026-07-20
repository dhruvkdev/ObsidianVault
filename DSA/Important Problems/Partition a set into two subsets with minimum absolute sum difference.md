### Tags
#dp 

Given an array arr of n integers, partition the array into two **subsets** such that the **absolute difference** between their sums is minimized.

```txt
Example 1

**Input:** arr = [1, 7, 14, 5]

**Output:** 1

**Explanation:** The array can be partitioned as [1, 7, 5] and [14], with an absolute difference of 1.

Example 2

**Input:** arr = [3, 1, 6, 2, 2]

**Output:** 0

**Explanation:** The array can be partitioned as [3, 2, 2] and [6, 1], with an absolute difference of 0.
```

Constraints

- 1 ≤ n * sum of array elements ≤ 106
- 0 < arr[i] <= $10^4$

#### Solution:
Any number can be formed using the values till current index in two possible ways: 
1) It is already achieved till last index, then we'll exclude the current index.
2) number - arr[i] is achieved till last index, then we'll take that.
Now, we have all possible numbers that is possible till the current index, we can easily find the req. answer.

```cpp[]
class Solution{
  public:
	int minDifference(vector<int>&arr, int n)  { 
        int sum = 0;
        for(auto& i: arr)sum += i;
        vector<vector<bool>> dp(n, vector<bool>(sum + 1, false));
        for(int i=0; i<n; i++)dp[i][0] = true;
        dp[0][arr[0]] = true;
        for(int i = 1; i < n; i++){
            for(int j = 1; j <= sum; j++){
                if(dp[i-1][j])dp[i][j] = true;
                else{
                    if(j - arr[i] >= 0)dp[i][j] = dp[i-1][j - arr[i]];
                }
            }
        }
        int diff = sum;
        for(int i=0; i<= sum; i++){
            if(dp[n-1][i] == false)continue;
            diff = min(diff, abs(sum - i - i));
        }
        return diff;
	} 
};

```
