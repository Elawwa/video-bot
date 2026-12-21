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

# Reference 2: app.engineering (English, verified)
## Numbers
- 275K likes, 1.4K comments: "Japan braked its bullet trains before the earthquake hit." (a real event that shows how tech works)
- 557 likes (posted 20 h earlier): "Your car's screen is actually your phone." (CarPlay / Android Auto)
Lesson: a REAL story with stakes ("seconds before the biggest earthquake") beats a plain explainer. Tell tech through real events.

## Look (very achievable in code)
- Low-poly ISOMETRIC 3D scenes, dark navy (#141c26) with a faint cyan grid floor; one accent cyan #35D3F5 (glow, lines),
  orange #FFA02E for numbers, red #FF4D5E for danger (rings, waves).
- HUD panel top-left (rounded dark glass box): small grey labels + big live values that change:
  "POWER ● CUT / LIVE", "SPEED ~270 km/h", a mini slider "CASTING ●──── / IDLE". Values animate with the story.
- Context chip under the HUD: "TOHOKU LINE · 2011", "NORTHEAST JAPAN · 2011" (place + year).
- Glowing paths: cyan lines that draw themselves (rail line, signal from phone to screen), dotted arcs (signal jumps).
- Danger: red concentric rings pulsing (epicentre), red waves spreading ("S-WAVE · SLOW, STRONG" pill label).
- Map scenes: flat dark land shapes, cyan route, red ring; camera glides/rotates in 3D.
- Caption pill near the lower third: dark rounded box, 2-5 words, spoken word bold white, the rest grey (karaoke),
  keyword sometimes cyan. Font: rounded geometric bold (like Manrope / Rubik / Outfit).
- Camera always moving slowly (isometric orbit / push), scenes cut every 3-5 s.

## What we take from each reference
- From mkgohary: myth / "you're doing it wrong" hooks, big top headline words in colour, callout lines with labels,
  daily "DAY 07" series intro, practical tip at the end.
- From app.engineering: dark isometric world, live HUD panel + context chip, glowing self-drawing lines, pulsing rings,
  caption pill, and telling tech through real events ("In 2011 Japan cut the power to 33 bullet trains...").
- Themes: "Iso Night" (app.engineering-like) and "Studio Black" (mkgohary-like) become 2 of our rotating themes.

# Reference 3: speedy_devv (English, verified) - "How does Find My really work under the hood?" 10K likes, 98 comments
## Look
- A cartoon MASCOT of the creator (sunglasses, red T-shirt) stands at the bottom of the frame and reacts to every line:
  points up, pinches fingers for "small", holds a phone, points at the part. It gives the channel a face and personality.
- Exploded views: a phone split into layers floating in space (glass, screen, board, battery, back) with thin callout
  lines to white uppercase labels (SCREEN, BATTERY, PROCESSOR).
- Macro zoom into the board: the chip that matters GLOWS gold, everything else stays dark.
- 3D city map at night with a phone icon in rings, a glowing gold arc (signal path), big numbers ("24", "UP TO HOURS").
- Text: 1-3 words at a time in the upper third, thin grey + bold white mix ("Your **phone**"), blur-in / blur-out per word.
- Small honest note bottom-left: "Illustration, parts simplified" (good for trust and for YouTube's rules).
- Background: very dark charcoal with a faint grid.

## What we take (owner decision: NO mascot)
- NOT used: the mascot presenter. Owner said no mascot.
- (old idea, rejected) An ORIGINAL Tech Myths mascot (our own character, made once as a pose set: point, explain, shocked, pinch "tiny",
  thumbs up, thinking, holding phone, facepalm for myths). Cut out with a transparent background, placed bottom-right,
  switching pose with the script. Builds recognition and follows -> people follow characters, not just facts.
- Exploded-view template, glowing-part zoom, word-by-word headline, and the "Illustration, simplified" note.
