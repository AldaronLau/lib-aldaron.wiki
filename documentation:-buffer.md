# Functions for buffers

Easier string and data management.

----

    uint8_t la_buffer_byte(la_buffer_t* buffer);

Returns the byte at the cursor in "buffer".

----

    void la_buffer_resize(la_buffer_t* buffer);

Resizes the buffer if the cursor is at the end of the buffer.

----