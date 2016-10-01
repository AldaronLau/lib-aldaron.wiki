# List!

la_list_t is equivalent to cl_list ( clump linked list ).

---
    void la_list_alphabetize(la_list_t *list);
Arrange the items of "list" in alphabetical order.

---
    void la_list_iterate(void* context, la_list_t *list, la_iterator_fn_t fn);
Iterate through a clump list.  "context" is passed to "fn".  "list" is the list to iterate through.  "fn" is the function that does something with the data.

Note: la_iterator_fn_t = `void fn(void* context, void* data);`

---