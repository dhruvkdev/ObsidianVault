[LeetCode](https://leetcode.com/problems/number-of-substrings-containing-all-three-characters/)[TUF+ Solution](https://takeuforward.org/plus/dsa/problems/number-of-substrings-containing-all-three-characters?subject=dsa&approach=optimal&tab=editorial)

[[Sliding Window]]
Given a string s , consisting only of characters 'a' , 'b' , 'c'. Find the **number** of substrings that contain at least **one** occurrence of all these characters 'a' , 'b' , 'c'.

Example 1

**Input :** s = "abcba"
**Output :** 5
**Explanation :** The substrings containing at least one occurrence of the characters 'a' , 'b' , 'c' are "abc" , "abcb" , "abcba" , "bcba" , "cba".

### Optimal Idea
The idea here is to use a for loop to iterate through the array, as moving forward in the array update the last seen of 'a', 'b', 'c' in the hash array. Now, check if the current substring has atleast one of each 'a', 'b', 'c', if so, then the previous substrings must be having these characters too, so add all such substrings in the count varaible and return it.

### **Approach:**

- First, initialize few variables: An array`lastSeen` of size 3 ({-1, -1, -1}) to store the last seen index of characters 'a', 'b', 'c' respectively, `count` to 0 to keep track of the number of valid substrings found.
- Use a loop to iterate through each character in the string. Update the lastSeen array for the current character's index. After updating lastSeen, check if all characters 'a', 'b', 'c' have been seen at least once.
- Now, the minimum length of the valid substring will be the current index - min. index of(a,b,c), and the total number of valid substrings before current index is min(a, b, c)+1.
- Add the calculated count to count. After iterating through all characters in string, return count.

### **Code**
```cpp[]
class Solution {
public:
    int numberOfSubstrings(string s) {
        //your code goes here
        vector<int>f(3, -1);
        int ans = 0, n = s.length();
        for(int i=0; i<n; i++){
            f[s[i]-'a']=i;
            int mi = *(min_element(f.begin(), f.end()));
            if(mi == -1)continue;
            ans += mi+1;
        }
        return ans;
    }
};
```
