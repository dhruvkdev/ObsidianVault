[[Binary Search Tree]]
[TUF+](https://takeuforward.org/plus/dsa/problems/bst-iterator?subject=dsa&approach=optimal&tab=editorial)
Implement the **BSTIterator** class that represents an iterator over the in-order traversal of a binary search tree (BST):

- **BSTIterator(TreeNode root)** Initializes an object of the BSTIterator class. The root of the BST is given as part of the constructor. The pointer should be initialized to a non-existent number smaller than any element in the BST.
- **boolean hasNext()** Returns true if there exists a number in the traversal to the right of the pointer, otherwise returns false.
- **int next()** Moves the pointer to the right, then returns the number at the pointer.

Notice that by initializing the pointer to a non-existent smallest number, the first call to the next() will return the smallest element in the BST.

Assume that the next() calls will always be valid. That is, there will be at least a next number in the in-order traversal when the next() is called.

### Idea
The problem is extremely simple if $O(N)$ space complexity is allowed, but there is a better way which optimizes the space complexity to $O(H)$ space, where H is the height of tree.

The idea is to store all the left elements in the stack, and to traverse right, whenever we pop out an element then we push all the right elements of it into the stack.


## Approach

- **Constructor `BSTIterator(TreeNode root)`:**
    - Use a stack (Last In First Out) within the constructor.
    - Start from the root and traverse to the leftmost node, pushing each encountered node onto the stack.
- **`next()` function:**
    - Pop the top element from the stack.
    - Move to the right subtree of the popped node and traverse down its left subtree, pushing encountered nodes onto the stack.
    - Return the value of the popped node.
- **`hasNext()` function:**
    - Check if the stack is not empty.
    - If the stack contains elements, return `true`, indicating there are more nodes to iterate over.
    - If the stack is empty, return `false`, indicating there are no more nodes to iterate over.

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

class BSTIterator{
    stack<TreeNode*> st;
	public:
		BSTIterator(TreeNode* root){
            while(root){
                st.push(root);
                root = root->left;
            }
		}
		
		bool hasNext(){
			return !st.empty();
		}
		
		int next(){
            TreeNode* curr = st.top();
            st.pop();
            TreeNode* node = curr->right;
            while(node){
                st.push(node);
                node = node->left;
            }
            return curr->data;
		}
};

/**
 * Your BSTIterator object will be instantiated and called as such:
 * BSTIterator* obj = new BSTIterator(root);
 * int param_1 = obj->next();
 * bool param_2 = obj->hasNext();
 */
```
