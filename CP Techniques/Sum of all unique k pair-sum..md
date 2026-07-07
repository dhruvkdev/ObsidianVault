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



