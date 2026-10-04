Given a 2D array **matrix** that is row-wise sorted. The task is to find the median of the given matrix.
m-rows,
n-columns.

1 4 9
2 5 6
3 7 8

Median = 5.

## Brute Force:
Sort all: T.C. = O( (m*n) * log( m*n ) )
S.C. = O( mn )

## Optimal
The CORE is that we set the search space to [1, 1e9], and we check how many numbers are smaller than that of the mid, The Median will be the smallest of them which has at least (m*n)/2 elements smaller than that.
T.C. = O( log2(1e9) * n * log(m) )
S.C. = O(1)
