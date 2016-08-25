# Here are functions for sending signals between threads

Use this API to send a signal to a thread.

----

    void la_signal_init(la_signal_t* wait);

Use this function to initialize a la_signal_t.  This will make it so there is a delay in `la_signal_wait()` until you call `la_signal_send()`

----

    void la_signal_wait(la_signal_t* wait);

Wait until another thread call `la_signal_send()` on "wait"

----

    void la_signal_send(la_signal_t* wait);

Send a signal to another thread to stop waiting in `la_signal_wait()`.

----
