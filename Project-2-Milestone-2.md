# Project 2 Milestone 2

# Analysis Of In-Memory B+ Tree

## Types

Before analysing the operation in the given code, we need to understand the data types it uses.

### record

```c++
typedef struct record {
    int value;
} record;
```

This is the data type which saves the `value` related to a `key` in the B+ Tree. In my implementation, however, I will use `slots` instead.

| Field   | Description           |
| ------- | --------------------- |
| `value` | value of the `record` |

### node

```c++
typedef struct node {
    void ** pointers;
    int * keys;
    struct node * parent;
    bool is_leaf;
    int num_keys;
    struct node * next; // Used for queue.
} node;
```

This is the data type which represents the each `node` in the B+ Tree. I will use the type `page_t` and `PageIO` interface to deal with nodes.

The definition of the field differs depending on whether the node is leaf or not.

1. Leaf Node

    | Field      | Description                                                          |
    | ---------- | -------------------------------------------------------------------- |
    | `pointers` | The pointer of `record` that matches the `key` in the node.          |
    | `keys`     | Array of `key`s in the saved `record`s.                              |
    | `parent`   | Address of the parent node.                                          |
    | `is_leaf`  | `true`                                                               |
    | `num_keys` | The number of `key`s in the node.                                    |
    | `next`     | The pointer to next leaf node. `NULL` if the node is last leaf node. |

2. Internal Node

    | Field      | Description                                                                    |
    | ---------- | ------------------------------------------------------------------------------ |
    | `pointers` | Pointer to the `node` which consists of the `key`s less than a specific `key`. |
    | `keys`     | Array of `key`s                                                                |
    | `parent`   | Address of the parent node                                                     |
    | `is_leaf`  | `false`                                                                        |
    | `num_keys` | The number of `key`s in the node.                                              |
    | `next`     | Not used.                                                                      |

## Insertion

Insertion is performed by calling following function.

```c++
node * insert( node * root, int key, int value );
```

The function works as follows:

1. When a duplicate key is inserted, return `root`.
2. Make a `record` with `make_record()` function.
3. If the tree is not yet created, call `start_new_tree()` and return.
4. Find the leaf node in which the `record` will fit with `find_leaf()` function.
5. If the leaf node is not yet full, invoke `insert_into_leaf()` and return.
6. Otherwise, invoke `insert_into_leaf_after_splitting()` and return.

Description of the functions mentioned above, and the functions needed inside those functions are below.

-   **make_record**

    ```c++
    record * make_record(int value)
    ```

    Allocate a `record` and store `value` to it. If memory could not be allocated, throw an error.

    <!-- -   **Parameters:**
        `value` - `value` to store
    -   **Returns:**
        newly allocated `record` structure. -->

-   **start_new_tree**

    ```c++
    node * start_new_tree(int key, record * pointer)
    ```

    Create a node with `make_leaf()`, which internally calls `make_record()` and changes `is_leaf` field, and puts `key` and `record` into the node. Return the result.

    <!-- -   **Parameters:**
        `key` - `key` to store
        `pointer` - pointer to the `record` which will be stored in the node.
    -   **Returns:**
        A root(leaf) node created. -->

-   **find_leaf**

    ```c++
    node * find_leaf( node * root, int key, bool verbose)
    ```

    Returns a leaf node that contains given `key`. Print the path to the leaf if `verbose` is true.

    <!-- -   **Parameters:**
        `root` - the root of the tree to search.
        `key` - `key` to find.
        `verbose` - whether to print the path.
    -   **Returns:**
        A leaf node that contains given `key` -->

-   **insert_into_leaf()**

    ```c++
    node * insert_into_leaf( node * leaf, int key, record * pointer)
    ```

    From the `leaf` node, push the keys and records one to the right, and insert the new `key` and `pointer` into the node.

    <!-- -   **Parameters:**
        `leaf` - The node to insert `record` to.
        `key` - The value of the key to insert.
        `pointer` - Pointer to the `record` to be inserted.
    -   **Returns:**
        New leaf node that contains given `key` and `pointer`. -->

-   **insert_into_leaf_after_splitting()**

    ```c++
    node * insert_into_leaf_after_splitting( node * root, node * leaf, int key, record * pointer)
    ```

    Using `temp_keys` and `temp_pointers`, sort them including the new `key` and `pointer`. Split the node in to halves and copy the right half into a new node.

    Call `insert_into_parent()` with new `key` from the new node and finish the operation.

-   **insert_into_parent()**

    ```c++
    node * insert_into_parent(node * root, node * left, int key, node * right)
    ```

    insert `key` to `left`'s parent and return the root node.

    If new root has to be made, invoke `insert_into_new_root()` and return.

    Else if the parent node can contain one more key, then invoke `insert_into_node()` with given `key` then return.

    Otherwise, invoke `insert_into_node_after_splitting()` and return.

