## Problem Statement:
A tree with nodes N is given, and I have to print the count of the number of paths in the tree such that there is at least one common edge between these two paths for q queries.

### Solution Idea:
**1) Break the edges**
When we break the edges of the path, we get the K distinct components where K is the number of nodes in the path (a, b).
>[! Claim]
>Any two nodes of each of these K components of sizes S1, S2, ..., Sk will result in an invalid path, other than these paths, all the other paths are valid paths.

![[20260828_233504.jpg]]

$$Total \space invalid \space pairs = \sum_{i}{ \binom{S_i}{2}}$$
where $S_i$ is the size of each component.
$$ = \sum \frac{S_i \cdot (S_i - 1)}{2}$$
$$ = \frac{\sum S_i ^ 2 \space - \sum S_i}{2}$$
$$ = \frac{\sum{S_i ^ 2} \space - N}{2}$$
$$=> Valid = \binom{N}{2} - Invalid$$
$$ => Valid = \frac{N^2 - \sum {S_i ^2}}{2}$$
