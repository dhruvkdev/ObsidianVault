[TUF+](https://takeuforward.org/plus/dsa/problems/candy?subject=dsa&approach=optimal&tab=editorial)

A line of **N** kids is standing there. The rating values listed in the integer array **ratings** are assigned to each kid.
These kids are receiving candy, according to the following criteria:
- There must be at least one candy for every child.
- Kids whose scores are higher than their neighbors receive more candies than their neighbors.
Return the **minimum** number of candies needed to distribute among children.


### Brute Force
First, scan the children from left to right, giving more candies to those with higher ratings than the child before them. Then, scan from right to left, ensuring children with higher ratings than the children after them also get more candies. The total number of candies needed is the sum of the maximum number of candies assigned from both directions for each child.

```cpp[]
class Solution {
public:
    int candy(vector<int>& ratings) {
        //your code goes here
        int n = ratings.size();
        vector<int>l(n, 1), r(n, 1);
        for(int i=1; i<n; i++){
            if(ratings[i] > ratings[i-1])l[i] = l[i-1]+1;
        }
        for(int i=n-2; i>=0; i--){
            if(ratings[i] > ratings[i+1])r[i] = r[i+1]+1;
        }
        int ans = 0;
        for(int i=0; i<n; i++)ans += max(l[i], r[i]);
        return ans;
    }
};
```

### Optimal
Instead of iterating over the rating array three times, the Greedy Approach optimizes it by handling the ratings in a single pass. The trend of the ratings is tracked as the array is traversed: increasing trends result in more candies for higher ratings, and decreasing trends ensure proper distribution for lower ratings. By balancing these trends, children with higher ratings receive more candies, achieving optimal and minimal candy distribution.

### Approach

- Start by initializing the total number of candies to 1 and set the current slope to stable.
- Begin iterating through the ratings array from the second child to the last.
- If the current child's rating is equal to the previous one, give the current child the minimum required candy (1 candy), as the neighbor criteria for higher ratings does not apply.
- If the ratings are not equal, identify an increasing trend. Assign more candies to each child in this trend, incrementing as the ratings increase.
- After the increasing trend, identify a decreasing trend. Assign more candies to each child in this trend, incrementing as the ratings decrease.
- Compare the candy counts from the increasing and decreasing trends. If the decreasing trend exceeds the peak from the increasing trend, adjust the total number of candies to ensure children with higher ratings get more candies than their neighbors.
- After processing all children, return the total number of candies distributed.

```cpp[]
class Solution {
public:
    int candy(vector<int>& ratings) {
        //your code goes here
        int n = ratings.size();
        int sum = 1;
        int i = 1;
        while(i < n){
            if(ratings[i] == ratings[i-1]){
                sum += 1;
                i++;
                continue;
            }
            int peak = 1;
            while(i < n && ratings[i] > ratings[i-1]){
                peak++;
                sum += peak;
                i++;
            }
            int down = 1;
            while(i < n && ratings[i] < ratings[i-1]){
                sum += down;
                i++;
                down++;
            }
            if(down > peak)sum += (down - peak);
        }
        return sum;
    }
};
```
