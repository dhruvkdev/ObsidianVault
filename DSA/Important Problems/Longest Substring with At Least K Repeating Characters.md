[LeetCode](https://leetcode.com/problems/longest-substring-with-at-least-k-repeating-characters/description/?envType=problem-list-v2&envId=sliding-window)

[[Sliding Window]]
Given a string `s` and an integer `k`, return _the length of the longest substring of_ `s` _such that the frequency of each character in this substring is greater than or equal to_ `k`.

if no such substring exists, return 0.

**Example 1:**

**Input:** s = "aaabb", k = 3
**Output:** 3
**Explanation:** The longest substring is "aaa", as 'a' is repeated 3 times.

**Example 2:**

**Input:** s = "ababbc", k = 2
**Output:** 5
**Explanation:** The longest substring is "ababb", as 'a' is repeated 2 times and 'b' is repeated 3 times.

### Optimal Idea
This is a very neat idea because there is no clear way to tackle shrinking and expanding of the window. 
**The idea here is to allow $maxUniques$ in a valid window, and find the maximum answer from max Unique from 1 - 26.**

# 🔥 Intuition

A valid substring must satisfy:

- Every character present in the substring appears **at least `k` times**.
- The number of distinct characters can vary.

The main challenge is that directly checking frequency constraints for every substring is expensive.

💡 Key Observation:

Any valid substring must have some fixed number of distinct characters.

Since the string contains only lowercase English letters, the number of unique characters can only range from:

```text
1 → 26
```

So instead of searching for the answer directly, we iterate over:

```text
maxUnique = 1, 2, 3 ... 26
```

and find the longest substring having:

- Exactly `maxUnique` distinct characters.
- Every distinct character appears at least `k` times.

This transforms the problem into a Sliding Window problem.

## Why Naive Sliding Window Fails

Your first instinct might be: use a sliding window, track frequencies, shrink when the condition breaks. But there's a fundamental flaw — **you have no clean shrink trigger**.

In classic sliding window problems (e.g. "longest substring with at most 2 distinct chars"), you shrink when one condition is violated. Here, shrinking from the left might fix one character's count but ruin another's. There's no single moment where you _know_ it's time to shrink.

> You need an extra constraint to make the window behave predictably.

## Why "Exactly maxUnique" Covers All Cases

You might worry: what if the optimal answer has 3 distinct characters — do we still find it?

Yes. When `maxUnique = 3`, the sliding window finds the longest window with exactly 3 distinct characters where all appear ≥ k times. That is precisely the window we're looking for. Since we try every value of `maxUnique` from 1 to 26, **no valid window is ever missed**.

---

# 🚀 Approach

For every possible number of unique characters:

```cpp
maxUnique = 1 to 26
```

use a sliding window.  
Maintain:

### `unique`

Number of distinct characters currently inside the window.

### `cnt`

Number of characters whose frequency is at least `k`.

### `freq[26]`

Frequency array for the current window.

---

## Expanding Window

When adding a character:

```cpp
if(freq[ch] == 0) unique++;
if(freq[ch] == k-1) cnt++;
```

The second condition means this character has now reached frequency `k`.

---

## Shrinking Window

If:

```cpp
unique > maxUnique
```

shrink from the left.

While removing:

```cpp
if(freq[ch] == 1) unique--;
if(freq[ch] == k) cnt--;
```

The second condition means this character is no longer appearing at least `k` times.

---

## Valid Window

A window is valid when:

```cpp
cnt == unique
```

meaning every unique character appears at least `k` times.  
Since we're currently solving for exactly:

```cpp
maxUnique
```

distinct characters:

```cpp
cnt == unique && unique == maxUnique
```

gives a valid answer candidate.

### Code

```cpp
class Solution {
public:
    int longestSubstring(string s, int k) {
        int n = s.length();
        auto f = [&](int maxUnique){
            unordered_map<int, int> mp;
            int uniq = 0, cnt = 0;
            int i=0, j=0, ans = 0;
            while(j < n){
                mp[s[j]]++;
                if(mp[s[j]] == 1)uniq++;
                if(mp[s[j]] == k)cnt++;
                while(uniq > maxUnique){
                    mp[s[i]]--;
                    if(mp[s[i]] == 0)uniq--;
                    if(mp[s[i]] == k-1)cnt--;
                    i++;
                }
                if(uniq == cnt && uniq == maxUnique)ans = max(ans, j-i+1);
                j++;
            }
            return ans;
        };
        int res = 0;
        for(int i=1; i<=26; i++){
            int curr = f(i);
            res = max(res, curr);
        }
        return res;
    }
};
```