-   **insert_into_new_root()**

    ```c++
    node * insert_into_new_root(node * left, int key, node * right)
    ```

    Create a new root node containing one key `key` and return it.

-   **insert_into_node()**

    ```c++
    node * insert_into_node(node * root, node * n, int left_index, int key, node * right)
    ```

    Insert new key `key`, and new node pointer `right` into the node `n` and return.

    Should only be called when `n` has remaining space to insert new key.

-   **insert_into_node_after_splitting()**

    ```c++
    node * insert_into_node_after_splitting(node * root, node * old_node, int left_index, int key, node * right)
    ```

    Using `temp_keys` and `temp_pointers`, sort them including the new `key` and `pointer`. Split the node in to halves and copy the right half into a new node.

    Update the children of copied node to make sure `parent` field has correct value.

    Call `insert_into_parent()` with new `key` from the new node and finish the operation.

## Deletion

Delete operation is done with following function in `bpt.c`.

```c++
node * db_delete( node * root, int key )
```

The function is simple.

1. Find a leaf node containing given `key` and `record` with `find_leaf()` and `find()`.

2. If the `key` exists in the tree, invoke `delete_entry()` to remove `record` from the tree.

Description of the functions mentioned above, and the functions needed inside those functions are below.

-   **delete_entry()**

    ```c++
    node * delete_entry(node * root, node * n, int key, void * pointer)
    ```

    Delete the `key` and `record` from the tree and apply appropriate transformations to the tree.

    1.  Invoke `remove_entry_from_node()` and delete `key` and `pointer` from the node.
    2.  If `n` equals the root node, invoke `adjust_root()` and return the `root`.
    3.  If the change on tree structure is not needed, return `root`.
    4.  If redistribution can occur, call `redistribute_nodes()` and return.
    5.  Otherwise, call `coalesce_node()` and return.

-   **remove_entry_from_node()**

    ```c++
    node * remove_entry_from_node(node * n, int key, node * pointer)
    ```

    Remove the given `key` and `pointer` from the node `n` by pulling entries one by one.

    Overwrite the last entry with `NULL`.

-   **adjust_root()**

    ```c++
    node * adjust_root(node * root)
    ```

    1. If the root is not empty, just return the `root`.
    2. Else if the `root` is empty, its child(only child) becomes new root.
    3. Otherwise, the tree becomes empty.

-   **redistribute_nodes()**

    ```c++
    node * redistribute_nodes(node * root, node * n, node * neighbor, int neighbor_index, int k_prime_index, int k_prime)
    ```

    After `deletion` operation, if the size of the node is too small such that tree structure has to be changed, and at the same time, the size of the node `neighbor` is too large such that it cannot perform merge opertion, this function is invoked.

    When the node `n` has `neighbor`on its left, get the last data from the node `neighbor` and insert it into `n`'s leftmost.

    Otherwise, get the first data from the node `neighbor` and insert it into `n`'s rightmost.

    After that, change the size of the nodes appropriatly. (+1 to the `n` and -1 to the `neighbor`)

-   **coalesce_nodes()**

    ```c++
    node * coalesce_nodes(node * root, node * n, node * neighbor, int neighbor_index, int k_prime)
    ```

    After `deletion` operation, if the size of the node is too small such that tree structure has to be changed, and at the same time, the size of `neighbor` is small enough that merge operation can be performed, this function is invoked.

    Merge node `n` and node `neighbor`.

    For implementation convenience, if the node `n` is leftmost, then swap `n` and `neighbor` in the beginning of the function.

# Structure Modifications

Now let's look in detail about the flow when split or merge occurs.

## Split

There are two functions that does the split operation. `insert_into_leaf_after_splitting()` and `insert_into_node_after_splitting()`.

### Inserting Into Leaf

-   `insert_into_leaf_after_splitting()` is called by main insert function `insert()` when the leaf node found at the beginning is already full.

-   After the operation is performed, the function internally called `insert_into_parent()`.

-   This function calls `insert_into_node()` or `insert_into_node_after_splitting()`, to recursively insert the key into the tree.

### Inserting Into Node

-   `insert_into_node_after_splitting()` is called by `insert_into_parent()` when the node is already full.

-   After the operation is performed, the function internally called `insert_into_parent()`. Just like the `insert_into_leaf_after_splitting()`.

## Merge

Merge operation only happens in the function `coalesce_nodes()`.

In my implementation, however, I divided the operation into two operations - `merge_internal()` and `merge_leaf()`.

Infomation about these new functions is provided in the next chapter.

### Coalesce Nodes

-   After the merge operation, `delete_entry()` is called internally to remove the key fromm the parent.
-   If the structure modification occurs in the parent node, then `coalesce_nodes()` can be called again, recursively modifying the structure until it reaches the node that does not need modification.

