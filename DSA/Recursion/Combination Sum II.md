Given collection of candidate numbers (candidates) and a integer target_._Find all **unique combinations** in candidates where the sum is equal to the target.There can only be **one** **usage** of each number in the candidates combination and return the answer in **sorted** order.

  

e.g : The combination {1, 1, 2} and {1, 2, 1} are not unique.


## Idea:
To skip the duplicates, we need to sort the candidates array, and if we are not taking the current element, then we must skip all the elements which are equal to the current element, if we choose to take the current element, then it is standard take, no-take scenario.

## Code:

```
class Solution {
    void sol(int i, vector<int>& curr, int currSum, vector<int>& candidates, vector<vector<int>>& ans){
        if(currSum == 0){
            ans.push_back(curr);
        }
        if(currSum <= 0)return;
        if(i >= candidates.size())return;
        curr.push_back(candidates[i]);
        sol(i+1, curr, currSum-candidates[i], candidates, ans);
        curr.pop_back();
        int j=i;
        while(j+1 < candidates.size() && candidates[j] == candidates[j+1])j++;
        sol(j+1, curr, currSum, candidates, ans);
    }
public:
    vector<vector<int>> combinationSum2(vector<int>& candidates, int target) {
        vector<int> curr;
        vector<vector<int>> ans;
        sort(candidates.begin(), candidates.end());
        sol(0, curr, target, candidates, ans);
        return ans;
    }
};
```
