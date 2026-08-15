[CF Blog](https://codeforces.com/blog/entry/92130)
> [!summary] Core idea  
> **Minimum adjacent swaps needed to sort an array = number of inversions.**

## 1. Inversion

A pair `(i, j)` is an inversion if:

```text
i < j and a[i] > a[j]
```

Example:

```text
[3, 1, 2]
```

Inversions:

```text
(3,1), (3,2) → 2
```

So sorting requires **2 adjacent swaps**.

---

## 2. Why?

An adjacent swap changes the relative order of only two elements.

Therefore, the inversion count changes by exactly:

```text
+1 or -1
```

To sort an array, we must reduce the inversion count to `0`.

So if there are `k` inversions:

```text
minimum swaps ≥ k
```

And whenever the array isn't sorted, we can swap an adjacent inverted pair, reducing the count by `1`.

Hence:

```text
minimum adjacent swaps = inversions
```

---

## 3. Count Inversions in O(n log n)

For every `a[j]`, count previous elements greater than it:

```text
number of i < j such that a[i] > a[j]
```

Use a **Fenwick Tree (BIT)** storing frequencies.

```cpp
long long ans = 0;

for (int x : a) {
    ans += bit.sum(n) - bit.sum(x);
    bit.add(x, 1);
}
```

Complexity:

```text
O(n log n)
```

For arbitrary/large values, use **coordinate compression** first.

---

## 4. Transform A → B

If all elements are distinct:

1. Store the position of every value in `B`.
2. Replace every `A[i]` with its position in `B`.
3. Count inversions.

Example:

```text
A = [3, 1, 2]
B = [1, 2, 3]
```

Map values to their positions in `B`:

```text
A → [3, 1, 2]
```

The inversion count is `2`, so the answer is `2`.

### Pattern

```text
A
↓
map values → target positions
↓
permutation
↓
count inversions
```

---

## 5. Inverse Permutation

For a permutation `a`:

```text
a⁻¹[x] = position of x in a
```

Important property:

```text
inversions(a) = inversions(a⁻¹)
```

Sometimes working with positions instead of values makes a problem much easier.

---

## 6. Recognition Pattern

When a problem mentions:

- adjacent swaps
- minimum swaps
- rearranging a sequence
- transforming `A → B`
- relative ordering

Think:

```text
Adjacent swaps
      ↓
Relative order
      ↓
Inversions
      ↓
Fenwick Tree
```

> [!tip] Key takeaway  
> **When you see adjacent swaps, immediately ask whether the problem can be reduced to counting inversions.**