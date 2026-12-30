---
name: desi-moral-toon
description: Make a Hindi 2D cartoon moral-story video (16:9, Adobe Animate / Chroma Toon look, puppet characters on painted village backgrounds, AI voices) entirely with code. Use when the user asks for a "kahani", "moral story cartoon", "Hindi animated story", or a video in the style of Ghar Tak Toons style channels.
---

# Desi Moral Toon: story -> MP4 with code

You turn a topic into a finished cartoon video. The full renderer is at the bottom of this file. **Do not rewrite it**: copy it to disk, write a new `story.json`, render, look at the stills, fix, render again.

## 0. Where this style comes from (and how sure we are)

Reference: `https://youtu.be/HYiwRHFsFdY` (32:52, "ठंड में गरीब घर आए मेहमान"), analysed with the method of `github.com/JuneYaooo/rea-video` (judge each shot, then overlays, materials, sound, remake route).
YouTube blocked the video download, so the evidence is **199 preview frames (320x180, one every ~10 s), the thumbnail, and the title/description/disclaimer card**. No audio or continuous motion was available.

| Finding | Confidence |
|---|---|
| 2D puppet animation (`anim_2d`), not live action or 3D | High (seen) |
| Layout, characters, colours, camera framing, grades, branding | High (seen) |
| Tools: Photoshop, ibisPaint, Illustrator, Chroma Toon, Animate CC, AutoDraft, ElevenLabs/voice artists, Premiere/Filmora/KineMaster, YouTube Audio Library | As stated on the video's own disclaimer card |
| No burned-in dialogue subtitles | High (none in 199 frames) |
| Mouth flaps, arm gestures, blinks, walk cycle, snow movement | Inferred from pose changes between stills and the genre |
| Voice tone, music, sound effects, exact cut timing, transitions | **Not verified.** Defaults here are genre conventions |

Never tell the user this is a pixel copy. It is the same visual grammar drawn in vector code.

## 1. Style bible

**Frame.** 1920x1080, 16:9. Character animation on 12 fps ("on twos"), export 24 fps.

**Opening.** Black disclaimer card (red underlined italic serif heading, white bold italic text) for 4-9 s, then fade up into the first location.

**Backgrounds.** Warm, detailed, front-facing. Rooms use one-point perspective: back wall, two narrow side walls, floor in the bottom quarter, often a red-brown beam ceiling. Furniture is symmetric around a central cot. Outdoors: blue sky, big leafy trees, tiled or thatched houses, bare earth.

**Characters.** Thin dark-brown outline, flat fill, one soft shade. About 6 heads tall, standing height about 60% of the frame, feet near y = 0.87. Each character keeps one signature outfit for the whole video:
- Poor daughter: coral-pink saree, yellow blouse, long black braid.
- Poor son-in-law / son: blue kurta, white dhoti, moustache.
- Old mother: deep-blue saree with gold border, dark green blouse, bun.
- Old father: mustard kurta, white stole and dhoti, red turban, moustache.
- Rich daughter-in-law: purple saree, magenta blouse, high bun.
- Rich man: light pink shirt/kurta, white dhoti.

**Staging.** Speakers stand or sit left and right, facing each other, with the cot between them. Elders sit on the cot. Poor scenes eat cross-legged on the floor with a brass thali. Sleeping = one person on the cot, one on the floor, each under a flat blanket.

**Camera.** Locked. No pans, no slow zooms. About 7 of 8 sampled frames are wide shots; the rest are a **hard cut to a 1.5-1.8x punch-in of the same composition** on whoever carries the emotion.

**Mood grades.** Day: warm, saturated. Night: blue-violet multiply. Winter outdoors: desaturated blue with fog low down and falling snow. Hardship room: bare grey walls, barred window, fire. Memory: washed out.

**Inserts.** Shock beat: dark door, knocking hand, white speed lines. Time skip: mountain sunrise. Travel: characters walking across an outdoor background.

**Branding.** Semi-transparent white channel name bottom-left, round badge top-right, on every frame after the card. Use the **user's** channel name. Never copy another channel's name, logo, thumbnail or script.

## 2. Story formula (read from the pictures, so treat as a guide)

Moral stories built on **contrast**: the same guests, request or hardship meets a poor-but-kind home and a rich-but-selfish home, and the ending reverses their fortunes.

| Act | Share | Content | Locations |
|---|---|---|---|
| 0 | card | Disclaimer | black |
| 1 Setup | 0-12% | Both households and their attitudes | rich_room, poor_room, village_yard |
| 2 Trigger | 12-20% | Hardship (winter), a meal with too little, a night of worry | poor_room, night |
| 3 Guests | 20-45% | Elders arrive at the rich house, get the bare cold room | rich_room, dark_room |
| 4 Contrast | 45-70% | Turned out, then welcomed by the poor couple with fire and food | mansion, poor_room |
| 5 Turn | 70-90% | Night journey, knock, sunrise, everyone confronts | snow yard, knock, sunrise |
| 6 Moral | 90-100% | Rich lose comfort, shared meal, one-line lesson | any |

- Scenes run about 30-60 s, mostly two or three people talking. Dialogue drives everything.
- Short spoken Hindi (Devanagari), 8-18 words per line. Narrator lines are allowed to bridge scenes (give the narrator a cast entry and set `who` to it while no such actor is on screen).
- Put a hook in the first 20 s and state the moral in the last line.
- Length: about 140 spoken Hindi words per minute. A 3 min video is about 420 words. The reference is 33 min; build long videos in 3-5 min parts and join them with `ffmpeg -f concat`.

## 3. Workflow

1. Ask nothing unless essential. Default: 2-4 minutes, Hindi, a new original story, channel name "Meri Kahani Toons".
2. Set up (Node 18+, Python 3.9+):
   ```bash
   mkdir toon && cd toon && npm init -y
   npm i @resvg/resvg-js ffmpeg-static      # if ffmpeg-static fails: npm i @resvg/resvg-js, use system ffmpeg
   pip install edge-tts                     # free Hindi voices, needs internet
   ```
3. Save the three files from section 6 (`engine.mjs`, `voices.py`, `story.json` as the example).
4. Write your own `story.json` (schema in section 4).
5. `node engine.mjs story.json --stills stills/` and **open the PNGs**. Check the list in section 5. Stills do not need audio.
6. `python voices.py story.json` then `node engine.mjs story.voiced.json video.mp4`.
7. Deliver `video.mp4` and say what differs from the reference.

If TTS is unreachable, render `story.json` directly: line lengths are estimated, the video is silent, and you must say so. Recorded or ElevenLabs audio works too: set `"audio": "path.mp3"` on any line.

## 4. story.json

