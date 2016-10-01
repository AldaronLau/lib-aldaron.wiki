These are functions common to all lib-aldaron programs.

---
    void la_print(const char* format, ...);
Equivalent to printf on PCS.  On Android it writes out to the logcat.

---
    void la_panic(const char* format, ...);
Print out an error and exit.

---
    void la_dont(void* context);
Do Nothing.

---
    const char* la_error(const char* format, ...);
Returns a returnable string for a function's error.

---
    int32_t la_start(void* fnc_init, la_fn_t fnc_loop, la_fn_t fnc_kill, uint8_t openwindow, const char* name, size_t ctx_size);
Start Lib Aldaron.  It will run "fnc_init" then go into a loop of "fnc_loop" and then "fnc_kill" when the program exits.  "openwindow" is 1 if you want to open a window.  "openwindow" is 0 to have a headless program.  "name" is the name of the program.  "ctx_size" is the size of the context you'd like to allocate.