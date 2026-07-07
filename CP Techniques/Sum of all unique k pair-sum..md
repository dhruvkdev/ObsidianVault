**Tags:** #combinatorics #dp #math #optimization
**Problem:** Given an array of $N$ elements, calculate the sum of the products of all possible subsets of size $K$, in $O(N \cdot K)$ time instead of $O(N^K)$.

For example, for $K=3$ on an array $S$:

$$Answer = \sum_{i < j < k} S_i \cdot S_j \cdot S_k$$

This is a very informal technique, there is no formal name of this technique or so. 

## Idea
Let's say we have the elements as: a, b, c. Now, we are having the new element d.
So, how can d contribute to the result. (We are looking for triplets product for now. k = 3)

with only a:
singles: a
doubles:
triplets:

with a, b:
singles: a, b
doubles: a*b
triplets:

with a,b,c:
singles: a, b, c
doubles: ab, ac, bc
triplets: a*b*c

with a,b,c,d:
singles: a, b, c, d
doubles: ab, ac, bc, ad, bd, gd
triplets: a*b*c

We can see a pattern, that is no. of new doubles can be found using previous multiplying singles and current alphabet, similarly, triplets can be found using previous pairs and current alphabet. 

So, we can keep track of the sum of prev singles, doubles and trips, and finally return trips.

### The State Transition (The $O(1)$ Trick)

Instead of nested loops, we iterate through the array exactly once, maintaining the running sums of products for all sizes up to $K$.

When a new element $x$ arrives, it can either:

1. Not be included in a subset of size $k$ (which leaves us with our existing $k$-sized subsets).
    
2. Be included as the $k$-th element, multiplying against all existing subsets of size $k-1$.
    

**The general recurrence relation:**

$$DP[k] = DP[k] + (x \cdot DP[k-1])$$

_(Where $DP[k]$ is the sum of products of all $k$-sized subsets seen so far)._

### C++ Implementation

> **Crucial Implementation Detail:** You **must** iterate backwards from $K$ down to 1. If you iterate forwards, you will accidentally use the newly updated $DP[k-1]$ to calculate $DP[k]$, meaning the current element $x$ could multiply against itself.

C++

```cpp[]
#include <vector>
#include <iostream>

using namespace std;

// Calculates sum of products of all k-sized subsets
long long calc_symmetric_polynomial(const vector<long long>& arr, int K) {
    // dp[i] stores the sum of products of subsets of size i
    vector<long long> dp(K + 1, 0);
    
    // Base case: There is exactly 1 way to choose an empty subset (product sum = 1)
    dp[0] = 1; 

    for (long long x : arr) {
        // Iterate BACKWARDS to prevent x from being reused in the same step
        for (int k = K; k >= 1; k--) {
            dp[k] = dp[k] + (x * dp[k - 1]);
            // If the problem requires modulo arithmetic, apply it here:
            // dp[k] = (dp[k] + (x * dp[k - 1]) % MOD) % MOD;
        }
    }

    return dp[K];
}
```

### The Intuition (The Bucket Analogy)

Imagine elements are incoming buckets of balls. You want to pick exactly 3 balls from 3 different buckets. You already know how many ways you can pick 1, 2, or 3 balls from the buckets seen _so far_.

When a new bucket with $x$ balls arrives:

- **To find new Triples (size 3):** Pair 1 ball from the new bucket with any existing valid Pair (size 2) from older buckets. -> `triples += x * pairs`
    
- **To find new Pairs (size 2):** Pair 1 ball from the new bucket with any existing Single ball (size 1) from older buckets. -> `pairs += x * sum`
    
- **To update Singles (size 1):** Add the $x$ new balls to the single pool. -> `sum += x`
    

### Mathematical Proof (Inductive Factoring)

Let $P_n$ be the sum of products of pairs for the first $n$ elements.

$$P_n = \sum_{1 \le i < j \le n} s_i s_j$$

We can isolate all terms that include the newly added element $s_n$:

$$P_n = \left( \sum_{1 \le i < j \le n-1} s_i s_j \right) + \left( \sum_{i=1}^{n-1} s_i s_n \right)$$

The first term is just the pairs from the previous step ($P_{n-1}$). In the second term, $s_n$ is a common factor, so we pull it out:

$$P_n = P_{n-1} + s_n \cdot \left( \sum_{i=1}^{n-1} s_i \right)$$

The expression inside the parentheses is the sum of all elements seen so far ($Sum_{n-1}$). Therefore:

$$P_n = P_{n-1} + s_n \cdot Sum_{n-1}$$

This exact factoring logic applies to subsets of any size $K$.

