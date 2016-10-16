# Here is a list of functions that deal with files.

These functions uses linux-style file names regardless of which operating system you're using.
These functions all return NULL unless there is an error; then they return the error in a null-terminated string.

---

    const char* la_file_basename(char* base, const char* filename);

Get the name of the directory that "filename" is in and save it to "base".  The size of base must be equivalent to the size of "filename" minus 1.  To declare "base" correctly use: `char base[strlen(filename)];`.

---

    const char* la_file_append(const char* filename, const void* data, uint32_t size);

Append "size" bytes of "data" to the file "filename".

---

    const char* la_file_truncate(const char* filename);

Delete all of the bytes in a file, so it becomes empty.

---

    uint8_t la_file_exist(const char* path);

Returns:
- FILE_TYPE_NONE or 0 when the file "path" doesn't exist.
- FILE_TYPE_DIR or 1 when the file "path" is a directory
- FILE_TYPE_FILE or 2 when the file "path" exists and is a file.
- FILE_TYPE_UNKNOWN or 3 when the user doesn't have permission to open the file.

---

    const char* la_file_load(la_buffer_t* load, const char* file_name);

Copy contents of file "file_name" into buffer "load".

---
    const char* la_file_mkdir(const char* path);
Create a directory, and any dependencies of that directory ( like `mkdir -p` )

---
    la_list_t* la_file_ls(const char* dirname, uint8_t recursive);
Returns a list of all of the files in directory "dirname".  If "recursive" is 1 then it will also include the files inside the folders that are inside "dirname".  The returned list must be freed with `cl_list_destroy()`.

---
    const char* la_file_resloc(const char* prg_folder, const char* rname);
Returns the designated location for a resource file.  "prg_folder" is the name of the folder for all of the program's resources - it should be your name or company name followed by the name of the program or game, using an underscore as a separator (example: jeronlau_supergame ).  "rname" is the file name.  Here's an example scenario:

    la_print("resource location = %s", la_file_resloc("jeronlau_ultraprogram", "user-preferences");

Will give you the following output ( after creating the parent folder(s) ):

    resource location = /home/jeron/.aldaron/jeronlau_ultraprogram/user-preferences

---
    void la_file_rm(const char* filename);
Delete file pointed to by "filename" from the file system.

---
    char la_file_savezip(const char* package_name, const char* file_name, void *data, uint64_t data_size);
Add a file to a zip package.  "package_name" is the name of the package to add "file_name" to.  The contents to save to "file_name" is stored in "data".  "data_size" is the size of "data".

Returns 1 if file is unable to be made.  Returns 0 on success.

---
    char* la_file_compress(const char* folder);
Create zip file with the contents of the folder "folder".  Returns the name of the created package ( needs to be freed by programmer ).

---
    const char* la_file_loadzip(la_buffer_t* rtn, la_buffer_t* data, const char* file_name);
Loads file "file_name" contained within zipfile "data" and stores output in "rtn".
The return value is NULL unless there is an error.

---