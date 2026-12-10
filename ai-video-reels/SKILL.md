---
name: ai-video-reels
description: Plan, voice, generate and assemble short AI video ads/reels (9:16 + 16:9) for Indian brands in Hindi/Hinglish, on a tight credit budget. Use when the user asks for a reel, ad video, explainer, story episode or talking-head clip made with AI image/video/voice tools (Higgsfield, ChatGPT images, Google Flow/Veo, ElevenLabs) plus local ffmpeg/HTML assembly.
---

# AI Video Reels — the working playbook

Lessons from ~3 months of making daily brand reels and ads. Every rule here came from a real rejection; follow them in order.

## 0. Before anything is generated

1. **Plan first, generate after approval.** Send the user:
   - a timeline table: `Time | Spoken line | What is on screen | Model | Credits`
   - assets you will use (stills, screens, voices, BGM), and the total credit estimate.
   Then ask "Generate karun?" — spend nothing until they say yes. Small layout test stills are fine.
2. **Budget cap per video** (default 60 credits, images + clips + audio together). Quote every planned call with the cost tool first, total it, and fit the plan under the cap. If it can't fit, propose a cheaper version.
3. **Check the balance** before planning; if it is short, say so up front (and when the plan renews).
4. **Split tools by cost:** stills/characters/props from ChatGPT or Google Flow in the browser (free on a subscription); paid video credits only for motion clips and voices.
5. Read the brand's style guide and past finals before any brand graphic. Pass real logo/mascot artwork as an image reference — never describe a logo in words.

## 1. Script

- **30 s default** (ads 15 s). 5–6 shots, cuts every 1–2 s, punch-in zooms.
- **Hook in the first 1–2 s** (a question, a bold line, a striking visual). Measure it: 3-second-view rate per impression. A cartoon/character hook beat plain UI hooks in our tests.
- **Natural flow:** who/where → problem → brand. Never start "from anywhere", never open with a checklist.
- Write like a real person telling their story, with concrete details, not ad copy.
- **Vary how the character discovers the brand** — a friend's tip, searching, already has the app. Don't reuse one device ("saw the ad") until it feels repeated.
- **Mostly VO, minimal on-camera dialogue.** Multi-character dialogue skits kept breaking lip-sync — dropped. At most one short on-camera line, single speaker, close-up. Never play VO over a visibly talking face.
- Emotional, relatable Indian slice of life; brand revealed near the end.
- Money asked from friends/family = chat-UI motion graphic (neutral, never WhatsApp branding).
- Respect the brand's claims list (what it is / is not: app vs website, lends vs doesn't). Never invent features.
- For ad platforms: keep a policy-safe wording list (no guaranteed approval, no "instant money" claims, fine-print line).

## 2. Voice-over (the part users notice most)

See `references/voice.md` for the details. Short version:
- **Every line must carry emotion.** Default = ElevenLabs-style engine with inline acted tags (`[worried, low]`, `[sighs]`, `[relieved, happy]`). Flat reads get rejected.
- **Script spelling:** pure Hindi in Devanagari; English words in Latin letters inside the line ("Notes के अंदर आप properly update करें"); acronyms in Devanagari letters for TTS (ईएमआई, केवाईसी, यूपीआई) and Latin only on screen.
- **Cast by measurement, not by guess:** audition 3–4 voices on one hard line, Whisper-transcribe, keep the lowest CER that fits the character's age.
- **Generate the whole script as ONE take**, split it at real pauses. Re-voicing a single line makes it sound like a different person — re-do the full take instead.
- **Whisper-check every line** (medium/large; small is too weak). Rephrase words that fail.
- Brand name: if TTS keeps mangling it, use a recorded human clip of the name.
- Calm/B2B host characters: measured delivery, no drama (overrides the emotion rule).

## 3. Images & clips

- One consistent character: make a character sheet, pass it as an image reference on every shot (not as text). Keep the face, clothes, room consistent.
- Name ≠ specification: deities, mascots, props — list the physical features and zoom-check the result.
- **Phones on screen = the real app screen, always.** Never blank, black or AI-invented UI. See `references/phone-screens.md`.
- Image models redraw UI text (misspellings) → warp the real crisp screen onto the generated phone locally.
- Realism: avoid models whose acting looks AI (we rejected Wan). Do a short paid test before committing to a realistic UGC look.
- Lip-sync options, cheapest first: (a) 2D puppet mouth-flap driven by VO loudness — 0 video credits; (b) Seedance-type omni-reference with your VO as audio reference; (c) let the model speak, then voice-change the whole track into one voice (timing holds). See `references/lipsync.md`.
- Get many cuts from few clips: re-cut, punch-ins, speed ramps, camera moves done locally.
- Remove small props / watermarks locally (OpenCV inpaint, ffmpeg `delogo`) instead of regenerating.
- If a generator blocks a prompt (third-party content), don't fight it — make that shot a still + motion locally and move on.

## 4. Assembly (local, 0 credits)

- HTML/CSS scenes rendered frame-by-frame with Puppeteer (or Swift/ffmpeg) → full control of text, captions, phone screens, end cards.
- Captions and on-screen text must match the **final** VO take word for word.
- Motion-graphic pills/labels never sit on a phone screen or a face; elements never touch each other.
- 16:9 is its own layout (fill the frame), never a pasted 9:16.
- End card: logo + CTA exactly as the brand uses it (e.g. "<App> · Play Store पर").
- Sound: see `references/audio.md` — BGM always, SFX sparingly (3–5 per 30 s), VO ≈ −16 LUFS, BGM ducked under it, no dead-silence gaps.

## 5. QA before delivering (every time)

- 1 fps contact sheet + full-res zoom of every phone, logo, text and face frame.
- `ffmpeg -af silencedetect=n=-50dB:d=0.25` on the final mix — any gap except the lead-in = fix.
- Whisper the final audio once more against the captions.
- Check logic slips (two phones in one hand, wrong amount on screen, night VO on a day shot).
- Open the final video for the user; copy it to the finals folder with a dated name.
- Long renders/uploads: show a live progress bar.

## 6. After it runs as an ad

Read the numbers per creative: installs/results, cost per result, hook rate (3-s plays ÷ impressions), hold (plays at 25/50/75/100 %), average watch time. Turn off creatives with spend and zero results after a fair test, give budget room to cheap winners, and build the next creative from what the data says (e.g. best hook + best body). Give a new campaign 2–3 days of learning before judging.

## References
- `references/voice.md` — casting, TTS spelling rules, one-take split, Whisper QA
- `references/phone-screens.md` — real-screen phone mockups that hold up when zoomed
- `references/lipsync.md` — three lip-sync recipes with costs
- `references/audio.md` — BGM/SFX/levels
- `references/workflow-checklist.md` — copy-paste checklist for every job
