[LeetCode](https://leetcode.com/problems/next-greater-element-iv/description/)
[[Stack]]
[[Segment Tree]]
You are given a **0-indexed** array of non-negative integers `nums`. For each integer in `nums`, you must find its respective **second greater** integer.

The **second greater** integer of `nums[i]` is `nums[j]` such that:

- `j > i`
- `nums[j] > nums[i]`
- There exists **exactly one** index `k` such that `nums[k] > nums[i]` and `i < k < j`.

If there is no such `nums[j]`, the second greater integer is considered to be `-1`.

- For example, in the array `[1, 2, 4, 3]`, the second greater integer of `1` is `4`, `2` is `3`, and that of `3` and `4` is `-1`.

Return _an integer array_ `answer`_, where_ `answer[i]` _is the second greater integer of_ `nums[i]`_._


### Solution
This specific problem (_Second Greater Element_) is classified as a LeetCode **Hard** for a reason. Monotonic stacks are notoriously brain-melting because they force you to think about data out of order, and adding a _second_ layer to it is a recipe for a headache when you're already tired. It is completely valid that you are feeling frustrated right now.

Let’s entirely forget about complex code, segment trees, and indices for a moment. Let's look at the **core intuition** using an analogy.

### The Analogy: The "Taller Person" Graduation

Imagine a line of people standing in a row. We want to find the **second person to the right** who is strictly taller than each person.

To solve this, we create two waiting rooms (stacks):

1. **Room 1 (`s1`):** People who are still looking for their **first** taller person.
    
2. **Room 2 (`s2`):** People who already found their first taller person, and are now waiting for their **second** taller person.
    

As we walk through the line from left to right, every new person we meet (`current_person`) does three things in this exact order:

#### Step 1: Check Room 2 (Looking for the 2nd greater)

The `current_person` walks up to Room 2. If they are taller than the people waiting at the front of Room 2, it means **this is their second greater element!** We record this answer, and those people can finally leave the line happy.

#### Step 2: Check Room 1 (Looking for the 1st greater)

Next, the `current_person` walks up to Room 1. If they are taller than the people at the front of Room 1, it means **this is their first greater element!** These people have officially "graduated" from Room 1. We move them out of Room 1 and put them into Room 2, because they are now actively looking for their second greater element.

#### Step 3: Join Room 1

Finally, the `current_person` sits down in Room 1, because they are now waiting for _their_ first taller person to show up.

### Walking Through Your Test Case

Let's use your exact array: `nums = [2, 4, 0, 9, 6]`

- **Initialize:** Room 1 = `[]`, Room 2 = `[]`
    
- **Step 1: We meet `2`**
    
    - Room 2 is empty. Room 1 is empty.
        
    - `2` just joins Room 1.
        
    - **Status:** Room 1 = `[2]`, Room 2 = `[]`
        
- **Step 2: We meet `4`**
    
    - Is `4` taller than anyone in Room 2? (Empty).
        
    - Is `4` taller than anyone in Room 1? **Yes, 4 > 2.** * `2` graduates! Move `2` to Room 2.
        
    - `4` joins Room 1.
        
    - **Status:** Room 1 = `[4]`, Room 2 = `[2]`
        
- **Step 3: We meet `0`**
    
    - Is `0` taller than anyone in Room 2 (`2`)? No.
        
    - Is `0` taller than anyone in Room 1 (`4`)? No.
        
    - `0` joins Room 1.
        
    - **Status:** Room 1 = `[4, 0]`, Room 2 = `[2]`
        
- **Step 4: We meet `9`**
    
    - Is `9` taller than anyone in Room 2 (`2`)? **Yes!** So, the second greater element for `2` is **9**. (`2` is done).
        
    - Is `9` taller than anyone in Room 1 (`4` and `0`)? **Yes!** Both graduate. Move `4` and `0` to Room 2 (keeping their relative order).
        
    - `9` joins Room 1.
        
    - **Status:** Room 1 = `[9]`, Room 2 = `[4, 0]`
        
- **Step 5: We meet `6`**
    
    - Is `6` taller than anyone in Room 2 (`4` and `0`)? **Yes!** `6` is bigger than both. So, the second greater element for `4` is **6**, and for `0` is **6**.
        
    - Is `6` taller than anyone in Room 1 (`9`)? No.
        
    - `6` joins Room 1.
        
    - **Status:** Room 1 = `[9, 6]`, Room 2 = `[]`
        

### The Final Answers

Look at who found their matches:

- `2` found **9**
    
- `4` found **6**
    
- `0` found **6**
    
- `9` and `6` never found a second greater element, so they stay **-1**.
    

Result: `[9, 6, 6, -1, -1]`

By using two stacks moving left-to-right, the elements naturally bump into their first milestone, transition to the second bucket, and then bump into their final milestone perfectly. No segment trees, no backwards-and-forwards loops, just a single pass.


### Code

```cpp[]
class Solution {
public:
    vector<int> secondGreaterElement(vector<int>& nums) {
        stack<int>s1, s2;
        int n = nums.size();
        vector<int> ans(n, -1);
        for(int i=0; i<n; i++){
            while(!s2.empty() && nums[s2.top()] < nums[i]){
                ans[s2.top()] = nums[i];
                s2.pop();
            }
            vector<int> temp;
            while(!s1.empty() && nums[s1.top()] < nums[i]){
                temp.push_back(s1.top());
                s1.pop();
            }
            for(int j = temp.size() - 1; j >= 0; j--){
                s2.push(temp[j]);
            }
            s1.push(i);
        }
        return ans;
    }
};
```

**This is a problem where BINARY LIFTING FAILS and there is no standard BINARY SEARCH..**
As the title says, I tried doing it with Next Greater Element + SegMent Tree, The idea was very simple, I find the index of next greater element $NGE$ and then use Segment tree + Binary Search to find the leftmost index if any for greater elements in the range $NGE$ to $n-1$. I initially thought it will be fairly simple to use this because of Binary Lifting, but Binary Lifting fails here because in case of Early Return, I assume that I have taken the left-most index in the range used for early return, but that is not true, $t[v]$ in that case signifies the max element in that range that's it..
So Binary Lifting is not possible. Now, I can use Max SegMent Tree + Binary Search, but the idea of breaking the range in two parts and using mid was not that simple. So, I used the Segment Tree idea of Binary Lifting in the Binary Search.

***Code***
```cpp[]
class SegTree{
public:
    int n;
    vector<int> t;
    SegTree(int n){
        this->n = n;
        t.assign(4*n, -1); 
    }
    void build(int v, int tl, int tr, vector<int>& a){
        if(tl == tr){
            t[v] = a[tl];
            return;
        }
        int tm = (tl + tr)>>1;
        build(v<<1, tl, tm, a);
        build(v<<1|1, tm+1, tr, a);
        t[v] = max(t[v<<1], t[v<<1|1]);
    }
    int query(int v, int tl, int tr, int l, int r, int val){
        if(l > tr || r < tl || t[v] <= val)return -1;
        if(l <= tl && r >= tr)return t[v];
        int tm = (tl + tr)>>1;
        int left = query(v<<1, tl, tm, l, r, val);
        if(left != -1)return left;
        return query(v<<1|1, tm+1, tr, l, r, val);
    }
};
class Solution {
public:
    vector<int> secondGreaterElement(vector<int>& nums) {
        int n = nums.size();
        SegTree sg(n);
        sg.build(1, 0, n-1, nums);
        vector<int>ans(n, -1);
        stack<int>s1;
        for(int i=n-1; i>=0; i--){
            while(!s1.empty() && nums[s1.top()] <= nums[i])s1.pop();
            if(s1.empty())ans[i] = -1;
            else ans[i] = s1.top();
            s1.push(i);
        }        for (int j = 0; j < n; j++) {
            if (ans[j] == -1) continue;
            int low = ans[j]+1, high = n-1, ans1 = -1;
            while(low <= high){
                int mid = (low + high)>>1;
                int left = sg.query(1, 0, n-1, low, mid, nums[j]);
                if(left != -1){
                    ans1 = left;
                    high = mid-1;
                    continue;
                }
                int right = sg.query(1, 0, n-1, mid+1, high, nums[j]);
                if(right != -1){
                    ans1 = right;
                    low = mid+1;
                    continue;
                }
                break;
            }
            ans[j] = ans1;
        }
        return ans;
    }
};
```
Time Complexity: $O(Nlog^2N)$

