[TUF+](https://takeuforward.org/plus/dsa/problems/valid-paranthesis-checker?subject=dsa&approach=optimal)
Find the validity of an input string **s** that only contains the letters '(', ')' and '*'.

A string entered is legitimate if

- Any left parenthesis '(' must have a corresponding right parenthesis ')'.
- Any right parenthesis ')' must have a corresponding left parenthesis '('.
- Left parenthesis '(' must go before the corresponding right parenthesis ')'.
- '*' could be treated as a single right parenthesis ')' or a single left parenthesis '(' or an empty string "".
## My initial idea
Use DP but that is about $O(N^2)$ time complexity. So, that wouldn't pass.

## Actual Solution

This problem involves [[Greedy]] approach.
Instead of treating each asterisk as three separate branches in a recursion tree, maintain two variables representing the minimum and maximum possible number of open parentheses. As each character in the string is processed, update these variables accordingly. If an asterisk is encountered, adjust the range to reflect its three possible replacements. Throughout the process, ensure that the minimum number of open parentheses never goes negative. At the end of the string, check if the minimum count is zero to determine validity.

```
class Solution {  
public:
    bool isValid(string s) {
        //your code goes here
        int n = s.length();
        int mi = 0, ma = 0;
        for(int i=0; i<n; i++){
            if(s[i] == '('){
                mi++;
                ma++;
            }else if(s[i] == ')'){
                mi--;
                ma--;
            }else{
                mi--;
                ma++;
            }
            if(ma < 0)return 0;
            if(mi < 0)mi = 0;
        }
        return mi == 0;
    }
};
```
