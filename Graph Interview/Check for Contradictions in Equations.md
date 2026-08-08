[TUF+](https://takeuforward.org/plus/dsa/problems/check-the-contradictions-in-equations?approach=optimal)
You are given a 2D array of strings equations and an array of real numbers values, where equations[i] = [Ai, Bi] and values[i] means that Ai / Bi = values[i].

Determine if there exists a contradiction in the equations. Return true if there is a contradiction, or false otherwise.

**Note :**
- When checking if two numbers are equal, check that their absolute difference is less than 10-5.
- The testcases are generated such that there are no cases targeting precision, i.e. using double is enough to solve the problem.

```txt
Example 1

**Input :** equations = [ ["a", "b"], ["c", "a"], ["a", "a"] ], values = [1.5, 2.0, 1.0]

**Output :** false

**Explanation :**

The given equations are: a / b = 1.5, c / a = 2.0, a / a = 1.0

There are no contradictions in the equations. One possible assignment to satisfy all equations is:

a = 3, b = 2 and c = 6.
```
