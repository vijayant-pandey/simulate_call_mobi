# Voice sample analysis

Analysis of the 8 recordings in `voice_samples/`, measured on 29 Oct 2026 with Praat (via the
parselmouth library) and NumPy. All are female voices.

The numbers describe **how** each voice sounds: pitch, melody, pace, clarity and tone.
They don't capture **what** is said. The words and language weren't transcribed.

The file names (`voice_preview_<name> – <description>.mp3`) match the preview clips from
the ElevenLabs voice library.

---

## At a glance

| Voice | Typical pitch | Pitch range | Expressiveness | Pace | Tone | Clarity |
|---|---|---|---|---|---|---|
| **Anjura** | 196 Hz (lowest) | 116–254 Hz | Very expressive | Normal | Darkest, warm | Medium, a little creaky |
| **Payal** | 201 Hz (low) | 173–238 Hz | Flattest, steady | Slowest | Medium | Clear |
| **Halle** | 226 Hz (mid) | 189–286 Hz | Calm, gentle movement | Normal | Bright | Clear |
| **Zara** | 230 Hz (mid) | 162–347 Hz | Very expressive | Brisk | Dark, soft | Medium, breathy |
| **Roopa** | 243 Hz (mid-high) | 186–372 Hz | Expressive | **Fastest** | Medium-warm | Medium |
| **Ayesha** | 245 Hz (mid-high) | 187–334 Hz | Expressive | Brisk | Bright | Breathy |
| **Vidya** | 255 Hz (high) | 200–312 Hz | Moderate, steady | Fast | Medium | **Clearest** |
| **Tara** | 271 Hz (highest) | 180–426 Hz | **Most expressive** | Normal | Bright | **Most breathy** |

**Pitch for comparison:** women's voices usually average about 180–250 Hz. The app's
pitch slider for female voices covers 150–320 Hz, so all 8 fit.

---

## What each measurement means

| Measurement | Meaning |
|---|---|
| **Typical pitch** (median F0) | The voice's usual pitch, in hertz (Hz). Higher numbers sound higher. |
| **Pitch range** (10th–90th percentile) | The low and high points the voice normally reaches, ignoring rare extremes. |
| **Expressiveness** (pitch variation, in semitones) | How much the voice rises and falls. Below 3 sounds steady and even; above 5 sounds very lively and sing-song. |
| **Pitch movement** (semitones per second) | How quickly the pitch changes. Higher means a more animated, playful melody. |
| **Pace** (syllables per second while talking) | Speaking speed, excluding pauses. About 4.5 is relaxed, 5.5 normal and 6.5 or more fast. This is estimated from loudness peaks and may be off by about ±10%. |
| **Pauses** | Silences longer than 0.25 s, and their average length. |
| **Clarity** (HNR, harmonics-to-noise ratio) | How "clean" the voice is. Higher (16 dB or more) is clear and ringing; lower (12 dB or less) has more air or breath in it. |
| **Jitter and shimmer** | Small wobbles in pitch and loudness from one vocal-cord cycle to the next. Higher values sound rougher, creakier or breathier. |
| **Formants** (F1, F2, F3) | Resonances of the mouth and throat that give a voice its character, its "timbre". |
| **Tone** (spectral centroid) | The balance between bass and treble. Higher sounds brighter or crisper; lower sounds darker, softer or warmer. |
| **Loudness** (RMS and peak, dBFS) | How loud the recording is; 0 dBFS is the maximum a file can hold. |

---

## Voice by voice

### Anjura — "gentle romantic companion"
`voice_preview_anjura – gentle romantic companion.mp3`

