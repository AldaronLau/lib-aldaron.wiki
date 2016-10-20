# RO ( Render-able Objects )

These functions manipulate ro's.  You must use them to draw on the screen.

---
    void la_ro_rect(la_window_t* window, la_ro_t* ro, float w, float h);
Resize an "ro" to a rectangle with width and height "w" & "h".

---
    void la_ro_color_tris(la_window_t* window, la_ro_t *ro, float* triangles, float* colors, uint32_t tricount);
Set an "ro" to vector graphics based on a sequence of triangles.  "triangles" is an array of triangles ( 9 floats per triangle: XYZ * 3).  "colors" is an array of colors, 1 color for each vertex.  "tricount" is how many triangles.

---
    void la_ro_plain_tris(la_window_t* window, la_ro_t *ro, float* triangles, float* colors, uint32_t tricount);
Set an "ro" to vector graphics based on a sequence of triangles.  "triangles" is an array of triangles ( 9 floats per triangle: XYZ * 3).  "colors" is a color - 4 floats (RGBA).  "tricount" is how many triangles.

---
    void la_ro_color_rect(la_window_t* window, la_ro_t* ro, float* colors, float w, float h);
Set an "ro" to a gradient rectangle with width and height "w" & "h".  "colors" is 4x4 array of 4 colors with RGBA Channels.

---
    void la_ro_plain_rect(la_window_t* window, la_ro_t* ro, float* colors, float w, float h);
Set an "ro" to a single color rectangle with width and height "w" & "h".  "colors" is an array of 4 values: RGBA.

---
    void la_ro_image_rect(la_window_t* window, la_ro_t *ro, uint32_t tex, float w, float h);
Set an "ro" to a textured rectangle with width and height "w" & h". "tex" is a texture id.

---
    void la_ro_change_orient(la_ro_t *ro, uint8_t orient);
Change the orientation of an "ro".  "orient" is 0 for normal rendering, 1 for upside-down rendering, and 2 for backwards rendering.

---
    void la_ro_change_image(la_ro_t *ro, uint32_t img, uint8_t w, uint8_t h, int16_t map, uint8_t orient);
Change the texture of an "ro" to image "img".  Optionally use texture map: "w" is how many characters wide the texture is. "h" is How many characters high the texture is.  "map" is The character value to map.  Set "map" to -1 for full texture ( not using character map ).  When "map" is -1, "w" and "h" are ignored.  "orient" is 0 for normal rendering, 1 for upside-down rendering, and 2 for backwards rendering.

---
    void la_ro_change_color(la_ro_t* ro, float* rgba);
Change the colors (gradient) of an "ro" to "rgba".

---
    void la_ro_change_plain(la_ro_t* ro, float* rgba);
Change the color of an "ro" to "rgba".

---
    void la_ro_move(la_ro_t* ro, la_v3_t pos);
Move an "ro" to "pos".

---
    void la_ro_draw_shader(la_ro_t* ro, jlgr_glsl_t* sh);
Draw "ro" on the screen using shader "sh".

---
    void la_ro_draw(la_ro_t* ro);
Draw "ro" on the screen.

---
    void la_ro_pr(void* context, la_window_t* window, la_ro_t* ro, la_fn_t drawfn);
Render onto the "ro" using pre-rendering.  "drawfn" is the function that draws onto the "ro".

---
    float la_ro_ar(la_window_t* window);
Get the aspect ratio of the current pre-renderer (y:x).  Usable as height of pre-renderer on coordinate grid.

---
    uint8_t la_ro_collide(la_ro_t *ro1, la_ro_t *ro2);
Returns 1 if the two renderable objects collide, otherwise returns 0.

---
    void la_ro_clamp(la_v3_t xyz, la_ro_t *ro, la_v3_t* rtn);
Clamp a coordinate ( "xyz" ) to an renderable object ( "ro" ) and write it to "rtn".

---
    void la_ro_free(la_ro_t *ro);
Free an "ro".

---