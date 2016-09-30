# Here is a list of functions for dealing with dynamic memory

These functions are for manipulating memory.

----

    uint64_t la_memory_used(void);

Get the number of bytes of RAM that the program is using.

----

    void* la_memory_clear(void* data, uint64_t size);

Sets the first "size" bytes of "data" to 0 (uint8_t).
This function returns "data".

----

    void* la_memory_copy(const void* src, void* dst, uint64_t size);

Copy "size" bytes from "src" to "dst".
This function returns "dst".

----

    void* la_memory_stringcopy(const char* src, char* dst, uint64_t size);

Copy "size" bytes of a string from "src" to "dst", and add a null terminating byte.
So, "dst" must have "size" + 1 bytes allocated to prevent memory errors.
This function returns "dst".

----

    void* la_memory_makecopy(const void* data, uint64_t size);

Allocate new dynamic memory of "size" bytes,  And copy "size" bytes of "data" to it.
This function returns a copy of "data".

----

    void* la_memory_allocate(uint64_t size);

Allocate new dynamic memory of "size" bytes.  The memory is initialized to 0.
This function returns a pointer to the newly allocated dynamic memory.

----

    void* la_memory_resize(void* data, uint64_t size);

Resize data allocated with `la_memory_allocate()` to "size" bytes.  The new memory is not initialized.

----

    void* la_memory_free(void* data);

Free dynamic memory "data".
This function returns NULL.  I recommend you use it like this: `data = la_memory_free(data)`.

----

    void* la_memory_instant(void);

Get a piece of memory to be used instantly.  Any calls to la_memory_instant() on the same thread following the first call disqualifies the old memory.

----

    const char* la_memory_dtostr(float value);

Convert a double to a string.  The string returned is an instant, so if you don't use it right away, it may be freed or replaced with another variable.

----