# My version of B+ Tree

Overall, the implementation is based on the given B+ Tree implementation. However, I rewrote the code from the scratch to better understand the logic, and the flow of operations. Moreover, instead of using pointers of pointers when making a `temp_pointers`, I used standard library's `vector`. This is because I am more familiar with vectors than pointers.

The two main changes in my version is that it is a disk-based implementation, and that it can store variable length values.

## Disk Based Implementations

### Page

To implement B+ Tree on disk, we need to define the page structure.

```c++
class page_t
{
private:
    char data[PAGE_SIZE];
    template<class T>
    void offsetCheck(uint16_t offset);
public:
    page_t();
    template<class T>
    void get_data(T* dest, uint16_t offset);
    template<class T>
    T get_data(uint16_t offset);
    void get_data(char* dest, uint16_t offset, uint16_t size);
    template<class T>
    void set_data(const T src, uint16_t offset);
    void set_data(const char* src, uint16_t offset, uint16_t size);
};
```

Base page_t class is defined as above. `offsetCheck()` function is called inside `get_data()` and `set_data()` before using memcpy to check whethere offset is valid(i.e. does not go over the size of page - 4096).

Other function's implementation is too trival, so I will not describe it here.

### Page Data

Structure of a page differs depending whether it is leaf or not. If it is a leaf page, it will contain slots and values. It will contain branch factors otherwise. We need to define those structures.

```c++
class slot_t {
private:
    char data[SLOT_SIZE];
public:
    slot_t();
    int64_t get_key() const;
    uint16_t get_size() const;
    uint16_t get_offset() const;
    void set_key(int64_t key);
    void set_size(uint16_t size);
    void set_offset(uint16_t offset);
};

class branch_factor_t{
private:
    char data[BRANCH_FACTOR_SIZE];
public:
    branch_factor_t();
    int64_t get_key() const;
    pagenum_t get_pagenum() const;
    void set_key(int64_t key);
    void set_pagenum(pagenum_t pagenum);
};
```

Note that the content of the structure is defined as char array. This is because, for `slot_t`, if we define structure as below, the size becomes larger than what we expect it to be.

```c++
class slot_t {
private:
	int64_t key;
	uint16_t size;
	uint16_t offset;
};
```

Implementation of member functions is also too trival. Thus I will not explain it here.

### Util Functions

```c++
namespace PageIO {
    namespace HeaderPage {
        pagenum_t get_free_pagenum(page_t* page);
        uint64_t get_num_pages(page_t* page);
        pagenum_t get_root_pagenum(page_t* page);
        void set_free_pagenum(page_t* page, pagenum_t free_pagenum);
        void set_num_pages(page_t* page, uint64_t num_pages);
        void set_root_pagenum(page_t* page, pagenum_t root_pagenum);
    }
    namespace FreePage {
        pagenum_t get_next_free_pagenum(page_t* page);
        void set_next_free_pagenum(page_t* page, pagenum_t next_free_pagenum);
    }
    namespace BPT {
        pagenum_t get_parent_pagenum(page_t* page);
        int get_is_leaf(page_t* page);
        int get_num_keys(page_t* page);
        void set_parent_pagenum(page_t* page, pagenum_t parent_pagenum);
        void set_is_leaf(page_t* page, int is_leaf);
        void set_num_keys(page_t* page, int num_keys);

        namespace InternalPage {
            pagenum_t get_leftmost_pagenum(page_t* page);
            branch_factor_t get_nth_branch_factor(page_t* page, int n);
            void set_leftmost_pagenum(page_t* page, pagenum_t leftmost_pagenum);
            void set_nth_branch_factor(page_t* page, int n, branch_factor_t branch_factor);
        }
        namespace LeafPage {
            uint64_t get_amount_free_space(page_t* page);
            pagenum_t get_right_sibling_pagenum(page_t* page);
            slot_t get_nth_slot(page_t* page, int n);
            void set_amount_free_space(page_t* page, uint64_t amount_free_space);
            void set_right_sibling_pagenum(page_t* page, pagenum_t right_sibling_pagenum);
            void set_nth_slot(page_t* page, int n, slot_t slot);
        }
    }
}
```

Utility functions related to Page IO is in the namespace PageIO, seperated by nested namespace.

`HeaderPage` and `FreePage` namespace are explained in the [here](TOTO link to wiki to milestone 1). In the namespace of `BPT` we have page header's field getters and setters that work just like the ones in `PageIO::HeaderPage` and `PageIO::FreePage`.

In the interface such as `PageIO::BPt::InternalPage::get_nth_branch_factor()` which returns a object rather than a value, it internally copies the object, instead of returning the pointer. This ensures that the value is encapsulated.

## Variable Length Fields

