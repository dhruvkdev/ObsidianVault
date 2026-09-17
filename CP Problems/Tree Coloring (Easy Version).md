[Codeforces](https://codeforces.com/problemset/problem/2183/D1)
![[Pasted image 20260917112605.png]]

### What was I thinking wrong?
I thought of this problem as if, for every node, we have the option to plug that node with the nodes with depth = current depth -2, and current depth - 1 but excluding its parent, I checked if for number of children of node u, the cnt(d(u) - 1) + cnt(d(u)) - 1 is greater than or equal to the number of children of this node or not, if not, then we'll have to add the number of ways. 

The issue with this approach is that we cannot guarantee that the number of valid nodes  = number of ways to plug this node, because they earlier node may be always plugged with some other node, and hence that is not the correct idea. This will result in lesser or equal ways.

## Correct Idea
Suppose the number of points at depth i is ti. First, points at the same depth cannot be colored simultaneously, so the lower bound for the answer is maxti.

However, note that if points in layer x share a common parent, they and their parent also cannot be colored simultaneously. Thus, the answer must also be compared with max(tx+1).

We claim this is the answer. Proof follows from the constructive proof in D2.

```cpp
void solve() {
    int n;
    cin>>n;
    vector<vector<int>> g(n + 1);
    for(int i = 1; i < n; i++){
        int x, y;
        cin>>x>>y;
        g[x].pb(y);
        g[y].pb(x);
    }
    vector<int> d(n + 1, 0), ch(n+1, 0);
    map<int, int> cnt;
    auto dfs = [&](const auto& self, int u, int p) -> void{
        d[u] = d[p] + 1;
        cnt[d[u]]++;
        for(auto& v: g[u]){
            if(v == p)continue;
            ch[u]++;
            self(self, v, u);
        }
    };
    dfs(dfs, 1, 0);
    // cout<<d<<"\n";
    int ans = 0;
    for(auto& [x, y]: cnt)chmax(ans, y);
    for(auto& x: ch)chmax(ans, x + 1);
    cout<<ans<<"\n";
}
```
