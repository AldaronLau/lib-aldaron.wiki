# Functions for accessing protected variables.

Protected variables must be read and written to using these functions, so they are thread safe.

----

    void la_safe_set_float(safe_float_t* var, float value);
    void la_safe_set_uint8(safe_uint8_t* var, uint8_t value);
    void la_safe_set_uint16(safe_uint16_t* var, uint16_t value);
    void la_safe_set_uint32(safe_uint32_t* var, uint32_t value);

Set the value of "var" to "value"

----

    float la_safe_get_float(safe_float_t* var);
    uint8_t la_safe_get_uint8(safe_uint8_t* var);
    uint16_t la_safe_get_uint16(safe_uint16_t* var);
    uint32_t la_safe_get_uint32(safe_uint32_t* var);

Get the value of "var".

----