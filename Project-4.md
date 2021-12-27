# Project 4

# Lock Table

## Summary

In this project, we will be using a lock table to manage the access to the database. But for simplicity, we will not be considering any deadlock.

We had six tests that were provided to test our lock table. The tests were:

- Simple Test: Test that lock_acquire() and lock_release() are implemented according to the format announced in the specification (e.g., return type).
- Multi-Thread Test: Test whether sequential execution is guaranteed while multiple threads simultaneously acquire and release locks on a shared resource record.
- Transfer Test: Test whether the account total can be calculated consistently in the presence of a transaction that repeatedly performs remittance.
- Ex-transfer Test: Test whether the account total can be calculated consistently while performing more complicated operations slightly (e.g., one transaction remits multiple times).
- Long Lock List Test: Test whether there is no problem in operation even if the lock list is long because multiple locks are held on a single record.
- Hash Key Range Test: Test whether the problem does not occur in a situation where collisions occur frequently because the keyspace is very large and the lock is held frequently.

## Hash Function

In order to use hash table provided by STL(`std::unordered_map`), we need to define a hash function which takes a pair of `int64_t` and returns a `size_t`. I defined my own hash function as follows:
```c++
struct Hash {
	size_t operator()(const std::pair<int64_t, int64_t>& p) const {
		return std::hash<int64_t>()(p.first ^ 0x5555555555555555) ^ std::hash<int64_t>()(p.second);
	}
};
```
There are few other hash combine algorithms which we can find online, but I used this method because it is simple and easy to understand.

Doing a XOR operation on two different hashes is very generally known method to combien two hashes. However, there is a problem with this simple algorithm. A pair value of `(a,b)` and `(b,a)` will have the same hash value. This means that hash collision will occur quite frequently.

We can avoid this by having a xor of the first value with `0101...0101` which is `0x55...55`. This will make the first value different from the second value in the most cases since we will not have the table_id value near `LONG_LONG_MAX`.

## Type Definitions

- `lock_t`: A lock object.
    ```c++
    struct lock_t {
        lock_t* next;
        lock_t* prev;
        hash_table_entry_t* sentinel;
        pthread_cond_t lock_table_cond;
    };
    ```
    It has pointer to both prev and next locks. It also has a pointer to the hash table entry. And it contains a condition variable. This is used to notify the waiting thread that the lock is released.
- `hash_table_entry_t`: A hash table entry.
    ```c++
    struct hash_table_entry_t {
        int64_t table_id;
        int64_t key;
        lock_t* tail;
        lock_t* head;
    };
    ```
    It is a metadata-containing structure. It keeps track of the doubly linked list structure which holds the locks.

## APIs

- `init_lock_table()`: Initialize the lock table.
    1. Initialize the `lock_table_latch` variable with `PTHREAD_MUTEX_INITIALIZER` macro.
    2. Return 0 on success, -1 on failure.
- `lock_acquire(int64_t table_id, int64_t key)`: Acquire a lock on the given key.
    1. Acquire the lock table lock.
    2. If the lock is already acquired, wait until the lock is released.
    3. If the lock is not acquired, acquire the lock.
    4. Release the lock table lock.
    5. Return the acquired lock on success, NULL on failure.
- `lock_release(lock_t* lock_obj)`: Release a given lock.
    1. Acquire the lock table lock.
    2. Release the lock.
    3. Notify the waiting thread that the lock is released.
    4. Release the lock table lock.
    5. Return 0 on success.