We can store variable size values by using a slotted page structure. This is why we defined `slot_t` above. By selecting this structure, I had to modify the logic on insertion and deletion on leaf nodes.

Insertion on leaf nodes is totally different than the in-memory implementation. When inserting a new data, I had to calculate the correct offset for every entry. Assuming that the value field is packed helped me implement this since I didn't have to worry about the offset. I could just calculate it from how much available space it has.

Structure modifications on insertion logic was quite straight forward and easier to implement since I only had to modify the split index to be first record that will exceed 50% of the space it can use instead of the half the number of keys it can store.

Deletion on leaf nodes is quite tricky. Although the values are packed inside the page, it does not need to be sorted. This means that after deleting the entry, I cannot simply pull everything by the size of the deleted value. I went through process of copying everything into memory and re-inserting it into the page. Thus, the value is sorted after the deletion operation.

# Testing

I made 6 different tests to test my B+ Tree implementation.

1. Insert Operation Small
2. Delete Operation Small
3. Insert Operation Large
4. Delete Operation Large
5. Insert Operation Randomized
6. Delete Operation Randomized

## Insert Operation Small

-   Insert small number(100) of key-value pairs into the B+ Tree
-   Find the inserted key check if it exists.

This tests the leaf node insetion and leaf node split operation. But does not run any of the code related to node operation and node split operation. So, if this test fails, it means that operation related to leaf node has problem.

## Delete Operation Small

-   Using the same data file from `Insert Operation Small`, delete 90 entrys from 11 to 100.
-   Every time it deletes somthing from the B+ Tree, check for all keys such that deleted key does not exist anymore, and also not deleted keys are still in the B+ Tree.

This tests the leaf node deletion. Invoking both redistribute and merge operation on leaf node.

Because n is a small number, I could run the find operation O(N^2) times and still get fast test result.

## Insert Operation Large

-   Insert large number(100000) of key-value pairs into the B+ Tree
-   Find the inserted key check if it exists.

This tests the overall insert operation. So, if this test fails, it means that operation related to insetion has problem.

## Delete Operation Large

-   Using the same data file from `Insert Operation Large`, delete all 100000 entrys.
-   Every time it deletes somthing from the B+ Tree, check for 10 random keys such that deleted key does not exist anymore, and also not deleted keys are still in the B+ Tree.

Because n is a large number, I cannot run the find operation O(N^2) times. I used random distribution and choose 10 random keys to find.

### Test Justification

I was curious about if choosing 10 random keys to find is enough to test. So I wanted to prove the probability to find error is large enough.

-   Assumption: key deleting is not properly deleted, or one other key is also deleted.

I wrote a python program to check the probability to find error.

```python
from random import randint

res = []
T = 10

for test in range(T):
    found = 0
    total = 100
    for _ in range(total):
        print(f"running {test+1}th test, {_+1}th run.")
        err_found = False
        err_index = randint(0, 99999)
        check = [ 0 for i in range(100000) ]
        for _del in range(100000):
            if _del == err_index:
                check[randint(0, 99999)] ^= 1
            for __ in range(10):
                x = randint(0, 99999)
                if check[x] == 1 and x >= _del:
                    err_found = True
                elif check[x] == 0 and x < _del:
                    err_found = True
            check[_del] = 1
        found += 1 if err_found else 0

    print(f"{test+1}th test result: {found/total}")
    res.append(found/total)

print(sum(res)/T)
```

This will run 10 independent tests that will run 100 independent tests.

We will get probability every time we run 100 runs, and averaging them will give us more accurate result.

| Test    | Probability |
| ------- | ----------- |
| 1       | 0.83        |
| 2       | 0.85        |
| 3       | 0.81        |
| 4       | 0.86        |
| 5       | 0.82        |
| 6       | 0.81        |
| 7       | 0.85        |
| 8       | 0.88        |
| 9       | 0.80        |
| 10      | 0.85        |
| Average | 0.836       |

This means that with 1000 runs, the average probability equals 0.836.

Since this distribution approximately follows a normal distribution, we can calculate the probability of detecting error is in a range of small value from 0.836.

Assuming as a (probably) worst case, the probability of error detection being 0.8, running this same test twice with different seed as a random generator will give 1 - (1-0.8)*(1-0.8) = 0.96 of probability of error detection. Thus, this method is valid.


## Insert Operation Randomized

Randomized insertion test will test that when split occured, and a smaller key than the k_prime is inserted, makes sure that given key is corretly inserted.

It uses `std::shuffle` to randomize the insertion order.

## Delete Operation Randomized

-   Using the same data file from `Insert Operation Randomized`, delete all 100000 entrys, in random order.
-   Every time it deletes somthing from the B+ Tree, check for 10 random keys such that deleted key does not exist anymore, and also not deleted keys are still in the B+ Tree.

It uses same approach as `Delete Operation Large` to validate the test.