| | |
|---|---|
| Length | 6.8 s (4.3 s of speech) |
| Typical pitch | **196 Hz** (mean 195 Hz), the lowest of the set |
| Pitch range | 116–254 Hz (13.6 semitones), with dips as low as 84 Hz and peaks up to 437 Hz |
| Expressiveness | 5.5 semitones, very expressive |
| Pitch movement | 28.6 semitones/s |
| Pace | 5.8 syllables/s while talking (normal) |
| Pauses | 1 pause, long (1.1 s) |
| Clarity | HNR 13.1 dB (medium) |
| Jitter / shimmer | 2.4% / 8.6%, the roughest of the set |
| Formants | F1 452 · F2 1751 · F3 2849 Hz |
| Tone | 1,902 Hz, the darkest and warmest |
| Loudness | −22.5 dBFS average, −4.5 dBFS peak |
| Recording | MP3, 44.1 kHz, mono, 128 kbps |

**Character:** low, warm and soft, with dramatic rises and falls. The very low dips and high
jitter point to a creaky, intimate whisper-like quality at phrase ends.

**Closest the app can get today:** female voice, pitch slider at **195 Hz**. The app's lowest
Indian English female voice (Google "ene", natural pitch 182 Hz) is the nearest match.

---

### Ayesha — "confident and encouraging"
`voice_preview_ayesha - confident and encouraging.mp3`

| | |
|---|---|
| Length | 7.9 s (5.2 s of speech) |
| Typical pitch | **245 Hz** (mean 254 Hz) |
| Pitch range | 187–334 Hz (10.0 semitones) |
| Expressiveness | 3.8 semitones, expressive |
| Pitch movement | 26.0 semitones/s |
| Pace | 6.0 syllables/s (brisk) |
| Pauses | 3, short (0.47 s average) |
| Clarity | HNR 11.5 dB (breathy) |
| Jitter / shimmer | 1.9% / 7.9% |
| Formants | F1 501 · F2 1941 · F3 2916 Hz, the most open, forward vowels |
| Tone | 2,947 Hz (bright) |
| Loudness | −23.0 dBFS average, −5.0 dBFS peak |
| Recording | MP3, 44.1 kHz, mono, 209 kbps |

**Character:** mid-high and bright, with energetic, forward vowels and a brisk pace. The breathy
quality gives it a friendly, upbeat feel.

**Closest the app can get today:** female voice, pitch slider at **245 Hz** (nearest built-in:
Google "ena", 237 Hz).

---

### Halle — "engaging, friendly and calm"
`voice_preview_halle - engaging, friendly and calm.mp3`

| | |
|---|---|
| Length | 9.0 s (6.0 s of speech) |
| Typical pitch | **226 Hz** (mean 231 Hz) |
| Pitch range | 189–286 Hz (7.2 semitones) |
| Expressiveness | 3.7 semitones, moderate |
| Pitch movement | 14.8 semitones/s, the slowest and smoothest melody |
| Pace | 5.5 syllables/s (normal) |
| Pauses | 3, medium (0.78 s average) |
| Clarity | HNR 16.2 dB (clear) |
| Jitter / shimmer | 1.3% / 6.5%, the smoothest of the set |
| Formants | F1 469 · F2 1712 · F3 2800 Hz |
| Tone | 3,335 Hz, the brightest |
| Loudness | −26.8 dBFS average, −7.8 dBFS peak (the quietest recording) |
| Recording | MP3, 44.1 kHz, mono, 128 kbps |

**Character:** a clean, bright mid-range voice with gentle, unhurried melody. The steadiest and
smoothest delivery, which makes it the easiest for regular text-to-speech to approximate.

**Closest the app can get today:** female voice, pitch slider at **225 Hz** (nearest built-in:
Google "iog", US, 226 Hz, or "ena", Indian, 237 Hz).

---

### Payal — "natural, laid-back and warm"
`voice_preview_payal - natural, laid-back and warm.mp3`

