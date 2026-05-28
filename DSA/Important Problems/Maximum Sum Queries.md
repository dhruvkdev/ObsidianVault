[LeetCode](https://leetcode.com/problems/maximum-sum-queries/description/?envType=problem-list-v2&envId=binary-indexed-tree)

You are given two **0-indexed** integer arrays `nums1` and `nums2`, each of length `n`, and a **1-indexed 2D array** `queries` where `queries[i] = [xi, yi]`.

For the `ith` query, find the **maximum value** of `nums1[j] + nums2[j]` among all indices `j` `(0 <= j < n)`, where `nums1[j] >= xi` and `nums2[j] >= yi`, or **-1** if there is no `j` satisfying the constraints.

Return _an array_ `answer` _where_ `answer[i]` _is the answer to the_ `ith` _query._


## Idea
[Full Video Solution](https://www.youtube.com/watch?v=NoEtwEeLGNI)

The main idea is to firstly find the `dominator points` which are the points which dominates other points in their presence.

Once the `dominator points` are found, by using monotonically decreasing stacks. We can build an array such that the x-values are in sorted order and vice versa for y-values. We can then proceed to find the index of the search region using binary search and then finally use [[Segment Tree]] f