```
brand        { name, badge }            omit to remove the watermark
width        1920 (default) | 960 for fast drafts
music        path to a royalty-free track (optional, looped), musicVolume 0.12
backgrounds  { "my_name": "bg/file.png" }   painted images usable as a location
cast         { id: { type: "woman"|"man", main, lower, blouse, border, skin, hair,
                     hairStyle: "braid"|"bun", mustache, turban, stole, voice, rate, pitch } }
shots[]
  type       omit for a scene | "card" (title, text[]) | "knock"
  location   poor_room | rich_room | dark_room | village_yard | mansion | sunrise | your background
  grade      day | night | winter | tense | memory
  snow       true            fadeIn  seconds          duration  minimum seconds
  focus      actor id -> punch-in cut, zoom 1.65
  fire       x (0..1)        meal    true puts a thali before floor sitters
  sfx        audio file played at the start of the shot
  actors[]   { id, x: 0..1, pose: stand|sit|floor|bed|ground, face: left|right,
               mood, enterFrom (x to walk in from), awake, blanket, scale }
  lines[]    { who, text, mood: neutral|happy|sad|angry|surprised, audio }
```

Placement that works: standing pair at x 0.20 / 0.31; seated pair on cot at 0.55 / 0.69 (rich_room sit 0.69); floor pair at 0.24 / 0.73; bed 0.52 with ground 0.50.
`bed` and `sit` are tuned to the built-in cots. On a custom background check the stills and prefer `stand` or `floor`.

**Closer to the painted look (optional).** If you can generate images, make empty backgrounds and register them under `backgrounds`. Prompt:
> Empty background plate for a 2D Indian cartoon, [PLACE], front view, one-point perspective, floor in the bottom quarter, clear open floor for characters, warm painted lighting, rich detail, no people, no text, 16:9

## 5. QA checklist (look at every still)

- [ ] No one floats, sinks into furniture, or is cut off; speakers do not overlap.
- [ ] Speakers face each other.
- [ ] Each character has the same outfit in every shot.
- [ ] Punch-in keeps the face in frame.
- [ ] A new shot every 4-15 s of dialogue: alternate wide, punch-in, wide. Never one static shot over 20 s.
- [ ] Night, winter and hardship grades match the story beat.
- [ ] Watermark is the user's brand.

Known limits: profile views, hugging, carrying objects and vehicles are not in the rig. Stage around them, or add a function to `LOC` / `actorSvg` in the same outline style.

## 6. Code

### engine.mjs
````js
// toon-story engine: story.json -> MP4 (Indian 2D moral-story cartoon style)
// usage: node engine.mjs story.json out.mp4            full render
//        node engine.mjs story.json --stills stills/   one PNG per shot (fast QA)
import fs from 'node:fs'
import path from 'node:path'
import { spawn, spawnSync } from 'node:child_process'
import { Resvg } from '@resvg/resvg-js'

const bundled = await import('ffmpeg-static').then((m) => m.default).catch(() => null) // optional
const FFMPEG = process.env.FFMPEG || (bundled && fs.existsSync(bundled) ? bundled : 'ffmpeg')
const W = 1920, H = 1080, ANIM_FPS = 12, OUT_FPS = 24
const INK = '#3a2118'

/* ---------- svg helpers ---------- */
const esc = (s) => String(s).replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/"/g, '&quot;')
const rect = (x, y, w, h, fill, extra = '') => `<rect x="${x}" y="${y}" width="${w}" height="${h}" fill="${fill}" ${extra}/>`
const ell = (cx, cy, rx, ry, fill, extra = '') => `<ellipse cx="${cx}" cy="${cy}" rx="${rx}" ry="${ry}" fill="${fill}" ${extra}/>`
const P = (d, fill, extra = '') => `<path d="${d}" fill="${fill}" ${extra}/>`
const ink = (w = 2.5) => `stroke="${INK}" stroke-width="${w}" stroke-linejoin="round" stroke-linecap="round"`
const line = (d, c, w) => `<path d="${d}" fill="none" stroke="${c}" stroke-width="${w}" stroke-linecap="round" stroke-linejoin="round"/>`
const lin = (id, stops, x2 = 0, y2 = 1) => `<linearGradient id="${id}" x1="0" y1="0" x2="${x2}" y2="${y2}">${stops.map(([o, c]) => `<stop offset="${o}" stop-color="${c}"/>`).join('')}</linearGradient>`
function rng(seed) { let s = seed % 2147483647 || 1; return () => (s = (s * 16807) % 2147483647) / 2147483647 }

/* ---------- background parts ---------- */
function sky(h = H) { return `<defs>${lin('sky', [[0, '#4f92d8'], [1, '#cfeaf6']])}</defs>` + rect(0, 0, W, h, 'url(#sky)') +
  [[300, 150, 1], [1100, 100, 1.4], [1650, 230, .9]].map(([x, y, s]) => `<g transform="translate(${x} ${y}) scale(${s})" opacity=".9">${ell(0, 0, 90, 34, '#fff')}${ell(60, -18, 60, 36, '#fff')}${ell(-55, 8, 60, 24, '#fff')}</g>`).join('') }
