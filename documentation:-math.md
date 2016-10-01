# Functions for doing math

----
    uint32_t la_math_random(uint32_t a);
This function returns a random integer from 0 to "a".

----
    double la_math_add01(double v1, double v2);
Add "v1" and "v2", Keeping within a range of 0-1.  If v1 + v2 is more than one, the number will be subtracted from until it isn't.  For example `la_math_add01(.5, .6);` will return `.1`.  The same rules go for if it's less than one.

----
    double la_math_dif01(double v1, double v2);
Find the smallest difference between "v1" and "v2".  "v1" and "v2" must be within a range of 0-1.  The returned value will also be within a range of 0-1.

----
    void la_math_v3_add(la_v3_t* v1, la_v3_t v2);
Add a vector ("v2") onto another vector ("v1"). ( Think of it like this: v1 += v2; )

----
    void la_math_v3_sub(la_v3_t* v1, la_v3_t v2);
Subtract a vector ("v2") from another vector ("v1"). ( Think of it like this: v1 -= v2; )

----