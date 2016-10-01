# Mode

Programs often have multiple states or "screens".  In lib-aldaron these are called "modes".  They are optional to use.

---
    void la_mode_init(void* context, la_mode_t* mode, la_mode_t newmode);
Set the initial "mode" to "newmode".

---
    void la_mode_change(void* context, la_mode_t* mode, la_mode_t newmode);
Change the "mode" from "mode" to "newmode".

---
    void la_mode_run(void* context, la_mode_t mode);
Run the "mode"'s loop.

---