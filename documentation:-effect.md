# Effect!

Draw fancily.

---
    void la_effect_light(la_ro_t* ro, la_light_t* lights, uint8_t light_count, la_v3_t material_brightness);
Draw an "ro" with lighting effects.  "lights" is an array of lights to shine at the vertex object.  "lightcount" is how many lights are in the array, and "material_brightness" is an RGB color that defines how the "ro" looks.

---
    void la_effect_fade(la_ro_t* ro, float a);
Draw an "ro", multiplying each pixel's alpha value by "a".

---
    void la_effect_hue(la_ro_t* ro, float c[]);
Draw an "ro", changing the hue of each pixel.  "c" is the new hue, and RGBA color.

---