function tree(x, y, s, seed) {
  const r = rng(seed); let o = P(`M${x - 22 * s} ${y}Q${x - 8 * s} ${y - 120 * s} ${x - 30 * s} ${y - 240 * s}L${x + 20 * s} ${y - 240 * s}Q${x + 8 * s} ${y - 100 * s} ${x + 26 * s} ${y}Z`, '#6b4226', ink(3))
  for (const [c, n, lift] of [['#2f6b2a', 26, 0], ['#458a32', 22, 18], ['#6fac3e', 16, 36]])
    for (let i = 0; i < n; i++) o += ell(x + (r() - .5) * 300 * s, y - (260 + r() * 150 + lift) * s, (32 + r() * 34) * s, (24 + r() * 24) * s, c)
  return o
}
function cottage(x, y, w, h, wall = '#d9c3a0', roof = '#a4472c') {
  let o = rect(x, y - h, w, h, wall, ink(3)) + P(`M${x - 60} ${y - h + 10}L${x + w * .15} ${y - h - h * .5}L${x + w * .85} ${y - h - h * .5}L${x + w + 60} ${y - h + 10}Z`, roof, ink(4))
  for (let i = x - 30; i < x + w + 30; i += 34) o += line(`M${i} ${y - h + 8}L${x + w / 2 + (i - x - w / 2) * .72} ${y - h * 1.48}`, '#00000030', 5)
  o += rect(x + w / 2 - 45, y - h * .66, 90, h * .66, '#4a2a1a', ink(3))
  for (const wx of [x + w * .12, x + w * .72]) o += rect(wx, y - h * .66, w * .16, h * .32, '#3c2a20', ink(3)) + line(`M${wx + w * .08} ${y - h * .66}v${h * .32}`, '#b58a55', 6)
  for (let px = x + 20; px <= x + w - 20; px += (w - 40) / 3) o += rect(px - 7, y - h, 14, h, '#6d4428', ink(2))
  return o + rect(x - 20, y - 14, w + 40, 24, '#a98e6c', ink(3))
}
function ground(y, c1, c2, seed = 5) {
  const r = rng(seed); let o = `<defs>${lin('gr', [[0, c1], [1, c2]])}</defs>` + rect(0, y, W, H - y, 'url(#gr)')
  for (let i = 0; i < 260; i++) { const gy = y + r() * (H - y); o += ell(r() * W, gy, 2 + r() * 7, 1 + r() * 3, '#6e4b2a', 'opacity=".25"') }
  return o
}
// one-point perspective room: back wall + side walls + floor (+ optional beam ceiling)
function room({ wall, side, floor, floor2, trim, ceil }) {
  const by = 800
  let o = `<defs>${lin('wl', [[0, side], [1, wall]])}${lin('fl', [[0, floor2], [1, floor]])}</defs>` + rect(0, 0, W, H, 'url(#wl)')
  o += P(`M0 0L170 70V${by}L0 960Z`, side) + P(`M${W} 0L${W - 170} 70V${by}L${W} 960Z`, side)
  o += P(`M0 960L170 ${by}H${W - 170}L${W} 960V${H}H0Z`, 'url(#fl)') + line(`M0 955L170 ${by}H${W - 170}L${W} 955`, trim, 14)
  if (ceil) { o += P(`M0 0H${W}L${W - 170} 90H170Z`, '#8d3b22', ink(3)); for (let i = 0; i <= 14; i++) o += line(`M${i * 137} 0L${170 + i * 113} 90`, '#4f2012', 14); o += rect(170, 80, W - 340, 20, '#5a2a18', ink(2)) }
  else o += line(`M0 0L170 70H${W - 170}L${W} 0`, '#00000025', 6)
  // painted-light feel: warm glow from the window side + corner vignette
  o += `<defs><radialGradient id="glow"><stop offset="0" stop-color="#fff1c4" stop-opacity=".38"/><stop offset="1" stop-color="#fff1c4" stop-opacity="0"/></radialGradient><radialGradient id="vig" r=".72"><stop offset=".6" stop-color="#1a0d06" stop-opacity="0"/><stop offset="1" stop-color="#1a0d06" stop-opacity=".38"/></radialGradient></defs>`
  return o + ell(1150, 520, 760, 560, 'url(#glow)') + rect(0, 0, W, H, 'url(#vig)')
}
function barredWindow(x, y, w, h, arch = false) {
  const d = arch ? `M${x} ${y + h}V${y + w / 2}A${w / 2} ${w / 2} 0 0 1 ${x + w} ${y + w / 2}V${y + h}Z` : `M${x} ${y}h${w}v${h}h${-w}Z`
  let o = `<defs>${lin('wsky', [[0, '#6fb4ea'], [1, '#e8f6e0']])}<clipPath id="wc"><path d="${d}"/></clipPath></defs>` + P(d, 'url(#wsky)')
  o += `<g clip-path="url(#wc)">${tree(x + w * .72, y + h + 150, .75, 9)}</g>` + P(d, 'none', 'stroke="#5b2c16" stroke-width="20"')
  for (let i = 1; i < 5; i++) o += line(`M${x + (w * i) / 5} ${y + (arch ? 20 : 0)}v${h - (arch ? 20 : 0)}`, '#4a2414', 9)
  if (!arch) for (const sx of [x - 70, x + w + 12]) o += rect(sx, y - 6, 58, h + 12, '#8a4522', ink(3)) + rect(sx + 9, y + 12, 40, h - 24, '#a4592c', ink(2))
  return o
}
function wardrobe(x, y, w, h) {
  return P(`M${x - 14} ${y + 24}Q${x + w / 2} ${y - 50} ${x + w + 14} ${y + 24}Z`, '#7a3418', ink(3)) + rect(x, y + 20, w, h - 20, '#96461f', ink(3)) +
    [0, 1].map((i) => rect(x + 14 + (i * w) / 2, y + 44, w / 2 - 28, h - 90, '#aa5527', ink(3)) + ell(x + w / 2 - 14 + i * 28, y + h / 2, 6, 14, '#3b1d0e')).join('') + rect(x - 8, y + h - 18, w + 16, 26, '#5f2a12', ink(2))
}
// cot drawn so the sleeping surface is at y=seat
function cot(x, w, seat, sheet, wood = '#7a3a1c', poster = false) {
  let o = ''
  if (poster) { for (const px of [x + 8, x + w - 22]) o += rect(px, seat - 520, 14, 520, '#1f4a42', ink(2)); o += rect(x + 8, seat - 526, w - 16, 14, '#1f4a42', ink(2)) }
  o += rect(x + w - 30, seat - 160, 42, 290, wood, ink(3)) + rect(x - 12, seat - 90, 42, 220, wood, ink(3)) + rect(x, seat + 56, w, 34, wood, ink(3))
  o += P(`M${x + 20} ${seat - 18}H${x + w - 24}L${x + w - 4} ${seat + 74}H${x}Z`, sheet, ink(3))
  for (let i = x + 80; i < x + w - 40; i += 90) o += line(`M${i} ${seat + 6}q8 30 -4 62`, '#00000025', 6)
  return o + line(`M${x + 4} ${seat + 68}H${x + w - 8}`, '#3f8f4a', 8) + ell(x + w - 105, seat - 24, 72, 26, '#d9a0a8', ink(3))
}

