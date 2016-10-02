# Sound & Music

These functions are for utilizing speakers!

---
    void la_audio_play(la_audio_t* jlau, la_sound_t* audio, float in, la_v3_t* vec);
Play "audio"

---
    void la_audio_lock(la_audio_t* jlau, la_sound_t* audio, float in, la_v3_t* vec);
Play audio, and disregard any following calls to `la_audio_lock()` with the same "audio" parameter.

---
    void la_audio_pause(la_audio_t* jlau, la_sound_t* audio);
Pause "audio"

---
    void la_audio_resume(la_audio_t* jlau, la_sound_t* audio);
Resume "audio"

---
    uint8_t la_audio_wait(la_audio_t* jlau, la_sound_t* w_audio, la_sound_t* n_audio, float in, la_v3_t* vec);
If "w_audio" has finished than play "n_audio".  Fade in for "in" seconds.  And set direction to "vec" or for omnidirectional set "vec" to NULL.

---
    void la_audio_stop(la_sound_t* audio, float out);
Fade out "audio" for "out" seconds.  Pass NULL for "audio" to fade out all audio.

---
    void la_audio_load(la_audio_t* jlau, la_sound_t* audio, la_buffer_t* zipdata, const char* filename, uint8_t music);
Load an audiotrack from a zipfile.  "audio" is an unintialized audio object.  "zipdata" is zip data.  "filename" is the file from the zip to load.  "music" is whether the audio should be used as a music track or not.

---
    la_audio_t* la_audio_init(void);
Set up audio.

---
    void la_audio_kill(la_audio_t* audio);
Close audio.

---