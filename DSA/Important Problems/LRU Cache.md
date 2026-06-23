[[Doubly Linked List]]
[LeetCode](https://leetcode.com/problems/lru-cache/)
[TUF+ Solution](https://takeuforward.org/plus/dsa/problems/lru-cache?subject=dsa&approach=optimal&tab=editorial)

Design a data structure that follows the constraints of **Least Recently Used (LRU)** cache.
Implement the LRUCache class:
**LRUCache(int capacity):** We need to initialize the LRU cache with positive size capacity.
**int get(int key):** Returns the value of the key if the key exists, otherwise return -1.
**void put(int key,int value):** Update the value of the key if the key exists. Otherwise, add the key-value pair to the cache. If the number of keys exceeds the capacity from this operation, evict the least recently used key.  

The functions get and put must each run in **O(1)** average time complexity.

Note : In Input is provided in 2D array format where the first number in each array denotes the operation (1-put, 2-get) to perform. The next integers are the values used for the operation.

Example 1

Input: Capacity = 2, nums = [ [1, 1, 1], [1, 2, 2], [2, 1], [1, 3, 3], [2, 2], [1, 4, 4], [2, 1], [2, 3], [2, 4] ]

Output:

 [null, null, 1, null, -1, null, -1, 3, 4]

Explanation:

LRUCache lRUCache = new LRUCache(2);

1st entry of nums is (**1**, 1, 1). 1 - represents put call. lRUCache.put(1, 1); // cache is {1=1}

2nd entry of nums is (**1**, 2, 2). 1 - represents put call. lRUCache.put(2, 2); // cache is {1=1, 2=2}

3rd entry of nums is (**2**, 1). 2 - represents get call. lRUCache.get(1);  // return 1

lRUCache.put(3, 3); // LRU key was 2, evicts key 2, cache is {1=1, 3=3}

lRUCache.get(2);  // returns -1 (not found)

lRUCache.put(4, 4); // LRU key was 1, evicts key 1, cache is {4=4, 3=3}

lRUCache.get(1);  // return -1 (not found)

lRUCache.get(3);  // return 3

lRUCache.get(4);  // return 4


### Solution

We need to delete the given key and we need to insert at the other end of the data structure whenever we access some element. If we want to support O(1) deletion and insertion, we can use Linked List (Doubly).
But, there is a catch while using this to avoid ton of edge cases. We can fix a dummy head and dummy tail, and insert or delete in between keeping, head and tail fixed. This avoids ton of edge cases.

### Code

```cpp[]
class LinkedList{
public:
    int key;
    int val;
    LinkedList* next;
    LinkedList* prev;
    LinkedList(int key = -1, int val = 0, LinkedList* next = nullptr, LinkedList* prev = nullptr){
        this->key = key;
        this->val = val;
        this->next = next;
        this->prev = prev;
    }
};
class LRUCache {
    public:
    LinkedList* head = new LinkedList(-1, -1);
    LinkedList* tail = new LinkedList(-1, -1);
    unordered_map<int, LinkedList*>mp;
    int cap;
    LRUCache(int capacity) {
        this->cap = capacity;
        head->next = tail;
        tail->prev = head;
    }
    int del(LinkedList* curr){
        LinkedList* prev = curr->prev;
        LinkedList* next = curr->next;
        if(prev)prev->next = next;
        if(next)next->prev = prev;
        int key = curr->key;
        delete curr;
        return key;
    }
    LinkedList* add(LinkedList* tail, int key, int val){
        LinkedList* curr = new LinkedList(key, val);
        curr->next = tail;
        curr->prev = tail->prev;
        curr->prev->next = curr;
        tail->prev = curr;
        return curr;
    }
    int get(int key_) {
        if(mp.find(key_) != mp.end()){
            int value = mp[key_]->val;
            int key = del(mp[key_]);
            LinkedList* curr = add(tail, key, value);
            mp[key] = curr;
            return value;
        }
        return -1;
    }

    void put(int key_, int value) {
        if(mp.find(key_) != mp.end()){
            LinkedList* curr = add(tail, key_, value);
            del(mp[key_]);
            mp[key_] = curr;
        }else{
            if(mp.size() < cap){
                LinkedList* curr = add(tail, key_, value);
                mp[key_] = curr;
            }else{
                int rem = del(head->next);
                mp.erase(rem);
                LinkedList* curr = add(tail, key_, value);
                mp[key_] = curr;
            }
        }
    }
};

```