/* ---------- locations. front = things drawn over floor but behind actors ---------- */
const LOC = {
  poor_room: () => room({ wall: '#93a57e', side: '#728463', floor: '#e2c093', floor2: '#b4976f', trim: '#6e3b20', ceil: true }) +
    wardrobe(225, 300, 340, 545) + barredWindow(1080, 290, 270, 270) + cot(640, 850, 735, '#e7b416') +
    [0, 1].map((i) => rect(1660 + i * 140, 420, 22, 480, '#6b3418', ink(2))).join('') + [520, 660].map((y) => rect(1650, y, 190, 16, '#6b3418', ink(2))).join('') +
    ['#8e3fb0', '#d6459a', '#4cab3c'].map((c, i) => P(`M${1685 + i * 42} 528h38l6 120h-48Z`, c, ink(2))).join(''),
  rich_room: () => room({ wall: '#efc99a', side: '#cf9a6c', floor: '#e8c29a', floor2: '#c2956c', trim: '#8a4a26' }) +
    barredWindow(520, 160, 300, 470, true) + rect(190, 250, 280, 580, '#8b431f', ink(3)) +
    [0, 1, 2].map((r) => rect(214, 280 + r * 120, 232, 100, '#4a2a20', ink(2)) + [0, 1, 2, 3, 4].map((i) => rect(226 + i * 44, 310 + r * 120 + (i % 2) * 14, 30, 68 - (i % 2) * 14, ['#3f7f88', '#b8543a', '#d0a040', '#6b4a8a', '#4d7a3c'][(i + r) % 5], ink(1.5))).join('')).join('') +
    cot(800, 830, 735, '#d9677c', '#8b431f', true) + rect(1600, 260, 210, 280, '#7a4a20', ink(3)) + rect(1620, 280, 170, 240, '#9cc4b4') + tree(1700, 560, .55, 4) +
    ell(1765, 790, 110, 30, '#8b431f', ink(3)) + rect(1750, 800, 30, 130, '#6b3418', ink(2)) + P('M1725 778q-5 -75 45 -75t45 75Z', '#f4efe6', ink(2.5)) + line('M1813 730q40 8 6 34', INK, 5),
  dark_room: () => room({ wall: '#7b6f68', side: '#544c4a', floor: '#77737a', floor2: '#59545a', trim: '#2f3d34' }) +
    barredWindow(850, 270, 250, 210) + rect(200, 190, 130, 660, '#3f241a', ink(3)) + rect(345, 210, 90, 630, '#4b2b1e', ink(3)) + rect(1610, 200, 200, 650, '#43261b', ink(3)) +
    cot(580, 800, 750, '#7e2a55', '#3f2016') + ell(1450, 330, 70, 70, '#ffd98a', 'opacity=".22"') + rect(1432, 305, 36, 52, '#ffe4a0', ink(3)),
  village_yard: () => sky(700) + tree(170, 720, 1.5, 3) + tree(1780, 700, 1.25, 8) + tree(1480, 690, .9, 12) + ground(690, '#c9a477', '#e8cb9c') +
    cottage(560, 745, 760, 270) + cottage(1500, 735, 330, 150, '#c7a67c', '#b58b45') + ell(230, 830, 120, 34, '#8a837a', ink(3)) + rect(110, 830, 240, 80, '#9d968b', ink(3)) + ell(230, 830, 92, 22, '#34484c') +
    line('M140 830V610H320V830', '#5b3a22', 16),
  mansion: () => sky(760) + tree(90, 760, 1.5, 21) + tree(1860, 750, 1.3, 33) + ground(750, '#d8b28a', '#ecd2a8') +
    rect(300, 430, 1330, 360, '#b95a3a', ink(4)) + rect(520, 150, 890, 280, '#c8693f', ink(4)) + rect(490, 130, 950, 36, '#e9c99a', ink(3)) + rect(270, 410, 1390, 34, '#e9c99a', ink(3)) +
    [380, 610, 880, 1150, 1400].map((x, i) => P(`M${x} ${i === 2 ? 790 : 700}V540a80 80 0 0 1 160 0V${i === 2 ? 790 : 700}Z`, i === 2 ? '#3b2418' : '#2f5d52', 'stroke="#f0d6a8" stroke-width="16"') + line(`M${x + 80} 465V${i === 2 ? 790 : 700}`, '#e2b66a', 7)).join('') +
    [620, 880, 1140].map((x) => P(`M${x} 390V270a70 70 0 0 1 140 0V390Z`, '#2f5d52', 'stroke="#f0d6a8" stroke-width="14"')).join('') +
    Array.from({ length: 30 }, (_, i) => rect(530 + i * 29, 375, 12, 40, '#efe0c0', ink(1.5))).join('') + [300, 560, 1340, 1600].map((x) => rect(x, 430, 30, 360, '#e3b57e', ink(3))).join('') +
    rect(720, 782, 480, 22, '#d9c4a4', ink(3)) + rect(680, 804, 560, 24, '#c9b291', ink(3)) +
    [350, 540, 1380, 1570].map((x) => tree(x, 830, .22, x) + P(`M${x - 34} 800h68l-12 56h-44Z`, '#b5542c', ink(3))).join(''),
  sunrise: () => `<defs>${lin('sr', [[0, '#7fa9c9'], [.6, '#f6cf8c'], [1, '#fbe3ae']])}<radialGradient id="sun"><stop offset="0" stop-color="#fffbe0"/><stop offset=".25" stop-color="#ffe9a0" stop-opacity=".9"/><stop offset="1" stop-color="#ffd070" stop-opacity="0"/></radialGradient></defs>` +
    rect(0, 0, W, H, 'url(#sr)') + ell(960, 390, 430, 430, 'url(#sun)') + Array.from({ length: 9 }, (_, i) => P(`M960 390L${-200 + i * 280} 1080h90Z`, '#fff3c0', 'opacity=".18"')).join('') +
    P('M0 700L300 420L560 650L820 470L1120 700L1420 400L1920 690V1080H0Z', '#8a7f72') + P('M0 800Q400 620 800 780T1920 740V1080H0Z', '#5f6b45') + P('M0 930Q600 780 1100 920T1920 880V1080H0Z', '#3c4a2a') + tree(90, 1120, 1.4, 6) + tree(1830, 1110, 1.5, 17),
}

