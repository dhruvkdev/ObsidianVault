[GFG](https://www.geeksforgeeks.org/problems/alien-dictionary/1)
#### Tags: #toposort 
A new alien language uses the English alphabet, but the order of letters is unknown. You are given a list of **words[]** from the alien language’s dictionary, where the words are claimed to be **sorted lexicographically** according to the language’s rules.

Your task is to determine **the correct order of letters** in this alien language based on the given words. If the order is valid, return a string containing the unique letters in lexicographically increasing order as per the new language's rules. If there are multiple valid orders, return any one of them.

However, if the given arrangement of words is inconsistent with any possible letter ordering, return an empty string **("")**.

> A string **a** is lexicographically smaller than a string **b** if, at the first position where they differ, the character in **a** appears earlier in the alien language than the corresponding character in **b**. If all characters in the shorter word match the beginning of the longer word, the shorter word is considered smaller.

**Note:** Your implementation will be tested using a driver code. It will print **true** if your returned order correctly follows the alien language’s lexicographic rules; otherwise, it will print **false**.

**Examples:**

**Input:** words[] = ["baa", "abcd", "abca", "cab", "cad"]  
**Output:** true  
**Explanation:** A possible correct order of letters in the alien dictionary is "bdac".  
The pair "baa" and "abcd" suggests 'b' appears before 'a' in the alien dictionary.
The pair "abcd" and "abca" suggests 'd' appears before 'a' in the alien dictionary.
The pair "abca" and "cab" suggests 'a' appears before 'c' in the alien dictionary.
The pair "cab" and "cad" suggests 'b' appears before 'd' in the alien dictionary.
So, 'b' → 'd' → 'a' → 'c' is a valid ordering.

**Input:** words[] = ["caa", "aaa", "aab"]  
**Output:** true  
**Explanation:** A possible correct order of letters in the alien dictionary is "cab".The pair "caa" and "aaa" suggests 'c' appears before 'a'.  
The pair "aaa" and "aab" suggests 'a' appear before 'b' in the alien dictionary.   
So, 'c' → 'a' → 'b' is a valid ordering.

**Input:** words[] = ["ab", "cd", "ef", "ad"]  
**Output:** ""  
**Explanation:** No valid ordering of letters is possible.  
The pair "ab" and "ef" suggests "a" appears before "e".  
The pair "ef" and "ad" suggests "e" appears before "a", which contradicts the ordering rules.

**Constraints:  
1 ≤ words.length ≤ 5001 ≤ words[i].length ≤ 100words[i] consists only of lowercase English letters.

## Idea:
The main idea to solve this problem is that we need to establish which character appears before what alphabet. It is pretty obvious that this problem can be transformed into [[Topological Sort]] problem. 
We just need to derive the graphical rules for ordering and then simple topological sorting will result in the correct solution. 

#### The important things to take care for this problem.
- There can be multiple entries of the same rules, and to avoid multiple edges, we need to take help of `unorederd_set`.
- If we initialize the `in-degrees` of all the alphabets to 0, then all the alphabets which are not in the consideration will also be included in our answer. So, we can initialize them with -1, and finally the ones which are being used can be initialized to 0.
- If there are two adjacent words such that one is the prefix of other and if the one which appears first is of larger length then it's an invalid ordering, so we need to return `""`.

## Code
```cpp[]
class Solution {
  public:
    string findOrder(vector<string> &dict) {
        // code here
        int N = dict.size();
        vector<vector<int>>g(26);
        vector<int>ind(26, -1);
        for(auto& i: dict){
            for(auto& x: i)ind[x-'a'] = 0;
        }
        int cnt = 0;
        for(auto& i: ind)if(i == 0)cnt++;
        set<pair<int, int>>st;
        for(int i=1; i<N; i++){
            int l = 0, r = 0;
            while(l < dict[i-1].length() && r < dict[i].length() && dict[i-1][l] == dict[i][r]){
                l++;
                r++;
            }
            if(l < dict[i-1].length() && r < dict[i].length()){
                st.insert({dict[i-1][l]-'a',dict[i][r]-'a'});
            }else if(l < dict[i-1].length() && r == dict[i].length())return "";
        }
        for(auto& [p, q]: st){
            g[p].push_back(q);
            ind[q]++;
        }
        queue<int>q;
        for(int i=0; i<26; i++){
            if(ind[i] == 0)q.push(i);
        }
        string ans;
        while(!q.empty()){
            int curr = q.front();
            q.pop();
            ans.push_back(curr+'a');
            for(auto& i: g[curr]){
                if(ind[i] == 0)continue;
                ind[i]--;
                if(ind[i] == 0)q.push(i);
            }
        }
        if(ans.length() < cnt)return "";
        // cout<<ans<<"\n";
        return ans;
    }
};
```

## Common mistakes

A nice checklist.

- Forgetting prefix invalid case
- Comparing all differing characters instead of only the first
- Adding duplicate edges (incorrect indegree)
- Including unused characters in answer
- Forgetting cycle detection

---

## Mental model

I like adding one sentence that captures the entire problem.

> The dictionary already gives a partially ordered set of characters. Build a graph representing these precedence constraints and compute any valid topological ordering.

---

## 10. Tiny example

These are surprisingly useful for revision.

```
baa
abcd
abca
cab
cad
```

Edges

```
b -> a
d -> a
a -> c
b -> d
```

Graph

```
b
|\
| \
v  v
d  a
 \ |
  \|
   c
```

Topological order

```
b d a c
```