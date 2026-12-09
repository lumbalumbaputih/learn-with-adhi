# Learn with Adhi – Project Memory

## Owner
Adhi (adhiazure@gmail.com) – building this for his kids, Rayyan and Raya.

---

## ⚙️ Operating Procedure (SOP) – READ FIRST, follow every session

This project is built in **small, fully-shippable steps**. The #1 rule: **never end a session with half-finished work in the tree, and never let this doc go stale.** Both have bitten us before.

**The loop for EVERY change (no exceptions):**
1. **One small step at a time.** A "step" = one self-contained, working increment (e.g. *one* course gets the boss engine; *one* Track-D feature). Don't batch unrelated work into a giant commit.
2. **Verify it works** before moving on: grep your change, sanity-check the JS, confirm the disguise rules + wiring are intact (open it mentally / check the obvious failure modes).
3. **Update the docs in the SAME step** (non-negotiable – this is why the doc went stale before):
   - Move shipped items into **"What's Already Built"** and update their **Status** column.
   - Append a dated entry to **`PROGRESS.md`** (what changed, files touched, what's next).
4. **Commit + push** the step. Small, descriptive message. Every commit must leave the tree in a *working* state so a dropped session never loses or half-bakes anything.
5. Only then start the next step.

**Definition of Done** for any course/feature = it works **+** disguise intact **+** wired in all required places (see the wiring checklist below) **+** docs updated **+** committed & pushed. "Done" is never just "code written."

**Sources of truth:** this CLAUDE.md "What's Already Built" + Status = the current high-level state. `PROGRESS.md` = the chronological build log (newest on top). Keep BOTH current, every step.

**Branch/PR:** work on the assigned feature branch; open a **draft PR** early so each pushed step is saved & preview-deployed; keep the disguise + single-file rules below.

---

## The Core Mission: Rayyan's Accelerated Learning

**The goal:** Make Rayyan genuinely love and excel at both math and coding – learning 3–5 years ahead of his actual grade level.

**The constraint (critical):** Rayyan must never feel like he's doing advanced or "too hard" work. The moment he feels that, he makes excuses to stop. Every course must feel like a game or adventure, not school. Never reveal grade levels to him, never frame content as "advanced."

**Rayyan's profile:**
- Currently in **Grade 2 SD (elementary)** in Indonesia (~7–8 years old)
- Loves trains, KAI, and adventure themes
- Responds well to gamification (stars, progress bars, boss battles)
- Needs visual/interactive learning – not text-heavy

**The disguise strategy:**
- Never say "Kelas 3/4/5" in a way Rayyan sees – use adventure themes instead
- Themes per grade: KAI Train (Gr3), Space/Rocket (Gr4), Deep Ocean (Gr5), etc.
- For coding: never say "programming" or "coding" – say "mengajari robot" (teaching the robot), "membuat petualangan" (making adventures)
- Language: **Bahasa Indonesia UI + English for code/commands** (mirrors real programming, teaches tech vocabulary naturally)

---

## What's Already Built

### Math Ladder (`rayyan.html` hub)
| Course (what Rayyan sees) | Theme | Hidden Level | File | Key | Status |
|---|---|---|---|---|---|
| Petualangan Angka | Basic (no special theme) | Gr2 | `courses/math/rayyan-math-grade2-v1.html` | `rayyanMath` | ✅ Done (sound + boss battle 👾) |
| Petualangan KAI 🚂 | KAI Train Adventure | Gr3 | `courses/math/rayyan-math-grade3.html` | `rayyanMath3` | ✅ Done (sound + boss battle) |
| Petualangan Antariksa 🚀 | Space/Rocket Adventure | Gr4 | `courses/math/rayyan-math-grade4.html` | `rayyanMath4` | ✅ Done (sound + boss battle) |
| Laut Dalam 🌊 | Deep Ocean Adventure | Gr5 | `courses/math/rayyan-math-grade5.html` | `rayyanMath5` | ✅ Done (full boss + sound + rich interactions) |
| Kota Masa Depan 🏙️ | Future City builder | Gr6 | `courses/math/rayyan-math-grade6.html` | `rayyanMath6` | ✅ Done (full boss) |
| Lab Misteri X 🧪 | Mystery Lab (find the unknown X) | Gr7 | `courses/math/rayyan-math-grade7.html` | `rayyanMath7` | ✅ Done – **5-yrs-ahead algebra capstone** |

→ Math ladder now reaches **Gr7 = ~5 years ahead** (real algebra), fully disguised. **Math content target MET.**
→ ⚠️ Note (2026-06-04 audit + Phase 1 build): Gr2–4 used the *old basic engine*; Gr5–7 have the rich one. **Phase 1a ✅** added the `SFX` module (procedural Web Audio, hooked at `showToast()`) to Gr2–4 (coding v1 already had its own `AX` sound system). **Phase 1b (in progress):** a lite boss battle on chapter 6 (enemy + HP bar that drains with correct answers + hit anim + victory; no lives/timer yet) — **math Gr2–4 ✅ done** (enemies 👾/👹/👽), coding-v1 boss pending. **Plan-v2 Y1 ✅ (2026-06-09):** Gr2–4 also got Gr5's rich question types (`drag-sort`/`number-line`/`bar-fill`) back-ported, so the early courses are no longer MC/input-only.

### Coding Ladder (`rayyan.html` hub)
| Course (what Rayyan sees) | Theme | Hidden Concepts | File | Key | Status |
|---|---|---|---|---|---|
| Pabrik Robot KAI 🤖 | Train Robot Factory | Sequencing → Conditionals → Loops → Variables → Functions → Integration | `courses/coding/rayyan-coding-v1.html` | `rayyanCoding` | ✅ Done (drag-blocks + `AX` sound; ch6 is a **full themed multi-step boss mission** — route stations that light up, signal/passenger state, 5 unlocking steps, confetti victory) |
| Robot Antariksa 🛰️ | Space Robots | Events, lists/arrays, nested loops, boolean logic, integration | `courses/coding/rayyan-coding-v2.html` | `rayyanCoding2` | ✅ Done (blocks + full boss) |
| Mantra Kode ✨ | Code Spells | `console.log`, variables, if/else, loops, functions | `courses/coding/rayyan-coding-v3.html` | `rayyanCoding3` | ✅ Lessons are fill-in-the-blank, **PLUS a real "Lab Mantra Bebas" JS sandbox** (type & run real JavaScript, live `console.log` output + real errors, sandboxed via `new Function`) — the "type real code" payoff is now real |
| Studio Pelukis Kode 🎨 | Code Painter (Canvas) | Coordinates, shapes, loops/patterns, randomness, animation | `courses/coding/rayyan-coding-v4.html` | `rayyanCoding4` | ✅ Lessons fill-in-the-blank, **PLUS a real "Kanvas Bebas" free-draw sandbox** (type `kotak`/`lingkaran`/`garis`/`tulis` commands → live canvas, real errors) — he paints his own art now |
| Buat Game-mu Sendiri 🎮 | Make Your Own Game | Game loop, sprite/input, spawning, collision, score/state | `courses/coding/rayyan-coding-v5.html` | `rayyanCoding5` | ✅ Lessons fill-in-the-blank, **PLUS a real playable "Kereta Lari" game** (🎮 Mainkan Game-mu! — canvas, jump, spawning obstacles, collision, score, game-over/restart) the kid plays & replays — the "build a game" payoff is now real |
| Robot Ahli Matematika 🤖 (Track C Bridge) | Use code to DO math | Shapes & angles, number patterns, order-of-ops, coordinates + `y=2x`, solve-for-X | `courses/coding/rayyan-bridge-v1.html` | `rayyanBridge` | ✅ Done (4 interactive canvases + Gr7-style boss + celebration animation; MC de-biased) |

→ All 5 coding rungs **+ the Track C "Bridge" + Plan v3 F2/F4** shipped — **Rayyan now has 16 adventures** (the 15th is the shared Kebun Ajaib garden game, see Raya's Content; the 16th is the Piala Kapi football game below).
- **Timbangan Misteri ⚖️** (`courses/math/rayyan-balance-v1.html`, key `rayyanBalance`) – ✅ **balance lab** (2026-06-10): 6 levels, SVG beam tilt = feedback, drag weights, discover solve-for-X by feel.
- **Masinis Kapi 🚆** (`courses/games/rayyan-masinis-v1.html`, key `rayyanMasinis`) – ✅ **mission simulation** (2026-06-10): 6 missions, scrolling cab-view canvas, math IS the controls (fuel/time/passengers), no "Salah!" toasts — wrong = funny train consequence. v3/v5 lessons are still fill-in-the-blank but now have the **real** JS sandbox + playable game alongside them; the Bridge proves he can use code to *do* math.
- **Piala Kapi ⚽** (`courses/games/rayyan-bola-v1.html`, key `rayyanBola`) – ✅ **3D football tournament** (2026-12-09, built at Adhi's request "bikinin game buat rayyan dong, seputar bola"; he chose *sepak bola*, *hidden learning*, *3D (Three.js)*, *solo + 2-player*). Vendored Three.js r128, no new libraries. A full stadium (striped pitch with real markings, goal with a net that bulges on a goal, ~750 instanced fans that jump on a goal, floodlights, friendly ad boards, flags that show the wind, day/sunset/night skies with lightning and fireworks in the final). **Tim Kereta (Rayyan, shirt "RAYYAN 10") vs 6 original teams from his adventure world**: Roket 🚀, Paus 🐋, Robot 🤖, Lab 🧪, Elang 🦅, Badai ⛈️ (no real clubs or brands). **The maths is the aim, never a quiz:** the keeper saves everything except the scouted weak spot, so the exact value decides the goal. Levels unlock in order: (1) Titik Lemah Kiper: coordinates on a grid over the goal (x orange, y blue; tasks include a swapped-pair trap, "k steps right of the keeper", `x = a + b, y = c − d`) → (2) Tendangan Lambung: type the kick power = distance in metres for a lob over the wall into a gold ring (5 m grass stripes × n, a + b, t0 − k "moved closer", n × m giant steps, 2 × a + b; a labelled ruler is drawn on the grass) → (3) Operan Jitu: pass on a protractor (0° right, 90° ahead, 180° left; 45/135, 30/60/120/150, *siku-siku* = 90°, sums like 45° + 30°, half turn / 2 × 60° / 180° − 45°); a correct pass becomes a cut-scene where the teammate scores → (4) Gawang Terbelah: the goal is split into equal coloured parts and the weak spot is a fraction (quarters, thirds, 2/8 = 1/4, thirds/halves on a 6-split, "more than 1/2 but less than 3/4") → (5) Angin Kencang: a number line −5…5 under the goal and wind that pushes the ball, aim = target − wind, including negatives → (6) **FINAL** at night vs a giant keeper: one of each plus `x = a × b + c`, then a trophy ceremony. Stars by misses (levels 1–5: ≤1 → 3★, ≤3 → 2★, else 1★; final ≤2 / ≤5), 18★ max. **Wrong answers never say "Salah!":** the ball is saved, hits the post ("TANG!"), falls short or blows wide, and a two-step hint follows (with misconception hints: swapped coordinates, counting fractions from the wrong post, aiming at the target and ignoring the wind, aiming with the wind); after 3 tries Kapi shows the answer with its working and a "Tendang bersama Kapi ⚽" button kicks it together. First miss per task logs `rayyanWeakSpots` as `rayyanBola:<koordinat|jarak|sudut|pecahan|angin>` (mapped to koordinat/kali/sudut/pecahan/kurang; **two new topics `koordinat` and `sudut`** got labels in `dashboard.html` and two daily-quest questions each in `rayyan.html`, so a miss can be healed). **Adu Penalti (2 players, no stars):** pick names (Rayyan/Ayah/Ibu/Raya/Teman, or 🤖 Kapi as player 2), the shooter taps one of 6 zones, a "Serahkan ke …, jangan intip!" cover screen hands the tablet over, the keeper picks left/middle/right; 5 kicks each with an early finish, then sudden death. Camera framing is computed from the free screen area (top bar, coach bubble, control panel), and the camera re-frames after every hint, so the goal is never under the coach or the controls; on short landscape phones the coach moves to a left column and the controls to a right column. `id-ID` read-aloud for every instruction and hint (🗣️ repeats), WebAudio SFX and crowd (🔊 mute, `pialaKapiMuted`), saved player names `pialaKapiPk`, WebGL fallback, reduced-motion respected. Wired in all places: `rayyan.html` ADVENTURES (16th map stop) + a GAMES card (4 game), `kids.html` (`sumStars` + pills 16 petualangan / 4 game), `auth.js`, `dashboard.html` (`COURSE_NAMES` + `WEAK_TOPIC_MAP` + `TOPIC_LABELS`), `sw.js` (`PRECACHE`, `CACHE_VERSION`→`lwa-v6`), `index.html` kids strip (16 petualangan · 8 game). Verified by a headless real-tap play-through (see `PROGRESS.md` 2026-12-09). 🧪 Not yet: a real device (touch feel, frame rate with the crowd on an older tablet, `id-ID` voice availability), and Rayyan himself (the difficulty steps are a guess).

### Raya's Content (younger sibling, ~3–4 years old)
- **Matematika Raya** (`courses/math/raya-math-v1.html`, key `rayaMath`) – visual, tap-to-count.
- **Belajar Bersama Raya** (`courses/learning/raya-learning-visual-v1.html`, key `rayaVisual`) – colors, shapes, animals, matching.
- **Logika & Pola Raya 🧩** (`courses/learning/raya-logic-v1.html`, key `rayaLogic`) – ✅ **early reasoning** (2026-06-09): 6 chapters × 5 q — patterns (what-comes-next) → size compare → odd-one-out → categories → 2-step sequencing → mixed review. Audio built-in from day one.
- **Jelajah Dunia 🌍** (`courses/learning/raya-world-v1.html`, key `rayaWorld`) – ✅ **world knowledge** (2026-06-10): 6 chapters × 5 q — Lawan Kata (opposites) → Tubuhku (body parts) → Makanan & Minuman → Kendaraan → Cuaca & Langit → BOSS mixed review. Emoji visuals for now (CC0-photo upgrade = X2; build env blocked image hosts). Renamed from "Dunia Raya" to avoid colliding with the hub page title.
- 🔊 **All 5 Raya courses have sound (2026-06-09/10):** SFX jingles + Web-Speech read-aloud (`id-ID`) with a "🔊 Dengarkan" button, auto-read questions, and spoken answer feedback — Raya can now play without a parent narrating. (Hardened 2026-06-09: deferred `speak()` after `cancel()` + utterance ref, fixing silent playback on Chrome/Android.)
- **Buku Cerita Ajaib 📖** (`courses/learning/raya-story-v1.html`, key `rayaStory`) – ✅ **interactive storybook** (2026-06-10): 10-page tap-along story *Kiki si Kucing Naik Kereta* 🐱🚂, 4 interaction types (tap-reveal/find/count/choice), no fail state, Suara auto read-aloud.
- **Papan Tulis Ajaib ✏️** (`courses/learning/raya-tracing-v1.html`, key `rayaTracing`) – ✅ **letter tracing** (2026-06-10): 4 chapters (vowels + R-A-Y-A + B-C-D + H-K), forgiving 70% path-coverage detection, celebrate popup on each letter, no fail state.
- **Belajar Huruf Bersama Raya 📖** (`courses/learning/raya-literacy-v1.html`, key `rayaLiteracy`) – ✅ **literacy / pre-reading** (the big peer-gap closer): **9 chapters covering all 26 letters** — Vokal A-I-U-E-O → Konsonan B-G → H-M → N-T → Q-Z (recognition, each with an example word) → Bunyi Awal (beginning sounds, 🍎→A, 12q) → Besar & Kecil (upper/lowercase drag-match, all 26) → Kata Pertama (first words, IBU→👩, 10q) → BOSS Petualangan Huruf (mixed review). 66 questions, same Raya engine (parent read-aloud, stars, confetti, tap/drag). Wired in all 4 places (`raya.html`, `kids.html`, `auth.js`, `dashboard.html`).
- **Akuarium Raya 🐠** (`courses/games/raya-akuarium-v1.html`, key `rayaAkuarium`) – ✅ **3D aquarium game** (2026-06-26): Raya's **first 3D star-earning game** (the 3 existing 3D games are family/front-door only; this one is hers and counts toward her stars). Tap-to-pick sea creatures in a vendored-Three.js r128 tank (Raycaster object-picking + big transparent hit-spheres = toddler-forgiving tap targets; same engine pattern as Robot Rapi). **6 no-fail, audio-guided levels:** Sentuh Ikannya (free play) → Ayo Hitung (count 1–5, numbers spoken) → Cari Warna (color-match, color-swatch cue) → Besar & Kecil (size) → Teman Laut (find gurita/kepiting/kura-kura/bintang laut) → BOSS Pesta Akuarium (count + color + find, 3D confetti). **Built for a non-reader:** color swatches + emoji hints + `id-ID` read-aloud (`Suara`) + WebAudio `SFX` carry ALL meaning (no instruction depends on reading); wrong tap = gentle fish wiggle + spoken redirect, **never "Salah!"**, **full stars on completion** (no fail state, per the v3 no-fail rule). Play area auto-fits the visible camera frustum (`computeBounds()`) so **no fish swims off-screen on a narrow portrait phone** — found & fixed via a headless projection test. OrbitControls (tap-vs-drag rejection), WebGL fallback, 🔇 mute (`rayaAkuariumMuted`), `lastPlayed` stamp for the parent dashboard. Wired in **all 6 places**: `raya.html` (GAMES, with progress + star count), `kids.html` (`sumStars` + pill), `auth.js` (`PROGRESS_KEYS_BY_TYPE`), `dashboard.html` (`COURSE_NAMES`), `sw.js` (`PRECACHE` + the vendored `three.min.js`/`OrbitControls.js`, `CACHE_VERSION`→`lwa-v2`), `index.html` kids-strip (3→4 game). 🧪 needs a real-device WebGL/touch pass.
- **Kebun Ajaib 🌻🌷** (`courses/games/kebun-ajaib-v1.html`, keys `rayaKebun` + `rayyanKebun`) – ✅ **shared 2D garden game, one file with a mode per child** (2026-11-27, built at Adhi's request: "a really good and beautiful game for Raya and Rayyan"; Adhi chose *pick a player*, *hidden learning*, *Magic Garden*, *polished 2D*). Start screen picks Raya or Rayyan (hubs deep-link with `?p=raya` / `?p=rayyan`, so the picker is skipped); stars go to whoever plays. Hand-drawn canvas world (no images, no libraries): day-to-night sky with a smiling sun, moon and stars, parallax hills, blossom trees, picket fence, swaying faced flowers, butterflies/bees/ladybug/snail/bird/caterpillar/owl/frog, particles, rain, lightning and a rainbow; gentle music-box soundtrack (🎵 toggle, `kebunAjaibMusic`) + WebAudio SFX + 🔊 mute (`kebunAjaibMuted`); a bee mascot speech bubble. **The menu garden grows with progress** (more flowers per star; pond + frog, tree blossom, beehive, rainbow, lit lanterns as levels are finished). **Raya (no-fail, voice-guided, full stars):** Tanam Bibit (plant, water, count aloud) → Petik & Hitung (pick N flowers into a basket, 2–5) → Bunga Warna-warni (find the colour; a wrong tap names the colour it is) → Pola Bunga (AB/AAB/ABC flower patterns) → Teman Kebun (find the creature + a spoken fact) → **BOSS** Pesta Malam (catch fireflies in a jar, glowing colours, owl/frog, then release the fireflies). **Rayyan (hidden learning, randomised numbers, stars by misses):** Petak Bibit (arrays/multiplication + build a bed of N in R rows) → Tangki Air (fractions on a tappable water tank, incl. equivalent fractions and "fraction of 24 litres") → Bunga Raksasa (arithmetic + doubling sequences, nth term, inverse "which day?") → Rangkai Bunga (division with remainders into vases) → Pagar Kebun (perimeter vs area, inverse side, L-shape area) → **BOSS** Awan Badai (8-hit storm cloud: 2-digit×1-digit, fraction of amount, day-12 term, remainder, perimeter/area, and `3 × ❓ + 4 = 25` / `❓ ÷ 4 = 7` / `❓ + ❓ + 5 = 21` mystery boxes). Wrong answers never say "Salah!": the visual reacts and a two-step hint appears (with misconception hints such as "that's the area, the fence goes round the edge"); after 3 tries the answer is shown with its working and he moves on. First miss per task logs `rayyanWeakSpots` as `rayyanKebun:<level>` (mapped kali/pecahan/pola/bagi in both `WEAK_TOPIC_MAP`s). Disguise intact: no grade words, missions not tests. Wired in all places: `raya.html` GAMES (with progress), `rayyan.html` ADVENTURES (15th map stop, counts his stars) **and** a GAMES card (so he can find it now), `kids.html` (`sumStars` both kids + pills: Rayyan 15 petualangan / 3 game, Raya 4 game), `auth.js` `PROGRESS_KEYS_BY_TYPE` (both), `dashboard.html` `COURSE_NAMES` (both) + `WEAK_TOPIC_MAP`, `sw.js` `PRECACHE` (`CACHE_VERSION`→`lwa-v4`), `index.html` kids-strip (15 petualangan · 6 game). Verified by a headless real-tap play-through of all 12 levels on tablet (1024×768), phone portrait (390×844) and phone landscape (844×390): 18★ each, stars + `lastPlayed` saved, weak spots logged, zero JS errors; a fit check on 5 screen sizes (360×640 to 1180×820) found every control on screen with a hint showing. 🧪 Not yet tested on a real device: touch feel, `id-ID` voice availability, music/speech after the first tap on iPad Safari, and frame rate on an older tablet.
- **Kereta Raya 🚂** (`courses/games/raya-kereta-v1.html`, key `rayaKereta`) – ✅ **3D train game** (2026-06-26): Raya's 2nd 3D star-game, themed to the **family KAI train world** (the "one connected world" principle — Kiki rides the same train; ties Raya's world to her brother's train biome). **Distinct mechanic from the aquarium:** *sorting/pairing* — tap a piece of cargo → tap the matching wagon (vendored Three.js r128 + Raycaster, big hit-spheres). Cute KAI locomotive (face, chimney, cowcatcher, spinning wheels) + open-top colored wagons + station + scenery. **6 no-fail, audio-guided levels:** Muat Keretanya (free load) → Kereta Warna (color-match, the matching wagon **glows** as a no-read hint) → Hitung Penumpang (count animal passengers boarding, spoken) → Siapa Naik? (find/board the named animal) → Muatan Bentuk (shape-match: bulat/kotak/bintang) → **BOSS** Jalan-Jalan! (color-sort a 4-wagon train → a long scenic **departure ride**, camera follows + confetti). **The reward every level is the train chugging off on a 3D ride** (whistle "tut tut!", wheels spin, scenery parallax). Non-reader-first: color swatches + shape/animal emoji cues + `id-ID` read-aloud + WebAudio; wrong wagon = gentle bump + spoken redirect, **never "Salah!"**, **full stars** on completion. `fitCamera()` frames the whole train for any aspect (no wagon off-screen on portrait); **once a cargo is held, taps prefer wagon hits** so foreground cargo can't steal a wagon tap. WebGL fallback, 🔇 mute (`rayaKeretaMuted`), `lastPlayed` stamp. Verified by headless play-through of **all 6 levels** (both interaction modes + the ride + star persistence → 18★, zero errors). Wired in all 6 places (`sw.js` `CACHE_VERSION`→`lwa-v3`; `index.html` kids-strip 4→5 game). 🧪 needs a real-device WebGL/touch pass.
- **Pawai Hewan 🐥** (`courses/games/raya-pawai-v1.html`, key `rayaPawai`) – ✅ **50-level pattern game** (2026-11-28). Adhi asked for a long, easy-to-hard pattern game because Raya "is still very bad" at patterns; asked first, he chose: start from copying (even AB is hard), an **animal parade**, **1 star per level (50 max)**; first asked for 100 levels, then changed it to 50. **5 places × 10 levels**, level 10 of each is a mixed "Pesta": 🌳 Taman = AB only (copy → what's next → floats fade → a distractor → fill 2) · 🏖️ Pantai = AB in the middle + balloon colours, AAB, ABB · 🌲 Hutan = ABC, AABB, big/small · 🌾 Sawah = colour/size patterns, missing piece, find the one in the wrong place · 🏮 Pawai Malam = ABCD, same pattern with new animals, find the repeating group, growing pattern (1, 2, 3, …). **Scaffolds:** each repeating unit rides its own parade float (*mobil hias*) early on, then the floats go away; each role has its own note, so a pattern is also a tune; the voice chants the pattern in rhythm while the animals hop. **No-fail:** miss 1 = chant again, miss 2 = groups coloured + answer glows, miss 3 = answer bounces and is named; a round with ≥2 misses adds one extra practice round (once per level). Levels unlock in order (parent toggle "Buka semua level"). Parent panel (👪 on the map) explains the ladder and lists the levels where she needed most help (`rayaPawaiHelp`, this device only). Mute `rayaPawaiMuted`. DOM + emoji + inline SVG scenery, no libraries. Wired in all 6 places: `raya.html` (first GAMES card; new optional `unit` field so the card says "x/50 level"; also fixed its stale "3 game" counts → 5), `kids.html` (`sumStars` + pill 5 game), `auth.js`, `dashboard.html` (total 50), `sw.js` (`PRECACHE`, `CACHE_VERSION`→`lwa-v5`), `index.html` kids strip (7 game). Verified by a headless real-tap play-through of all 50 levels at 1024×768, 390×844 and 844×390 (50★, zero errors, no control off-screen or covered, hints and extra rounds exercised) plus a screenshot review. 🧪 Not yet: a real device, a real `id-ID` voice (headless has no speech), and Raya herself (the difficulty steps are a researched guess; watch where she stalls in the parent panel). **Natural voice (2026-11-28, in progress):** every spoken line now has an id in the game's `<script id="voiceLines">` JSON block (132 lines, ~3,300 characters). `scripts/pawai-voice-build.py` records them once into `assets/audio/pawai/<id>.mp3` + `manifest.json` (Google Cloud Text-to-Speech, or `--engine edge` for Microsoft's unofficial read-aloud voices); the game plays a clip only when the manifest hash matches the line's current text, otherwise the device voice reads it, so editing a line never plays stale audio. Chants are scheduled word by word (each animal hops on its word, groups get a pause). **Adhi chose Google** (after hearing Microsoft samples); no clips are committed yet because the Google key isn't in place: it goes in as a Network secret on the `learn-with-adhi` cloud environment (host `texttospeech.googleapis.com`, header `X-Goog-Api-Key`), then: `voices` → `sample` a few for Adhi → `build --voice <his pick>`. Clips are cached by `sw.js` on first online play (not precached). **Art redesign (2026-11-28, Adhi: "make the graphic better"):** the emoji animals are replaced by a hand-drawn inline-SVG cast (`ART` module: 13 animals + Kiki the drum-major cat + balloons; same look on every device, eyes blink, feet step while marching; the cat is now orange, so it shares colour family `O` with the lion and they never appear together). Scenery is layered (`SCN` module): sky gradient with drifting clouds/sun/moon/stars/fireworks, bunting or lanterns across the top, a horizon strip (hills, sea, pines, rice terraces under a volcano, night village) whose base `--hz` is set by `layout()` to the top parade road, a textured ground below, and corner pieces pinned to the bottom corners so portrait phones still see them. Floats have polka-dot sides, a scalloped skirt and spoked wheels that turn when the parade marches off; the road is a striped parade street. Start screen (bouncing colourful title, cast marching), map (route of place medallions, Kiki marks the next level) and win card (turning rays) restyled. Game logic unchanged. **Clarity fix (2026-11-28, Adhi: "on some level there is no right answer"):** every round always had a valid answer, but two kinds didn't look like it. "Same pattern, new animals" (translate, levels 43–45, 50) now stands every role on a coloured disc in both rows (`ROLE_COL`, `addStand()`; same colour = same animal), pulses all free choices together with "Pilih teman baru, yang mana saja!" when any pick is fine, and on a miss lights the earlier animal on the same colour; the new animals also avoid the model's colour families (no orange cat next to an orange lion). "Find the one in the wrong place" (fix) shows a bouncing hand under the row, because it has no buttons.

> **Raya gap analysis (2026-06-04):** she was solid on early numeracy + colors/shapes/animals but had **zero literacy** — the single highest-leverage "ahead of peers" skill for a 3–4 yr old. `rayaLiteracy` closes that. ✅ **Logika & Pola** shipped 2026-06-09 (`rayaLogic`). ✅ **Jelajah Dunia** (world knowledge, = plan-v2 R3) shipped 2026-06-10 (`rayaWorld`) — her content ladder is now complete; remaining work is quality (X2 real photos).

- ~~`courses/learning/raya-learning-paud-v1.html`~~ — the never-wired near-duplicate of the visual course was **deleted 2026-06-10** (plan-v2 R4; its phantom `rayaLearning` key was already removed from the star lists on 2026-06-04).

### Games
- Petualangan Kereta (choose-your-own-adventure stories)
- Kereta Rayyan: Lari Cepat! (endless runner game)
- Cari Bersama Raya (find-it / Where's Waldo style)
- **Ular Tangga 3D 🎲** (`courses/games/ular-tangga-v1.html`, id `ular-tangga-game`) – ✅ **3D classic Snakes & Ladders** (2026-06-13): the universally-known board game in real 3D (vendored Three.js r128, no new deps). 10×10 numbered board, 7 arcing tube ladders + 8 wavy snakes (eyed heads), tumbling 3D dice, color pawns that hop tile-by-tile / climb / slide, OrbitControls + 🔭 top-down toggle, WebAudio SFX + mute. 2–4 players local hotseat, classic rules (6 = roll again, overshoot bounces back, first to 100 wins → 🏆 + 3D confetti). Bahasa Indonesia. **Family game, NOT a per-kid star course** → manifest front door only (`assets/courses.json`, category **"Play"**); not in `kids.html`/`sumStars`/`sw.js`. 🧪 needs a real-device WebGL/touch pass.
- **Penyelamat Bumi 🌍** (`courses/games/eco-board-v1.html`, id `eco-board-game`) – ✅ **3D sustainability / climate board game** (2026-06-13): a real Three.js (r128, vendored locally at `assets/js/vendor/`, MIT) race-around-the-board for **2–4 players, kids→adults together** (local hotseat). 24-tile ring, tumbling 3D dice, hopping pawn tokens, floating spinning Earth. Land on Kuis (18-q eco/climate quiz, no-penalty), Aksi Hijau (+), Bencana Iklim (−), Tahukah (fact +1), Bonus corners (+5); first to the target Poin Bumi wins. Bahasa Indonesia, WebAudio SFX + mute. **Family game, NOT a per-kid star course** → wired on the manifest front door only (`assets/courses.json`, category **"Play"**); deliberately *not* in `kids.html`/`sumStars`/`sw.js`. 🧪 needs a real-device WebGL/touch pass.
- **Robot Rapi 🤖✨** (`courses/games/robot-rapi-v1.html`, id `robot-rapi-game`) – ✅ **3D file-organization game** (2026-06-17): teaches **digital file organization** (a real digital-literacy skill) disguised as helping a friendly robot tidy its data warehouse. Vendored Three.js r128 + a tap-to-pick `Raycaster` layer (the first 3D game here to do object picking; the others are dice-button only). Core mechanic = **tap a file → tap a folder**, with arc-fly + sparkle on a match and a gentle folder-shake on a miss (**no "Salah!", no fail state**, per the v3 no-punishment rule). 6 levels: (1) berkas vs folder → (2) sort by type → (3) clear file names → (4) sub-folders / paths (`Foto › Liburan`) → (5) *find* a file by opening folders → (6) BOSS: clean a messy computer to 100% Kerapian → 🏆 + 3D confetti. Watching robot mascot cheers, ✨ tidiness meter, ⭐ stars-by-attempts (local-only `robotRapiProgress`), 🗂️ level select, WebAudio SFX + 🔇 mute, OrbitControls, WebGL fallback. Bahasa Indonesia UI + real tech words (Berkas/Folder). **Built at Adhi's request as a *family game* (front door only)** — wired on the manifest (`assets/courses.json`, category **"Play"**, n `G3`) + sitemap; deliberately *not* in `rayyan.html`/`kids.html`/`sumStars`/`auth.js`/`dashboard.html`/`sw.js` (so it does NOT count toward Rayyan's stars). 🧪 needs a real-device WebGL/touch pass.

### Sites & projects (manifest front door only)
- **Cek Fakta Iklim** (`cek-fakta-iklim/`, id `cek-fakta-iklim`, n `R3`, category **"Research"**) – ✅ **Skeptical Science in Bahasa Indonesia** (2026-10-05): Adhi's static fact-checking site (an MVP, also his SUST5004 Creativity Project). 87 posts, Google Translate text clearly labelled, WhatsApp share button, glossary, read-aloud, AI-disclosure boxes. Built outside this repo (claco workspace, v9 build) and dropped in as a folder; first card in the grid. **Manifest front door only:** not wired into the kids files, `sw.js` or the sitemap. **v10 (2026-10-05) added a light/dark toggle** (header button, saved in `localStorage` `cfi-theme`, follows the device by default). **v11 (2026-10-06) added a purple explanation panel at the top of the home page only** (prototype/MVP intro for presentations, bilingual, no Hide button, "Lihat situsnya" scrolls to the site. **v12 (2026-10-06) added a "Why plain Indonesian?" block inside that panel** (pull-quote plus three reasons, ID/EN, no statistic yet, deliberately worded as "not everyone has had the chance to study science", not as "Indonesians are poorly educated"; **v13 (2026-10-06) dropped "Jika hibah didapat" / "If a grant is secured" from the "next steps" card**, so that card no longer names a grant as the condition; **v14 (2026-10-06) dropped the "blue boxes ... AI help, not expert-checked" sentence from the panel fine print** (the same disclosure stays in the footer, About page, glossary and the blue boxes themselves); **v15 (2026-10-06) then dropped the per-box "Written with AI help, not checked by an expert. Not part of the original article." line from the blue boxes**, so the AI disclosure now lives in the yellow notice at the top of every article, the footer, the About page and the glossary; **v16 (2026-10-06) then removed the footer sentence "Kotak biru ditulis dengan bantuan AI", the About sentence about reading the 76 short fact checks, and the whole About section "Siapa yang menulis kotak biru?"** (plus the same sentence in the About page no-JS fallback), so the AI disclosure then lived only in the yellow notice at the top of every article, the glossary note and the WhatsApp share note; **v17 (2026-10-06) then removed the glossary note ("Penjelasan di kamus ini ditulis dengan bantuan AI ...")**, so it now lives only in the yellow notice at the top of every article and the WhatsApp share note). The source of truth is the claco build script, so change the site there and re-copy the output; do not hand-edit `cek-fakta-iklim/` here. Open: permission from Skeptical Science/Gigafact, native-speaker review, real-phone test.
- **Perth Transit Map** (`perth-transit/`, id `perth-transit-map`, n `T4`, category **"Tools"**, `arc` icon, sea accent) – ✅ **Perth buses and trains moving through the day** (2026-10-17): a live-transit-style map, but **simulated from the official static timetable (GTFS), NOT live** (there is no public vehicle feed; the page says so in the header badge, a "Simulated" label and the About dialog). 8 train lines + 341 bus routes, about 1,300 vehicles at the weekday morning peak, time scrubber, route/stop search with next timetable departures, 3D mode, phone bottom sheet. Static site, no backend, no build step: vendored MapLibre GL JS 6.11.2 (BSD-3), self-hosted Archivo font (OFL), compiled timetable JSON in `perth-transit/data/`; basemap tiles come from OpenFreeMap at runtime (plain-background fallback if unreachable). Built outside this repo (claco workspace `2-claout/projects/perth-transit/`) and dropped in as a folder, copied byte-for-byte from its `site/`. **Manifest front door only:** first card in the grid; not wired into the kids files, `sw.js` or the sitemap. **Timetable expires 2027-01-11** (the page then shows a banner and no vehicles until the data is rebuilt in claco). **Data licence:** timetable data from the Public Transport Authority of WA; the About dialog must keep the sentence "This data is available free of charge from www.transperth.wa.gov.au." and the app must not be named with the Authority's brand names. Licence is non-exclusive and revocable, commercial use is not addressed, and Claude only read a summary of the terms, so Adhi should read the source page. **Source of truth: THIS repo since 2026-10-18 (Adhi's decision)**: edit `perth-transit/` here and never re-copy claco's `site/` over it (that would wipe the ferry and v1.1 onwards); claco only keeps the original GTFS compiler for timetable rebuilds (copy just the five `data/*.json` back, then run `scripts/perth-transit-add-ferry.py`). The older copy-back-to-claco notes below are superseded. **v1.1 (2026-10-17, edited in THIS repo at Adhi's request, because the claco folder was not available in that cloud session):** trains are now long rounded bars and buses short pills, both rotated to the direction of travel with a white front tip from zoom 13.5 (`mapview.js`, symbol layers `veh-halo`/`veh`/`veh-arrow` replacing the old circles), plus a **version chip "v1.1 · What's new"** with a plain-language changelog that opens on hover or tap (`index.html` `#whatsnew`, `style.css`, `app.js`; desktop: in the panel footer, bottom-left; phones: top-left beside "Simulated"). ⚠️ **Copy these four files (plus `perth-transit/README.md`) back into claco** before the next re-copy, or it will wipe v1.1. **Full project context lives in `perth-transit/README.md`** (the original build brief, Adhi's design decisions, how the compiler and engine work, test results, licence notes, open items and the version history). Read it before changing the map, and add each new version to its section 12 as well as to the What's new list. **v1.2 (2026-10-17, also in this repo):** on phones the day chart under the clock is hidden (`.scrub-chart` in the phone media query), so the time box is one slim row; copy `style.css`/`index.html` back to claco too. Add each future change as a new entry at the top of the What's-new list, in words a non-technical person understands. **v1.3 (2026-10-17, also in this repo): ferry added** (Elizabeth Quay to Mends St, 414 trips) by `scripts/perth-transit-add-ferry.py`, which appends route type 4 to the compiled `perth-transit/data/*.json` without the claco compiler; the claco compiler still drops ferries, so a re-copy from claco loses them unless the script is re-run or `compile_gtfs.py` is changed. **v1.4 (2026-10-17, also in this repo):** dark mode (follows the device, moon/sun button, `ptm-theme` in localStorage; `mapview.setTheme()` swaps the OpenFreeMap basemap and redraws the app's layers), a "How busy is this line?" trips-per-hour chart on route pages (`sim.js` `routeDay`/`sameNameRoutes`; frequency, not crowding), and Vercel Web Analytics on the map page (path only via `beforeSend`). **v1.5 (2026-10-17, also in this repo):** from zoom 15 buses show as route-number tags with a direction pointer (one canvas-drawn image per label/colour/theme via `styleimagemissing`; `TAG_Z` must stay a whole number). **v1.6 (2026-10-17, also in this repo):** accuracy fixes group contract entries into 338 public routes while preserving all 55,495 trips; route selection now includes all contracts. Peak frequency describes the busiest direction as an origin-departure average and first/last trips after midnight say next day. Independent raw-GTFS checks cover 1,014 route/day summaries; reproducible scripts live in `scripts/perth-transit-{check-accuracy.mjs,gtfs-expectations.py}`. **v1.7 (2026-10-17, also in this repo):** smoother display-synchronised vehicle updates (up to 30/s), viewport culling, cached geometry, progressive basemap/font loading, and versioned module/CSS URLs. Pause/play, reduced-motion startup, editable time on phones, keyboard skip links/radio groups/focus, spoken search results and hourly data tables improve inclusion. Regression browser script `scripts/perth-transit-browser-check.cjs` includes seven passing axe states, pause/hidden work, mobile controls and stale-cache startup. **v1.8 (2026-10-17, also in this repo):** favourite places in Map/Stops: Home, Work and custom names; map-centre/current-location/selected-stop saving, nearby stops, edit/delete and themed map markers. `favourites.js` validates local-only storage (`ptm-favourite-places-v1`), handles denied location/storage errors and cancelled requests, and syncs tabs on the same device. Model and browser tests live in `scripts/perth-transit-favourites-{check.mjs,browser-check.cjs}`; three new axe states and existing regression checks pass. Release queries are `?v=1.8`. v1.6/v1.7 were merged in PR #163; v1.8 favourites were merged in PR #164. **Perth Train Spotter, the kids' mode (2026-10-18, building; Phase 1 complete: K0.1 + K1.1 train card + K1.2 Hop on! ride (`ride.js`, Node check `scripts/perth-transit-check-kids.mjs`) + K1.3 sounds/settings (`sound.js`, `localStorage` `ptmKids`); **next is the real-kids gate (Adhi), not Phase 2**: `perth-transit/kids.html` + `kids.js` + `kids.css`, reached from the yellow Kids button on the map, trains+ferry only with outlined big shapes on coloured lines, Pause/Slow/Fast/Rocket, pretend day, wake-up button, For grown-ups dialog with the licence/privacy text; checks in the kids section of `scripts/perth-transit-browser-check.cjs`). Plan and step status:** `perth-transit/KIDS-PLAN.md`: a separate `perth-transit/kids.html` for **any kid visiting** (English, deliberately NOT wired into the family star system), trains and ferry only with big icons, a train card with a moving line strip, "Hop on!" ride-along, "Spot it!" missions, a Station Passport, races, day/night, and a labelled "pretend day" so the page doesn't go blank when the timetable expires on 2027-01-11. Steps K0.1 to K3.5 with a real-kids go/no-go gate after Phase 1; D1 (this repo), D2 (separate page) and D6 (name) decided by Adhi 2026-10-18, the rest on the recommendations. Read it before continuing kids' mode. Not wired into the family star system, `sw.js` or `assets/courses.json` (a site card only after the real-kids gate, per D5). **v1.9 (2026-10-18): realistic train motion.** Adhi asked for trains that "take a moment to drop on and off passengers". `sim.js` `MOTION`/`_motion()`/`_movePosition()`: trains stand at each station up to 25 s (usually 15 to 25 s; leave on the published minute; when the whole-minute timetable is too tight, up to 30 s late, and once that limit is reached a stop can be as short as about 6 s, 19 stops e.g. Shenton Park; never early, last stop on time) and speed up/slow down at 0.9 m/s² up to 130 km/h; the ferry slows into the jetty; **buses unchanged** (they stop only on request). All figures are assumptions, said so in What's new and About. Check: `scripts/perth-transit-check-motion.mjs`. **Pre-merge review fixes (2026-10-18, independent review + adversarial verification before merging PR #165):** the missed-train state no longer breaks later train cards (`riding()` counts `ride.done`); tapping your own train keeps the ride; the arrival pause gives the chosen speed back with reduced motion too; `mapview.js` follows a vehicle whose id is 0 (`following !== null`, also fixes the main map's Follow for that weekday 7:49am Yanchep train); a keyboard "Pick a train" button (WCAG 2.1.1) and focus kept on a visible button; "From the timetable, not live" under the title and "should be moving" wording; read-aloud uses on-device voices only (`localService`); pretend label moved into the dock; station bubble and card no longer overlap; side-card layout on short landscape screens (from 640 px wide, below the map credit, notch-safe); ride buttons pinned in the card. A second review round caught that the first layout fix hid the strip and Hop on! on real phone browser heights; reworked (full-height card below the credit, bubble placed above the card by JS, compact card while riding on short phones) and guarded by an 8-size x 2-day layout matrix in the browser check. **Publication:** originally merged to `main` on 2026-10-17 (PR #157) and public; accuracy/performance/accessibility (PR #163), favourites (PR #164) and realistic train motion/Perth Train Spotter (PR #165) are also merged. Open: read the data licence page, choose a real name, and test real phones/assistive technology and Safari/Firefox.

**Perth Transit v1.10 place-name search (2026-10-20, PR #167):** the main map searches a bundled catalogue of 15,711 real OpenStreetMap places, including 104 hotels (source `2026-10-19T22:22:21Z`). Search accepts names, alternative names and suburbs, then opens a labelled pin, nearby timetable stops and a save-favourite action at the exact selected coordinates. Map place points/names appear from zoom 14 with a Place names layer toggle and survive theme changes; destination text remains readable without external glyphs. Queries stay local; there is no paid search API or key. `scripts/perth-transit-build-places.py` refreshes the ODbL extract offline and safely preserves prior data on failed/partial downloads. Source credit/licence is in `perth-transit/data/places.LICENSE.md`. Model, builder, fixture browser/accessibility and existing map/favourites/Train Spotter regressions pass. The live-provider check (`scripts/perth-transit-places-live-browser-check.cjs`) verifies Duxton and Pan Pacific searches, nearby departures, real hotel labels, dark mode and phone layout using real provider tiles/fonts with TLS verification enabled. See `perth-transit/README.md` section 5.1 for refresh and validation commands. Real devices remain untested. **v1.10.1 phone fix (2026-10-20):** typing reveals results; expand the stops panel before moving the camera so named/favourite destinations stay above the controls. A fresh touch-visit regression failed on v1.10 and passes with the fix. Shared release queries advanced to `?v=1.11` with the kids controls below.

**Perth Transit v1.11 kids controls (2026-10-20):** Train Spotter opens at current Perth time at 1× instead of 10×. Now returns from playback/ride to today’s Perth time, respecting reduced-motion pause and the labelled pretend-day fallback. Me requests a one-shot device location only after a tap/browser permission and shows a blue dot in the Perth map area; no coordinate storage or URL sharing. Denial, timeout, outside-area and cancelled late responses are handled. This explicitly requested enhancement supersedes KIDS-PLAN’s original no-location rule; it does not change the Phase 1 real-kids gate. Vehicle positions remain timetable-based. Existing browser tests cover clock/reset, location/privacy/accessibility and the 8-size × 2-day card/ride layout matrix. Release queries: `?v=1.11`.


### Adult courses (manifest only)
- **Working Well With Claude** (`courses/ai/working-with-claude-v1.html`, id `working-with-claude`, n `20`, Practice, mawar) – ✅ **Done** (2026-10-27, PR #172): 7 modules + References on working with the late-2026 Claude app, Cowork and Claude Code (what changed; where instructions belong; the brief; plan-build-check; delegating; trust, safety and skill formation; this site's own setup reviewed). Researched from Anthropic's docs plus independent studies; 23 annotated references. Quiz-gated progress (2 of 3 to pass), 13 copyable templates. Module 7 critiques this repo's setup (CLAUDE.md size, prose-only critical rules, unused connectors); act on those separately. The April course `2026-04-18-claude-efficiency-course-v1.html` stays, with dated "Updated October 2026" corrections and a link to this one. **Product facts age fast:** re-check Module 1's model table and the Module 2/5 menu names after each model launch.

---

## The Build Plan – Roadmap to "3–5 Years Ahead"

This is the master plan for which courses to build so Rayyan hits the goal: genuinely
loving + excelling at **both** math and coding, ~5 years ahead, with the disguise intact.

### Gap analysis – where he is vs. the target *(updated 2026-06-04 audit)*
- **Math:** ✅ ladder now reaches **Gr7** (real algebra, ≈5 yrs ahead). Content target **MET**. Remaining: back-port the boss/sound/rich-interaction engine into Gr2–4 (the earliest courses are the most bare – bad first impression).
- **Coding:** ✅ all 5 rungs shipped, and the two headline payoffs are now **real**: v3 has a live JS sandbox ("Lab Mantra Bebas") and v5 has a real playable game ("Kereta Lari"). (The chapter *lessons* in v3/v4/v5 are still fill-in-the-blank, but the real-code / real-game experiences now exist alongside them.) v1's ch6 turned out to be a full multi-step boss mission already (the old "label-only" note was wrong) — so all coding rungs now have real boss/payoff experiences.
- **Bridge:** ✅ **shipped** — Track C "Robot Ahli Matematika" (key `rayyanBridge`): the math×coding crossover where he uses code to draw shapes/angles, generate number patterns, evaluate order-of-operations, plot coordinates (incl. `y=2x`), and solve for X — capped by a boss + celebration canvas.
- **"Love it" layer (Track D):** ✅ **functionally complete**. Confetti + per-course boss battles + a daily streak (🔥 `rayyanStreak`) + a medal cabinet (🏅 8 badges) + a printable certificate (🏆 `window.print`) + a daily quest (⚡ Misi Harian, also the Track-E Flash Drill) + a **biome-tinted world map** (upcoming stops preview their region's colour) — all live on `rayyan.html` (Phase 2). Remaining big-ticket gaps are now in coding: the v1 boss and the Phase 3 "real code / real game" payoffs.

The content rungs are ~done; the job is now (1) make the *start* as fun as the rest, (2) make the "real code / real game" promises real, and (3) build the retention layer. A kid only gets 5 years ahead if he keeps showing up, so Track D is a first-class deliverable, not polish.

---

### TRACK A – Math Ladder: finish the climb to algebra
Same engine as existing math courses (6 chapters, ch6 = BOSS, stars, localStorage). New biomes
extend the one continuous adventure world.

**A1 · Math Gr6 – "Kota Masa Depan" 🏙️** (Future City builder · key `rayyanMath6`)
*Hidden: Kelas 6 SD. Theme ties to Adhi's Feifelusia city vision – build, measure & run a city.*
| Ch | What Rayyan sees | Hidden topic |
|---|---|---|
| 1 | Suhu & Lantai Kota | Integers / negative numbers (operations) |
| 2 | Campur Bahan Bangunan | Ratio & proportion, scale |
| 3 | Roda Raksasa & Pipa | Circle – circumference & area (π) |
| 4 | Gedung Pencakar Langit | Volume & surface area (prisma, tabung, limas, kerucut, bola) |
| 5 | Peta Grid Kota | Coordinate plane (x/y, quadrants) |
| 6 | BOSS: Pusat Data Kota | Statistics (mean/median/mode, charts) + debit/rate |

**A2 · Math Gr7 – "Lab Misteri X" 🧪** (Mystery Lab: find the unknown X · key `rayyanMath7`) – **THE 5-YEARS-AHEAD CAPSTONE**
*Hidden: SMP Kelas 7 – the algebra leap. Reframed as a detective lab where every puzzle hides a secret "X" to uncover – abstraction disguised as mystery-solving, so it feels like the most exciting course, not the hardest.*
| Ch | What Rayyan sees | Hidden topic |
|---|---|---|
| 1 | Kotak Petunjuk | Sets / himpunan (union, intersection, Venn) |
| 2 | Mesin Hitung Lab | Integer & fraction operations, intro powers/roots |
| 3 | Bahasa Rahasia | Algebraic expressions (variables, terms, simplify, substitute) |
| 4 | Temukan X! | Linear equations & inequalities, 1 variable – *solve for the unknown* |
| 5 | Uang & Skala Misi | Social arithmetic (profit/discount/interest) + ratio/scale |
| 6 | BOSS: Bukti Akhir | Lines, angles, triangles/quadrilaterals + mixed-mystery boss |

> ⚠️ Gr7 is dense. If 6 chapters feel cramped, split into **7a (Bilangan & Aljabar)** and **7b (Geometri & Data)**. Decide during build.

*(Stretch, optional: Gr8 – linear functions/graphs, Pythagoras, probability – only if he's flying.)*

---

### TRACK B – Coding Ladder: blocks → real typed code → his own game
Each is a single-file course, 6 chapters, BOSS finale, same stars/localStorage engine. Keep the
disguise: "mengajari robot", "membuat petualangan" – never "coding/programming". Indonesian UI + English code.

**B1 · "Robot Antariksa" 🛰️** (Space Robots · key `rayyanCoding2`) – intermediate block logic
| Ch | What Rayyan sees | Hidden CS |
|---|---|---|
| 1 | Tombol & Sinyal | Events ("when pressed / when arrived") |
| 2 | Daftar Muatan | Lists / arrays (add, remove, count, loop) |
| 3 | Ulang di Dalam Ulang | Nested loops (rows × columns) |
| 4 | Logika AND / OR / NOT | Boolean & compound conditions, operators |
| 5 | Robot Pintar | Combine variables + lists + logic to decide |
| 6 | BOSS: Misi Mars | Multi-step autonomous mission |

**B2 · "Mantra Kode" ✨💻** (Code Spells · key `rayyanCoding3`) – **the leap from drag-blocks to TYPING real code**
*Recommended language: **JavaScript** (matches this whole site; lets him eventually edit/build his own pages). Alt: Python. Frame typed code as "magic words you spell out".*
| Ch | What Rayyan sees | Hidden CS |
|---|---|---|
| 1 | Mantra Pertama | `console.log`, run code, fix typos (syntax) |
| 2 | Kotak Ajaib | Real variables (`let`, numbers/strings) |
| 3 | Mantra Bercabang | `if / else`, comparisons |
| 4 | Mantra Berulang | `for` / `while` loops |
| 5 | Resep Mantra | Real `function`s with params & return |
| 6 | BOSS: Mantra Gabungan | A small typed program (guessing/fortune game) |

**B3 · "Studio Pelukis Kode" 🎨** (Code Painter · key `rayyanCoding4`) – creative coding (Canvas)
*Visible output = huge motivation. Also secretly reinforces coordinates/angles from math.*
| Ch | What Rayyan sees | Hidden CS |
|---|---|---|
| 1 | Titik & Garis | Coordinates, draw primitives |
| 2 | Bentuk & Warna | Shapes, color, fill |
| 3 | Pola Ajaib | Loops → repeating patterns/spirals |
| 4 | Acak! | Randomness / generative art |
| 5 | Gerak! | Animation loop (frame by frame) |
| 6 | BOSS: Kartu Animasi | Animated scene (a moving KAI train!) |

**B4 · "Buat Game-mu Sendiri" 🎮** (Make Your Own Game · key `rayyanCoding5`) – capstone
*He builds what he already plays (mirrors the train-runner game). Strongest possible payoff.*
| Ch | What Rayyan sees | Hidden CS |
|---|---|---|
| 1 | Panggung Game | Game loop + canvas setup |
| 2 | Sang Pahlawan | Sprite + keyboard/tap input |
| 3 | Rintangan | Spawning & moving obstacles |
| 4 | Tabrakan! | Collision detection, lives |
| 5 | Skor & Bintang | Score, win/lose state |
| 6 | BOSS: Rilis Game-mu | Polish + "publish" his own playable page |

**B5 (stretch) · "Penjinak Data" 🐍** (Data Tamer · key `rayyanCoding6`) – intro Python + simple algorithms (sorting/searching as "taming data creatures"). Only after B4.

---

### TRACK C – The Bridge: "Robot Ahli Matematika" 🤖➗ — ✅ SHIPPED (`courses/coding/rayyan-bridge-v1.html`, key `rayyanBridge`)
*key `rayyanBridge`. Build **after B3 (needs drawing) + Gr6 (coordinates/geometry)**. Proves he can use code to DO math – cements both ladders into one skill.*
| Ch | What Rayyan sees | Links to |
|---|---|---|
| 1 | Robot Penggambar Bentuk | Turtle/Canvas polygons → angles & shapes |
| 2 | Mesin Pola Bilangan | Loops generate sequences (multiples, patterns) |
| 3 | Kalkulator Buatan Sendiri | Operations + order of operations |
| 4 | Plot Peta Koordinat | Plot points/lines; gentle `y = 2x` graph |
| 5 | Detektif X | Code that solves for X → links to Gr7 algebra |
| 6 | BOSS: Visual Matematika | Animate a math idea end-to-end |

---

### TRACK D – "Make Him Love It" engagement layer (decides success)
Build alongside content. These keep him returning, which is what actually compounds into 5 years ahead.
- **Unified World Map** – upgrade `rayyan.html` so math + coding read as ONE connected world (two rails of one journey, or regions of one map), not separate subjects.
- **Daily Quest + Streak** – one small daily challenge pulling from already-completed topics (localStorage streak counter). Doubles as spaced-repetition review.
- **Badge / Medal Cabinet + Certificate** – collectible rewards per milestone; a printable "graduation" certificate at big bosses (real-world reward Adhi can hand over).
- **Boss battles between worlds + a Grand Boss** at the end of each ladder.
- **Fluency mini-games** (see Track E) surfaced as "Ayo Main!" games, not drills.
- Polish: sound, confetti/celebration, big tap targets, fast load.

### TRACK E – Foundation maintenance (no holes)
Going 5 years ahead is only safe if earlier skills stay sharp.
- **"Latihan Kilat" (Flash Drills)** – 60-second mixed mini-quizzes (times tables, mental math, past topics) framed as a game/race. Adaptive: revisit weak spots. Ties into the daily streak.

---

### Suggested build order (phases) – *status updated 2026-06-04*
1. ✅ **Phase 1 – finish the in-progress ladders:** A1 (Gr6 City) · B1 (Robot Antariksa). **DONE.**
2. ✅ **Phase 2 – the two big leaps:** A2 (Gr7 algebra) **DONE & solid** · B2 (Mantra Kode) now has a **real JS sandbox** ("Lab Mantra Bebas") so he actually types & runs code. **DONE.**
3. ✅ **Phase 3 – make it real & joyful:** B3 ✅ shipped · B4 now ends with a **real playable game** ("Kereta Lari") · v3 has a **real JS sandbox**. Track C "the Bridge" ✅ **now shipped too**.
4. ❌ **Phase 4 – love/retention layer (THE priority now):** unified/themed map, daily quest/streak, badges + printable certificate, Flash Drills. Barely started.
5. **Phase 5 – stretch:** B5 (Python) · Gr8 math.

**Next-up recommendation:** superseded by **Improvement Plan v3** below (2026-06-10) — Tracks A–E and Plan v2 are essentially done; v3 (new lesson formats) is the current prioritized queue.

---

## Improvement Plan v2 – 2026-06-09 (✅ shipped except X1 device pass + X2 Raya photos — superseded by Plan v3 below)

> Planning audit of all 17 course files (not just the docs). The original roadmap is ~complete:
> content ladders ✅, retention layer ✅, real sandbox/game payoffs ✅. What's left is **quality
> asymmetry**: Raya's courses are silent, and Rayyan's *first* courses are his plainest.
> Each item below = one SOP step (ship → verify → docs → commit/push). Ordered by leverage.

### Verified gaps this plan is built on (grepped 2026-06-09)
- **Raya has ZERO audio.** No SFX, no read-aloud in any of her 3 courses (`grep AudioContext|new Audio|speechSynthesis` → 0). A *literacy* course that never plays a letter **sound**, for a kid who can't read the prompts — every session requires a parent narrator.
- **Rayyan Gr2–4 are MC/input-only.** They got SFX + lite boss (Phase 1), but have 0 drag/canvas/number-line interactions, while Gr5 has `drag-sort`, `number-line`, `bar-fill`. His easiest courses are his most boring — backwards for a kid who quits when bored.
- **Coding v4 is the last ⚠️ course:** real demo canvases but the kid never draws his own art.
- **Misi Harian is random, not adaptive:** Track E promised "revisit weak spots" — wrong answers are never recorded anywhere.

### RAYA queue (bigger gaps, and she can't work around them herself)
**R1 · Suara untuk Raya 🔊 — read-aloud + SFX in all 3 Raya courses** — ✅ **DONE (2026-06-09)**
- All 3 Raya courses (`rayaLiteracy`, `rayaVisual`, `rayaMath`) now have: the `SFX` module (correct/wrong jingles + completion fanfare), a `Suara` read-aloud module (Web Speech API, `id-ID` voice, graceful no-op if unsupported), a **🔊 Dengarkan** button on every question, auto-read on question render, and spoken feedback (the `ok` line — e.g. "Hebat! Huruf A! Contoh: Apel" — letter *sounds*, not just shapes). Parent notices updated. Emoji are stripped from TTS via `cleanSay()`.

**R2 · New course: "Logika & Pola" 🧩** (key `rayaLogic`, `courses/learning/raya-logic-v1.html`) — ✅ **DONE (2026-06-09)**
- Shipped with 6 chapters × 5 questions (30 q): Pola Apa Selanjutnya? (AB/AAB/ABB patterns) → Besar & Kecil (size/length/height/weight compare) → Mana yang Beda? (odd-one-out incl. a color-dot round) → Kelompokkan! (categories) → Urutan Cerita (2-step sequencing: 🥚→🐣, 🐛→🦋) → Petualangan Logika (mixed review). Same Raya `pick` engine, R1 audio (SFX + Suara read-aloud + 🔊 Dengarkan) from day one, answer positions varied. Wired in all 4 places + count pills bumped (Raya now 4 courses).

**R3 · New course: "Jelajah Dunia" 🌍** (key `rayaWorld`, `courses/learning/raya-world-v1.html`) — ✅ **DONE (2026-06-10)**
- Shipped: 6 chapters × 5 q (30 q) — Lawan Kata (opposites) → Tubuhku (body parts) → Makanan & Minuman → Kendaraan (incl. 🚂 di rel!) → Cuaca & Langit → BOSS Petualangan Dunia (mixed). Same Raya engine + audio, wired in all 4 places, pills bumped (Raya now 5 courses).
- **Renamed from the planned "Dunia Raya"** — `raya.html` (the hub) was already titled "Dunia Raya", so the course name would have collided.
- ⚠️ Shipped with **emoji visuals, not the planned CC0 photos**: the build environment's network allowlist blocks image hosts (Wikimedia/Openverse tested 403). Photo upgrade (`assets/img/raya-world/`) moved into **X2** — needs a session with image-host network access (or Adhi drops photos into the repo).

**R4 · Raya housekeeping** — ✅ **DONE (2026-06-10)**
- Deleted the never-wired duplicate `courses/learning/raya-learning-paud-v1.html` and the dead `assets/js/sync.js` (+ its unused `<script>` tag in `rayyan.html`). Flagged for Adhi's confirmation in the PR per the SOP.

### RAYYAN queue
**Y1 · Rich interactions back-ported to Gr2–4** *(finish the first-impression fix properly)* — ✅ **DONE (2026-06-09)**
- Gr5's rich question types now live in all three early courses (renderers adapted to the old `state`/`showToast` engine, CSS ported, dispatch extended):
  - **Gr2:** `drag-sort` (urutkan 5,10,15,20,25) + `number-line` (🚂 marker, odd-number pattern → 9) in the *patterns* chapter.
  - **Gr3:** all 3 types — place-value `drag-sort` (7.001/7.010/7.100), pecahan `bar-fill` (1/2 of 6 kotak), pecahan `drag-sort` (1/4 → 1/3 → 1/2). 🚂 marker.
  - **Gr4:** all 3 types — rounding `number-line` (🚀 marker, 67 → 70), big-number `drag-sort` (89.998 → 100.000), tangki-roket `bar-fill` (3/4 of 8 = 6, sneaks in pecahan senilai).

**Y2 · v4 "Studio Pelukis Kode": let him paint 🎨** — ✅ **DONE (2026-06-09)**
- Added the **"Kanvas Bebas"** free-play screen (home button → `sKanvas`): type real JS drawing commands against an Indonesian helper API — `kotak(x,y,w,h,'merah')`, `lingkaran`, `garis`, `tulis`, `acak`, `bersihkan` — run via `new Function` with a 5000-shape guard, live `<canvas>` render, real error messages, command cheat-sheet, starter art (incl. a `for`-loop). Stretch (localStorage gallery) deferred to Y4.

**Y3 · Adaptive Misi Harian (finish Track E)** — ✅ **DONE (2026-06-09)**
- (a) All 6 math courses (Gr2–7) log wrong answers into localStorage `rayyanWeakSpots` (`{"<courseKey>:<chapterId>": {miss,last}}`) via a `logWeakSpot()` hook in `showToast` (old engine) / `handleAnswer` (rich engine). (b) `rayyan.html` Misi Harian: QUESTS are topic-tagged (kali/bagi/tambah/kurang/pecahan/pola), `WEAK_TOPIC_MAP` maps chapter ids → topics, daily pick is weighted `1 + min(misses,8)` (deterministic per day), and a correct review **heals** one miss on that topic.

**Y4 · "Karya-mu" shelf on `rayyan.html`** — ✅ **DONE (2026-06-10)**
- All three creations persist on success: v4 Kanvas Bebas → `rayyanKanvasArt` `{code,shapes,when}` (restored into the editor on reopen), v3 Lab Mantra → `rayyanMantraLab` `{code,when}` (idem), v5 Kereta Lari → `rayyanKeretaLari` `{best,when}` (game-over screen now also shows "Rekor: N").
- New **🖼️ Karya-mu** section on `rayyan.html` (after the medal cabinet, hidden until ≥1 creation exists): his last painting **re-rendered live** on a mini canvas (same `kotak`/`lingkaran`/… helper set as v4), his last typed spell as a code snippet (`textContent`, injection-safe), and his best runner score — each card links back to its course.

**Y5 · Stretch (only if he's flying):** Gr8 math biome · B5 Python "Penjinak Data".

### Cross-cutting
**X1 · Real-device pass 📱** — one session on the actual tablet/phone: tap-target sizes, speech-synthesis voice availability on the real device (id-ID voices vary by OS), Web-Audio-after-gesture, load time. Log findings in PROGRESS.md and fix the top 3.

**X2 · Asset richness pass 🖼️** *(unlocked by Adhi 2026-06-09: internet images/APIs allowed)* — upgrade visuals where it adds real learning/joy value, one course per step:
- ✅ **(2026-06-10) Kenney CC0 sprites downloaded** into `assets/img/kenney/` (platformer obstacles/clouds, space enemies/UFOs/meteor, 9 medals) from the GitHub mirror of the Kenney pack (kenney.nl itself + photo hosts are blocked by the env's network allowlist; mirror license verified CC0, every image visually vetted; see `assets/img/kenney/LICENSE.md`).
- ✅ **(2026-06-10) Both runner games upgraded:** the standalone `rayyan-train-run-v1.html` (sprite cactus/rock obstacles + sprite clouds) and v5's in-course "Kereta Lari" (sprite obstacles). All sprite drawing **falls back to the original vector/rect art if images fail** — hitboxes untouched.
- ✅ **(2026-06-10) Medal cabinet + Gr4 boss:** earned badges on `rayyan.html` show Kenney medal art (emoji corner-overlay keeps meaning, `onerror` emoji fallback); the Gr4 space boss 👽 is now a Kenney UFO sprite (same fallback).
- **Raya visual & literacy:** real CC0 photos for animals/objects (emoji → photo where recognition matters) — ⏳ still blocked: no reachable photo host in this env (Pixabay/Pexels/Wikimedia/Openverse all 403). Needs a different env or photos dropped into the repo.
- Follow the Technical Stack guardrails: download into `assets/`, license-check, never let a lesson depend on live network.

### Recommended order
`R1a (literacy audio)` → `R1b/R1c (other 2 Raya courses)` → `Y2 (v4 canvas)` → `Y1 (Gr2→3→4, one per step)` → `R2 (Logika & Pola)` → `Y3 (adaptive drill)` → `R3` → `Y4` → `R4/X1` → stretch.
*Rationale: R1 unlocks Raya's entire existing catalog for solo use (one mechanism, 3 courses); Y2 is the last broken promise; Y1 fixes what Rayyan actually touches first; new content (R2/R3) only after existing content is at full quality.*

### Decisions for Adhi (per SOP: pick the rec, note it, don't block)
- **R1 voice:** Web Speech API (free, offline-ish, instant) — recommended — vs. pre-recorded MP3s (consistent voice but heavy + violates single-file rule).
- **R4:** delete `raya-learning-paud-v1.html` (rec) vs. keep on disk.
- **Y2 command names:** Indonesian helper API (`kotak`, `lingkaran` — rec for age 7) vs. raw canvas JS.

### Per-course build spec (every new Rayyan course MUST follow)
- **One self-contained HTML file**, vanilla HTML/CSS/JS, design-system tokens, mobile-first, big tap targets, minimal text, instant visual/audio feedback.
- **6 chapters**, chapter 6 = BOSS. Star rating per chapter.
- **localStorage shape:** `{ totalStars, progress: { <chapterId>: { stars } } }` (matches `getProgress()` in `rayyan.html`). Use the keys assigned above.
- **File naming:** math → `courses/math/rayyan-math-gradeN.html`; coding → `courses/coding/rayyan-<theme>-vN.html`.
- **Wire it up (3 places):** add to `ADVENTURES` (or `GAMES`) in `rayyan.html` (emoji, title, blurb, href, progressKey, totalChapters); add the new key to the `sumStars([...])` list in `kids.html`; bump the "X petualangan" pill + "/ N petualangan selesai" counts in `kids.html` and `rayyan.html` **and the kids-strip counts on `index.html`** (added 2026-06-10, plan-v4 A1); **add the course file to `PRECACHE` in `sw.js`** so it works offline (added 2026-06-10, plan-v4 B1).
- **Disguise rules (non-negotiable):** no grade numbers Rayyan can see; adventure framing only; for coding say "mengajari robot / membuat petualangan", never "coding/programming". Indonesian UI + English code.
- **One world:** new themes must connect to the existing biomes (train → space → ocean → city → lab), so it feels like one journey.

### Definition of Done – the goal is reached when…
- **Math:** Gr6 + Gr7 shipped → ladder = ~5 yrs ahead (real algebra), disguised, Rayyan earns stars through the Gr7 boss.
- **Coding:** B1–B4 shipped → he goes from blocks to typing real code to **publishing a game he built himself**.
- **Bridge** shipped → he uses code to solve/visualize math.
- **Engagement layer** live → unified map, daily streak, badges, Flash Drills.
- **Behavioral proof:** Rayyan returns voluntarily, holds a streak, and never frames any of it as "hard" or "advanced."

### Decisions to confirm with Adhi (don't block – pick the rec, note it)
- Gr6 theme: **Future City** (recommended, ties to Feifelusia) vs. another biome (jungle/mountain/arctic).
- Gr7: keep **6 chapters** vs. split into **7a/7b**.
- First real language in B2: **JavaScript** (recommended) vs. Python.

---

## Improvement Plan v3 – 2026-06-10: Lesson-Format Diversification (the current build queue)

> **Adhi's green light (2026-06-10): lessons may use ANY format, not just the 6-chapter quiz engine.**
> The diagnosis: all 17 courses share one DNA — *question → answer → toast → stars*. Even the
> "rich" interactions (drag-sort, number-line) are still quiz items wearing costumes. That
> monoculture is now the quality ceiling: a 3–4 yr old learns through **story and play**, not
> assessment; a 7–8 yr old racing 5 years ahead needs **exploration and construction** to build
> intuition, not just answer-checking. v3 adds *new lesson shapes* — each one still a single
> self-contained HTML file, still disguised, still wired into the same hub/star system.

### The five formats (each pilot = one SOP step: ship → verify → docs → commit/push)

**F1 · Raya: "Buku Cerita Ajaib" 📖✨ — interactive read-aloud storybook** *(pilot first — highest leverage)* ✅ **DONE (2026-06-10)**
- A tap-along picture book, NOT a quiz: full-screen emoji-scene pages, auto read-aloud (reuse the
  hardened `Suara` module), one gentle interaction per page ("tap the red balloon", "tap each duck
  to count them — *satu, dua, tiga!*"), **no wrong answers, no fail state** — every page ends in
  delight. Learning rides inside the narrative (counting, colors, opposites = stealth review of
  her whole catalog).
- Pilot story: **"Kiki si Kucing Naik Kereta"** 🐱🚂 (ties Raya's world to Rayyan's train biome —
  one family universe). ~10 pages, 1 interaction each.
- File `courses/learning/raya-story-v1.html`, key `rayaStory`. Progress: finishing the book = full
  stars for its single "chapter" (keeps the standard `{totalStars, progress}` shape so all 4 wiring
  points work unchanged; the kid sees stickers, not scores).

**F2 · Rayyan: "Timbangan Misteri" ⚖️ — equation-balance manipulative lab** *(deepest learning win)* ✅ **DONE (2026-06-10)**
- A real direct-manipulation toy: a balance scale he keeps level by dragging weights and mystery
  boxes (❓ = X) onto pans. Levels climb from numeric balancing → find the hidden box's weight →
  *remove the same thing from both sides* — he discovers **solving for X by feel**, the intuition
  the Gr7 quiz course can't teach. No multiple choice anywhere; the scale tipping IS the feedback.
- 6 levels-as-chapters (level 6 = BOSS: two boxes / two-step equations), stars by attempts, lives
  in the **Lab biome** next to Lab Misteri X.
- File `courses/math/rayyan-balance-v1.html`, key `rayyanBalance`. Drag via pointer events (same
  pattern as the existing `drag-sort`); scale tilt = CSS transform on a beam, weights re-parent
  between pans.

**F3 · Raya: "Papan Tulis Ajaib" ✏️ — letter-tracing board** *(closes the literacy loop)* ✅ **DONE (2026-06-10)**
- Her literacy course teaches letter *recognition*; this adds **pre-writing**: trace letters with a
  finger on a canvas over a dotted guide with a start-arrow. Forgiving detection (sample the guide
  path; stroke must cover ~80% of points within a fat radius — no order strictness beyond
  start-zone). On success: the letter animates, `Suara` says its sound + an example word, confetti.
- Scope: the 5 vowels + R-A-Y (her name!) first = 8 letters in v1; chapters = letter groups.
- File `courses/learning/raya-tracing-v1.html`, key `rayaTracing`.

**F4 · Rayyan: "Masinis Kapi" 🚆 — mission-simulation lesson** ✅ **DONE (2026-06-10)**
- He IS the train driver: a side-scrolling cab view where missions *require* math to proceed —
  fuel purchase (rate × distance), departure-board arithmetic (elapsed time), passenger loading
  (multiplication/division into carriages), speed-limit zones (compare/round). The math is the
  *controls of the game*, never a quiz interrupt. Wrong math = funny consequence (overshoot the
  station), retry instantly.
- 6 missions-as-chapters, mission 6 = BOSS (a full timetabled run). Reuses the runner-game canvas
  muscle + Kenney sprites. File `courses/games/rayyan-masinis-v1.html`, key `rayyanMasinis`.

**F5 · Stretch: "Cerita Pilihanmu: Misteri di Stasiun" 🔍 — Rayyan story-quest**
- Branching interactive fiction where embedded puzzles gate the plot (a cipher = pattern practice,
  a locked door = equation). Builds on the existing choose-your-own-adventure engine. Only after
  F1–F4 land.

### Format-specific build rules (extends, not replaces, the per-course spec)
- Everything in the v2 per-course spec still applies (single file, disguise, 4-place wiring,
  design tokens, Raya audio from day one) **except** the "6 chapters of questions" shape — formats
  may define chapters as pages/levels/missions, as long as the localStorage shape stays
  `{ totalStars, progress: { <chapterId>: { stars } } }` so `getProgress()`/sync/dashboard work untouched.
- **No-fail formats (F1/F3):** completion always awards full stars; difficulty lives in the
  interaction, never in punishment. Raya must never see a ❌.
- **Manipulative/sim formats (F2/F4):** the world state IS the feedback (scale tips, train
  overshoots) — avoid toast-popup "Salah!" patterns entirely.
- New formats still connect to the one adventure world (Kiki rides the SAME train; the balance lab
  sits in the Lab biome; Masinis runs the KAI line).

### Recommended order & rationale
`F1 (Raya storybook)` → `F2 (balance lab)` → `F3 (tracing)` → `F4 (Masinis sim)` → `F5 (stretch)`.
*F1 first: Raya's entire catalog is quiz-shaped and she's the age where story IS the curriculum —
one pilot proves the no-fail format cheaply. F2 second: it's the single deepest learning upgrade
for Rayyan's capstone skill (algebra intuition). F3 is small and closes literacy. F4 is the
biggest build, so it goes after the format patterns are proven.*

### Decisions for Adhi (per SOP: pick the rec, note it, don't block)
- **F1 progress model:** full stars on book completion (rec — keeps hub wiring untouched) vs. a
  separate starless "sticker book" system.
- **F2 placement:** wire as a math ADVENTURE in the Lab biome (rec) vs. under GAMES.
- **F3 letter set:** vowels + R-A-Y-A's letters first (rec — her own name is the killer feature)
  vs. straight A–Z order.

---

## Improvement Plan v4 – 2026-06-10: Front Door, Resilience & the Parent Loop (current queue after v3)

> Adhi asked (2026-06-10): *"how could Learn with Adhi be better — improve what's important but
> missing, and make the index front page better."* Full-site audit below. The kids' content ladders
> are in great shape after v2/v3; the **neglected surfaces are the adult-facing front door, the
> parent loop, and resilience** (offline / real devices). Each item = one SOP step
> (ship → verify → docs → commit/push).

### Verified findings this plan is built on (audited 2026-06-10)
- **index.html bugs/staleness:**
  - The **"Language" filter chip matches zero courses** (no such category in `courses.json`) → clicking it shows a silently empty grid, and there's no empty-state message either. Chips are hardcoded while categories live in the manifest.
  - Hero claims "**12 courses** live" — the manifest actually has **11 courses + 3 tools + 2 research reports** (16 items).
  - Nav has two dead links (**"Notes"**, **"About"** → `#`) and **no parent entry point** (login/dashboard unreachable from the front page).
  - On phones (<640px) the **entire nav disappears** (`display:none`) — no menu at all; kids.html only reachable via the yellow strip.
  - The featured course is **hardcoded in HTML** while `courses.json` has an unused `featured: true` flag → drift risk.
  - The **"✓ Read" pill can only ever show for 2 of 11 adult courses** — only `design-principles` + `perth-architecture` write `lwa:completed`; `assets/js/progress.js` (which automates it) is referenced only by the unused course template.
  - No search, no JSON-LD, no skip-link, chips lack `aria-pressed`, no `:focus-visible` styles.
- **sitemap.xml is stale:** missing `design-principles`, `perth-architecture`, and both research reports.
- **README.md is very stale:** still lists IELTS courses (deleted), claims a dark/light theme the index doesn't have, lists the old fonts (DM Serif/Nunito instead of Bricolage/Inter).
- **Parent dashboard is thin:** it shows stars-per-course, but `rayyanWeakSpots` (collected since plan-v2 Y3 for the adaptive Misi Harian) is **never shown to the parent** — the single most actionable dataset on the site.
- **No offline story:** courses are single-file, but every visit needs the network (Google Fonts, fresh HTML fetch, Firebase). The Technical-Stack guardrail says "lesson must never break on flaky wifi" — true *within* a loaded lesson, false for the site as a whole (tablet in the car / hotel wifi).

### PILLAR A — Front door & adult library
**A1 · index.html refresh + sitemap** — ✅ **DONE (2026-06-10)**
- Filter chips render dynamically from the manifest's actual categories (kills the dead-chip class of bug forever) + an empty-state message + client-side **search** over title/blurb/tags.
- Hero counts computed live from the manifest (static fallback text corrected); featured panel renders the `featured: true` manifest item (hardcoded copy kept as no-JS fallback).
- Nav fixed: dead links removed, **Parents → dashboard.html** and **About → #about** added, compact mobile nav (Courses + Kids ✦ stay visible on phones).
- New **About** section (#about) — who/why/how, builds trust with strangers (careful: no "disguise" wording that could leak the strategy).
- Kids strip states concrete counts (14 petualangan · 7 kursus · 3 game). ⚠️ This adds a wiring point — see the updated wiring checklist.
- A11y: skip-link, `:focus-visible`, `aria-pressed`. SEO: JSON-LD (WebSite + ItemList), sitemap refreshed (+4 missing pages).

**A2 · Make adult completion real** — add `assets/js/progress.js` + `data-course-id` (+ the thin `.progress-bar` element it drives) to the 9 adult courses that never mark completion; ids must match `courses.json` ids so the "✓ Read" pill and the hero "finished on this device" count become honest. One sweep, low risk.

**A3 · README refresh** — rewrite to match reality (structure, fonts, kids' world, manifest-driven hub, no theme toggle). Quick step; removes the worst "docs lie" in the repo.

**A4 (later) · Per-course meta sweep** — canonical + og tags on adult course pages. Low priority.

### PILLAR B — Kids: resilience & device-readiness
**B1 · Offline/PWA layer** — ✅ **DONE (2026-06-10)**
- `sw.js` + `manifest.webmanifest`, registered on the 3 kid hubs (covers the whole origin once active; adult-only visitors never pay the precache cost). **Online behavior is unchanged:** pages + `courses.json` are network-first (cache is only the offline fallback — no stale-cache hell, deploys flow immediately); same-origin assets cache-first with background refresh; Google Fonts + Firebase compat libs cache-first; Firestore/auth APIs, `/api/`, `/_vercel/` never intercepted.
- Precaches all 54 kid-world files on install (3 hubs + 14 Rayyan adventures + 2 games + 7 Raya courses + 1 game + 24 Kenney sprites + `auth.js` + icons) → car-trip/hotel-wifi mode even for pages never opened before. Per-file `cache.add` so a single 404 can't void the install; versioned `lwa-*` cache, old versions purged on activate, `skipWaiting` + `clients.claim`. Uncached offline navigations land on `kids.html`.
- "Add to Home Screen" works (standalone, starts at `kids.html`) — feels like a real app on the tablet.
- ⚠️ New wiring point: new kid course files must be added to `PRECACHE` in `sw.js` (see checklist). 🧪 Real-device offline + install test folded into B2.

**B2 · X1 carried — real-device pass 📱** — tap targets, `id-ID` voice availability, Web-Audio-after-gesture, load times on the actual tablet; log findings in PROGRESS.md, fix the top 3.

**B3 · Sound/voice settings ⚙️** — persisted per-device `lwaSettings` (`{sfx, voice}`), a small toggle on the kid hubs, respected by the `SFX`/`Suara`/`AX` modules (roll out hubs + Raya courses first — she's the read-aloud user). Parents sometimes need quiet; today the only option is device mute.

**B4 · X2 carried — Raya real photos 🖼️** — still blocked (no reachable image host in this build env): needs Adhi to drop photos into `assets/img/raya-world/` or a session with image-host network access.

### PILLAR C — Parent loop (make the dashboard worth opening)
**C1 · Weak-spots panel on dashboard.html** — ✅ **DONE (2026-06-10)**
- Each rayyan-type kid card now shows **"🎯 Perlu latihan bareng"**: top-3 struggling topics (misses aggregated by topic via a `WEAK_TOPIC_MAP` copy — keep in sync with `rayyan.html`'s), each with a "N× keliru" count and "Ulangi: <adventure>" (the course where he missed most). Positive "✨ Tidak ada kesulitan terdeteksi" line once he has stars but no recorded struggles; hidden for brand-new kids and Raya-type kids.
- **Cross-device:** `pushKidProgress` (auth.js) now rides `rayyanWeakSpots` into the kid doc as a `weakSpots` field — `update()` replaces the field wholesale so quest-healed topics disappear from the cloud too; devices without the localStorage key skip the write (a parent's phone can't clobber the kid's data). Dashboard falls back to this device's localStorage when the cloud field is missing (same-device case).

**C2 · "Active this week"** — stamp `lastPlayed` (ISO date) into each course's localStorage key on save (1-line change per save helper), then the dashboard shows per-kid recency + a simple stars-this-week delta (snapshot totals on each dashboard open).

**C3 (not recommended now) · Email digest** — needs a backend/cron; revisit only if the dashboard goes unopened.

### PILLAR D — Content backlog (only after the quality work above)
- **D1 · F5 carried** — Rayyan story-quest "Misteri di Stasiun" 🔍 (branching fiction, puzzle-gated plot).
- **D2 · Raya "Berhitung Lanjut" 🔢** — numbers 11–20 + intro penjumlahan/pengurangan within 10 (her math course is tap-to-count; this is the natural next rung at 4–5 yrs).
- **D3 · Y5 carried** — Gr8 math biome / Python "Penjinak Data" (only if Rayyan is flying).

### Recommended order
`A1 (✅ done)` → `C1 (✅ done)` → `B1 (✅ done)` → `A2 + A3 (adult completion + README, one light session)` → `B3 (sound settings)` → `B2/X1 (needs the physical device)` → `D-track`.
*Rationale: A1 was the direct ask. C1 is the highest value-per-effort anywhere (data already collected, parent acts on it tomorrow). B1 removes the biggest real-world failure mode (no wifi = no learning). A2/A3 make the adult side honest. D only after quality.*

### Decisions for Adhi (per SOP: pick the rec, note it, don't block)
- **A1 About copy:** a short honest draft ships at `index.html#about` — edit freely, it's plain HTML.
- **B1 scope:** precache *all* kid courses up front (heavier first load, rec — guarantees car-trip mode) vs. cache-each-course-on-first-visit.
- **C2 privacy:** `lastPlayed` syncs inside the existing per-kid Firestore doc (rec) vs. local-only.

---

## Adult Course Standard

Every adult course on this site follows the **sidebar layout** introduced in `design-principles-course-v1.html` and confirmed in `aasb-s2-climate-disclosures-v1.html`. This is the canonical pattern — the older `ai-capability-course.html` (single-scroll, DM Serif fonts) is legacy and should not be replicated.

**Multi-part series precedent:** for a course too big for one file, follow `courses/math-thinking/` (Proof Expedition: `EXPEDITION-PLAN.md` + hub + one file per part) — this pattern was reused for `courses/project-management/` (PMBOK 8, Field-Tested: `PMBOK8-PLAN.md` + `pmbok8-hub.html` + `pmbok8-partN-*.html`, started 2026-08-04) and for `courses/project-people/` (Project & People — an 11-part OB-for-project-managers series built from Adhi's uploaded PRJM6010 lecture deck, preserving all deck terminology: `PROJECT-PEOPLE-PLAN.md` + `project-people-hub.html` + `project-people-partN-*.html`, started 2026-10-21, hub + Part 1 shipped). A series' own `<SLUG>-PLAN.md` is the source of truth for its build status and remaining parts — check it before continuing a series rather than re-deriving the plan. Only the hub gets a manifest entry in `assets/courses.json`; individual parts are reached through the hub only.

### File & wiring
- **One self-contained HTML file**, vanilla HTML/CSS/JS, no build tools, no frameworks.
- File path: `courses/<category>/<slug>-v1.html` (e.g. `courses/design/design-principles-course-v1.html`).
- **Only wiring point:** add an entry to `assets/courses.json`. The index hub derives everything else (chips, counts, featured panel) from the manifest. Adult courses are NOT wired into `rayyan.html`, `kids.html`, `auth.js`, `dashboard.html`, or `sw.js`.
- `courses.json` entry shape:
  ```json
  {
    "id": "kebab-case-id",
    "n": "NN",
    "title": "Course Title",
    "blurb": "One or two sentences – what you learn and why it matters.",
    "category": "Foundations | Life | Practice | Research | Tools | Play",
    "tags": ["Beginner|Intermediate", "Topic"],
    "primitive": "arc | dot | blade | eye | slab | wave | plus",
    "accent": "tomato | mango | forest | sea | mawar | indigo | ink",
    "path": "courses/<category>/<slug>-v1.html",
    "duration": "~N days | ~N weeks | Series | Tool | Report | Game",
    "featured": true   // optional, only one course at a time
  }
  ```

### HTML boilerplate
```html
<!DOCTYPE html>
<html lang="en" data-course-id="<id-matching-courses-json>">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Course Title · Learn with Adhi</title>
<meta name="description" content="...">
<meta name="author" content="Adhi">
<link rel="canonical" href="https://learnwithadhi.com/courses/.../...html">
<meta property="og:type" content="article">
<meta property="og:title" content="...">
<meta property="og:description" content="...">
<meta property="og:image" content="https://learnwithadhi.com/assets/on-<accent>-512.png">
<meta name="twitter:card" content="summary_large_image">
<script type="application/ld+json">{"@context":"https://schema.org","@type":"Course","name":"...","description":"...","provider":{"@type":"Person","name":"Adhi","url":"https://learnwithadhi.com"}}</script>
<link rel="icon" href="../../assets/favicon-32.png" type="image/png">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,400;12..96,500;12..96,700;12..96,800&family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
```

### CSS design tokens (copy verbatim, change only `--acc`/`--acc-dim`/`--acc-bg`)
```css
:root {
  --acc:#7C3AED; --acc-dim:#6D28D9; --acc-bg:rgba(124,58,237,0.08); /* change per course accent */
  --gold:#FFC234; --green:#1F9D55; --red:#FF5C39;
  --ink:#1A1614; --paper:#FBF4E6; --paper-2:#F4ECD8;
  --muted:#6B6259; --line:rgba(26,22,20,0.10); --line-s:rgba(26,22,20,0.16);
  --fd:'Bricolage Grotesque',sans-serif; --fb:'Inter',sans-serif; --fm:'JetBrains Mono',monospace;
  --ease:cubic-bezier(0.16,1,0.3,1);
}
```
Accent colours by design-system token:
| Token | Hex | Use for |
|---|---|---|
| `--tomato` | `#E03E2D` / `rgba(224,62,45,…)` | AI, urgent, action |
| `--mango` | `#D97706` / `rgba(217,119,6,…)` | Tools, practical |
| `--forest` | `#1F9D55` / `rgba(31,157,85,…)` | Climate, sustainability |
| `--sea` | `#2D6FB3` / `rgba(45,111,179,…)` | Travel, calm, research |
| `--mawar` | `#7C3AED` / `rgba(124,58,237,…)` | Design, creative |
| `--indigo` | `#1C5DDC` / `rgba(28,93,220,…)` | Tech, coding |
| `--ink` | `#1A1614` | Default / no colour |

### Layout structure
```
<body>
  <aside id="sidebar">               <!-- fixed dark sidebar, 268px wide -->
    .sb-logo (← back link + "COURSE" label)
    .sb-prog (progress bar + "X / N modules" text)
    <nav> (.nav-item × N with data-module="N") </nav>
    .sb-footer (← Back to all courses)
  </aside>
  <div id="mob-header"> (hamburger + course short title) </div>
  <div id="overlay"></div>
  <main id="main">
    <section id="module-1" class="module-section"> … </section>
    <section id="module-2" class="module-section"> … </section>
    …
  </main>
</body>
```

### Module content structure (repeat for each module)
```html
<section id="module-N" class="module-section">
  <div class="mod-eyebrow">Module 0N / 0T</div>
  <h1 class="mod-title">Title with <span class="acc">Coloured Word</span></h1>
  <p class="mod-lede">1–2 sentence hook — what and why.</p>
  <div class="mod-objectives">
    <div class="obj-label">What you'll learn</div>
    <ul class="obj-list"><li>…</li></ul>
  </div>
  <!-- Content sections -->
  <h2 class="sh">Section heading</h2>
  <h3 class="sub">Sub-heading</h3>
  <p>Body text (max-width 680px).</p>
  <ul class="bl"> / <ol class="nl">   <!-- bullet / numbered lists -->
  <div class="callout">…</div>        <!-- purple; add class gold or green to vary -->
  <div class="demo-box">…</div>       <!-- interactive demo or visual example -->
  <div class="concept-grid">…</div>   <!-- 3–4 concept cards -->
  <!-- Quiz at module end -->
  <div class="quiz-section">
    <div class="quiz-title">✍️ Quick check</div>
    <div class="q-card"> … </div>
  </div>
  <!-- Checklist (action step or reflection) -->
  <div class="checklist"> … </div>
  <!-- Resources -->
  <div class="resource-grid"> … </div>
  <!-- Module done button -->
  <button class="done-btn" onclick="markDone(N)">Mark module complete →</button>
  <!-- Completion banner on LAST module only -->
  <div id="completion-banner" style="display:none">…</div>
</section>
```

### Module count
- **Default: 6 modules** (mirrors the kids' 6-chapter pattern; keeps the commitment manageable).
- Allowed: 5–8 modules for topics that genuinely need it (e.g. the 8-expedition Proof series). Never inflate for bulk.
- Module 6 (or last) = **capstone / synthesis** — the "so what do I do with this" module, not just more content.

### Progress & localStorage
- `data-course-id` on `<html>` is the storage key namespace.
- Shape: `{ completedModules: [1,3,5], courseCompleted: false }`
- `markDone(n)` saves the module, updates sidebar nav (add `.done`), fills the progress bar, shows completion banner when all modules done, and sets `lwa:completed:<course-id>` (drives the "✓ Read" pill on `index.html`).
- JS pattern (copy from `design-principles-course-v1.html` — it is the reference implementation).

### Content quality bar
- **Teach the real thing, not a watered-down version.** Adult learners can handle nuance; condescension loses them faster than complexity.
- **Every concept needs a "so what."** Theory without application is dead weight. End every section with a concrete use or decision it unlocks.
- **Show, don't just tell.** Use `.demo-box` for visual/interactive examples wherever the concept has a shape (contrast, ratios, timelines, formulas). Inline CSS mini-widgets > walls of text.
- **Callouts for the non-obvious.** `.callout` = a surprising implication, a common misconception, or a nuance that changes how you use the concept. Not a summary repeat.
- **Quizzes test understanding, not recall.** Questions should require the learner to apply the idea, not just echo back a definition. 3–4 questions per module is the right density.
- **Module length:** aim for 8–15 minutes of reading per module (roughly 1 200–2 000 words of prose + demos). More than 20 min = split it.
- **Language:** plain English (or Bahasa Indonesia if the audience is explicitly Indonesian). No jargon without definition. No passive voice.

### Tone
Warm but direct. First-person plural ("we") for shared discovery. Address the reader as a capable adult who's just new to this topic. No corporate hedging ("it may be argued that…"), no over-explaining the obvious. Write as Adhi would explain it to a smart friend over coffee.

---

### Mandatory structure (every course, no exceptions)

#### Chrome & navigation
- **Sidebar** with: Adhi logo mark (links to `index.html`), module list with numbered nav items + ✓ marks, overall progress bar that fills as quizzes are completed (not just "Mark done" clicks), and a "← Back to all courses" footer link.
- **Prev / Next buttons** at the bottom of every module section — never leave the reader stranded.

#### Module header (every module must have all four)
1. Eyebrow label — `MODULE XX / XX` in monospace uppercase muted text
2. `h1.mod-title` with **one accent-coloured word** wrapped in `<span class="acc">`
3. `p.mod-lede` — 1–2 sentence hook
4. `div.mod-objectives` — "What you'll learn" bullet list (3–5 items)

#### Per-module content requirements
- **At least one SVG diagram** per module. Must carry real quantitative or structural information (a labelled flow, a scaled bar, a timeline with dates, a cause-effect map). Purely decorative SVGs don't count. Inline SVG in the HTML, not an `<img>` tag.
- **Stat cards** for key numbers — always 3-per-row, dark background (`var(--ink)`), white text, the number large in `var(--acc)`, a short label below. Use a `.stat-row` / `.stat-card` pattern.
- **Colour-coded callout boxes** — four variants, never interchanged:
  | Class | Colour | Use for |
  |---|---|---|
  | `.callout` (default) | `--acc` (course accent) | Key insight or definition |
  | `.callout.tomato` | `--tomato` `#E03E2D` | Warning, risk, critical caveat |
  | `.callout.green` | `--green` `#1F9D55` | Positive outcome, solution, good practice |
  | `.callout.blue` | `--sea` `#2D6FB3` | Factual / data point, neutral finding |
  | `.callout.mango` | `--mango` / `#D97706` | Nuance, context, "it depends" |
- **Inline 3-question quiz** per module — instant feedback (correct/wrong highlight + explanation), running score display (e.g. "2 / 3 correct"). Questions must test *application*, not recall. Quiz completion (≥ 2/3 correct) is what advances the overall progress bar.

#### References module (mandatory — always the last sidebar item)
Every course ends with a **References** module. It is a real module in the sidebar (numbered last, e.g. `MODULE 07 / 07`), not a footer footnote.

Structure:
```html
<section id="module-refs" class="module-section">
  <div class="mod-eyebrow">References</div>
  <h1 class="mod-title">Sources &amp; <span class="acc">Further Reading</span></h1>
  <p class="mod-lede">Every claim in this course traces back to a source. Here they are, annotated.</p>

  <!-- One .ref-item per source -->
  <div class="ref-item" style="border-left-color: var(--acc)">
    <div class="ref-citation">Author Last, First. "Title." <em>Journal/Publisher</em> Vol (Year): pages. DOI/URL.</div>
    <div class="ref-annotation">2–3 sentences: what this source contributes, and any caveats (bias, methodology limits, data vintage).</div>
    <a class="ref-link" href="…" target="_blank" rel="noopener">→ Source</a>
  </div>

  <!-- Closing data-quality callout -->
  <div class="callout tomato">
    <strong>Data quality note:</strong> [Course-specific caveats about the reliability, vintage, or geographic scope of the evidence base.]
  </div>
</section>
```

Rules:
- **Citation format:** Chicago 17th edition (Author Last, First. *Title*. Publisher, Year. DOI or URL).
- **Annotation:** 2–3 sentences — what it contributes + any caveats (methodology limits, data vintage, potential bias). No annotation = the ref doesn't ship.
- **"→ Source" link:** DOI for peer-reviewed papers; direct URL for grey literature/reports; Google Scholar or publisher page for books. Every ref-item must have one.
- **Colour-code by topic group** using left-border colours (reuse the callout colour set — pick one colour per thematic group within the course and apply it consistently to that group's ref-items).
- **Closing data-quality callout** (`.callout.tomato`) flagging caveats specific to this course's evidence base (e.g. "Most studies are US/EU; Indonesian data is sparse").

---

## Technical Stack
- Pure HTML + CSS + Vanilla JS, single-file per course
- No build tools, no frameworks
- **External resources (Adhi's green light, 2026-06-09):** internet images/APIs ARE allowed to make courses richer. Guardrails:
  - **Prefer downloaded assets over hotlinks:** fetch free-license images/sprites/sounds (CC0/free: Pixabay, Pexels, Kenney.nl game assets, OpenMoji/Twemoji SVGs) into `assets/img/` / `assets/audio/` and reference locally — richness without runtime network risk (kid on a tablet, lesson must never break on flaky wifi). Hotlinking a stable CDN (jsDelivr) is acceptable as a fallback.
  - **Browser-native APIs freely:** `speechSynthesis` (read-aloud), Web Audio, Canvas — no network needed.
  - **Runtime third-party APIs only with a graceful offline fallback** (course must still be fully playable without it). Pre-vet every image — nothing dynamically fetched and unreviewed should ever render in front of the kids.
  - License-check everything (CC0 / explicit free license); note the source in PROGRESS.md when adding assets.
- Hosted on Vercel (learn-with-adhi project)
- **Offline layer (plan-v4 B1):** `sw.js` precaches the kid world (hubs + all kid courses + sprites); pages are network-first so the SW never serves stale HTML online. `manifest.webmanifest` makes the kids' world installable (Add to Home Screen → standalone, starts at `kids.html`). New kid course files must be added to `PRECACHE`.
- Progress stored in localStorage (per-course keys: `rayyanMath`, `rayyanMath3`, etc.)
- Hub page: `kids.html`
- All kids courses in: `courses/math/`, `courses/coding/`, `courses/games/`, `courses/learning/`

## Design System
- Font display: Bricolage Grotesque (bold, playful)
- Font body: Nunito or Inter (readable for kids)
- Colors: --tomato, --mango, --forest, --sea, --mawar, --indigo
- Background: --paper (#FBF4E6 warm cream)
- Interactive: bold borders (2px solid var(--ink)), hover = translate(-4px,-4px) + box-shadow
- Card pattern: emoji thumb + card-body with title, blurb, progress
- Stars counter in header (localStorage-persisted)

## Notes for Future Claude Sessions
- **"The Build Plan" section above is the source of truth** for what to build next for Rayyan, in what order, with assigned themes/keys/chapters. Update it as courses ship (move them into "What's Already Built").
- Always keep the "disguise" intact – no grade numbers visible to Rayyan in the adventure courses
- The math and coding ladder should feel like ONE continuous adventure world, not separate subjects
- Raya is younger (PAUD) – her content is visual-only, minimal reading, tap/drag interactions
- **Wiring a new Rayyan (kids) course:** update the `ADVENTURES`/`GAMES` array in `rayyan.html`, add its key to `sumStars([...])` in `kids.html` AND to `PROGRESS_KEYS_BY_TYPE` in `assets/js/auth.js` (for cloud sync) AND to `COURSE_NAMES` in `dashboard.html` (for the parent view), add the course file to `PRECACHE` in `sw.js` (offline layer, since plan-v4 B1), and bump the count pills — incl. the kids-strip counts on `index.html` (since plan-v4 A1). (For *adult* courses instead, update `assets/courses.json` only — the index hub derives chips/counts/featured from the manifest.)
- **2026-06-04 audit:** all 12 Rayyan adventures (incl. the Track C Bridge) + 2 Raya courses are shipped & wired (this doc previously under-counted them). Math answers spot-checked correct. Fixed disguise leaks: the Gr2–5 `<title>` and bug-report `courseName` no longer show "Kelas N" (theme names only). Biggest remaining gaps: the Track D retention layer, and the faked "real code"/"real game" payoffs in coding v3/v5.
- **Dead code:** ~~`assets/js/sync.js`~~ **deleted 2026-06-10** (plan-v2 R4) — it duplicated `assets/js/auth.js` (the live per-kid Firestore sync) and was never initialized; its lone `<script>` tag in `rayyan.html` was removed with it.
- **Tutor name:** ✅ unified to **"Kapi"** across all math courses (Gr2–4 were "Kai"/"Nova" → now Kapi; Gr5–7 already Kapi; Gr7 keeps the "Detektif Kapi" themed variant). The internal CSS classes/ids (`kai-name`, `nova-msg`, etc.) were left as-is (not visible to Rayyan).
