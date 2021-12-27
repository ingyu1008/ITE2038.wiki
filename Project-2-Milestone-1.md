# Project 2

## Milestone 1

Disk Space Manager

---

### Defined Classes

-   page_t
    -   Fields
        -   `data`: A char array that is 4096 bytes long.
    -   Private Methods
        -   `void offsetCheck<T>(uint64_t offset)`: Throw exception when invalid offset is given.
    -   Public Methods
        -   `void get_data<T>(T* dest), uint64_t offset`: Copies data at offset into dest.
        -   `T get_data<T>(uint64_t offset)`: returns a interpretation of byte array at offset as type T.
        -   `void set_data<T>(T* src, uint64_t offset)`: Copies data at src into page at offset.

---

### PageIO

```cpp
pagenum_t PageIO::HeaderPage::get_free_page_number(page_t* page) {
    return page->get_data<pagenum_t>(HEADER_FREE_OFFSET);
}
uint64_t PageIO::HeaderPage::get_num_pages(page_t* page) {
    return page->get_data<uint64_t>(HEADER_NUMPAGE_OFFSET);
}
void PageIO::HeaderPage::set_free_page_number(page_t* page, pagenum_t free_page_number) {
    page->set_data(free_page_number, HEADER_FREE_OFFSET);
}
void PageIO::HeaderPage::set_num_pages(page_t* page, uint64_t num_pages) {
    page->set_data(num_pages, HEADER_NUMPAGE_OFFSET);
}
pagenum_t PageIO::FreePage::get_next_free_page_number(page_t* page) {
    return page->get_data<pagenum_t>(FREE_FREE_OFFSET);
}
void PageIO::FreePage::set_next_free_page_number(page_t* page, pagenum_t next_free_page_number) {
    page->set_data(next_free_page_number, FREE_FREE_OFFSET);
}
```

Using the `get_data()` and `set_data()` interface, it provides more human-friendly interfaces.

---

### Implementations

-   `get_data`

    ```cpp
    template<class T>
    T page_t::get_data(uint64_t offset) {
        offsetCheck<T>(offset);
        T ret;
        memcpy(&ret, data + offset, sizeof(T));
        return ret;
    }
    template<class T>
    void page_t::get_data(T* dest, uint64_t offset) {
        offsetCheck<T>(offset);
        memcpy(dest, data + offset, sizeof(T));
    }
    ```

    -   How it works
        -   At byte level, it copies contents of the data, from a appropriate offset to the variable.

-   `set_data`

    ```cpp
    template<class T>
    void page_t::set_data(const T src, uint64_t offset) {
        offsetCheck<T>(offset);
        memcpy(data + offset, &src, sizeof(T));
    }
    ```
    -   How it works
        -   At byte level, it copies contents of given parameter, interpreting it as a byte array, to the appropriate offset of data field.

---

### Disk Space Manager APIs

-   `file_open_database_file`
    -   Open existing database file or create a new one if it does not exist.
    -   Initial file size is set to 10 MiB by default.
    -   Implementation:
        1. opens the file with `open()`, remembering file descriptor for future use.
        2. If the size of the file is greater than 0, goto 5.
        3. With a for loop, initialize the free pages (2559 pages).
        4. Write header page.
        5. return the file descriptor.
-   `file_alloc_page()`
    -   This method allocates an on-disk page from the free page list.
    -   Doubles the file space if there is no free pages
    -   Implementation:
        1. Read the header page to get the next free page number.
        2. If there is no free pages left, new pages are allocated. (double the current size)
        3. Re-write the header page with new next free page number.
        4. Return the page number of the allocated page.
-   `file_free_page()`
    -   This method frees an on-disk page from the free page list.
    -   Implementation:
        1. Read the header page to get the next free page number.
        2. Overwrite the given page with a free page with next free page number equal to header's next free page number.
        3. Re-write the header page with new next free page number.
-   `file_read_page()`
    -   This method reads the on-disk page into the given buffer.
    -   Implementation:
        1. Read the file with the offset of pagenum\*PAGE_SIZE on the byte level, reinterpreting it as page_t object.
-   `file_write_page()`
    -   This method writes on the on-disk page from the given buffer.
    -   Implementation:
        1.  Write the given page_t object on the file with offset of pagenum\*PAGE_SIZE, reinterpreting it as byte array.
-   `file_close_database_file()`.
    -   This method closes all opened files
    -   Implementation:
        1.  Internally, a vector of file descriptors is managed. By iterating through this vector, we can close all opened files.

---

### Testing

####  File initialization

This part tests on the size of newly created files and reading, writing on header page.
1. If the database file with name `testdb` already exist, delete it.
2. Call `file_open_database_file("testdb")`.
3. Assure that the file descriptor returned is in range [0, 1023]
4. Read the header with `file_read_page`.
5. Check that the size of the file is equal to 10 MiB.
6. Check that the value saved in the first byte of header is equal to number of initial pages(2560)
7. Close the db.
####  Page Management 1 - Simple Allocation, Free

This part tests on the simple (de)allocation of the pages.
1. Open the db.
2. Read the header and allocate two pages. Assuring that both page's pagenum is the one that was on the first of the free page list.
3. Free the second page.
4. Re-read the header for sync.
5. Scan through the free page list and assure that 1. there is no page with same page number as the page that was allocated first, 2. there exists the page with same page number as the page that was freed.
6. Finally free the other file and close the db.

####  Page Management 2 - Advanced Allocation

This part tests that file size is multiplied by the factor of two, when there are no free pages left, trying to allocate new page.
1. Open the db.
2. With a for loop, allocate 2559 pages keeping the page numbers in a container. (This is the number of initial free pages)
3. Read the header and check that the size of the file and number of pages has not increased yet.
4. Allocate a new page.
5. Read the header and check that the size of the file and number of pages has increased.
6. Deallocate the pages and close the db.
####   Page I/O

1. Define a buffer variable to have size of 4096 bytes and contain random string of data.
2. Open the db.
3. Allocate a page and write that is on the buffer to the disk.
4. Read the page that was written on disk to another buffer, called dest.
5. Check that two buffers contain same material.
6. Free the page and close the db.
