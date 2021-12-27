# Project 3

# In-Memory Buffer Manager Implementation

## Summary

I have implemented six main functions (`init`, `open`, `read`, `alloc`, `free`, and `shutdown`) with the other helper functions in the `buffer.cc` file. The `init` function is used to initialize the buffer manager, which is used to allocate the memory for the buffer pool. The `open` function is used to open a file in the buffer pool. The `read` function is used to read a block from the buffer pool, evicting a block according to LRU policy if the buffer pool is full. The `alloc` function does the same thing with disk's `alloc` but it does it on the memory. The `free` function does the same thing with disk's `free` but it does it on the memory. The `shutdown` function is used to free the memory allocated for the buffer pool.

## Buffering Non-Header Pages

In my implementation, the buffer manager consists of buffer vector, and control block vector.

```c++
struct control_block_t {
    page_t* frame;
    int64_t table_id;
    pagenum_t pagenum;
    int is_dirty;
    int is_pinned;
    control_block_t* next;
    control_block_t* prev;
};
```

Control block of the buffer frame is structured like above. It consists of the pointer to the frame(as prof.Jung recommended in the lecture), the table id, the page number, the dirty bit, the pinned bit, and the next and previous control block. The last two fields are used for the doubly linked list.

In the source file, you can see a global variable `control_block_t* victim`. This pointer is the pointer to the control block that is going to be evicted(the tail of the doubly linked list). Everytime a new page is read, a helper function `move_to_beg_of_list` is called to move the control block to the beginning of the list.

At this moment, we are only considering the b-plus tree pages, we don't need functions like `alloc`, and `free`. We can just use disk manager's API for now.

Reading and Freeing the pages are quite stright forward because we are not considering header pages on the buffer. `buf_read_page` function will simply first find the required page in the buffer(implemented using `std::map`). If it is not present, it will ask for that page in the disk manager, and then read it into the buffer.

### Pinning the Page

When a page is asked by index layer, buffer will pin the page and return the control block to the index layer. And only way to unpin the page is to return the control block, which will set the pointer to the control block to `nullptr`.

I implemented this way so that index layer will no longer have access to the control block after returning it to the buffer layer.

### Minimum Buffer Size

One crucial point I had to think about is the minimum size of the buffer. If every page is pinned in the buffer, it will no longer able to read another page.

The first possible implementation I thought was to populate the bufffer size. This was possible if every time buffer vector's size is doubled, I update the control blocks. However, I didn't have time to implement this since the mid-term exams of other lectures were planned.

Therefore, I decided to find the minimum buffer size needed to successfully run the program. I did this by testing some extreme values for buffer size, like 1 and 2. I found out that 3 was minimum value and selected it to be the buffer size, if value less than 3 was given.

## Buffering the Header Page

The problem with header page is that in order to call `file_alloc_page` or `file_free_page` we need to flush the dirty header page in the buffer. But we cannot do this because it will violate LRU Policy.

The solution I came up with is to do this job partially on the buffer layer. For example `buf_alloc_page`:

1. if header page is not in the buffer pool, simply call `file_alloc_page` and return it.
2. if header page is in the buffer pool, read the next free page from the disk to a local variable and set the next free page number in the header page, which is in the buffer, to the appropriate value.
3. set the dirty bit of the header page to 1.
4. return the page number.

## Finding the page from the buffer pool

By the naive approach, we can scan the entire buffer pool to find the page. However, this is not efficient because it will take O(n) time to scan the entire buffer pool.

Therefore, I decided to use a `std::map` to find the page. The key is the pair of table_id and the page number, and the value is the control block. This way, we can find the page in O(logN) time.

## Results after implementing the buffer manager

-   Insertion / Deletion of 100,000 Records into the BPTree without buffer manager

    | type                      | time   |
    | ------------------------- | ------ |
    | InsertOperationLarge      | 49.28  |
    | DeleteOperationLarge      | 138.61 |
    | InsertOperationRandomized | 48.79  |
    | DeleteOperationRandomized | 161.35 |

-   Insertion / Deletion of 100,000 Records into the BPTree with buffer manager (`buf_size == 30`)

    | type                      | time   |
    | ------------------------- | ------ |
    | InsertOperationLarge      | 8.99   |
    | DeleteOperationLarge      | 41.80  |
    | InsertOperationRandomized | 14.58  |
    | DeleteOperationRandomized | 119.09 |

We can see that with buffer manager, the time for insertion and deletion is reduced by a factor of at most 5.

The reason for this is that we don't have to read the header page from disk every time we need to insert or delete a record. We can simply update the header page's next free page number and the dirty bit.

Moreover, the reason why randomized insetion is slower than sequential insertion is that cache hit ratio differ. More specifically, in the sequential insertion, there were 1,994,578 hits out of 2,004,859 page access, which is about 99.5% cache hit ratio. In the randomized insertion, there were 1,877,491 hits out of 1,987,296 page access, which is about 94.4% cache hit ratio.