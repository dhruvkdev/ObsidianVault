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
 
 and store the index of digits along with the number of values in bits, but this obviously will not work as I can have more than 1 position for each digit, meaning  