These Functions capture video & pictures from a webcam or other camera.

---
    void la_video_make_jpeg(la_buffer_t* rtn, uint8_t quality, uint8_t* pxdata, uint32_t w, uint32_t h);
Create a JPEG file from pixels "pxdata" with width "w" and height "h" and "quality" and save file to buffer "rtn".

---
    void la_video_load_jpeg(void* output, void* data, uint32_t size, uint32_t* w, uint32_t* h);
Load a JPEG from "data" of size "size".  Save width and height to "w" & "h".  Save pixels to "output".

---