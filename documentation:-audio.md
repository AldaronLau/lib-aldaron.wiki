# Sound & Music

---
    void la_audio_play(la_audio_t* jlau, la_sound_t* audio, float in, la_v3_t* vec);

---
    void la_audio_lock(la_audio_t* jlau, la_sound_t* audio, float in, la_v3_t* vec);
---

    void la_audio_pause(la_audio_t* jlau, la_sound_t* audio);
    void la_audio_resume(la_audio_t* jlau, la_sound_t* audio);
---
    uint8_t la_audio_wait(la_audio_t* jlau, la_sound_t* w_audio, la_sound_t* n_audio, float in, la_v3_t* vec);

---
    void la_audio_stop(la_sound_t* audio, float out);

---
    void la_audio_load(la_audio_t* jlau, la_sound_t* audio, la_buffer_t* zipdata, const char* filename, uint8_t music);

---
    la_audio_t* la_audio_init(void);

---