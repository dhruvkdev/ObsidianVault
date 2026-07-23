[LeetCode](https://leetcode.com/problems/insert-interval/)

This is the standard [[Greedy]] Problem.

Given a 2D array Intervals, where Intervals[i] = [start[i], end[i]] represents the start and end of the i-th interval, the array represents non-overlapping intervals sorted in ascending order by start[i]. 

Given another array newInterval, where newInterval = [start, end] represents the start and end of another interval, merge newInterval into Intervals such that Intervals remain non-overlapping and sorted in ascending order by start[i].

Return **Intervals** after the insertion of **newInterval**.


### Initial Idea and Recommendations
The idea is fairly simple, there will be 3 segments left part of the merge, the merge and the right part of it. So, I was trying to successfully break it into these three parts and was trying to solve it accordingly. My implementation got weirdly complex and full of edge cases: What if there is no merge (This was the most major edge case in my implementation and I did not want to handle every edge case separately.)

### The actual Solution idea:
I could update the newInterval array itself with its latest boundaries itself and then push that to the ans array.

```cpp[]
class Solution {
public:

    vector<vector<int>> insertNewInterval(vector<vector<int>>& Intervals, vector<int>& newInterval){

        //your code goes here
        int n = Intervals.size();
        int i = 0;
        vector<vector<int>>ans;
        ans.reserve(n+1);
        while((i < n) && (Intervals[i][1] < newInterval[0])){
            ans.push_back(Intervals[i]);
            i++;
        }
        while((i < n) && (Intervals[i][0] <= newInterval[1])){
            newInterval[0] = min(newInterval[0], Intervals[i][0]);
            newInterval[1] = max(newInterval[1], Intervals[i][1]);
            i++;
        }
        ans.push_back(newInterval);
        while(i < n){
            ans.push_back(Intervals[i]);
            i++;
        }
        return ans;
    }

};
```
