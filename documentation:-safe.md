# Functions for accessing protected variables.

Protected variables must be read and written to using these functions, so they are thread safe.

----

    void la_safe_set_float(safe_float_t* var, float value);
    void la_safe_set_uint8(safe_uint8_t* var, uint8_t value);
    void la_safe_set_uint16(safe_uint16_t* var, uint16_t value);
    void la_safe_set_uint32(safe_uint32_t* var, uint32_t value);
    void la_safe_set_int8(safe_int8_t* var, int8_t value);
    void la_safe_set_int16(safe_int16_t* var, int16_t value);
    void la_safe_set_int32(safe_int32_t* var, int32_t value);

Set the value of "var" to "value"

----

    float la_safe_get_float(safe_float_t* var);
    uint8_t la_safe_get_uint8(safe_uint8_t* var);
    uint16_t la_safe_get_uint16(safe_uint16_t* var);
    uint32_t la_safe_get_uint32(safe_uint32_t* var);
    int8_t la_safe_get_int8(safe_int8_t* var);
    int16_t la_safe_get_int16(safe_int16_t* var);
    int32_t la_safe_get_int32(safe_int32_t* var);

Get the value of "var".

----