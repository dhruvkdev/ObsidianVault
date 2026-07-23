[LeetCode](https://leetcode.com/problems/find-the-longest-valid-obstacle-course-at-each-position/description/?envType=problem-list-v2&envId=binary-indexed-tree)

You want to build some obstacle courses. You are given a **0-indexed** integer array `obstacles` of length `n`, where `obstacles[i]` describes the height of the `ith` obstacle.

For every index `i` between `0` and `n - 1` (**inclusive**), find the length of the **longest obstacle course** in `obstacles` such that:

- You choose any number of obstacles between `0` and `i` **inclusive**.
- You must include the `ith` obstacle in the course.
- You must put the chosen obstacles in the **same order** as they appear in `obstacles`.
- Every obstacle (except the first) is **taller** than or the **same height** as the obstacle immediately before it.

Return _an array_ `ans` _of length_ `n`, _where_ `ans[i]` _is the length of the **longest obstacle course** for index_ `i` _as described above_.

```
**Input:** obstacles = [1,2,3,2]
**Output:** [1,2,3,3]
**Explanation:** The longest valid obstacle course at each position is:
- i = 0: [1], [1] has length 1.
- i = 1: [1,2], [1,2] has length 2.
- i = 2: [1,2,3], [1,2,3] has length 3.
- i = 3: [1,2,3,2], [1,2,2] has length 3.
```



## Initial Thoughts

Clearly, problem wants us to find the Longest Decreasing Subsequence for each index. Using Dynamic Programming will cost us $O(n^2)$, which is very costly as the constraints are n <= 1e5. 

## Fenwick Tree Idea

We can maintain a [[Fenwick Tree]] for finding max in range, and instead of how many numbers are less than a particular value, we'll store the maxing length of increasing subsequence up to that value in the bit array, that should pretty much solve our problem.


## CODE
```cpp[]
class FenwickTree{
    int n;
    vector<int> bits;
    public:
    FenwickTree(int n){
        this->n = n;
        bits.assign(n+1, 0);
    }
    void update(int id, int val){
        id++;
        while(id <= n){
            bits[id] = max(bits[id], val);
            id += (id & -id);
        }
    }
    int query(int id){
        id++;
        int ans = 0;
        while(id > 0){
            ans = max(ans, bits[id]);
            id -= (id & -id);
        }
        return ans;
    }
};
class Solution {
public:
    vector<int> longestObstacleCourseAtEachPosition(vector<int>& obstacles) {
        int n = obstacles.size();   
        int ma = *(max_element(obstacles.begin(), obstacles.end()));
        FenwickTree* fw = new FenwickTree(ma+1);
        vector<int>ans(n);
        for(int i=0; i<n; i++){
            int k = fw->query(obstacles[i]); // We find the max LIS length which is less than the current value.
            ans[i] = k+1;
            fw->update(obstacles[i], k+1);
        }
        return ans;
    }
};
```

- Time Complexity = $O( n * (log \space max))$
- Space Complexity = $O( log \space max)$
