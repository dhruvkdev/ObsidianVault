[Recommended Video Material](https://www.youtube.com/watch?v=SPvdnB4vBQ0)

It is better than [[Fenwick Tree]] as Fenwick Tree can be used only if operation invertible, i.e. no min/max arbitary. 
Segment Tree is super flexible for all Range Query operations.

We can do Range Queries with Update. (Update & Query is not dependent on each other.)

#### Any Associative Operation can be used with Segment Tree
(A+(B+C)) = ((A+B)+C)

#### In case of No overlap, we return the `Identity Element` of the Operation.


We can take a divide-and-conquer approach when it comes to array segments. We compute and store the sum of the elements of the whole array, i.e. the sum of the segment  $a[0 \dots n-1]$ . We then split the array into two halves  $a[0 \dots (n-1)/2]$  and  $a[(n+1)/2 \dots n-1]$  and compute the sum of each halve and store them. Each of these two halves in turn are split in half, and so on until all segments reach size  $1$ .

We can view these segments as forming a binary tree: the root of this tree is the segment  $a[0 \dots n-1]$ , and each vertex (except leaf vertices) has exactly two child vertices. This is why the data structure is called "Segment Tree", even though in most implementations the tree is not constructed explicitly.

![[Pasted image 20260525214705.png]]

Now, for construction of the segment tree, we start at the bottom level (the leaf vertices) and assign them their respective values. On the basis of these values, we can compute the values of the previous level, using the `merge` function. And on the basis of those, we can compute the values of the previous, and repeat the procedure until we reach the root vertex.


### Sum Queries
In other words, the calculation of the query is a traversal of the tree, which spreads through all necessary branches of the tree, and uses the precomputed sum values of the segments in the tree.

Obviously we will start the traversal from the root vertex of the Segment Tree.

The procedure is illustrated in the following image. Again the array  $a = [1, 3, -2, 8, -7]$  is used, and here we want to compute the sum  $\sum_{i=2}^4 a[i]$ . The colored vertices will be visited, and we will use the precomputed values of the green vertices. This gives us the result  $-2 + 1 = -1$ .

### Update Queries (Point Update)
Now we want to modify a specific element in the array, let's say we want to do the assignment  $a[i] = x$ . And we have to rebuild the Segment Tree, such that it corresponds to the new, modified array.

This query is easier than the sum query. Each level of a Segment Tree forms a partition of the array. Therefore an element  $a[i]$  only contributes to one segment from each level. Thus only  $O(\log n)$  vertices need to be updated.


## IMPLEMENTATION

With 1-indexing, conveniently the left child of a vertex at index  $i$  is stored at index  $2i$ , and the right one at index  $2i + 1$ . Equivalently, the parent of a vertex at index  $i$  is stored at  $i/2$  (integer division).

We need to make the array of size $4n$.

```cpp[]
class SegTree{
    int n;
    vector<int>t;
    public:
    SegTree(int n){
        this->n = n;
        t.assign(4*n, 0);
    }
    void build(vector<int>& a, int v, int tl, int tr){
        if(tl == tr){
            t[v] = a[tl];
            return;
        }
        int tm = tl + (tr - tl)/2;
        build(a, 2*v, tl, tm);
        build(a, 2*v+1, tm+1, tr);
        t[v] = t[2*v] + t[2*v + 1];
    }
    int query(int v, int tl, int tr, int l, int r){
        if(l > tr || r < tl)return 0; // Return the identity value.
        if(l <= tl && r >= tr)return t[v];
        int tm = tl + (tr - tl)/2;
        int ans = 0;
        ans += query(2*v, tl, tm, l, r);
        ans += query(2*v + 1, tm+1, tr, l, r);
        return ans;
    }
    void update(int v, int tl, int tr, int id, int val){
        if(id > tr || id < tl)return;
        if(tl == id && tr == id){
            t[v] = val;
            return;
        }
        int tm = tl + (tr - tl)/2;
        update(2*v, tl, tm, id, val);
        update(2*v + 1, tm+1, tr, id, val);
        t[v] = t[2*v] + t[2*v+1];
    }
    void build(vector<int>& a){
        build(a, 1, 0, n-1);
    }
    int query(int l, int r){
        return query(1, 0, n-1, l, r);
    }
    void update(int id, int val){
        update(1, 0, n-1, id, val);
    }
};
```


## Lazy Propagation

All problems in the above sections discussed modification queries that only affected a single element of the array each. However the Segment Tree allows applying modification queries to an entire segment of contiguous elements, and perform the query in the same time  $O(\log n)$ .
#### Addition on segments[¶](https://cp-algorithms.com/data_structures/segment_tree.html#addition-on-segments "Permanent link")

We begin by considering problems of the simplest form: the modification query should add a number  $x$  to all numbers in the segment  $a[l \dots r]$ . The second query, that we are supposed to answer, asked simply for the value of  $a[i]$ .

To make the addition query efficient, we store at each vertex in the Segment Tree how many we should add to all numbers in the corresponding segment. For example, if the query "add 3 to the whole array  $a[0 \dots n-1]$ " comes, then we place the number 3 in the root of the tree. In general we have to place this number to multiple segments, which form a partition of the query segment. Thus we don't have to change all  $O(n)$  values, but only  $O(\log n)$  many.

If now there comes a query that asks the current value of a particular array entry, it is enough to go down the tree and add up all values found along the way.

```cpp[]
class SegTree{
    int n;
    vector<int> t;
    vector<bool>lazy;
    vector<int>unpropUpd;
public:
    SegTree(int n){
        this->n = n;
        t.assign(4*n, 0);
        lazy.assign(4*n, 0);
        unpropUpd.assign(4*n, 0);
    }
    void build(vector<int>& a, int v, int tl, int tr){
        if(tl == tr){
            t[v] = a[tl];
            return;
        }
        int tm = tl + (tr - tl)/2;
        build(a, 2*v, tl, tm);
        build(a, 2*v+1, tm+1, tr);
        t[v] = t[2*v] + t[2*v+1];
    }
    void apply(int v, int tl, int tr, int val){
        if(tl != tr){
            lazy[v] = true;
            unpropUpd[v] += val;
        }
        t[v] += (tr-tl+1)*val;
    }
    void pushDown(int v, int tl, int tr){
        if(!lazy[v])return;
        lazy[v] = false;
        int tm = tl + (tr - tl)/2;
        apply(2*v, tl, tm, unpropUpd[v]);
        apply(2*v+1, tm+1, tr, unpropUpd[v]);
        unpropUpd[v] = 0;
    }
    int query(int v, int tl, int tr, int l, int r){
        if(l > tr || r < tl)return 0;
        if(l <= tl && r >= tr)return t[v];
        pushDown(v, tl, tr);
        int tm = tl + (tr - tl)/2;
        int ans = 0;
        ans += query(2*v, tl, tm, l, r);
        ans += query(2*v+1, tm+1, tr, l, r);
        return ans;
    }
    void update(int v, int tl, int tr, int l, int r, int val){
        if(l > tr || r < tl)return;
        if(l <= tl && r >= tr){
            apply(v, tl, tr, val);
            return;
        }
        pushDown(v, tl, tr);
        int tm = tl + (tr - tl)/2;
        update(2*v, tl, tm, l, r, val);
        update(2*v+1, tm+1, tr, l, r, val);
        t[v] = t[2*v] + t[2*v+1];
    }
    void build(vector<int>& a){
        build(a, 1, 0, n-1);
    }
    int query(int l, int r){
        return query(1, 0, n-1, l, r);
    }
    void update(int l, int r, int val){
        update(1, 0, n-1, l, r, val);
    }
};
```


## Generic Segment Tree

We can use C++ objects for making complex segment trees while keeping the original traversal ideas same and only changing how the data is represented in the vector.

```cpp[]
class Node{
public:
    int v = 0; //1. can be anything, It is the unit element of our Segment Tree
    Node(){};
    Node(int v){
        this->v = v; //2. Default value of v.
    }
    void merge(const Node& l, const Node& r){
        v = l.v + r.v; //3. Merge function -- Merge logic can change.
    }
};

class Update{
public:
    int v = 0; //4. Identity Transformation of the current operation.
    Update(){};
    Update(int v){
        this->v = v; //5. Update the constructor initialization.
    }
    void combine(const Update& otherUpdate, const int& tl, const int& tr){
        v += otherUpdate.v; //6. How is the other update combined (unpropUpd[val]).
    }
    void apply(Node& node, const int& tl, const int& tr) const{
        node.v += (tr-tl+1)*v; //7. Applying the update recieved on the Node.
        // += for update, and '=' for assignment.
    }
};

template<typename node, typename update>
class SegTree{
public:
    int n;
    vector<node> t;
    vector<bool> lazy;
    vector<update> unpropUpd;
    node identityElement;
    update identityTransformation;
    SegTree(){};
    SegTree(int n){
        this->n = n;
        t.resize(4*n);
        lazy.assign(4*n, 0);
        unpropUpd.resize(4*n);
        identityElement = Node();
        identityTransformation = Update();
    }
    void apply(const int& v, const int& tl, const int& tr, const update& upd){
        if(tl != tr){
            lazy[v] = true;
            unpropUpd[v].combine(upd, tl, tr);
        }
        upd.apply(t[v], tl, tr);
    }
    void pushdown(const int& v, const int& tl, const int& tr){
        if(!lazy[v])return;
        lazy[v] = 0;
        int tm = tl + (tr - tl)/2;
        apply(2*v, tl, tm, unpropUpd[v]);
        apply(2*v+1, tm+1, tr, unpropUpd[v]);
        unpropUpd[v] = identityTransformation;
    }
    template<typename T>
    void build(const vector<T>& a, const int& v, const int& tl, const int& tr){
        if(tl == tr){
            t[v] = a[tl];
            return;
        }
        int tm = tl + (tr - tl)/2;
        build(a, 2*v, tl, tm);
        build(a, 2*v+1, tm+1, tr);
        t[v].merge(t[2*v], t[2*v+1]);
    }
    node query(const int& v, const int& tl, const int& tr, const int& l, const int& r){
        if(l > tr || r < tl)return identityElement;
        if(l <= tl && r >= tr)return t[v];
        pushdown(v, tl, tr);
        int tm = tl + (tr - tl)/2;
        node left = query(2*v, tl, tm, l, r);
        node right = query(2*v+1, tm+1, tr, l, r);
        node ans;
        ans.merge(left, right);
        return ans;
    }
    void rangeUpdate(const int& v, const int& tl, const int& tr, const int& l, const int& r, const update& val){
        if(l > tr || r < tl)return;
        if(l <= tl && r >= tr){
            apply(v, tl, tr, val);
            return;
        }
        pushdown(v, tl, tr);
        int tm = tl + (tr - tl)/2;
        rangeUpdate(2*v, tl, tm, l, r, val);
        rangeUpdate(2*v+1, tm+1, tr, l, r, val);
        t[v].merge(t[2*v], t[2*v+1]);
    }
    //Overloaded functions.
    template<typename T>
    void build(const vector<T>& a){
        build(a, 1, 0, n-1);
    }
    node query(const int& l, const int& r){
        return query(1, 0, n-1, l, r);
    }
    void rangeUpdate(const int& l, const int& r, const update& val){
        rangeUpdate(1, 0, n-1, l, r, val);
    }
};
```
