[[Stack]]
[LeetCode](https://leetcode.com/problems/maximal-rectangle/description/)

Given a m x n binary matrix filled with 0's and 1's, find the **largest** rectangle containing only 1's and return its **area**.

Example 1

Input: matrix = [[1, 0, 1, 0, 0], [1, 0, 1, 1, 1], [1, 1, 1, 1, 1], [1, 0, 0, 1, 0]]

Output: 6

Explanation: The highlighted part depicts the rectangle with the largest area i.e. 6.

![](https://static.takeuforward.org/content/ProblemSetter-FFzhyYF9)

### Optimal Idea:
This problem can be converted to ***Maximum rectangle area*** problem for each row, and we can use stack to solve this in $O(N \cdot M)$. 

1. Maintain a **heights[]** array of size M initialized to zeros.
2. For every row:
    - If cell is 1 → increase heights[j].
    - If cell is 0 → heights[j] = 0.
3. Treat the updated heights array as a histogram.
4. Use the stack-based **Largest Rectangle in Histogram** algorithm.
5. Track the maximum rectangle area across all rows.

## CODE
```cpp[]
class Solution
{
public:
    int maximalAreaOfSubMatrixOfAll1(vector<vector<int>> &matrix){
        int n = matrix.size();
        int m = matrix[0].size();
        for(int j=0; j<m; j++){
            for(int i=1; i<n; i++){
                if(matrix[i][j] == 1)matrix[i][j] += matrix[i-1][j];
            }
        }
        vector<vector<int>> nse(n, vector<int>(m, m)), pse(n, vector<int>(m, -1));
        for(int i=0; i<n; i++){
            stack<int>s;
            for(int j=0; j<m; j++){
                while(!s.empty() && matrix[i][s.top()] >= matrix[i][j])s.pop();
                if(!s.empty())pse[i][j] = s.top();
                s.push(j);
            }
            while(!s.empty())s.pop();
            for(int j=m-1; j>=0; j--){
                while(!s.empty() && matrix[i][s.top()] >= matrix[i][j])s.pop();
                if(!s.empty())nse[i][j] = s.top();
                s.push(j);
            }
        }
        int ans = 0;
        for(int i=0; i<n; i++){
            for(int j=0; j<m; j++){
                ans = max(ans, matrix[i][j]*(nse[i][j]-pse[i][j]-1));
            }
        }
        return ans;
    }
};
```
