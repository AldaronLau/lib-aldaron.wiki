# Functions for starting / stopping threads

Use these functions to make / stop threads.

---
    const char* la_thread_new(la_thread_t* thread, la_thread_fn_t fn, const char* name, void* data);
Create a new thread.  Returns NULL, unless there is an error, then a string containing the error is returned.  "thread" is a pointer to an uninitialized la_thread_t.  "fn" is a function: `int32_t fn(void* data);`.  "name" is the name of the thread.  "data" is a pointer to data that will be passed to the thread.

---
    int32_t la_thread_old(la_thread_t* thread);
Wait for a thread to finish.  "thread" is a pointer to a la_thread_t initialized with `la_thread_new()`.  This function returns the value returned from the thread ( return value of "fn" parameter in `la_thread_new()` ).

---
    uint64_t la_thread_current(void);
Returns an arbitrary number used to identify the current thread.

---