# Functions for buffers

Easier string and data management.

---
    void la_buffer_init(la_buffer_t* buffer);
Initialize a buffer at the minimum size.

---
    void la_buffer_free(la_buffer_t* buffer);
Free a buffer.

---
    void la_buffer_fromdata(la_buffer_t* buffer, const void *data, uint32_t size);
Initialize a buffer from data.  "data" is data to copy into the buffer.  "size" is how many bytes to copy into the buffer.  "buffer" is the buffer.

---
    void la_buffer_fromstring(la_buffer_t* buffer, const char* string);
Initialize a buffer from a NULL-terminated string.  Equivalent to `la_buffer_fromdata(buffer, string, strlen(string));`

---
    uint8_t la_buffer_byte(la_buffer_t* buffer);
Returns the byte at the cursor in "buffer".

---

    void la_buffer_resize(la_buffer_t* buffer);

Resizes the buffer if the cursor is at the end of the buffer.

---
    void la_buffer_format(la_buffer_t* buffer, const char* format, ...);
Format the data in a buffer like `printf()`.

---
    void la_buffer_read(la_buffer_t* buffer, void* var, uint32_t varsize);
Copy "varsize" bytes of "buffer"'s data at it's cursor into "var".

---
    void la_buffer_write(la_buffer_t* buffer, const void* var, uint32_t varsize);
Add "varsize" bytes of "var" at the cursor of "buffer".  This function will overwrite any existing data at & after the cursor.

---
    void la_buffer_del(la_buffer_t* buffer);
Delete byte at cursor in "buffer".

---
    void la_buffer_ins(la_buffer_t* buffer, uint8_t pvalue);
Inserts a byte at cursor in "buffer".  If not enough size is available, the new memory will be allocated. Value 0 is treated as null byte - don't use.

---
    char* la_buffer_tostring(la_buffer_t* buffer);
Convert "buffer" into a string.

---
    uint8_t la_buffer_next(la_buffer_t* buffer, const char* particle);
Tests if the text at the cursor in "buffer" is equivalent to "particle".  Returns 1 if particle is found at the cursor.  Returns 0 if particle is not at the cursor.

---