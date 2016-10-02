# Render Text

Use these functions to draw text on the screen.

---
    void la_text(la_window_t* window, const char* format, ...);
Draw text onto the screen.  Text is read from "format".

---
    void la_text_centered(la_window_t* window, const char *str, float y, float* color);
Draw text at y position "y", and with color "color".  Text is read from "str".

---