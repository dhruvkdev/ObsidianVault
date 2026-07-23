[LeetCode](https://leetcode.com/problems/minimum-possible-integer-after-at-most-k-adjacent-swaps-on-digits/description/?envType=problem-list-v2&envId=binary-indexed-tree)
You are given a string `num` representing **the digits** of a very large integer and an integer `k`. You are allowed to swap any two adjacent digits of the integer **at most** `k` times.

Return _the minimum integer you can obtain also as a string_.

**Input:** num = "4321", k = 4
**Output:** "1342"
**Explanation:** The steps to obtain the minimum integer from 4321 with 4 adjacent swaps are shown.
4321 -> 3421 -> 3412 -> 3142 -> 1342

## Problem
It is very simple to see that just finding smallest number in the range of $k$ is not enough, we must also need to find it's index to find how much of swaps are needed to correctly place the current element to it's correct position.

My initial idea was to modify [[Fenwick Tree]] implemetation to store a 

```
vector<pair<int, int>>bits
```
 
 and store the index of digits along with the number of values in bits, but this obviously will not work as I can have more than 1 position for each digit, meaning duplicates are allowed.
 Although I may argue that I can store something like 
 ```
 vector<pair<vector<int>, int>> bits;
 ``` 
 This might not be a good idea as for any index, we would also need to find the minimum operation that we need to spend to place the digit on correct place, maybe something of sort 
 ```
 vector<pair<min_priority_queue, int>>bits;
 ```
This can be arguably used, but the same can be implemented beautifully decoupling the min priority queue and bits array completely.

## IDEA

We greedily take the smallest digit in the range of remaining `k` from the current index we are filling (start from 1st position) and swap it all the way left to the current index. We make sure that we have the right updated cost to take a digit by using BIT to store how many digits have been taken to the left of that digit. The actual cost of taking that digit to the current index is its position subtracted by how many digits have been taken to the left of this digit.

The remaining digits not taken is then put to the back of the answer string.

# Explanation of getting the actual cost of taking a digit and swapping it all the way to the current index:

When there are no swaps done, the cost of taking a digit and swapping it to the first position is its position (subtracted by 1). Say we take the digit in position `x` for the first index. When we move to the next index (2nd position), the cost for all digits in front of `x` (to the left) is still its position (since they were all shifted right during the swapping and their distance from the current index stays the same). However, all digits to the right of `x` will cost less (since the current index is closer by 1, but their positions have not changed).

This continues for the rest and the actual cost of taking a digit `x` to the current index is its position subtracted by how many digits to the left of `x` has been taken. We keep track of this efficiently using the [[Fenwick Tree]].

# Implementation:

In the code below, I first store the positions for each digit in priority queues (Can be done in a vector and sorted after as well).

Then, while I am still taking digits (`ctr < n`) and I still have remaining swaps (`k > 0`), I will look for the smallest affordable digit by looking at each priority queue for each digit, then if the furthest left untaken digit's actual cost is affordable, I will take it and update the Fenwick tree.

The last sorting using `resort` empties out the priority queues since they are filled with digits that have not been taken and I will append them to the string according to their positions since their ordering stays the same throughout all the swapping.

## CODE

```cpp[]
class FenwickTree{
    int n;
    vector<int>bits;
    public:
    FenwickTree(int n){
        this->n = n;
        bits.assign(n+1, 0);
    }
    void update(int id, int val){
        id++;
        while(id <= n){
            bits[id] += val;
            id += (id & -id);
        }
    }
    int query(int id){
        id++;
        int ans = 0;
        while(id > 0){
            ans += bits[id];
            id -= (id & -id);
        }
        return ans;
    }
};
class Solution {    
public:
    string minInteger(string num, int k) {
        int n = num.length();
        FenwickTree* fw = new FenwickTree(n+1);
        vector<pair<int, int>> left;
        priority_queue<int, vector<int>, greater<int>> idx[10];
        string ans = "";
        for(int i=0; i<n; i++){
            idx[num[i]-'0'].push(i);
        }
        int ctr = 0;
        while(ctr < n && k > 0){
            for(int i=0; i<10; i++){
                if(idx[i].empty())continue;
                int top = idx[i].top();
                int alr = fw->query(top-1);
                int act = top - alr;
                if(act <= k){
                    idx[i].pop();
                    ans += i+'0';
                    k -= act;
                    fw->update(top, 1);
                    break;
                }
            }
            ctr++;
        }
        left.reserve(n);
        for(int i=0; i<10; i++){
            while(!idx[i].empty()){
                left.push_back({idx[i].top(), i});
                idx[i].pop();
            }
        }
        sort(left.begin(), left.end());
        for(auto& [p, q]: left)ans += q+'0';
        // cout<<ans<<"\n";
        return ans;
    }
};
```
