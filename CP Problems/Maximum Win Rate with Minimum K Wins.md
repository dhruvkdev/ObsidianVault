---
tags:
  - cp
  - binary-search-on-answer
  - two-pointers
  - prefix-sums
  - math
  - atcoder
date: 2026-08-12
difficulty: Hard
link: https://atcoder.jp/contests/abc469/tasks/abc469_e
---

## 📝 Problem Statement
Given a string $S$ of length $N$ consisting of `o` (wins) and `x` (losses), find the **maximum possible win rate** in a contiguous subsegment of games, subject to the constraint that the chosen subsegment must contain **at least $K$ wins**.

**Constraints:**
- $1 \le K \le N \le 10^6$

---

## ⚠️ Pitfall: Why Finding the Shortest K-Win Segment Fails
A very common initial intuition is to find the **shortest possible subsegment** that contains exactly $K$ wins. 

The logic seems sound at first: Win rate is calculated as $\frac{\text{wins}}{\text{length}}$. If we fix the numerator (wins = $K$), we should minimize the denominator (length) to maximize the fraction, right?

**Wrong.** The problem states the segment must have *at least* $K$ wins, not *exactly* $K$ wins. By restricting ourselves to the shortest segment of $K$ wins, we ignore the possibility that extending the segment might allow us to absorb a highly concentrated streak of wins later on, which would drag our overall average up.

### Counterexample
Let $K = 2$ and the string $S = $ `o x o o o`.

If we look for the shortest segment with at least 2 wins:
*   The shortest valid segment is `o x o` (indices 0 to 2).
*   **Length:** 3
*   **Wins:** 2
*   **Win Rate:** $2/3 \approx 66.6\%$

But look what happens if we extend the segment to include the rest of the string:
*   **Extend by 1:** `o x o o` $\rightarrow$ 3 wins / length 4 $\rightarrow$ **$75\%$**
*   **Extend by 2:** `o x o o o` $\rightarrow$ 4 wins / length 5 $\rightarrow$ **$80\%$**

By expanding our window past the minimum required $K$ wins, we absorbed a pure streak of `o`s. The density of wins *outside* our initial small window was higher than the density *inside* it, so adding them improved the overall average. This is why we must evaluate all valid segments, which binary search on the answer handles elegantly.

---

## 💡 Key Insight & Mathematical Transformation
The beauty of this problem lies in transforming a difficult fractional maximization problem into a linear inequality that can be checked linearly.

Instead of directly finding the maximum win rate, we use **Binary Search on the Answer**. We guess a win rate $x$ and check if it's possible to achieve a win rate of $\ge x$ in a valid subsegment.

Let $r$ be the right boundary and $l$ be the index just before the left boundary.
- **Total games played:** $r - l$
- **Total wins:** $pf[r] - pf[l]$ (where $pf$ is the prefix sum array of wins)

We want to check if a valid $(l, r)$ pair exists such that:
$$ \frac{pf[r] - pf[l]}{r - l} \ge x $$

Since $r - l > 0$, we can safely rearrange the inequality:
$$ pf[r] - pf[l] \ge x \cdot (r - l) $$
$$ pf[r] - pf[l] \ge x \cdot r - x \cdot l $$
$$ pf[r] - x \cdot r \ge pf[l] - x \cdot l $$

**The goal simplifies to:** For a given $r$, can we find a valid $l$ (where $pf[r] - pf[l] \ge K$) such that $(pf[r] - x \cdot r) - (pf[l] - x \cdot l) \ge 0$? 

---

## ⚙️ Algorithmic Approach
1. **Binary Search:** Set bounds for the win rate: `low = 0.0`, `high = 1.0`. Iterate for a fixed number of steps (e.g., 60 iterations) for high precision.
2. **Predicate Function `sol(x)`:** 
   - Iterate a right pointer $r$ from 1 to $N$.
   - Maintain a left pointer $l$ starting at 0.
   - Advance $l$ as long as the $K$ wins condition ($pf[r] - pf[l] \ge K$) is satisfied.
   - Track the **minimum** value of $(pf[l] - x \cdot l)$ seen so far across all valid left boundaries. Let's call this `mi`.
   - If $(pf[r] - x \cdot r) - mi \ge 0$, then achieving a win rate of $x$ is possible. Return `true`.
   - If the loop finishes without returning true, return `false`.

---

## 💻 C++ Implementation

```cpp
#include <bits/stdc++.h>
using namespace std;

#define int long long
const int inf = 1e18;

void solve() {
    int n, k;
    cin >> n >> k;
    string s;
    cin >> s;
    
    // Prefix sum array to count 'o's
    vector<int> pf(n + 1, 0);
    for(int i = 1; i <= n; i++){
        pf[i] = pf[i-1] + (s[i-1] == 'o');
    }
    
    // Predicate: Can we achieve a win rate of at least x?
    auto sol = [&](double x){
        double mi = inf;
        int l = 0;
        
        for(int r = 1; r <= n; r++){
            // Advance left pointer to maintain at least k wins
            while(l <= r && pf[r] - pf[l] >= k){
                double curr = pf[l] - l * x;
                if (curr < mi) mi = curr;
                l++;
            }
            
            // If we have found at least one valid left boundary
            if(l > 0){
                double pr = pf[r] - r * x;
                if(pr - mi >= 0.0){
                    return true;
                }
            }
        }
        return false;
    };
    
    // Binary Search on Answer
    double low = 0.0, high = 1.0, ans = 0.0;
    for(int i = 0; i < 60; i++){
        double mid = low + (high - low) / 2.0;
        if(sol(mid)){
            ans = mid;
            low = mid;
        } else {
            high = mid;
        }
    }
    
    cout << fixed << setprecision(32) << ans << '\n';
}

int32_t main() {
    ios_base::sync_with_stdio(false); 
    cin.tie(NULL);
    solve();
    return 0;
}