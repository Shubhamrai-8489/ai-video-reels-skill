# Phone screens that survive a zoom

Rule: any visible phone screen shows the brand's REAL screen, edge to edge. Never black, blank, half-empty or invented UI. Blur private data (names, amounts) on real screenshots.

## Generating the phone shot
1. Before writing the image prompt, build a mockup: the real screen inside a black bezel on a plain background.
2. Attach (a) that mockup and (b) the character's previous still to the image prompt, and ask for the phone to show exactly that screen.
3. Never prompt "phone with a black screen" and paste later as the plan — that was rejected three times.

## Fixing the screen (image models redraw UI text badly)
After the still has the right pose and a lit screen:
1. Find the glass = the hole inside the black bezel ring (contour hierarchy works whatever the old screen shows).
2. Line-fit the 4 sides (skip corners) → perspective quad.
3. Warp the real crisp screen at 3× resolution, paste only inside the smoothed glass mask so the bezel and rounded corners stay real.
4. Pad the status bar away from rounded corners; draw the notch/punch-hole into the screen, not over a title.
5. Match scene brightness (≤6 % dimming), tiny blur only, keep thumbs that cross the glass in front.
6. Use the 3× still for punch-ins — a 1080-wide still zoomed 2× looks soft.

## Shot design
Two beats: wide (character + phone) → punch-in on the screen. The screen content must match the story (amount said = amount shown, night VO = night still).

## QA
Zoom every phone frame at full resolution: no white rim, no gap at a corner, no tilt vs the phone, no text clipped by corners, no second phone appearing.
