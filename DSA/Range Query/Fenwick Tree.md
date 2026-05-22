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



