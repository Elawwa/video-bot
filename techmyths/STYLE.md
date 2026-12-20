# Tech Myths style guide (studied from 5 mkgohary reels, Dec 2026)

## What performed best (likes)
1. 136K: "You keep braking ON the speed bump? You're ruining your suspension!"  (you're doing it wrong)
2. 94K:  "Warming your car 10 minutes in the morning hurts it, not helps!"      (myth busting)
3. 62K:  "P in an automatic gearbox does NOT mean brakes!"                       (myth busting)
4. 55K:  "Fill the fuel until the click, or to the top?"                       (everyday question)
5. 37K:  "Steering wheel shaking? Find the cause yourself."                    (diagnose your own problem)
Lesson: the winners attack something the viewer DOES every day and say it is wrong or harmful.
Our English versions: "Charging to 100% every night is killing your battery", "Closing apps does NOT save battery", etc.

## Look
- Background: almost black (#111-#1a1a1a) with a soft grey spotlight vignette in the middle. Never busy.
- One clean 3D object in the centre (product-render style, studio light, subtle reflections, no text):
  x-ray / transparent cutaways to show the inside, exploded views, close-ups of one part.
- Headline at the top: huge bold sans-serif, 1-3 words, white, with ONE key word in a colour:
  yellow #FFC531 (main), red #FF3B4E (danger/wrong), green #2BD67B (correct/good).
  Headline changes with almost every sentence (every 1.5-3 s) and animates in (pop / slide up / blur-in).
- Callout labels: a thin white line from the exact part to a small label box
  (yellow box with black bold word + a small grey English subtitle under it, e.g. "SENSING PORT").
  The line draws itself, then the label slides in. Small target circle on the part.
- Highlights: yellow ring around a part, a part turning red when broken, red "vibration" arcs,
  white particles (droplets, vapour), glow on the active part.
- HUD info pills: dark rounded box with a red border, e.g. "95 KM/H | shaking wheel".
- Big objects for comparisons: a balance scale with "1.5 TON", counters, gauges.
- Progress bar at the very top: 3-4 segments (chapters), the active one fills in yellow.
- Captions near the bottom (about 80% height): small, light grey, the word being spoken turns yellow (karaoke).

## Intro (first ~1.5 s)
- Series sticker title in a 3D/outlined white "sticker" font + a day counter that rolls (05 -> 06 -> 07) in yellow,
  "Day" under it, a pill "Season 2" at the bottom. It builds the habit of coming back daily.
- For us: "TECH MYTHS" sticker + "DAY 07" roller. Must be fast (<1.5 s): the hook must start immediately.

## Rhythm
- A new visual or headline every 1.5-3 s. Camera slowly orbits / pushes in on the 3D object all the time.
- 45-70 s total. Voice is fast, friendly, conversational, like a friend explaining.
- Structure: hook (myth or "you're doing it wrong") -> what the part is -> how it works inside (cutaway) ->
  why the habit is bad / the real reason -> what to do instead (tip) -> short punchline.

## How we copy this for free
- 3D objects: Agnes image (or Cloudflare FLUX) "studio product render on pure black background" for each object
  + the same object as a transparent x-ray cutaway when needed. Motion = slow push-in, parallax, small rotation.
- Everything else (headlines, callout lines, labels, rings, arcs, particles, HUD pills, counters, scale, progress bar,
  karaoke captions, day roller intro) = our own HTML/CSS/JS animation templates, rendered frame by frame
  with headless Chrome, then joined with the Kokoro voice in FFmpeg.
- Themes rotate every 5 episodes (colour accents, fonts, background), the layout system stays the same.
