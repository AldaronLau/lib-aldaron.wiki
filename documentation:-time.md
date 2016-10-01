# Time

Functions that handle time:

---
    void la_time_sleep(double seconds);
Do nothing for the number of seconds specified.

---
    double la_time(void);
Get the number of seconds since the start of the program

---
    double la_time_pulse(void);
At the start of each second this function returns 0.  Near the end it gets close to 1, then goes back to zero.

---
    double la_time_timer(double* timer);
Return the number of seconds since the last call to `la_time_timer()`.

---
    double la_time_regulatefps(double* timer, uint8_t* on_time);
Wait until 1/60th of a second has passed since the last call to `la_time_regulatefps()`.  If it goes overtime the value at "on_time" is set to 0, otherwise ( if it has time to spare ) it is set to 1.

---