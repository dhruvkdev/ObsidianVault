[LeetCode](https://leetcode.com/problems/insert-interval/)

Given a 2D array Intervals, where Intervals[i] = [start[i], end[i]] represents the start and end of the ith interval, the array represents non-overlapping intervals sorted in ascending order by start[i]. 

Given another array newInterval, where newInterval = [start, end] represents the start and end of another interval, merge newInterval into Intervals such that Intervals remain non-overlapping and sorted in ascending order by start[i].

Return **Intervals** after the insertion of **newInterval**.


### Initial Idea and Recommendations
The idea is fairly simple, there will be 3 segments left part of the merge, the merge and the right part of it. So, I was trying to successfully break it into these three parts and was trying to solve it accordingly. My implementation got weirdly complex and 