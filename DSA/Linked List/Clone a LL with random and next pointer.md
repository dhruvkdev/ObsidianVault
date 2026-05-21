
Given the head of a special linked list of n nodes where each node contains an additional pointer called 'random' which can point to any node in the list or null.

  

Construct a **deep copy** of the linked list where,

- n new nodes are created with corresponding values as original linked list.
- The random pointers point to the corresponding new nodes as per their arrangement in the original list.
- Return the head of the newly constructed linked list.

  

**Note**: For custom input, a n x 2 matrix is taken with each row having 2 values:  **{val, random_index}** where,

- **val**: an integer representing ListNode.val
- **random_index**: index of the node (0 - n-1) that the random pointer points to, otherwise -1. 

## Initial Idea/ Instinct
Use a HashMap to store every adrress with its copied address, and use that in future usecase.

```
/*
// Definition for a Node.
class Node {
public:
    int val;
    Node* next;
    Node* random;
    
    Node(int _val) {
        val = _val;
        next = NULL;
        random = NULL;
    }
};
*/
class Solution {
public:
    Node* copyRandomList(Node* head) {
        if(!head)return nullptr;
        Node* lead = new Node(head->val);
        unordered_map<Node*, Node*>mp;
        mp[head] = lead;
        Node* tmp = head;
        Node* curr = lead;
        while(tmp){
            if(tmp->next){
                if(mp.find(tmp->next) == mp.end()){
                    mp[tmp->next] = new Node(tmp->next->val);
                }
                curr->next = mp[tmp->next];
            }
            if(tmp->random){
                if(mp.find(tmp->random) == mp.end()){
                    mp[tmp->random] = new Node(tmp->random->val);
                }
                curr->random = mp[tmp->random];
            }
            tmp = tmp->next;
            curr = curr->next;
        }
        return lead;
    }
};
```

## OG Approach (Without extra Space of HashMap)

