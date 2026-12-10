# Voice-over

## Casting
- Audition 3–4 voices on ONE hard line (mixed Hindi + English + a number + the brand name).
- Transcribe each with Whisper (`--language hi`, model medium or large-v3; small drops aspiration like भ→ब). Compute CER against the script. Lower = better.
- Pick by CER **and** by age/gender fit (pitch is a good age cue). Give the user 2–4 short samples when the ear decides.
- One voice + one engine per character for the whole video. Never mix takes across engines.
- Some voices fail specific words (e.g. turn "कमेटी" into something else) — re-cast rather than fight it.
- Engines that can't speak a language (e.g. Telugu) return long junk audio: sanity-check durations.

## Writing the line for TTS
- Pure Hindi words → Devanagari. English words → Latin letters inside the Devanagari sentence.
- Acronyms → Devanagari letters as one word for TTS (ईएमआई, केवाईसी, यूपीआई, ओटीपी). Hyphenated letters (ई-एम-आई) come out with gaps.
- Rephrase number words that fail ("साढ़े" often breaks → say it another way).
- Avoid words the engine confuses ("ऐप्स" heard as "आपस" → "app" in Latin or another word).
- Some engines insert random pauses on "…" — use commas/full stops there.

## Emotion
- Plan an emotion per line (worried → hopeful → relieved).
- ElevenLabs-style engines act inline tags: `[sighs]`, `[laughs softly]`, `[worried, low]`, `[relieved, happy]`, `[out of breath]`. Tags are acted, not read (verify with Whisper).
- Some engines silently ignore emotion parameters — check the job really used them.
- Exception: calm presenter/B2B host = measured, confident, no drama.

## One take, then split
1. Generate the whole script in one take with tags inline.
2. Whisper with word timestamps.
3. Split into per-line files at real pauses, anchored on the first word of the next line.
4. If any line is wrong → regenerate the whole take, not one line (single re-voiced lines sound like another person).
5. Speed: `atempo` 1.05–1.15 for slow voices; time-fit character lines to clip mouth timings if needed.

## Final check
Whisper the finished mix; captions must match word for word.
