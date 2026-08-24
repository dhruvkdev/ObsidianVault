---
tags:
  - binaryLifting
  - graph
link: "[Codeforces](https://codeforces.com/problemset/problem/519/E)"
time limit: 2 sec.
---
### E. A and B and Lecture Rooms

A and B are preparing themselves for programming contests.

The University where A and B study is a set of rooms connected by corridors. Overall, the University has _n_ rooms connected by _n_ - 1 corridors so that you can get from any room to any other one by moving along the corridors. The rooms are numbered from 1 to _n_.

Every day А and B write contests in some rooms of their university, and after each contest they gather together in the same room and discuss problems. A and B want the distance from the rooms where problems are discussed to the rooms where contests are written to be equal. The distance between two rooms is the number of edges on the shortest path between them.

As they write contests in new rooms every day, they asked you to help them find the number of possible rooms to discuss problems for each of the following _m_ days.

Input

The first line contains integer _n_ (1 ≤ _n_ ≤ 105) — the number of rooms in the University.

The next _n_ - 1 lines describe the corridors. The _i_-th of these lines (1 ≤ _i_ ≤ _n_ - 1) contains two integers _a__i_ and $b_i (1 ≤ a_i, b_i ≤ n)$, showing that the _i_-th corridor connects rooms _a__i_ and _b__i_.

The next line contains integer _m_ (1 ≤ _m_ ≤ 105) — the number of queries.

Next _m_ lines describe the queries. The _j_-th of these lines (1 ≤ _j_ ≤ _m_) contains two integers _x__j_ and _y__j_ (1 ≤ _x__j_, _y__j_ ≤ _n_) that means that on the _j_-th day A will write the contest in the room _x__j_, B will write in the room _y__j_.

Output

In the _i_-th (1 ≤ _i_ ≤ _m_) line print the number of rooms that are equidistant from the rooms where A and B write contest on the _i_-th day.


Input
4  
1 2  
2 3  
2 4  
2  
1 2  
1 3  

Output
0  
2  

![[Pasted image 20260824194114.png]]

It can be seen that only finding mid point is not sufficient to find the answer.
*All the branches and nodes from the midpoint also contributes to the answer.*

