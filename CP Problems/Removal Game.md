---
tags:
  - competitive-programming
  - dynamic-programming
  - game-theory
  - c++
problem: CSES Removal Game
link: https://cses.fi/problemset/task/1084 (or equivalent)
---

# Removal Game - Optimal Tabulation Solution

## Core Insight & Game Theory Reduction
In a two-player zero-sum game where both players play optimally to maximize their own absolute or relative scores, tracking an explicit `turn` boolean in memoization is redundant and hazardous (due to state collisions where the same subarray $(i, j)$ is reached at different turns).

Instead, we can redefine the state definition:
> **`dp[i][j]`** = The **maximum score** the *current player* can guarantee from the subarray range $[i, j]$.

### State Transition
When the current player considers the subarray $[i, j]$:
1. If they pick the left element $x[i]$, they get $x[i]$ plus whatever score the opponent **does not** get from the remaining range $[i+1, j]$. 
2. The maximum score the opponent can get from $[i+1, j]$ is $\text{dp}[i+1][j]$. 
3. Therefore, the score left for the current player is:
   $$\text{Sum}(i+1, j) - \text{dp}[i+1][j]$$

Using prefix sums for $O(1)$ range sum queries, the recurrence relation becomes:
$$\text{dp}[i][j] = \max \Big( x[i] + (\text{get\_sum}(i+1, j) - \text{dp}[i+1][j]), \; x[j] + (\text{get\_sum}(i, j-1) - \text{dp}[i][j-1]) \Big)$$

---

## C++ Implementation (Bottom-Up Tabulation)

```cpp
/* Author: lolzxii */
#include <bits/stdc++.h>
using namespace std;

#define fastio ios_base::sync_with_stdio(false); cin.tie(NULL);
#define int long long

const int MAXN = 5005;
int dp[MAXN][MAXN];
int pref[MAXN];

int get_sum(int l, int r) {
    return pref[r + 1] - pref[l];
}

void solve() {
    int n;
    cin >> n;
    vector<int> x(n);
    for (int i = 0; i < n; i++) {
        cin >> x[i];
    }

    // Compute prefix sums for O(1) range sum queries
    pref[0] = 0;
    for (int i = 0; i < n; i++) {
        pref[i + 1] = pref[i] + x[i];
    }

    // Base cases: subsegments of length 1
    for (int i = 0; i < n; i++) {
        dp[i][i] = x[i];
    }

    // Iterate by length of the subarray
    for (int len = 2; len <= n; len++) {
        for (int i = 0; i <= n - len; i++) {
            int j = i + len - 1;
            int choose_left = x[i] + (get_sum(i + 1, j) - dp[i + 1][j]);
            int choose_right = x[j] + (get_sum(i, j - 1) - dp[i][j - 1]);
            dp[i][j] = max(choose_left, choose_right);
        }
    }

    cout << dp[0][n - 1] << "\n";
}

int32_t main() {
    fastio;
    int tt = 1;
    while (tt--) {
        solve();
    }
    return 0;
}
```


# Another Solution

The game is a kind of zero-sum game, as any number chosen by one player is an equivalent loss to the other. To make the game fully symmetric, let us define the score of the player making the next move as the sum of elements chosen by them minus the the sum of elements chosen by the other player.

In this variation there is no need to keep count of the players' scores separately. The current player always tries to maximize the score, and when moving to the next player, the total score is negated, which the other player then also tries to maximize.

For an optimal strategy, the current player should choose the move which maximizes the score that can be achieved by the end of the game regardless of the other player's moves. This approach is generally called minimax. Dynamic programming is a natural way to implement it, because the worst case scores that each move lead to can be computed beforehand as smaller subproblems.

Define the function $\mathrm{score}(l, r)$ as the maximum score the first player can achieve, when the game is played on the list $x_l, x_{l+1}, \dots, x_r$​.

After one move, the game reduces to an equivalent one with either the left or right number removed, and some difference in the score. The score of the smaller game is negated as the roles are reversed.

$$\mathrm{score}(l, r) = \max(x_l - \mathrm{score}(l+1, r), x_r - \mathrm{score}(l, r-1))$$

In the base case, when l = r, the first player has to choose the only number.

$\mathrm{score}(l, l) = x_l​$

A suitable order for computing these scores with dynamic programming is in increasing order of length, or r−l+1. A one-dimensional DP array is enough since the recursion only refers to subproblems that have the previous length.

Finally, we must convert the obtained score back into the form required by the problem statement: the score of the first player. Say a,b are the scores of the first and second player, respectively. The result we have obtained is r=a−b. We also know the total sum of all numbers in the list, $\mathrm{sum} = a + b$. Adding these two values together, we get

$r + \mathrm{sum} = (a - b) + (a + b) = 2a$

This is then divided by two to get the desired answer.

The time complexity of this solution is $O(n^2)$because each value of the $\mathrm{score}$ function is computed in constant time.

```cpp
#include <iostream>
using namespace std;
using ll = long long;

const int N = 5000;
int x[N];
ll score[N];

int main() {
    int n;
    cin >> n;

    ll sum = 0;
    for (int i = 0; i < n; ++i) {
        cin >> x[i];
        score[i] = x[i];
        sum += x[i];
    }

    for (int len = 2; len <= n; ++len) {
        for (int l = 0; l + len <= n; ++l) {
            int r = l + len - 1;
            score[l] = max(x[l] - score[l + 1], x[r] - score[l]);
        }
    }

    cout << (sum + score[0]) / 2 << endl;
}
```