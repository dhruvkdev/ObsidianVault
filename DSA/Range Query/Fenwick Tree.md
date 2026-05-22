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



# [[Binary Lifting in Fenwick Tree.]]

