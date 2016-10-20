# Window

---
    void la_window_fullscreen(la_window_t* window, uint8_t is);
Set fullscreen or not.  Default is not fullscreen.

---
    void la_window_fullscreen_toggle(la_window_t* window);
Toggles between fullscreen and not.

---
    uint16_t la_window_width(la_window_t* window);
Returns width in pixels, of the window.

---
    uint16_t la_window_height(la_window_t* window);
Returns height in pixels, of the window.

---
    void la_window_name(la_window_t* window, const char* window_name);
Change the window's name to "window_name".  You may never need to use this because the window is automatically named the name of your program.

---
    void la_window_icon(la_window_t* window,la_buffer_t* buffer,const char* fname);
Change window's icon.  "buffer" is zip data, and "fname" is the name of the file inside the zip to load as a window icon.

---
    float la_window_h(la_window_t* window);
Get window's height minus the size of a banner, if there is one.

---
    void la_window_clear(float r, float g, float b, float a);
Clear the window ( or current pre-renderer ) to one color.

---