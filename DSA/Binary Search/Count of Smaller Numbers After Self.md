Given an integer array `nums`, return _an integer array_ `counts` _where_ `counts[i]` _is the number of smaller elements to the right of_ `nums[i]`.

[LeetCode 315](https://leetcode.com/problems/count-of-smaller-numbers-after-self/description/)

## Approach
Using Merge Sort idea to sort in decreasing fashion.
In merge Sort, let's say we have two blocks, before merging, they will maintain the order(left one will be in the left part, and right one on the other.)
eg: 
						{5,2,6,1}
						/            \
					{5, 2}          {6,1}
					/   \             /     \
				   {5}     {2}      {6}   {1}

Here, before merging, 5 is in the leftmost, and so on, now, on merging if the left portion is greater than the right portion, since the array is decreasingly sorted, we can say that everything on the right must be sorted as well, and we'll update the index in ans array with +1 for the left element which was greater.


## Code: 

Standard Merge Sort Algorithm.
```cpp[]
class Solution {
    void merge(vector<pair<int, int>>& nums, vector<int>& ans, int l, int m, int r){
        vector<pair<int, int>>tmp(r-l+1);
        int i=l, j=m+1, k=0;
        while(i<=m && j<=r){
            if(nums[i].first > nums[j].first){
                ans[nums[i].second] += (r-j+1);
                tmp[k++] = nums[i++];
            }else{
                tmp[k++] = nums[j++];
            }
        }
        while(i <= m){
            tmp[k++] = nums[i++];
        }
        while(j <= r){
            tmp[k++] = nums[j++];
        }
        i = l, k=0;
        while(k < tmp.size()){
            nums[i++] = tmp[k++];
        }
    }
    void mergeSort(vector<pair<int, int>>& nums, vector<int>& ans, int l, int r){
        if(l < r){
            int m = l + (r-l)/2;
            mergeSort(nums, ans, l, m);
            mergeSort(nums, ans, m+1, r);
            merge(nums, ans, l, m, r);
        }
    }
public:
    vector<int> countSmaller(vector<int>& nums) {
        int n = nums.size();
        vector<int> ans(n);
        vector<pair<int, int>> arr(n);
        for(int i=0; i<n; i++){
            arr[i] = {nums[i], i};
        }
        mergeSort(arr, ans, 0, n-1);
        return ans;
    }
};
```