| | |
|---|---|
| Length | 13.1 s (9.5 s of speech) |
| Typical pitch | **201 Hz** (mean 204 Hz) |
| Pitch range | 173–238 Hz (5.5 semitones), the narrowest |
| Expressiveness | 2.4 semitones, the flattest and most even |
| Pitch movement | 16.2 semitones/s |
| Pace | 4.6 syllables/s, the slowest and most relaxed |
| Pauses | 3, short (0.55 s average) |
| Clarity | HNR 15.8 dB (clear) |
| Jitter / shimmer | 1.5% / 7.3% |
| Formants | F1 413 · F2 1796 · F3 2791 Hz |
| Tone | 2,589 Hz (medium) |
| Loudness | −20.4 dBFS average, −2.4 dBFS peak |
| Recording | MP3, 44.1 kHz, mono, 128 kbps |

**Character:** low-mid, relaxed and conversational, with an even, steady melody. Like Halle,
this style is relatively easy for text-to-speech to approximate.

**Closest the app can get today:** female voice, pitch slider at **200 Hz** (nearest built-in:
Google "tpf", US, 198 Hz, or "ene", Indian, 182 Hz).

---

### Roopa — "AI bestie and gossip buddy"
`voice_preview_roopa - ai bestie and gossip buddy.mp3`

| | |
|---|---|
| Length | 5.2 s (4.0 s of speech) |
| Typical pitch | **243 Hz** (mean 260 Hz) |
| Pitch range | 186–372 Hz (12.0 semitones) |
| Expressiveness | 4.3 semitones, expressive |
| Pitch movement | 30.8 semitones/s |
| Pace | **7.3 syllables/s**, the fastest by a clear margin |
| Pauses | 1, short (0.4 s) |
| Clarity | HNR 13.5 dB (medium) |
| Jitter / shimmer | 1.7% / 7.1% |
| Formants | F1 444 · F2 1822 · F3 2983 Hz |
| Tone | 2,310 Hz (medium-warm) |
| Loudness | −20.5 dBFS average, −2.8 dBFS peak |
| Recording | MP3, 48 kHz, mono, 794 kbps (high quality) |

**Character:** quick, chatty and animated, rushing through words with lots of pitch jumps. Very
lively, but hard for standard text-to-speech to imitate.

**Closest the app can get today:** female voice, pitch slider at **245 Hz** (nearest built-in:
Google "ena", 237 Hz). Matching her speed would need a speech-rate setting of about 1.4×, which
the app doesn't have yet.

---

### Tara — "girlfriend voice, feels romantic"
`voice_preview_tara - girlfriend voice, feels romantic.mp3`

| | |
|---|---|
| Length | 7.0 s (5.2 s of speech) |
| Typical pitch | **271 Hz** (mean 286 Hz), the highest |
| Pitch range | 180–426 Hz (14.9 semitones), the widest |
| Expressiveness | 5.6 semitones, the most expressive |
| Pitch movement | 45.8 semitones/s, by far the most animated |
| Pace | 5.4 syllables/s (normal) |
| Pauses | 2, short (0.36 s average) |
| Clarity | HNR 10.2 dB, the breathiest |
| Jitter / shimmer | 2.1% / 8.9% |
| Formants | F1 481 · F2 1746 · F3 2766 Hz |
| Tone | 3,267 Hz (bright) |
| Loudness | −21.7 dBFS average, −1.1 dBFS peak |
| Recording | MP3, 48 kHz, mono, 787 kbps (high quality) |

**Character:** high, airy and highly melodic, swooping across a very wide pitch range in a
soft, breathy voice. The most distinctive and the hardest for standard text-to-speech to copy.

**Closest the app can get today:** female voice, pitch slider at **270 Hz** (nearest built-in:
Google "enc", Indian, 276 Hz).

---

### Vidya — "chatty, bright and friendly"
`voice_preview_vidya - chatty, bright and friendly.mp3`

