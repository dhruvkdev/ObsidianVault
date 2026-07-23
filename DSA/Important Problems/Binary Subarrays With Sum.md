[LeetCode](https://leetcode.com/problems/binary-subarrays-with-sum/description/)
[TUF+ Solution](https://takeuforward.org/plus/dsa/problems/binary-subarrays-with-sum?subject=dsa&approach=optimal&tab=editorial)
[[Sliding Window]]

Given a binary array nums and an integer goal. Return the **number** of **non-empty subarrays** with a sum goal.
A subarray is a continuous part of the array.

Example 1
**Input :** nums = [1, 1, 0, 1, 0, 0, 1] , goal = 3
**Output :** 4
**Explanation :** The subarray with sum 3 are
[1, 1, 0, 1]
[1, 1, 0, 1, 0]
[1, 1, 0, 1, 0, 0]
[1, 0, 1, 0, 0, 1].

### Optimal Idea
Here, the idea is to use two-pointers approach to optimize the solution. So, basically instead of finding the count of substrings which have sum exactly equal to goal, try to find out count of subarrays whose sum is less than or equal to goal and the count of subarrays whose sum is less than or equal to goal-1. The difference of both the counts will provide the required result in linear time.

#### **Main CRUX of this approach**
If a subarray has sum <=,   goal, then all the subarray from that length will form a subarray with sum <= goal.
That is why whenever we find any subarray with sum <= goal, we can increment $r$ being sure that all the internal subarrays will be counted.

### Code
```cpp[]
class Solution {
public:
    int numSubarraysWithSum(vector<int>& nums, int goal) {
        //your code goes here
        int n = nums.size();
        auto f = [&](int x){
            if(x < 0)return 0;
            int l = 0, r = 0, sum = 0, count = 0;
            while(r < n){
                sum += nums[r];
                while(sum > x){
                    sum -= nums[l];
                    l++;
                }
                count += r-l+1;
                r++;
            }
            return count;
        };
        return f(goal)-f(goal-1);
    }
};
```