/* ---------- characters (feet at 0,0; standing height ~600) ---------- */
const CAST_DEFAULTS = {
  woman: { skin: '#e8a57a', hair: '#2a1712', main: '#e3586c', blouse: '#f0b02c', border: '#f3c545', hairStyle: 'braid' },
  man: { skin: '#dd9467', hair: '#2a1712', main: '#2b6cb5', lower: '#f4f0e4', mustache: true, turban: null, stole: null, hairStyle: 'short' },
}
function limb(pts, fill, w) { const d = 'M' + pts.map((p) => p.join(' ')).join('L'); return line(d, INK, w + 5) + line(d, fill, w) }
function hand(x, y, c, open) { return ell(x, y, open ? 17 : 11, open ? 9 : 15, c, ink(2.2)) }
function head(c, st) {
  const { mood = 'neutral', mouth = 0, blink = false, eyesShut = false } = st, woman = c.type === 'woman'
  let o = ''
  if (woman && c.hairStyle === 'bun') o += ell(-30, -588, 30, 27, c.hair, ink())
  o += P('M-42 -548C-52 -610 52 -614 44 -548L40 -505L-40 -505Z', c.hair, ink())
  o += P('M-33 -552C-33 -598 37 -598 37 -552C37 -520 24 -494 5 -488C-16 -492 -33 -520 -33 -552Z', c.skin, ink()) + P('M-32 -545C-30 -515 -18 -497 -2 -491C-20 -505 -20 -530 -20 -548Z', '#00000018')
  o += ell(-34, -540, 7, 11, c.skin, ink(2))
  o += woman ? P('M-37 -543C-44 -606 46 -606 40 -543C28 -574 12 -576 4 -588C-8 -570 -27 -574 -37 -543Z', c.hair, ink()) + ell(-35, -522, 4, 7, '#f3c545', ink(1.2))
    : P('M-36 -548C-46 -608 48 -610 39 -550C30 -572 2 -566 -20 -576C-22 -564 -30 -558 -36 -548Z', c.hair, ink())
  const tilt = mood === 'angry' ? 7 : mood === 'sad' ? -7 : 0, lift = mood === 'surprised' ? -6 : 0
  o += line(`M-19 ${-560 + lift}L-1 ${-560 + tilt + lift}`, c.hair, woman ? 3 : 5) + line(`M14 ${-560 + tilt + lift}L31 ${-560 + lift}`, c.hair, woman ? 3 : 5)
  for (const ex of [-10, 22]) {
    if (blink || eyesShut) o += line(`M${ex - 8} -546q8 5 16 0`, INK, 2.8)
    else o += ell(ex, -546, 8.5, mood === 'surprised' ? 8 : 5.5, '#fff', ink(1.8)) + ell(ex + 2.5, -546, 4, 4.5, '#2b160e') + line(`M${ex - 9} -550q9 -6 18 0`, INK, 2.6)
  }
  o += line('M8 -543q9 17 -2 19', '#8a4a30', 2.2)
  if (woman) o += ell(6, -567, 3.5, 3.5, '#c4142c')
  if (mouth === 2 || mood === 'surprised') o += ell(6, -508, 8, 8, '#6e1d1d', ink(2))
  else if (mouth === 1) o += ell(6, -508, 9, 4.5, '#6e1d1d', ink(2))
  else o += line(mood === 'happy' ? 'M-5 -511q11 11 23 0' : mood === 'sad' || mood === 'angry' ? 'M-4 -506q10 -7 20 0' : 'M-4 -509q10 4 20 0', woman ? '#b03040' : '#6e2a1e', 3.5)
  if (c.mustache) o += P('M-15 -513Q-4 -523 6 -518Q17 -523 28 -513Q15 -511 6 -514Q-4 -511 -15 -513Z', c.hair, ink(1.5))
  if (c.turban) o += P('M-40 -567C-50 -625 52 -630 45 -569Q4 -590 -40 -567Z', c.turban, ink()) + line('M-34 -590Q4 -615 38 -596', '#00000035', 4)
  return o
}
function arm(c, side, gesture, pose) {
  const sx = side * 40, sleeve = c.type === 'woman' ? c.blouse : c.main
  let el, hd
  if (side > 0 && gesture === 1) { el = [sx + 26, -392]; hd = [sx + 82, -405] }
  else if (side > 0 && gesture === 2) { el = [sx + 30, -398]; hd = [sx + 78, -438] }
  else if (pose === 'sit' || pose === 'floor') { el = [sx + side * 12, -385]; hd = [side * 22 + 22, -318] }
  else { el = [sx + side * 14, -380]; hd = [sx + side * 14, -298] }
  return limb([[sx, -458], el], sleeve, 27) + limb([el, hd], c.skin, 17) + hand(hd[0], hd[1], c.skin, side > 0 && gesture > 0) +
    (c.type === 'woman' ? line(`M${hd[0] * .8 + el[0] * .2 - 8} ${hd[1] * .8 + el[1] * .2}h17`, '#c8202c', 7) : '')
}
function actorSvg(c, st) {
  const woman = c.type === 'woman', pose = st.pose || 'stand'
  let lower = '', upperY = 0
  if (pose === 'stand') {
    const sw = st.walk ? (st.walk % 2 ? 22 : -22) : 0
    lower = woman ? P(`M-36 -372Q-60 -200 ${-72 + sw / 2} -8Q0 8 ${74 + sw / 2} -8Q52 -200 36 -372Z`, c.main, ink()) +
      line(`M${-70 + sw / 2} -18Q0 -2 ${71 + sw / 2} -18`, c.border, 10) + line('M-8 -350Q-22 -180 -26 -20M16 -340Q20 -200 30 -18', '#00000030', 6) +
      ell(-24 + sw, -2, 17, 8, c.skin, ink(2)) + ell(30 - sw, -2, 17, 8, c.skin, ink(2))
      : limb([[-20, -270], [-24 - sw, -150], [-24 - sw, -20]], c.lower, 40) + limb([[20, -270], [26 + sw, -150], [26 + sw, -20]], c.lower, 40) +
      ell(-18 - sw, -6, 27, 10, '#5a2c18', ink(2)) + ell(34 + sw, -6, 27, 10, '#5a2c18', ink(2))
  } else if (pose === 'sit') {
    upperY = 90 // hips on the cot (seat = feet - 190 units)
    lower = woman ? P('M-38 -282Q-58 -215 5 -200L20 -185L8 -5Q60 8 108 -6L102 -235Q76 -284 36 -282Z', c.main, ink()) + line('M10 -16Q60 -4 106 -17', c.border, 10) + line('M45 -225L52 -20', '#00000030', 6)
      : limb([[-12, -195], [50, -180], [40, -20]], c.lower, 42) + limb([[14, -195], [82, -184], [82, -20]], c.lower, 42) + ell(52, -6, 27, 10, '#5a2c18', ink(2)) + ell(94, -6, 27, 10, '#5a2c18', ink(2))
  } else {
    upperY = 290 // cross-legged on floor
    lower = P('M-40 -90Q-135 -40 -108 -8Q0 20 120 -8Q140 -42 42 -90Z', woman ? c.main : c.lower, ink()) + line('M-92 -24Q0 -2 102 -26', woman ? c.border : '#00000025', 9) + ell(58, -18, 26, 11, c.skin, ink(2))
  }
  let back = ''
  if (woman) back += P('M-30 -470Q-78 -380 -64 -200L-30 -220Q-40 -360 -8 -440Z', c.main, ink())
  let up = limb([[2, -505], [2, -465]], c.skin, 24)
  if (woman) {
    up += P('M-42 -470Q0 -488 42 -470L32 -400Q40 -378 37 -368L-37 -368Q-40 -385 -30 -402Z', c.skin, ink()) + P('M-43 -470Q0 -488 43 -470L33 -408Q0 -398 -31 -408Z', c.blouse, ink())
    up += P('M-46 -468Q-22 -486 -10 -476Q8 -420 40 -382L36 -360L-30 -360Q-38 -420 -46 -468Z', c.main, ink()) + line('M-12 -475Q8 -420 38 -384', c.border, 8) + line('M-38 -366H37', c.border, 8)
  } else {
    up += P('M-46 -466Q0 -492 46 -466L40 -360L52 -255Q0 -242 -52 -255L-40 -360Z', c.main, ink()) + line('M2 -475V-380', '#00000050', 3) + [-455, -430, -405].map((y) => ell(10, y, 3, 3, '#f1e3c0')).join('') + P('M-44 -460L-38 -360L-50 -256L-24 -253L-22 -440Z', '#00000018')
    if (c.stole) up += limb([[-24, -470], [-30, -300]], c.stole, 20)
  }
  up += arm(c, -1, 0, pose) + head(c, st) + arm(c, 1, st.gesture || 0, pose)
  if (woman && c.hairStyle === 'braid') for (let i = 0; i < 9; i++) up += ell(-30 - Math.min(i, 3) * 3, -500 + i * 17, 13 - i * .6, 12, c.hair, ink(1.8))
  return `<g transform="translate(0 ${upperY})">${back}</g>` + (pose === 'stand' ? lower : '') + `<g transform="translate(0 ${upperY})">${up}</g>` + (pose !== 'stand' ? lower : '')
}
function thali(x, y) { return ell(x, y, 66, 17, '#d8a63a', ink(3)) + ell(x, y - 4, 26, 9, '#fbf7ea', ink(1.5)) + ell(x - 40, y - 2, 11, 5, '#c46a24') + ell(x + 40, y - 2, 11, 5, '#5c8a2c') }
function sleeper(c, st, x, y, blanket) {
  const hx = x + 200
  return P(`M${x - 260} ${y + 18}Q${x - 220} ${y - 75} ${x - 100} ${y - 80}Q${x + 60} ${y - 125} ${x + 165} ${y - 50}L${x + 175} ${y + 18}Z`, blanket, ink(3)) +
    line(`M${x - 160} ${y - 45}q90 -20 200 10`, '#00000025', 6) +
    `<g transform="translate(${hx} ${y - 34}) rotate(68) translate(0 545)">${head(c, st)}</g>` +
    (st.gesture ? limb([[x + 140, y - 45], [x + 170, y - 90], [x + 185 + st.gesture * 8, y - 150]], c.skin, 16) + hand(x + 185 + st.gesture * 8, y - 155, c.skin, false) : '')
}

