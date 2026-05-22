We are trying to find `pos`, which is the position of lower bound of `v` in prefix sums array, where `v` is the value we are searching for. So, we initialise `pos = 0` and set each bit of `pos`, from most significant bit to least significant bit. Whenever a bit is set to 1, the value of `pos` increases (or lifts). While increasing or lifting `pos`, we make sure that prefix sum till `pos` should be less than `v`, for which we maintain the prefix `sum` and update it whenever we increase or lift `pos`.

```
int pos = 0;

for(int pw = highestPower; pw; pw >>= 1){
    if(pos + pw <= n && bit[pos + pw] < k){
        k -= bit[pos + pw];
        pos += pw;
    }
}

return pos + 1;
```
Binary lifting on a Fenwick tree finds the **largest index whose prefix sum is still less than k**, then returns the next index.


Given a Fenwick Tree storing frequencies:

```
idx:  1 2 3 4 5freq: 1 0 2 1 3
```

Find the smallest index `i` such that:

```
prefixSum(i) >= k
```

This is commonly called:

- ${k^{th}}$ smallest element
- ${k^{th}}$ active position
- ${k^{th}}$ free slot
- order statistic query
# Key Observation

Normal binary search:

```
while(l < r){
    mid = (l+r)/2;
    if(query(mid) >= k) r = mid;
    else l = mid+1;
}
```

takes:

```
O(log² n)
```

because every step calls a Fenwick query.

Binary lifting does it in:

```
O(log n)
```

by walking directly on Fenwick nodes.

# Core Invariant

Maintain:

```
pos = largest index known to have prefixSum(pos) < k
```

Initially:

```
pos = 0;
```

because:

```
prefixSum(0) = 0 < k
```

---

# Idea

Try to increase `pos` using powers of two:

```
2^20, 2^19, 2^18, ...
```

If moving by that amount still keeps:

```
prefixSum(newPos) < k
```

then take the jump.

Otherwise skip it.

This is identical in spirit to binary search:

```
Try largest jump.If valid → take it.Else → reject it.
```

# Fenwick Magic

Suppose:

```
next = pos + pw;
```

Instead of computing:

```
query(next)
```

we use Fenwick's stored partial sums:

```
bit[next]
```

which already represents the contribution of that block.

If:

```
bit[next] < k
```

then:

```
k -= bit[next];pos = next;
```

meaning:

> "We can skip this entire Fenwick block."


# Why return `pos + 1`?

At the end:

```
pos = largest index with prefixSum(pos) < original_k
```

The answer is:

```
smallest index with prefixSum(index) >= original_k
```

which is exactly:

```
pos + 1
```

---

# Mental Model

Binary lifting does **not** find the answer.

It finds:

```
the last bad position
```

Then returns:

```
the first good position
```

# Requirements

Works when frequencies are:

```
>= 0
```

Typically:

```
0/1 frequencies
```

for:

- ${k^{th}}$ active element
- ${k^{th}}$ free slot
- order statistics
- queue reconstruction
- dynamic rankings