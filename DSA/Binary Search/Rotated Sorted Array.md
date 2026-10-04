## Type 1 : Find the minimum in the rotated sorted array.
7, 7, 7, 7, 7, 7, 0=> return index of 0.
# IDEA: Reject the left half if it is sorted, and right half if it is sorted. 
nums => 7 7 7 7 7 7 0
index => 0 1 2 3 4 5 6

low = 0, high = 6
mid = 3
nums(mid) > nums(high) => low = mid+1 (since this is the unsorted half and mid cannot be the smallest).

low = 4, high = 6
mid = 5
nums(mid) > nums(high) => low = mid+1

low = 6, high = 6 => break;

code:
```cpp
int findMin(vector<int>& nums){
	int low = 0, high = nums.size()-1;
	while(low < high){
		int mid = low + (high - low)/2;
		if(nums[low] == nums[mid] && nums[mid] == nums[high]){
			low++;
			high--;
			continue;
		}
		if(nums[mid] > nums[high]){
			low = mid+1;
		}else high = mid;
	}
	return low;
}
```

## Type 2: Search in Rotated Sorted Array (With Duplicates).

NOTE: The approach that find the minimum and break the array in two halves and apply BS separately fails as the min. does not guarantee a pivot in case of duplicates.

## Wrong Approach:
```cpp[]
class Solution {
    int findMin(vector<int>& nums){
        int low = 0, high = nums.size()-1;
        while(low < high){
            int mid = low + (high-low)/2;
            if(nums[low] == nums[mid] && nums[mid] == nums[high]){
                low++;
                high--;
            }else if(nums[mid] > nums[high])low = mid + 1;
            else high = mid;
        }
        return low;
    }
    bool bs(vector<int>& nums, int start, int end, int target){
        while(start <= end){
            int mid = start + (end - start)/2;
            if(nums[mid] == target)return 1;
            if(nums[mid] > target)end = mid - 1;
            else start = mid+1; 
        }
        return 0;
    }
public:
    bool search(vector<int>& nums, int target) {
        int n = nums.size();
        int mini = findMin(nums);
        cout<<mini<<"\n";
        int s1 = 0, e1 = mini-1;
        int s2 = mini, e2 = n-1;
        return bs(nums, s1, e1, target) || bs(nums, s2, e2, target);
    }
};
```

## Correct Idea: Search in decreasing space and increasing space accordingly.

```cpp[]
class Solution {
public:
    bool search(vector<int>& nums, int target) {
        int low = 0, high = nums.size()-1;
        while(low <= high){
            int mid = low + (high - low)/2;
            if(nums[mid] == target || nums[low] == target || nums[high] == target)return 1;
            if(nums[low] == nums[mid] && nums[mid] == nums[high]){
                low++;
                high--;
                continue;
            }
            if(nums[low] <= nums[mid]){
                if(nums[low] <= target && target <= nums[mid]){
                    high = mid-1;
                }else low = mid+1;
            }else{
                if(nums[mid] <= target && target <= nums[high]){
                    low = mid+1;
                }else high = mid-1;
            }
        }
        return 0;
    }
};
```
