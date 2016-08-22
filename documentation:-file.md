# Here is a list of functions that deal with files.

These functions uses linux-style file names regardless of which operating system you're using.
These functions all return NULL unless there is an error; then they return the error in a null-terminated string.

---

    const char* la_file_basename(char* base, const char* filename);

Get the name of the directory that "filename" is in and save it to "base".  The size of base must be equivalent to the size of "filename" minus 1.  To declare "base" correctly use: `char base[strlen(filename)];`.

---

    const char* la_file_append(const char* filename, const void* data, size_t size);

Append "size" bytes of "data" to the file "filename".

---

    const char* la_file_mkdir(const char* path);

Create a directory, and any dependencies of that directory ( like `mkdir -p` )

---