| | |
|---|---|
| Length | 5.4 s (4.6 s of speech) |
| Typical pitch | **255 Hz** (mean 255 Hz) |
| Pitch range | 200–312 Hz (7.7 semitones) |
| Expressiveness | 2.9 semitones, steady |
| Pitch movement | 21.5 semitones/s |
| Pace | 6.1 syllables/s (fast), with almost no pauses |
| Pauses | 1, short (0.34 s) |
| Clarity | HNR 17.1 dB, the clearest |
| Jitter / shimmer | 1.7% / 7.1% |
| Formants | F1 375 · F2 1700 · F3 2742 Hz, the most closed and rounded vowels |
| Tone | 2,700 Hz (medium) |
| Loudness | −24.2 dBFS average, −1.8 dBFS peak |
| Recording | MP3, 44.1 kHz, mono, 128 kbps |

**Character:** a high, clean, ringing voice that talks quickly and continuously but keeps the
pitch fairly steady. Clear rather than breathy.

**Closest the app can get today:** female voice, pitch slider at **255 Hz** (nearest built-in:
Google "ena", 237 Hz). Matching her speed would need about 1.2× speech rate.

---

### Zara — "soft, professional and gentle"
`voice_preview_zara - soft, professional and gentle.mp3`

| | |
|---|---|
| Length | 8.7 s (5.7 s of speech) |
| Typical pitch | **230 Hz** (mean 245 Hz) |
| Pitch range | 162–347 Hz (13.2 semitones), with dips to 86 Hz |
| Expressiveness | 5.6 semitones, very expressive |
| Pitch movement | 31.1 semitones/s |
| Pace | 6.4 syllables/s (brisk) |
| Pauses | 4, short (0.44 s average), the most pauses |
| Clarity | HNR 13.1 dB (medium, soft) |
| Jitter / shimmer | 2.4% / 9.0%, the highest shimmer |
| Formants | F1 436 · F2 1938 · F3 2966 Hz |
| Tone | 1,997 Hz (dark and soft) |
| Loudness | −22.9 dBFS average, −2.0 dBFS peak |
| Recording | MP3, 48 kHz, mono, 784 kbps (high quality) |

**Character:** a soft, dark, slightly breathy mid-range voice with lively melody and frequent
short pauses. Gentle, but with more movement than "professional" suggests.

**Closest the app can get today:** female voice, pitch slider at **230 Hz** (nearest built-in:
Google "ena", 237 Hz).

---

## What this means for options A, B and C

**C. Matching pitch and speed with the phone's voice**
- **What matches:** the typical pitch, set with the slider. Speed would match too if a
  speech-rate setting were added; the app doesn't have one yet.
- **What doesn't match:** the timbre (formants, brightness), the breathiness and the expressive
  melody. These voices swing over 5–15 semitones, while built-in text-to-speech stays much flatter.
- **Result:** at best a voice "in the same range". The closest fits are the steadier voices,
  **Payal, Halle and Vidya**. Expressive voices such as **Tara, Anjura, Zara and Roopa** won't
  sound like themselves.

**A. Playing the recordings themselves**
- Sounds exactly like the voice, but only says what's in each clip. These clips are 5–13 seconds
  long and contain whatever the preview says, not your own text.

**B. Using the voice service these samples come from**
- These look like ElevenLabs voice-library voices, so no cloning should be needed: the app could
  ask that service to read **your typed text in that exact voice** and play the result during
  the call.
- Needs internet when you schedule the call, an ElevenLabs account and API key, and depending on
  usage a paid plan.
- This is the only option that gives these voices saying any text you type.

---

## How the numbers were measured

- **Pitch:** Praat's autocorrelation pitch tracker, every 10 ms, searching 75–500 Hz.
  Median and percentiles are used because rare tracking errors and creaky phrase endings
  pull the mean around.
- **Pace:** syllables estimated from voiced loudness peaks that rise at least 2 dB above the
  previous dip, in the style of de Jong and Wempe (2009). Treat these as estimates.
- **Pauses:** stretches more than 25 dB below the recording's loud speech, lasting 0.25 s or longer.
- **Jitter, shimmer and HNR:** Praat's standard voice-report settings.
- **Formants:** Praat Burg method, up to 5 formants below 5.5 kHz, medians over voiced frames.
- **Tone:** spectral centroid of the whole recording.
