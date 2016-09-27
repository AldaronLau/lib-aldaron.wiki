# Functions for buffers

Easier string and data management.

----

    void la_buffer_init(la_buffer_t* buffer);

Initialize a buffer at the minimum size.

----

    uint8_t la_buffer_byte(la_buffer_t* buffer);

Returns the byte at the cursor in "buffer".

----

    void la_buffer_resize(la_buffer_t* buffer);

Resizes the buffer if the cursor is at the end of the buffer.

----

    void la_buffer_format(la_buffer_t* buffer, const char* format, ...);

Format the data in a buffer like `printf()`.

----

    void la_buffer_add(la_buffer_t* buffer, const void* var, uint32_t varsize);
Add "varsize" bytes of "var" at the cursor of "buffer".  This function will overwrite any existing data at & after the cursor.

----