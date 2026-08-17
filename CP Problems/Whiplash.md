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
If we choose index 2 and perform the operation, then we get $$(a_1 \oplus a_2), a_2, (a_3 \oplus a_2), (a_4 \oplus a_2)$$
Now, if I choose index 1, and perform the operation again, we get.
$$(a_1 \oplus a_2), a1, (a_3 \oplus a_1), (a_4 \oplus a_1)$$

Now, if we again choose index 1 and perform the operation again, we get,
$$a_2, a_1, a_3, a_4$$

Which means that we can swap any two numbers at any index in the original array, means that we can rearrange the array to get new `b` array for sure. Now, what if array `b` contains any element which is not in array `a`.

---

> [!summary] Core idea  
> For **even `n`**, every sequence of operations is equivalent, as a **multiset**, to either:
> 
> - doing nothing, or
>     
> - performing exactly **one operation** using some original value `a_i`.
>     
> 
> The XOR sums tell us exactly which value must be used:
> 
> `x = Sa ^ Sb`

---

## 1. Operation

Choose an index `i` and XOR every other element with `a[i]`:

```cpp
a[j] ^= a[i]; // j != i
```

`a[i]` itself stays unchanged.

For example:

```text
[a1, a2, a3, a4]

choose i = 2

→ [a1 ^ a2, a2, a3 ^ a2, a4 ^ a2]
```

---

## 2. Key Lemma — Multiple Operations Collapse to One

Let `T_i` mean "perform the operation using index `i`".

Consider two different indices `i != j`.

After `T_i`:

```text
i      → ai
j      → aj ^ ai
other  → ak ^ ai
```

Now apply `T_j`. The chosen value is `aj ^ ai`.

For index `i`:

```text
ai ^ (aj ^ ai)
= aj
```

For another index `k`:

```text
(ak ^ ai) ^ (aj ^ ai)
= ak ^ aj
```

So after `T_i` followed by `T_j`, we get:

```text
i      → aj
j      → aj ^ ai
other  → ak ^ aj
```

Compare this with performing only `T_j` initially:

```text
i      → ai ^ aj
j      → aj
other  → ak ^ aj
```

The two results differ only by swapping the values at `i` and `j`.

Therefore:

> [!important]  
> `T_i(T_j(a))` is a **permutation** of `T_j(a)`.

Since positions do not matter, the earlier operation can be removed.

Repeating this argument means **any sequence of operations reduces to either 0 or 1 effective operation**.

Hence only these states matter:

```text
a
```

or

```text
T_i(a)
```

for some original `a_i`.

---

## 3. We Can Permute the Array

Three operations can swap two elements:

```text
T_i(T_j(T_i(a)))
```

This swaps the values at `i` and `j` while leaving all other values unchanged.

Therefore:

> [!note]  
> We only care about the **multiset** of values, not their positions.

So comparing arrays can be done by sorting them.

---

## 4. XOR Sum After One Operation

Let

```text
Sa = a1 ^ a2 ^ ... ^ an
```

Suppose we perform an operation using `a_i`.

Every element except `a_i` is XORed with `a_i`.

There are `n - 1` such elements.

Because `n` is even:

```text
n - 1 is odd
```

Therefore `a_i` appears an odd number of times in the XOR.

So:

```text
S' = Sa ^ ai
```

### Why?

```text
S'
= Sa ^ ai ^ ai ^ ... ^ ai
             ↑
        n - 1 times
```

Pairs cancel:

```text
x ^ x = 0
```

and because `n - 1` is odd, one `ai` remains.

Thus:

```text
S' = Sa ^ ai
```

---

## 5. The `Sa ^ Sb` Trick

Suppose `b` is reachable after a non-zero number of operations.

From the collapse lemma, `b` must be equivalent to performing **one operation** using some original value `a_i`.

Therefore:

```text
Sb = Sa ^ ai
```

XOR both sides with `Sa`:

