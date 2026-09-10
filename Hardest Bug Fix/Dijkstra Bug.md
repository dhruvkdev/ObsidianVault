This is a notoriously difficult bug, where a variable is changing it's value mid program mysteriously, even though I did not make any change to the variable. While debugging, I'm sure the issue is just that the variable's value mysteriously being changed mid program.


blah blah blah..

```cpp

```

### Earlier Code:

```cpp
how on earth is currWeight getting mutated??

class Solution{
public:
    vector<int> dijkstra(int V, vector<vector<int>> edges, int S) {
        vector<vector<pair<int, int>>> graph(V);
        for(auto& i: edges){
            if(i[0] == i[1])continue;
            // cout<<i[0]<<" "<<i[1]<<" "<<i[2]<<"\n";
            graph[i[0]].push_back({i[1], i[2]});
            graph[i[1]].push_back({i[0], i[2]});
        }
        for(int i=0; i<V; i++){
            cout<<i<<": ";
            for(auto& [x, w]: graph[i])cout<<"{"<<x<<","<<w<<"} ";
            cout<<"\n";
        }
        using pii = pair<int, int>;
        priority_queue<pii, vector<pii>, greater<pii>>pq;
        pq.push({0, S});
        const int inf = 1e9;
        vector<int>dis(V, inf);
        dis[S] = 0;
        while(!pq.empty()){
            auto& [currWeight, curr] = pq.top();
            cout<<curr<<" "<<currWeight<<"\n";
            pq.pop();
            for(auto& [child, childWeight]: graph[curr]){
                cout<<"currWeight: "<<currWeight<<"\n";
                if(dis[child] > currWeight + childWeight){
                    cout<<"currWeight: "<<currWeight<<"\n";
                    dis[child] = currWeight + childWeight;
                    cout<<"currWeight: "<<currWeight<<"\n";
                    cout<<"child: "<<child<<" "<<currWeight<<" "<<childWeight<<" "<<dis[child]<<"\n";
                    pq.push({dis[child], child});
                    cout<<"currWeight: "<<currWeight<<"\n";
                }
            }
        }
        for(auto& i: dis)if(i == inf){
            i = -1;
        }
        return dis;
    }
};
```

```txt
S
2
V
3
Edges
[[0, 1, 1], [0, 2, 6], [1, 2, 3]]
Wrong Answer
Your Output
6 9 0
Expected Output
4 3 0
Logs
0: {1,1} {2,6} 
1: {0,1} {2,3} 
2: {0,6} {1,3} 
2 0
currWeight: 0
currWeight: 0
currWeight: 0
child: 0 0 6 6
currWeight: 6
currWeight: 6
currWeight: 6
currWeight: 6
child: 1 6 3 9
currWeight: -1803190042
0 6
currWeight: 9
currWeight: 9
1 9
currWeight: 9
currWeight: 9


I am dying debugging this

```


If you look carefully that it is clear from this part of debugging that the only problem with this is that the variable's value is being changed.
```txt
currWeight: 0
currWeight: 0
currWeight: 0
child: 0 0 6 6
currWeight: 6
currWeight: 6
currWeight: 6
currWeight: 6
```

### Root Cause
The fundamental reason why this is happening is because of this line:
```cpp[]
auto& [currWeight, curr] = pq.top();
```

The bug is here:

```
auto& [currWeight, curr] = pq.top();
pq.pop();
```

`pq.top()`  returns a **reference to the element stored inside the priority queue**


By writing

```
auto& [currWeight, curr] = pq.top();
```

both `currWeight` and `curr` become **references** to that internal element.

Then you immediately do

```
pq.pop();
```

which destroys that element.

Now `currWeight` and `curr` are **dangling references**. Accessing them afterward is **undefined behavior**.

That's exactly why your log suddenly shows

```
currWeight: 6
...
currWeight: -1803190042
```

The memory that used to contain `{6, 0}` has already been freed/reused.

---

### Fix

Copy the pair before popping:

```
auto [currWeight, curr] = pq.top();   // no &
pq.pop();
```