/* ---------- atmosphere + overlays ---------- */
const GRADE = {
  day: '', winter: rect(0, 0, W, H, '#8fa0c8', 'opacity=".30"') + `<defs>${lin('fog', [[0, '#dfe6f200'], [1, '#dfe6f2']])}</defs>` + rect(0, 620, W, 460, 'url(#fog)', 'opacity=".35"'),
  night: rect(0, 0, W, H, '#1c2470', 'opacity=".46"'), tense: rect(0, 0, W, H, '#12081c', 'opacity=".20"'),
  memory: rect(0, 0, W, H, '#ffffff', 'opacity=".34"'),
}
function snow(t) {
  const r = rng(77); let o = ''
  for (let i = 0; i < 170; i++) { const x = r() * W, y0 = r() * H, loops = 1 + Math.floor(r() * 2), s = 2 + r() * 5; const ph = (t % 48) / 48; o += ell(x + Math.sin(ph * 6.283 + i) * 14, (y0 + ph * H * loops) % H, s, s, '#fff', `opacity="${(.35 + r() * .5).toFixed(2)}"`) }
  return o
}
function branding(brand) {
  if (!brand) return ''
  return `<text x="100" y="972" font-family="Arial, DejaVu Sans, sans-serif" font-weight="bold" font-size="58" fill="#fff" opacity=".55">${esc(brand.name)}</text>` +
    ell(1832, 57, 49, 49, '#3b2a8c', 'stroke="#f4c542" stroke-width="5"') + `<text x="1832" y="70" text-anchor="middle" font-family="Arial, DejaVu Sans, sans-serif" font-weight="bold" font-size="36" fill="#ffd84a">${esc(brand.badge || brand.name.slice(0, 2))}</text>`
}
function card(shot) {
  const txt = (s, y, size, fill, extra = '') => `<text x="960" y="${y}" text-anchor="middle" font-family="Times New Roman, DejaVu Serif, serif" font-weight="bold" font-style="italic" font-size="${size}" fill="${fill}" ${extra}>${esc(s)}</text>`
  return rect(0, 0, W, H, '#000') + txt(shot.title || 'Disclaimer:-', 140, 100, '#e0121a', 'text-decoration="underline"') + (shot.text || []).map((l, i) => txt(l, 320 + i * 80, 52, '#fff')).join('')
}
function knock(step) {
  let o = rect(0, 0, W, H, '#17121f') + rect(610, 80, 700, 1000, '#2b2236', 'stroke="#0b0810" stroke-width="18"') + P('M730 1080V360a230 180 0 0 1 460 0v720', 'none', 'stroke="#4a3d5c" stroke-width="12"')
  const r = rng(31)
  for (let i = 0; i < 60; i++) { const a = r() * 6.283, d = 560 + r() * 260; o += P(`M${960 + Math.cos(a) * d} ${540 + Math.sin(a) * d * .62}L${960 + Math.cos(a - .012) * 1500} ${540 + Math.sin(a - .012) * 1500}L${960 + Math.cos(a + .012) * 1500} ${540 + Math.sin(a + .012) * 1500}Z`, '#d9d4ee', 'opacity=".75"') }
  const dx = step ? -34 : 30
  return o + `<g transform="translate(${dx} ${-dx / 2})">${limb([[1260, 1150], [1050, 700]], '#8d82a8', 120)}${ell(1010, 620, 92, 108, '#8d82a8', ink(6))}${[0, 1, 2, 3].map((i) => ell(950, 550 + i * 48, 46, 25, '#8d82a8', ink(5))).join('')}</g>`
}

/* ---------- compose one frame ---------- */
const imgCache = {}
function dataUri(p) { return (imgCache[p] ||= `data:image/${p.endsWith('.png') ? 'png' : 'jpeg'};base64,${fs.readFileSync(p).toString('base64')}`) }
const seatY = (loc) => (loc === 'dark_room' ? 750 : 735)

