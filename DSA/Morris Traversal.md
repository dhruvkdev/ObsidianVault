[[Binary Tree]]
## Inorder Traversal
[TUF+](https://takeuforward.org/plus/dsa/problems/morris-inorder-traversal-?subject=dsa&approach=optimal&tab=editorial)

#### Intuition
Before going to the left of any subtree since, we will eventually come back to that node, so we find the right-most node of the curr->left, and to the right of that rightmost node, we attach the address to the current node, so, we can come back easily to the upper node. 

To remember if we are currently going down or we are coming up, we'll traverse to that rightmost point again, and see if the right to that currently points to current element.

Every node will be visited twice in this traversal, so the 
- Time Complexity: $O(N)$
- Space Complexity: $O(1)$

### Code
```cpp[]
/**
 * Definition for a binary tree node.
 * struct TreeNode {
 *     int data;
 *     TreeNode *left;
 *     TreeNode *right;
 *      TreeNode(int val) : data(val) , left(nullptr) , right(nullptr) {}
 * };
 **/

class Solution {
public:
    vector<int> getInorder(TreeNode* root) {
    	//your code goes here
        vector<int> inorder;
        TreeNode* curr = root;
        while(curr != nullptr){
            TreeNode* prev = curr->left;
            if(prev == nullptr){
                inorder.push_back(curr->data);
                curr = curr->right;
            }
            else{
                while(prev->right && prev->right != curr){
                    prev = prev->right;
                }
                if(prev->right == curr){
                    prev->right == nullptr;
                    inorder.push_back(curr->data);
                    curr = curr->right;
                }else{
                    prev->right = curr;
                    curr = curr->left;
                }
            }
        }
        return inorder;
    }
};
```

## Pre Order Traversal

#### Intuition
We do the exact same thing as in inorder traversal, but we print the data a bit smartly.
If we have no left member, we add the curr->data and move to the right, if we have left member, then while going down, we first add the curr->data, and not while coming up.

```cpp[]
/**
 * Definition for a binary tree node.
 * struct TreeNode {
 *     int data;
 *     TreeNode *left;
 *     TreeNode *right;
 *      TreeNode(int val) : data(val) , left(nullptr) , right(nullptr) {}
 * };
 **/

class Solution{
	public:
		vector<int> preorder(TreeNode* root){
	       //your code goes here
           vector<int> result;
            TreeNode* curr = root;
            while(curr != nullptr){
                if(curr->left == nullptr){
                    result.push_back(curr->data);
                    curr = curr->right;
                }else{
                    TreeNode* prev = curr->left;
                    while(prev->right && prev->right != curr){
                        prev = prev->right;
                    }
                    if(prev->right == curr){
                        prev->right = nullptr;
                        curr = curr->right;
                    }else{
                        prev->right = curr;
                        result.push_back(curr->data);
                        curr = curr->left;
                    }
                }
            }
            return result;
		}
};
```

