# Sound

- **BGM always**, mood matched to the story; let it shift at the turn (soften at the problem beat, lift at the brand reveal).
- **SFX sparingly:** only on a real visible action (tap, door, page turn) or one accent on the hook/end card. ~3–5 per 30 s, never one per shot. No decorative whoosh/pop/ding on every text animation.
- **Levels:** VO lead ≈ −16 LUFS integrated, peaks ≤ −3 dBFS. BGM −18 to −22 dB under VO, ducked ~6 dB while VO plays. SFX below VO. Gentle compression + high-pass on VO. Normalise once at the end.
- **No dead silence:** loops with silent bars + a ducking dip can drop the mix to < −50 dB and sound like the video froze. Run `ffmpeg -i out.mp4 -af silencedetect=n=-50dB:d=0.25 -f null -` and fix any gap except a short lead-in.
- Listen to the full mix before delivering.