```text
Sa ^ Sb = Sa ^ Sa ^ ai
        = 0 ^ ai
        = ai
```

Hence:

```text
x = Sa ^ Sb
```

where `x` is exactly the value that must have been used for the effective operation.

> [!important]  
> `Sa ^ Sb` is **not a guess**.
> 
> It is forced by the XOR-sum equation.

---

# 6. Final Characterization

There are only two cases.

### Case 1 — `a` and `b` already have the same multiset

```text
sort(a) == sort(b)
```

Then:

```text
YES
```

because we can perform zero operations.

### Case 2 — At least one operation is needed

Compute:

```text
x = Sa ^ Sb
```

For `b` to be reachable:

1. `x` must exist in the original array.
    
2. Performing the operation using `x` must produce the same multiset as `b`.
    

So the algorithm is:

```text
Sa = XOR of a
Sb = XOR of b

if multiset(a) == multiset(b):
    YES
    continue

x = Sa ^ Sb

if x does not occur in a:
    NO
    continue

perform operation using x

if resulting multiset == multiset(b):
    YES
else:
    NO
```

---

## 7. Why Checking Only `x` Works

Suppose `b` is actually reachable.

Then:

```text
b ~ T_i(a)
```

for some original `a_i`.

Taking XOR sums:

```text
Sb = Sa ^ ai
```

Therefore:

```text
ai = Sa ^ Sb
   = x
```

So **every valid transformation must use `x`**.

Therefore:

- `x` not in `a` → impossible.
    
- `x` in `a` → simulate the operation using `x`.
    
- If the resulting multiset equals `b` → reachable.
    

This proves both directions.

---

# 8. Algorithm

```cpp
// Compute XOR sums
int Sa = 0, Sb = 0;

for (int v : a) Sa ^= v;
for (int v : b) Sb ^= v;

// Case 1: already equal as multisets
vector<int> sorted_a = a;
vector<int> sorted_b = b;

sort(sorted_a.begin(), sorted_a.end());
sort(sorted_b.begin(), sorted_b.end());

if (sorted_a == sorted_b) {
    cout << "YES\n";
    continue;
}

// Required effective operation value
int x = Sa ^ Sb;

// x must exist in original a
bool found = false;

for (int v : a) {
    if (v == x) {
        found = true;
        break;
    }
}

if (!found) {
    cout << "NO\n";
    continue;
}

// Perform operation using x
vector<int> result = a;

for (int i = 0; i < n; i++) {
    if (result[i] != x) {
        result[i] ^= x;
    }
}

// Compare multisets
sort(result.begin(), result.end());

cout << (result == sorted_b ? "YES\n" : "NO\n");
```

> [!note]  
> If `x` appears multiple times, any occurrence can be chosen.  
> The operation depends on the **value** `x`, not which equal-valued index is selected.

---

# 9. Complexity

For each test case:

|Operation|Complexity|
|---|--:|
|XOR sums|`O(n)`|
|Find `x`|`O(n)`|
|Simulate operation|`O(n)`|
|Sort|`O(n log n)`|

Overall:

```text
O(n log n)
```

With:

```text
Σn ≤ 2 × 10^5
```

this is easily fast enough.

---

# 10. Mental Model

> [!tip] Remember this  
> For **even `n`**, operations are essentially:
> 
> **"Choose one value `x` from the original array and XOR it into every other value."**
> 
> Multiple operations do not create a fundamentally new multiset.

So only consider:

```text
a
```

and

```text
T_x(a)
```

for some `x` already present in `a`.

The XOR sum identifies `x`:

```text
Sb = Sa ^ x
```

therefore:

```text
x = Sa ^ Sb
```

### One-line takeaway

```text
same multiset → YES

otherwise:
    x = XOR(a) ^ XOR(b)
    x must exist in a
    apply operation with x
    compare multisets
```

> [!abstract] Core formula  
> **`x = Sa ^ Sb`**
> 
> because **`Sb = Sa ^ x`** after the one effective operation.

