[TUF+](https://takeuforward.org/plus/dsa/problems/number-of-distinct-islands?subject=dsa&approach=optimal)

You are given a 2D matrix grid of size N × M, where each cell contains either 0 or 1. Find the **number** of **distinct islands** where a group of connected 1s (horizontally or vertically) forms an island. Two islands are considered to be same if and only if one island is equal to another (not rotated or reflected).

Example 1

**Input:** grid = {[1, 1, 0, 0, 0], [1, 1, 0, 0, 0], [0, 0, 0, 1, 1],[0, 0, 0, 1, 1]}

**Output:** 1

**Explanation:**

![](https://static.takeuforward.org/content/ProblemSetter-uZ6QFTmg)

  
Same colored islands are equal. We have 2 equal islands, so we have only 1 distinct island.

Constraints

-   1 <= N, M <= 500
-   grid(i)(j) == 0 or 1

## Solution Idea:
