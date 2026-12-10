# Lip-sync recipes (cheapest first)

## A. 2D puppet mouth-flap — 0 video credits
1. Flat 2D character sheet on a solid key colour (e.g. magenta), then poses with the sheet as reference.
2. For each talking pose, a second image: "recreate pixel-identical, ONLY the mouth open".
3. Key out the background, align the open image to the closed one (ECC), paste ONLY the mouth region → no jitter.
4. In the render: mouth open when that line's VO loudness (RMS) > ~18 %, animate "on 2s" at 15 fps, add idle bob and pop entries.
Exact sync, ~15 images total. Great for cartoon explainers.

## B. Omni-reference video with your VO as audio reference
- Start image = the character still; audio reference = your final VO line; 480p is much cheaper than 720p (quote both).
- The model may re-speak slightly slower → time-warp the video between phrases (silencedetect) to land on your audio. Expect lips 0.1–0.3 s off; check by eye.

## C. Model speaks, then one voice-change pass
- Let the video model generate its own speech (synced by construction). Whisper-check it, trim gibberish tails (freeze the frame there).
- Assemble the whole track, wrap it in a black video, run ONE voice-change into your chosen voice. Timing holds to ~0.05 s and every segment has the same voice.

## Don'ts
- Don't lay fresh TTS over a clip whose lips were animated for different audio (mismatch is obvious).
- Don't stage multiple speaking characters in one AI clip — lines get given to the wrong person.
- Watch for over-acting (wide grins, eyebrow raises, head bobbing); prompt "calm, subtle micro-expressions" + a negative list for presenter types.
