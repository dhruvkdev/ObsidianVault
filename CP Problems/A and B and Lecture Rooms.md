---
tags:
  - binaryLifting
  - graph
link: "[Codeforces](https://codeforces.com/problemset/problem/519/E)"
time limit: 2 sec.
---
### E. A and B and Lecture Rooms

A and B are preparing themselves for programming contests.

The University where A and B study is a set of rooms connected by corridors. Overall, the University has _n_ rooms connected by _n_ - 1 corridors so that you can get from any room to any other one by moving along the corridors. The rooms are numbered from 1 to _n_.

Every day А and B write contests in some rooms of their university, and after each contest they gather together in the same room and discuss problems. A and B want the distance from the rooms where problems are discussed to the rooms where contests are written to be equal. The distance between two rooms is the number of edges on the shortest path between them.

As they write contests in new rooms every day, they asked you to help them find the number of possible rooms to discuss problems for each of the following _m_ days.

Input

The first line contains integer _n_ (1 ≤ _n_ ≤ 105) — the number of rooms in the University.

The next _n_ - 1 lines describe the corridors. The _i_-th of these lines (1 ≤ _i_ ≤ _n_ - 1) contains two integers _a__i_ and $b_i (1 ≤ a_i, b_i ≤ n)$, showing that the _i_-th corridor connects rooms _a__i_ and _b__i_.

The next line contains integer _m_ (1 ≤ _m_ ≤ 105) — the number of queries.

Next _m_ lines describe the queries. The _j_-th of these lines (1 ≤ _j_ ≤ _m_) contains two integers _x__j_ and _y__j_ (1 ≤ _x__j_, _y__j_ ≤ _n_) that means that on the _j_-th day A will write the contest in the room _x__j_, B will write in the room _y__j_.

Output

In the _i_-th (1 ≤ _i_ ≤ _m_) line print the number of rooms that are equidistant from the rooms where A and B write contest on the _i_-th day.


Input
4  
1 2  
2 3  
2 4  
2  
1 2  
1 3  

Output
0  
2  

![[Pasted image 20260824194114.png]]

It can be seen that only finding mid point is not sufficient to find the answer.
*All the branches and nodes from the midpoint also contributes to the answer.*

We can think of the solution as there can be only two possible configurations possible here.

1) V-shaped
2) Straight Line (a is the lca of b or vice versa).
In both the cases, we will have to find the mid point and count for number of branches. To count the number of the branches, we can take use of the total number of the children below it. And total extra nodes = nodes below that => nodes above that = n - (nodes below that), and we also want to exclude the children of the just below node. On calculation it comes out to be `ch[mid] - ch[low]`.

## Key Observation

For a query `(a, b)`, a valid room `v` must satisfy:

$$  
dist(v,a)=dist(v,b)  
$$

Let `lca = LCA(a,b)`.

- If `dist(a,b)` is **odd** → no midpoint → `0`.
    
- If `a == b` → every room works → `n`.
    

There are only two meaningful cases.

### 1. `dist(a, lca) == dist(b, lca)`

The midpoint is `lca`.

Remove the two edges going from `lca` towards `a` and `b`.

Everything else is equidistant:

```text
answer = n - size(subtree[next_a]) - size(subtree[next_b])
```

In the code, `ch[u]` is the number of nodes in the subtree of `u`, **excluding `u` itself**, so:

```cpp
n - (ch[a] + ch[b] + 2)
```

### 2. One side is longer

Suppose:

```text
dist(a, lca) > dist(b, lca)
```

The midpoint lies on the path `a -> lca`.

Let:

```text
mid = midpoint
low = node immediately before mid, towards a
```

All valid nodes are in the subtree of `mid`, except the subtree continuing towards `a`.

Therefore:

```cpp
answer = ch[mid] - ch[low]
```

Same logic if `b` is the longer side.

## Why "just find the midpoint" isn't enough

The midpoint itself is only **one** valid room.

Every branch going away from the `a-b` path from the midpoint is also equidistant from `a` and `b`.

So the answer is determined by **subtree sizes around the midpoint**, not just the midpoint itself.

## Data Structure

Use [[Binary Lifting]]:

- `up[u][j]` = `2^j`-th ancestor of `u`
    
- `d[u]` = depth
    
- `ch[u]` = number of descendants of `u` (excluding `u`)
    

This gives:

- LCA: `O(log n)`
    
- kth ancestor: `O(log n)`
    
- each query: `O(log n)`
    
- preprocessing: `O(n log n)`
    

Overall:

$$  
O((n+m)\log n)  
$$

### Cases

```text
a == b
    → n

dist(a,b) odd
    → 0

dist(a,lca) == dist(b,lca)
    → n - subtree(a-side) - subtree(b-side)

otherwise
    → subtree(mid) - subtree(node before mid)
```

```cpp
void solve() {
    int n;
    cin>>n;
    vector<vector<int>> g(n+1);
    for(int i=1; i<n; i++){
        int u, v;
        cin>>u>>v;
        g[u].pb(v);
        g[v].pb(u);
    }
    vector<vector<int>> up(n+1, vector<int>(21, 0));
    vector<int>d(n+1, 0);
    vector<int> ch(n+1, 0);
    auto dfs = [&](const auto& self, int u, int p)->void{
        d[u] = d[p] + 1;
        up[u][0] = p;
        for(auto& v: g[u]){
            if(v == p)continue;
            self(self, v, u);
        }
        ch[p] += ch[u] + 1;
    };
    dfs(dfs, 1, 0);
    for(int j = 1; j<21; j++){
        for(int i=1; i<=n; i++){
            if(up[i][j-1] != 0){
                up[i][j] = up[up[i][j-1]][j-1];
            }
        }
    }
    int m;
    cin>>m;
    while(m--){
        int a, b;
        cin>>a>>b;
        if(a == b){
            cout<<n<<"\n";
            continue;
        }
        int oa = a;
        int ob = b;
        if(d[a] > d[b]){
            int diff = d[a] - d[b];
            for(int i=20; i>=0; i--){
                if((diff >> i) & 1){
                    a = up[a][i];
                }
            }
        }else{
            int diff = d[b] - d[a];
            for(int i=20; i>=0; i--){
                if((diff >> i) & 1){
                    b = up[b][i];
                }
            }
        }
        for(int i=20; i>=0; i--){
            int u = up[a][i];
            int v = up[b][i];
            if(u == 0 || v == 0 || u == v)continue;
            a = u;
            b = v;
        }
        int lca = (a == b ? a : up[a][0]);
        int da = abs(d[lca] - d[oa]);
        int db = abs(d[lca] - d[ob]);
        if((da + db) & 1){
            cout<<0<<"\n";
        }else{
            if(da == db){
                cout<<n - (ch[a] + ch[b] + 2)<<"\n";
            }else{
                if(da > db){
                    int act = (da + db)>>1;
                    int mid = oa;
                    int less = act - 1;
                    int low = oa;
                    for(int i=20; i>=0; i--){
                        if((act >> i) & 1){
                            mid = up[mid][i];
                        }
                        if((less >> i) & 1){
                            low = up[low][i];
                        }
                    }
                    cout<<ch[mid] - ch[low]<<"\n";
                }else{
                    int act = (da + db)>>1;
                    int mid = ob;
                    int less = act - 1;
                    int low = ob;
                    for(int i=20; i>=0; i--){
                        if((act >> i) & 1){
                            mid = up[mid][i];
                        }
                        if((less >> i) & 1){
                            low = up[low][i];
                        }
                    }
                    cout<<ch[mid] - ch[low]<<"\n";
                }
            }
        }
    }
}

```