function compose(story, shot, t) {
  if (shot.type === 'card') return wrap(card(shot))
  if (shot.type === 'knock') return wrap(knock(Math.floor(t / 3) % 2) + branding(story.brand))
  const custom = story.backgrounds?.[shot.location]
  if (!custom && !LOC[shot.location]) throw new Error(`unknown location "${shot.location}". Built in: ${Object.keys(LOC).join(', ')}`)
  let world = custom ? `<image href="${dataUri(path.resolve(story._dir, custom))}" width="${W}" height="${H}" preserveAspectRatio="xMidYMid slice"/>` : LOC[shot.location]()
  const sec = t / ANIM_FPS, line_ = shot.lines?.find((l) => sec >= l._start && sec < l._end)
  const acts = (shot.actors || []).map((a) => {
    const c = story.cast[a.id]
    if (!c) throw new Error(`actor "${a.id}" is not defined in cast`)
    return { ...a, c: { ...CAST_DEFAULTS[c.type], ...c } }
  })
  const order = { bed: 0, sit: 1, stand: 2, floor: 3, ground: 4 }
  acts.sort((a, b) => (order[a.pose || 'stand'] - order[b.pose || 'stand']))
  let focus = null
  acts.forEach((a, i) => {
    const talking = line_?.who === a.id
    const k = t + i * 17
    const st = {
      pose: a.pose, mood: (talking && line_.mood) || a.mood || 'neutral',
      mouth: talking ? [0, 1, 2, 1, 0, 2, 1][(t + Math.floor(t / 5)) % 7] : 0,
      gesture: talking ? [0, 1, 1, 1, 2, 2, 1, 1][Math.floor((sec - line_._start) * 2) % 8] : 0,
      blink: k % 41 === 0, eyesShut: false,
    }
    let x = a.x * W
    if (a.enterFrom !== undefined && sec < 2) { x = (a.enterFrom + (a.x - a.enterFrom) * (sec / 2)) * W; st.walk = 1 + (Math.floor(t / 3) % 2) }
    const flip = (a.face || (a.x > 0.5 ? 'left' : 'right')) === 'left' ? -1 : 1
    let feet = 940
    if (a.pose === 'bed' || a.pose === 'ground') {
      const y = a.pose === 'bed' ? seatY(shot.location) : 955
      st.eyesShut = !talking && a.awake !== true
      world += sleeper(a.c, st, x, y, a.blanket || (a.pose === 'bed' ? '#f2809c' : '#8e1f4f'))
      if (a.id === shot.focus) focus = [x + 100, y - 90]
      return
    }
    if (a.pose === 'sit') feet = seatY(shot.location) + 190 * 1.08
    const s = 1.08 * (a.scale || 1)
    world += ell(x, feet, a.pose === 'floor' ? 140 : 85, 17, '#000', 'opacity=".22"') + `<g transform="translate(${x} ${feet}) scale(${s * flip} ${s})">${actorSvg(a.c, st)}</g>`
    if (a.pose === 'floor' && shot.meal) world += thali(x + 110 * flip, feet + 18)
    if (a.id === shot.focus) focus = [x, feet - (a.pose === 'floor' ? 200 : a.pose === 'sit' ? 320 : 420) * s]
  })
  if (shot.fire) { const f = t % 4; const fx = shot.fire * W; world += line(`M${fx - 80} 965L${fx + 80} 935M${fx - 80} 935L${fx + 80} 965`, '#5a2e14', 24) + ell(fx, 900, 190, 130, '#ff9a20', `opacity="${.12 + f * .015}"`) + P(`M${fx - 55} 945Q${fx - 70} 880 ${fx - 20} 850Q${fx - 14} 880 ${fx + (f - 1.5) * 8} ${800 - f * 9}Q${fx + 24} 870 ${fx + 40} 855Q${fx + 80} 920 ${fx + 50} 945Z`, '#f2621c', ink(3)) + P(`M${fx - 25} 945Q${fx - 30} 900 ${fx + (1.5 - f) * 6} ${862 - f * 5}Q${fx + 36} 910 ${fx + 26} 945Z`, '#ffd23c') }
  // camera: hard-cut punch-in only, never pan or zoom during a shot
  let cam = world
  if (shot.focus) {
    if (!focus) throw new Error(`shot focus "${shot.focus}" is not one of the shot's actors`)
    const z = shot.zoom || 1.65
    const tx = Math.min(0, Math.max(W - W * z, W / 2 - focus[0] * z)), ty = Math.min(0, Math.max(H - H * z, H * .46 - focus[1] * z))
    cam = `<g transform="translate(${tx} ${ty}) scale(${z})">${world}</g>`
  }
  let fx = GRADE[shot.grade || 'day']
  if (fx === undefined) throw new Error(`unknown grade "${shot.grade}"`)
  if (shot.snow) fx += snow(t)
  if (shot.fadeIn && sec < shot.fadeIn) fx += rect(0, 0, W, H, '#000', `opacity="${(1 - sec / shot.fadeIn).toFixed(2)}"`)
  return wrap(cam + fx + branding(story.brand))
}
function wrap(body) { return `<svg xmlns="http://www.w3.org/2000/svg" width="${W}" height="${H}" viewBox="0 0 ${W} ${H}">${body}</svg>` }
function raster(svg, width) { return new Resvg(svg, { fitTo: { mode: 'width', value: width }, font: { loadSystemFonts: true, defaultFontFamily: 'DejaVu Sans' } }).render() }

/* ---------- timing ---------- */
function audioSeconds(file) {
  const r = spawnSync(FFMPEG, ['-i', file], { encoding: 'utf8' })
  const m = /Duration: (\d+):(\d+):([\d.]+)/.exec(r.stderr || '')
  if (!m) throw new Error(`cannot read audio: ${file}`)
  return +m[1] * 3600 + +m[2] * 60 + +m[3]
}
function schedule(story) {
  const audio = []; let clock = 0
  for (const shot of story.shots) {
    let at = shot.lead ?? 0.4
    for (const l of shot.lines || []) {
      const file = l.audio && path.resolve(story._dir, l.audio)
      const dur = file ? audioSeconds(file) : Math.max(1.6, [...(l.text || '')].length / 13)
      l._start = at; l._end = at + dur; at += dur + 0.35
      if (file) audio.push({ file, at: clock + l._start, vol: 1 })
    }
    shot._dur = Math.max(shot.duration || 0, shot.lines?.length ? at : 3)
    shot._frames = Math.round(shot._dur * ANIM_FPS)
    if (shot.sfx) audio.push({ file: path.resolve(story._dir, shot.sfx), at: clock, vol: .8 })
    clock += shot._frames / ANIM_FPS
  }
  return { audio, total: clock }
}

/* ---------- main ---------- */
async function main() {
  const [, , storyPath, out = 'out.mp4', outDir = 'stills'] = process.argv
  if (!storyPath) throw new Error('usage: node engine.mjs story.json out.mp4 | --stills dir')
  const story = JSON.parse(fs.readFileSync(storyPath, 'utf8'))
  story._dir = path.dirname(path.resolve(storyPath))
  const { audio, total } = schedule(story)

  if (out === '--stills') {
    fs.mkdirSync(outDir, { recursive: true })
    story.shots.forEach((shot, i) => {
      const l = shot.lines?.[0], t = l ? Math.round((l._start + 0.8) * ANIM_FPS) : Math.min(shot._frames - 1, 30)
      fs.writeFileSync(path.join(outDir, `shot_${String(i).padStart(3, '0')}.png`), raster(compose(story, shot, t), 960).asPng())
    })
    console.log(`${story.shots.length} stills, planned length ${total.toFixed(1)}s`)
    return
  }

  const width = story.width || W, height = Math.round((width * 9) / 16)
  const silent = out + '.video.mp4'
  const ff = spawn(FFMPEG, ['-y', '-loglevel', 'error', '-f', 'rawvideo', '-pix_fmt', 'rgba', '-s', `${width}x${height}`, '-r', String(ANIM_FPS), '-i', '-', '-r', String(OUT_FPS), '-c:v', 'libx264', '-preset', 'veryfast', '-crf', '20', '-pix_fmt', 'yuv420p', silent], { stdio: ['pipe', 'inherit', 'inherit'] })
  const done = new Promise((res, rej) => ff.on('close', (c) => (c ? rej(new Error('ffmpeg failed')) : res())))
  const cache = new Map()
  for (const [i, shot] of story.shots.entries()) {
    for (let t = 0; t < shot._frames; t++) {
      const svg = compose(story, shot, t)
      let px = cache.get(svg)
      if (!px) { px = raster(svg, width).pixels; cache.set(svg, px); if (cache.size > 40) cache.delete(cache.keys().next().value) }
      if (!ff.stdin.write(px)) await new Promise((r) => ff.stdin.once('drain', r))
    }
    console.log(`shot ${i + 1}/${story.shots.length} done`)
  }
  ff.stdin.end(); await done

  if (story.music) audio.push({ file: path.resolve(story._dir, story.music), at: 0, vol: story.musicVolume ?? 0.12, loop: true })
  if (!audio.length) fs.renameSync(silent, out)
  else {
    const inputs = audio.flatMap((a) => [...(a.loop ? ['-stream_loop', '-1'] : []), '-i', a.file])
    const chains = audio.map((a, i) => `[${i + 1}:a]adelay=${Math.round(a.at * 1000)}:all=1,volume=${a.vol}[a${i}]`)
    const filter = `${chains.join(';')};${audio.map((_, i) => `[a${i}]`).join('')}amix=inputs=${audio.length}:duration=longest:normalize=0,alimiter=limit=0.95[a]`
    const r = spawnSync(FFMPEG, ['-y', '-loglevel', 'error', '-i', silent, ...inputs, '-filter_complex', filter, '-map', '0:v', '-map', '[a]', '-c:v', 'copy', '-c:a', 'aac', '-ar', '48000', '-ac', '2', '-t', String(total), out], { stdio: 'inherit' })
    if (r.status) throw new Error('audio mix failed')
    fs.unlinkSync(silent)
  }
  console.log(`wrote ${out} (${total.toFixed(1)}s)`)
}
main().catch((e) => { console.error(e.message); process.exit(1) })
````

