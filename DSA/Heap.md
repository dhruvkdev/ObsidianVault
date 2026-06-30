Heap is a data structure which gives maximum/minimum in $O(1)$ time and takes $O(logN)$ time to re-adjust its elements.

### Some Important Terminologies
1) Complete Binary Tree - It is a type of [[Binary Tree]] where every non-leaf node has exactly two children.
2) Almost Complete Binary Tree - Every node apart from the last and second last level must have exactly 2 children, and the leaf nodes must be from the left to right.
Heaps are stored as `almost complete binary tree`.

#### Max Heap
The root node contains the maximum element in its subtree for all the subtree.

#### Min Heap
The root node contains the minimum element in its subtree for all the subtree.

- In order to store heap, we use arrays and not pointers as used in Trees generally.


## Important Formulas (0-based indexing)
1) Left Child = $2 \cdot idx + 1$
2) Right Child = $2 \cdot idx + 2$
3) $$Parent = \left\lfloor \frac{idx-1}{2} \right\rfloor$$
4) If $n$ is the total number of elements then:$$Index \space of \space leaf \space nodes =\left\lfloor \frac{n}{2} \right\rfloor \space to \space (n-1)$$

### An important thing to note while building a min-heap

I can do it in two ways, I can write the heapUp function, and call that for every leaf node, or I can write the heapDown function and call that for every internal node. Now, second solution is better.

#### Code1
```cpp[]
class Solution {
    void heapDown(vector<int>& nums, int idx){
        int smallest = idx;
        int left = (idx<<1)|1;
        int right = (idx<<1)+2;
        if(left < nums.size() && nums[left] < nums[smallest]){
            smallest = left;
        }
        if(right < nums.size() && nums[right] < nums[smallest]){
            smallest = right;
        }
        if(smallest != idx){
            swap(nums[idx], nums[smallest]);
            heapDown(nums, smallest);
        }
    }
    void heapUp(vector<int>& nums, int idx){
        int par = (idx-1)>>1;
        if(idx && nums[par] > nums[idx]){
            swap(nums[par], nums[idx]);
            heapUp(nums, par);
        }
    }
public:
    void buildMinHeap(vector<int> &nums) {
        int n = nums.size();
        for(int i= n>>1; i<n; i++){
            heapUp(nums, i);
        }
    }
};
```

#### Code2
```cpp[]
class Solution {
    void heapDown(vector<int>& nums, int idx){
        int smallest = idx;
        int left = (idx<<1)|1;
        int right = (idx<<1)+2;
        if(left < nums.size() && nums[left] < nums[smallest]){
            smallest = left;
        }
        if(right < nums.size() && nums[right] < nums[smallest]){
            smallest = right;
        }
        if(smallest != idx){
            swap(nums[idx], nums[smallest]);
            heapDown(nums, smallest);
        }
    }
    void heapUp(vector<int>& nums, int idx){
        int par = (idx-1)>>1;
        if(idx && nums[par] > nums[idx]){
            swap(nums[par], nums[idx]);
            heapUp(nums, par);
        }
    }
public:
    void buildMinHeap(vector<int> &nums) {
        int n = nums.size();
        for(int i= n>>1 -1; i>=0; i--){
            heapDown(nums, i);
        }
    }
};
```


#### Proof why Code 2 is better than Code1.
Code 2 takes O(N) time complexity while Code 1 takes O(N logN) time complexity.

# Method 1: Your approach (`heapUp` every leaf)

```
for(int i = n/2; i < n; i++)    heapUp(nums, i);
```

There are approximately

n2\frac n22n​

leaf nodes.

For each leaf, `heapUp` may travel all the way to the root.

The height of a heap is

Θ(log⁡n)\Theta(\log n)Θ(logn)

Therefore, each call costs at most

O(log⁡n)O(\log n)O(logn)

Total:

n2×O(log⁡n)=O(nlog⁡n)\frac n2 \times O(\log n) = O(n\log n)2n​×O(logn)=O(nlogn)

This proof is enough.

---

### A slightly tighter argument

Some leaves won't actually travel all the way up.

But we're proving an **upper bound**.

Worst case:

```
100      /     \    90       80   /  \     /  \ 70  60   50   40...
```

The smallest values are at the leaves.

Every leaf bubbles almost to the root.

So

Ω(nlog⁡n)\Omega(n\log n)Ω(nlogn)

operations actually occur.

Hence

O(nlog⁡n)\boxed{O(n\log n)}O(nlogn)​

---

# Method 2: Floyd's algorithm

```
for(int i=n/2-1;i>=0;i--)    heapDown(nums,i);
```

At first glance this also looks like

```
n/2 nodes×log n=O(n log n)
```

But **that reasoning is wrong** because **most nodes are nowhere near height log⁡n\log nlogn**.

---

## Key Observation

Only the root has height

log⁡n.\log n.logn.

Almost every node is very close to the leaves.


Height means distance **to the nearest leaf**.

```
height 0 : leavesheight 1 : parents of leavesheight 2 : grandparents...height h : root
```

---

## Number of nodes at each height

Suppose heap height is

H=log⁡n.H=\log n.H=logn.

Then

|Height|Maximum nodes|
|---|---|
|0|n/2n/2n/2|
|1|n/4n/4n/4|
|2|n/8n/8n/8|
|3|n/16n/16n/16|
|...|...|

In general,

nodes at height h≤n2h+1\text{nodes at height }h \le \frac{n}{2^{h+1}}nodes at height h≤2h+1n​

---

## Cost per node

A node of height hhh

can move down at most

hhh

levels.

Therefore total work is

∑h=0log⁡nn2h+1⋅h\sum_{h=0}^{\log n} \frac{n}{2^{h+1}} \cdot hh=0∑logn​2h+1n​⋅h

Factor out nnn:

=n∑h=0log⁡nh2h+1= n \sum_{h=0}^{\log n} \frac{h}{2^{h+1}}=nh=0∑logn​2h+1h​

Now the beautiful part.

---

## The series converges!

Consider

1/2+2/4+3/8+4/16+⋯1/2+2/4+3/8+4/16+\cdots1/2+2/4+3/8+4/16+⋯

Compute a few terms.

```
0+1/4+2/8+3/16+4/32+5/64
```

Numerically,

```
0.25+0.25+0.1875+0.125+0.0781...
```

The sum approaches **2**.

In fact,

∑h=0∞h2h=2.\sum_{h=0}^{\infty}\frac{h}{2^h}=2.h=0∑∞​2hh​=2.

Therefore

$$
n \sum_{h=0}^{\log n} \frac{h}{2^{h+1}}
< n \sum_{h=0}^{\infty} \frac{h}{2^{h+1}}
= n.
$$

Hence

$$\boxed{O(n)}$$​