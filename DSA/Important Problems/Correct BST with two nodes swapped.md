[[Binary Search Tree]]
[TUF+](https://takeuforward.org/plus/dsa/problems/correct-bst-with-two-nodes-swapped?subject=dsa&approach=optimal&tab=editorial)

Given the root of a binary search tree (BST), where the values of exactly two nodes of the tree were **swapped** by mistake.

Recover the tree without changing its structure.

Example 1
**Input :** root = [1, 3, null, null, 2]
**Output :** [3, 1, null, null, 2]

**Explanation :**
3 cannot be a left child of 1 because 3 > 1. Swapping 1 and 3 makes the BST valid.

### Idea & Solution
In Order Traversal of BST gives us the sorted array, since exactly two nodes are swapped we need to find the two nodes which on swapping gives the sorted in-order array.
We use the idea of [[BST iterator]] to find the next element in the in-order traversal, and if the current node was greater than previous node, we store these two nodes and check for a smaller node later while storing it in second pointer. And lastly, we swap them up.

## Approach

- Use four pointers: `first`, `prev`, `middle`, and `last`. `first` and `middle` help identify the misplaced nodes, `prev` tracks the previous node during the inorder traversal, and `last` marks the second node of the misplaced pair if the nodes are not adjacent.
- Perform an inorder traversal of the BST, comparing each node's value with the previous node's value (`prev`) to detect any violations where the current node's value is less than the previous node's value. When a violation is found:
    - The first violation identifies the `first` and `middle` nodes. The `first` node is the first element encountered that is not greater than its previous node, and the `middle` node is temporarily stored in case the swapped nodes are adjacent.
    - If a second violation occurs, it indicates that the swapped nodes are not adjacent, and the `last` node is identified.
    - If no second violation is found, implying that the swapped nodes are adjacent, the `middle` node identified earlier is retained.
- Once the misplaced nodes are identified, perform the necessary swaps based on whether the nodes are adjacent or not:
    - If both `first` and `last` are identified, swap the values of the `first` and `last` nodes.
    - If only `first` and `middle` are identified, swap their values.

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
#define ll long long
class Solution {
public:
    void recoverTree(TreeNode* root) {
       //your code goes here
        stack<TreeNode*> s;
        while(root){
            s.push(root);
            root = root->left;
        }
        auto nxt = [&]()->TreeNode*{
            if(s.empty())return nullptr;
            TreeNode* curr = s.top();
            s.pop();
            TreeNode* node = curr->right;
            while(node){
                s.push(node);
                node = node->left;
            }
            return curr;
        };
        TreeNode* first = nullptr;
        TreeNode* sec = nullptr;
        TreeNode* pv = nxt();
        while(!s.empty()){
            TreeNode* curr = nxt();
            if(curr->data < pv->data){
                if(!first){
                    first = pv;
                }
                sec = curr;
            }
            pv = curr;
        }
        swap(first->data, sec->data);
    }
};
```
