# Window

---
    void la_window_name(la_window_t* window, const char* window_name);
Change the window's name to "window_name".  You may never need to use this because the window is automatically named the name of your program.

---
    void la_window_icon(la_window_t* window,la_buffer_t* buffer,const char* fname);
Change window's icon.  "buffer" is zip data, and "fname" is the name of the file inside the zip to load as a window icon.

---