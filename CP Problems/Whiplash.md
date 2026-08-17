---
tags:
  - observation
  - greedy
problem link: https://codeforces.com/contest/2254/problem/F
---
Yousef has given you an **even** integer `n` and two arrays `a` and `b`, both consisting of `n` non-negative integers.

### Operation

You can perform the following operation on array `a` any number of times, possibly zero:

1. Choose an index `i` (`1 ≤ i ≤ n`).
    
2. For every `j` such that `1 ≤ j ≤ n` and `j ≠ i`, replace:
    
    `a[j] = a[j] ⊕ a[i]`
    
    where `⊕` denotes the **bitwise XOR** operation.
    
3. The element `a[i]` remains unchanged.
    

### Task

Determine whether it is possible to transform array `a` into array `b` using a finite number of operations.

### Input

The first line contains an integer `t` (`1 ≤ t ≤ 10⁴`) — the number of test cases.

The description of the test cases follows.

For each test case:

#### First line

An **even** integer `n` (`2 ≤ n ≤ 2 × 10⁵`) — the length of the arrays.

#### Second line

`n` integers:

`a₁, a₂, …, aₙ`

where:

`0 ≤ aᵢ < 2³⁰`

##### Third line

`n` integers:

`b₁, b₂, …, bₙ`

where:

`0 ≤ bᵢ < 2³⁰`

It is guaranteed that the sum of `n` over all test cases does not exceed `2 × 10⁵`.

#### Output

For each test case, output:

- `YES` if array `a` can be transformed into array `b` using a finite number of operations.
    
- `NO` otherwise.
    

The answer can be printed in any case. For example, `yEs`, `yes`, `Yes`, and `YES` are all accepted.


## Observation
When we are given any array $$a_1, a_2, a_3, a_4$$
If we choose index 