### voices.py
````python
# free Hindi TTS for every line. usage: pip install edge-tts && python voices.py story.json
# writes voice/*.mp3 and story.voiced.json
import asyncio, json, os, sys
import edge_tts

async def main(src):
    story = json.load(open(src, encoding="utf-8"))
    base = os.path.dirname(os.path.abspath(src))
    os.makedirs(os.path.join(base, "voice"), exist_ok=True)
    n = 0
    for shot in story["shots"]:
        for line in shot.get("lines", []):
            who = story["cast"][line["who"]]
            voice = who.get("voice") or ("hi-IN-SwaraNeural" if who["type"] == "woman" else "hi-IN-MadhurNeural")
            rel = f"voice/{n:04d}.mp3"
            await edge_tts.Communicate(line["text"], voice, rate=who.get("rate", "+0%"), pitch=who.get("pitch", "+0Hz")).save(os.path.join(base, rel))
            line["audio"] = rel
            n += 1
    out = os.path.join(base, "story.voiced.json")
    json.dump(story, open(out, "w", encoding="utf-8"), ensure_ascii=False, indent=2)
    print(f"{n} lines voiced -> {out}")

asyncio.run(main(sys.argv[1]))
````

### story.json (working example, ~1 minute)
````json
{
  "brand": { "name": "Meri Kahani Toons", "badge": "MK" },
  "cast": {
    "meena": { "type": "woman" },
    "ramu": { "type": "man" },
    "amma": { "type": "woman", "main": "#1d3f8c", "blouse": "#2f5d3a", "hairStyle": "bun" },
    "baba": { "type": "man", "main": "#dca628", "turban": "#c02a24", "stole": "#f4f0e4" },
    "rani": { "type": "woman", "main": "#6c2c8e", "blouse": "#c92c66", "hairStyle": "bun" }
  },
  "shots": [
    { "type": "card", "duration": 4, "text": ["All characters, names and incidents in this story are fictitious.", "Any resemblance to real persons is purely coincidental.", "This story is made for moral awareness and entertainment."] },
    { "location": "village_yard", "grade": "winter", "snow": true, "fadeIn": 1.5, "duration": 5,
      "actors": [ { "id": "amma", "x": 0.3, "enterFrom": -0.1, "face": "right" }, { "id": "baba", "x": 0.42, "enterFrom": 0.02, "face": "right" } ],
      "lines": [ { "who": "baba", "text": "आज ठंड बहुत है, चलो बेटी के घर चलते हैं।" } ] },
    { "location": "poor_room",
      "actors": [ { "id": "ramu", "x": 0.2, "face": "right" }, { "id": "meena", "x": 0.31, "face": "right" }, { "id": "amma", "x": 0.55, "pose": "sit", "face": "left" }, { "id": "baba", "x": 0.69, "pose": "sit", "face": "left" } ],
      "lines": [ { "who": "meena", "text": "माँ, बाबा, आप आराम से बैठिए।", "mood": "happy" }, { "who": "baba", "text": "बेटी, हम कुछ दिन यहीं रहेंगे।" } ] },
    { "location": "poor_room", "focus": "amma",
      "actors": [ { "id": "amma", "x": 0.55, "pose": "sit", "face": "left" }, { "id": "baba", "x": 0.69, "pose": "sit", "face": "left" } ],
      "lines": [ { "who": "amma", "text": "पर तुम्हारे घर में रज़ाई तो एक ही है।", "mood": "sad" } ] },
    { "location": "poor_room", "meal": true,
      "actors": [ { "id": "ramu", "x": 0.24, "pose": "floor", "face": "right" }, { "id": "meena", "x": 0.73, "pose": "floor", "face": "left" } ],
      "lines": [ { "who": "ramu", "text": "घर में राशन भी कम है, अब क्या करें?", "mood": "sad" }, { "who": "meena", "text": "मेहमान भगवान होते हैं। कुछ इंतज़ाम हो जाएगा।" } ] },
    { "location": "poor_room", "grade": "night",
      "actors": [ { "id": "meena", "x": 0.52, "pose": "bed" }, { "id": "ramu", "x": 0.5, "pose": "ground", "awake": true } ],
      "lines": [ { "who": "ramu", "text": "कल मैं शहर जाकर काम ढूँढूँगा।" } ] },
    { "type": "knock", "duration": 2 },
    { "location": "sunrise", "duration": 3 },
    { "location": "rich_room",
      "actors": [ { "id": "ramu", "x": 0.29, "face": "right" }, { "id": "rani", "x": 0.69, "pose": "sit", "face": "left" } ],
      "lines": [ { "who": "ramu", "text": "दीदी, मुझे कुछ काम चाहिए।" }, { "who": "rani", "text": "मेरे पास तुम्हारे लिए कुछ नहीं है!", "mood": "angry" } ] },
    { "location": "dark_room", "grade": "tense", "fire": 0.46,
      "actors": [ { "id": "rani", "x": 0.2, "face": "right" }, { "id": "amma", "x": 0.62, "pose": "floor", "face": "left" }, { "id": "baba", "x": 0.76, "pose": "floor", "face": "left" } ],
      "lines": [ { "who": "rani", "text": "आग बुझा दो, लकड़ी महँगी आती है।", "mood": "angry" } ] },
    { "location": "mansion", "grade": "day",
      "actors": [ { "id": "meena", "x": 0.4, "face": "right", "mood": "happy" }, { "id": "amma", "x": 0.64, "face": "left", "mood": "happy" } ],
      "lines": [ { "who": "amma", "text": "जो दूसरों का सम्मान करता है, वही सच्चा अमीर है।", "mood": "happy" } ] }
  ]
}
````
