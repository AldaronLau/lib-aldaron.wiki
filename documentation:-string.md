# String Functions
These functions are for interpreting and editing strings ( char * ).

----
    const char* la_string_ffloat(float value);
Convert a double to a string. The string returned is an instant, so if you don't use it right away, it may be freed or replaced with another variable.

----
    uint32_t la_string_upto(const char* string, char chr);
Returns the number of characters in `string` until `chr` is a character.

----