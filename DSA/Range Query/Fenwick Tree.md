A Fenwick Tree (a.k.a. Binary Indexed Tree, or BIT) is a fairly common data structure. BITs are used to efficiently answer certain types of range queries, on ranges from a root to some distant node. They also allow quick updates on individual data points.

It can be used to perform various queries like:
- Range Sum
- Range Max Query
- Range Min Query 
- Range XOR

## IDEA
We want that on every point update, we don't have to update the whole prefix array, so we break the prefix array in the powers of 2, and this helps the update to be performed in $O(log\space n)$.

### Query Logic

```
int query(int id){
	// id must be 1-indexed.
	int ans = 0;
	while(id > 0){
		ans += bit[id];
		id -= (id & -id);
	}
}
```
This code removes the LSB (lowest set bit) every time and we can pick the answer from the correct range everytime.

```
id -= (id & -id);
```
This line in particular, removes the LSB from the current number.


### Update Logic

```
void update(int id, int val){
	//id must be 1-indexed.
	while(id <= n){
		bit[id] += val;
		id += (id & -id);
	}
}
```
This updates the value of the current to every index that it can contribute to.


## Complete Code

```
class fenwickTree{
public:
    int n;
    vector<int>bits;
    fenwickTree(int n){
        this->n = n;
        bits.assign(n+1, 0);
    }
    int query(int id){
	    //id must be 1-indexed.
        int ans = 0;
        while(id > 0){
            ans += bits[id];
            id -= (id & -id);
        }
        return ans;
    }
    void update(int id, int val){
	    //id must be 1-indexed.
        while(id <= n){
            bits[id] += val;
            id += (id & -id);
        }
    }
};
```



## QUESTIONS

### 1). Counting Inversions

![[Pasted image 20260522130934.png]]

For every number, we can look above the current number and sum it up, to get the correct answer each time.

For getting the answer each time, we'll call the answer for max value (query(7)), and then id (query(5)). This will give us  the no. of set bits ahead of 5, which is exactly what we want.


### 2). Find $K^{th}$ tallest

![[Pasted image 20260522131642.png]]

#### Idea 1.
We can use $Binary \space Search$ to find check if we are in the correct range, and then use fenwick tree to verify, if we are at the correct index or not. 
- Time Complexity = $O(log^2 \space (n))$
- Space Complexity = $O(n)$

#### Idea 2.

Making the Fenwick Tree.

![[Pasted image 20260522132650.png]]

![[Pasted image 20260522132739.png]]


![[Pasted image 20260522132809.png]]



Final BIT:

![[Pasted image 20260522132858.png]]

Let's say we are looking for 121.
Now firstly, I'll look at bit 10000 = 123, now, I'll look at bit 1000 = 123,
bit 100 = 120 ( < 121 ), So, I'll retain this Bit and now search for 121-120 = 1.
bit 110 = 3,
bit 101 = 1. 

- Time Complexity = $O( log \space n)$  => Due to Binary Walking.
- Space Complexity = $O(n)$



# Backward BIT (Range Update, Point Query)

- Range Update (a, b) {inclusive}

arr => 1 2 4 3 2 4
Now, we want to update the range from index 2 to index 4 by 1 (0-indexed)
We, can place 1 at the start of range "a", and place -1 after the range ends "b+1"

![[Pasted image 20260522134656.png]]



# The O.G. Binary Lifting Technique to find the $K^{th}$ Smallest in $O(log(n))$.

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

- kth smallest element
- kth active position
- kth free slot
- order statistic query
# Key Observation

Normal binary search:

```
while(l < r){    mid = (l+r)/2;    if(query(mid) >= k) r = mid;    else l = mid+1;}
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

