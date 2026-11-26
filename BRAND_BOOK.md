# The Chase — Unlock the City · Brand Book

> A mobile game that blends storytelling, trivia and city exploration. Players
> walk their own city, answer location-activated questions and collect Diamond
> Beacons to help the inventor **Mr. Arthur Chase** and his lab-created partner **Aero**
> repair time, because knowledge lost makes the future worse.
> The brand is **night-city electric**: chrome and deep navy, lit by a cyan
> beam on one side and an ultraviolet beam on the other.

Every colour in this book was sampled from the key art in [`base-images/`](base-images/)
and is defined once in [`tokens/colors.json`](tokens/colors.json)
(CSS: [`tokens/colors.css`](tokens/colors.css)). If this book and the tokens ever
disagree, **the tokens win**.

---

## 1. Brand essence

| | |
|---|---|
| **Name** | The Chase |
| **Tagline** | Unlock the City |
| **Lockup text** | `THE CHASE: UNLOCK THE CITY` (all caps) |
| **Personality** | Curious, warm, heroic, a little sci-fi, rooted in real streets. Smart, never smug |
| **Visual metaphor** | A chrome shield over a glowing city, split by two beams of light: cyan (the player, discovery, the present) and violet (time, the Cerebrium's timelines, Aero's telepathy) |
| **World** | Whatever city the player is in. Aero appears in the heart of each player's own city. The key art is set in Antwerp (cathedral spire, Centraal station, red-roof Grote Markt), overlaid with time rifts, beacons and lightning |
| **Purpose** | Entertainment with a point: locals and tourists learn about their city, and every correct answer helps the shared, global mission to change the future |

### The story

Mr. Arthur Chase is a brilliant inventor. Aero is his partner and fellow scientist: a highly
intelligent creature Mr. Chase created in his lab. **Aero is not a serpent**, and never a pet in
the "dumb animal" sense: Aero is as clever as Mr. Chase. Together they set out
to change the course of history and save a world on the brink. Their invention, the
**Cerebrium Project** time machine, misfires: it flings Aero and thousands of **Diamond
Beacons** into different timelines. Aero lands in the heart of every player's city, in the present, and talks
telepathically to Mr. Chase, who is stuck in the future, desperately repairing the machine.
The Diamond Beacons were sucked into the machine and scattered; players hold the key. By touring
their city and answering questions they recover the beacons, uncover the truth and save their
future. In return, Mr. Chase and Aero thank every player with gifts and coupons for helping.

### Cast

| Character | Role | Look | Signature colours |
|---|---|---|---|
| **Mr. Arthur Chase** | Brilliant inventor of the Cerebrium Project, working in the future to fix the time machine. Speaks to the player through Aero | Slicked dark hair, scar over the right brow, black double-breasted coat with brass buttons, chrome pauldrons and blue light strips, triangle insignia on the chest | `inventor-*`, `armor-glow`, `horn-gold`, `chrome`. Icons: `mr-chase` (UI and game), `chase-insignia` |
| **Aero** | Mr. Chase's lab-created partner and fellow scientist (**not a serpent**), highly intelligent, and **the player's guide**. Talks telepathically with Mr. Chase across two timelines (Aero in the present, Mr. Chase in the future). Lives in the player's city, gives clues through the telepathic bond, cheers them on. An ally, never a villain | Two golden horns swept back, beaked snout, purple eyes, teal head, slate scales, lavender belly, glowing cyan rune lines | `aero-*`, `horn-gold`, `chase-cyan`, `violet-glow` |
| **The Player** | Local or tourist exploring their city with a phone and a backpack | Everyday clothes, day-sky light | `day-sky`, `street-rose`, `diamond` family |
| **Diamond Beacons** | The collectible. Purely in-game: one sits at every question location and is collected when the player answers correctly | Faceted blue diamond floating above a glowing ring | `diamond` family, `chase-cyan` |

### How the game works

Summary only; the full rules (modes, pricing, coupons, launch) are in [`PRODUCT.md`](PRODUCT.md).

| Mechanic | Rule | Brand assets |
|---|---|---|
| **Urban exploration** | The player walks to real locations in their city | `map`, `route`, `landmark`, `marker-beacon` |
| **Location-activated questions** | Arriving within the GPS radius of a location unlocks a multiple-choice question about the city, general knowledge or pop culture | `question`, `question-card`, `landmark`, `knowledge`, `pop-culture` |
| **Points** | Every correct answer earns points and collects that location's Diamond Beacon | `beacon`, `marker-collected`, `success` colour |
| **Time penalty** | In timed routes and live events a wrong answer adds **5 seconds**, then the player tries again. No hints, no skipping | `time-penalty` (UI and game), `warning` colour |
| **Telepathic bond** | Aero tells the story in scripted beats (start, each beacon, finish) and relays Mr. Chase. Aero never gives answer hints | `telepathy`, `telepathic-link`, `marker-aero`, `violet-glow` |
| **The mission** | Beacons recovered by all players repair the Cerebrium and change the future | `cerebrium`, `time-machine`, `timeline`, `portal` |
| **Prizes** | **Every** participant, win or lose, gets coupons or discounts at local shops, bars, restaurants and businesses, redeemed by showing the screen | `coupon` (UI and game), `marker-partner`, `gold` family |

Naming in copy: always **Mr. Chase** or **Mr. Arthur Chase** (not "the Agent"), **Aero**
(not "the Serpent", never called a serpent, snake or dragon), **Diamond Beacons** or **beacons** (not crystals or gems), and the
**Cerebrium Project** or **the Cerebrium**.

---

## 2. Colour

### 2.1 Core palette — the emblem

These come straight from the logo. They carry the brand.

| Swatch | Token | Hex | RGB | Use |
|---|---|---|---|---|
| ![](https://placehold.co/24x24/05040B/05040B.png) | `void` | `#05040B` | 5, 4, 11 | Deepest background: splash, logo backdrop |
| ![](https://placehold.co/24x24/0B0E24/0B0E24.png) | `midnight` | `#0B0E24` | 11, 14, 36 | **Default app background** |
| ![](https://placehold.co/24x24/0F1033/0F1033.png) | `night-navy` | `#0F1033` | 15, 16, 51 | Cards, sheets, raised surfaces |
| ![](https://placehold.co/24x24/201153/201153.png) | `deep-indigo` | `#201153` | 32, 17, 83 | Violet-tinted surfaces, gradient starts |
| ![](https://placehold.co/24x24/10386B/10386B.png) | `shield-blue` | `#10386B` | 16, 56, 107 | Inner fill of the emblem; badges, filled icon bodies, ink on light |
| ![](https://placehold.co/24x24/1F62BC/1F62BC.png) | `electric-blue` | `#1F62BC` | 31, 98, 188 | **Primary** buttons and active states (with chrome text) |
| ![](https://placehold.co/24x24/2590D9/2590D9.png) | `signal-blue` | `#2590D9` | 37, 144, 217 | Links, focus rings, energy lines |
| ![](https://placehold.co/24x24/4ADEF6/4ADEF6.png) | `chase-cyan` | `#4ADEF6` | 74, 222, 246 | Hottest glow: player position, highlights, light cores |
| ![](https://placehold.co/24x24/662DC2/662DC2.png) | `ultraviolet` | `#662DC2` | 102, 45, 194 | **Secondary** brand colour: portals, rare/epic items, right-hand beam |
| ![](https://placehold.co/24x24/9B6BFF/9B6BFF.png) | `violet-glow` | `#9B6BFF` | 155, 107, 255 | Violet glows and text on dark |
| ![](https://placehold.co/24x24/F8F8FB/F8F8FB.png) | `chrome` | `#F8F8FB` | 248, 248, 251 | Brightest emblem silver; **primary text on dark** |
| ![](https://placehold.co/24x24/DCDFE9/DCDFE9.png) | `silver` | `#DCDFE9` | 220, 223, 233 | Emblem body; secondary text, strokes |
| ![](https://placehold.co/24x24/8E97B3/8E97B3.png) | `steel` | `#8E97B3` | 142, 151, 179 | Emblem bevel shadow; muted text, disabled |

### 2.2 Diamond — the Diamond Beacons

| Swatch | Token | Hex | Use |
|---|---|---|---|
| ![](https://placehold.co/24x24/E8F6FC/E8F6FC.png) | `ice` | `#E8F6FC` | Specular highlight, sparkles |
| ![](https://placehold.co/24x24/79DCF4/79DCF4.png) | `crystal` | `#79DCF4` | Light facet |
| ![](https://placehold.co/24x24/4FA8D9/4FA8D9.png) | `gem-blue` | `#4FA8D9` | Mid facet |
| ![](https://placehold.co/24x24/3B8ACB/3B8ACB.png) | `gem-shade` | `#3B8ACB` | Side facet |
| ![](https://placehold.co/24x24/2D74C2/2D74C2.png) | `gem-deep` | `#2D74C2` | Shadow facet |

### 2.3 Characters

| Swatch | Token | Hex | Use |
|---|---|---|---|
| ![](https://placehold.co/24x24/395073/395073.png) | `aero-scale` | `#395073` | Aero's body scales |
| ![](https://placehold.co/24x24/6E6A92/6E6A92.png) | `aero-belly` | `#6E6A92` | Aero's belly plates |
| ![](https://placehold.co/24x24/54838B/54838B.png) | `aero-head` | `#54838B` | Aero's teal head and snout |
| ![](https://placehold.co/24x24/1F2534/1F2534.png) | `aero-shade` | `#1F2534` | Deep shadow, outlines for character art and icons |
| ![](https://placehold.co/24x24/E9CF8E/E9CF8E.png) | `gold-light` | `#E9CF8E` | Lit side of gold, Aero's beak |
| ![](https://placehold.co/24x24/C9A55C/C9A55C.png) | `horn-gold` | `#C9A55C` | Aero's horns, Mr. Chase's brass buttons, coins, coupons — the only warm metal |
| ![](https://placehold.co/24x24/8D7850/8D7850.png) | `horn-shadow` | `#8D7850` | Shadow side of gold |
| ![](https://placehold.co/24x24/FFF6DD/FFF6DD.png) | `gold-shine` | `#FFF6DD` | Tiny specular glints on gold only |
| ![](https://placehold.co/24x24/1E1C22/1E1C22.png) | `inventor-coat` | `#1E1C22` | Mr. Chase's coat |
| ![](https://placehold.co/24x24/905635/905635.png) | `inventor-leather` | `#905635` | Belt, tool pouch |
| ![](https://placehold.co/24x24/ACBDC9/ACBDC9.png) | `inventor-shirt` | `#ACBDC9` | Mr. Chase's shirt |
| ![](https://placehold.co/24x24/D9A285/D9A285.png) | `inventor-skin` | `#D9A285` | Mr. Chase's skin, lit side |
| ![](https://placehold.co/24x24/A47B67/A47B67.png) | `inventor-skin-shade` | `#A47B67` | Mr. Chase's skin, shadow side |
| ![](https://placehold.co/24x24/2D201C/2D201C.png) | `inventor-hair` | `#2D201C` | Mr. Chase's slicked-back hair |
| ![](https://placehold.co/24x24/5A4339/5A4339.png) | `inventor-hair-light` | `#5A4339` | Hair highlight |
| ![](https://placehold.co/24x24/3FA9F5/3FA9F5.png) | `armor-glow` | `#3FA9F5` | Armour light strips, Mr. Chase's triangle insignia |

### 2.4 City (daylight scenes)

| Swatch | Token | Hex | Use |
|---|---|---|---|
| ![](https://placehold.co/24x24/71A7EA/71A7EA.png) | `day-sky` | `#71A7EA` | Daytime skies in key art and onboarding |
| ![](https://placehold.co/24x24/AF5930/AF5930.png) | `terracotta` | `#AF5930` | Old-town rooftops |
| ![](https://placehold.co/24x24/D0AA60/D0AA60.png) | `sandstone` | `#D0AA60` | Cathedral and station stone |
| ![](https://placehold.co/24x24/C43C57/C43C57.png) | `street-rose` | `#C43C57` | Warm accent from the player characters |

City colours are for **illustration only**, never for UI chrome.

### 2.5 Semantic (UI states)

| Swatch | Token | Hex | Meaning |
|---|---|---|---|
| ![](https://placehold.co/24x24/3DDC97/3DDC97.png) | `success` | `#3DDC97` | Correct answer, beacon collected, completed |
| ![](https://placehold.co/24x24/F5B841/F5B841.png) | `warning` | `#F5B841` | **Time penalty (−5 s)**, timer running low, low battery |
| ![](https://placehold.co/24x24/F0506E/F0506E.png) | `danger` | `#F0506E` | Wrong answer, errors, destructive actions. Never for Aero |
| ![](https://placehold.co/24x24/2590D9/2590D9.png) | `info` | `#2590D9` | Alias of `signal-blue` |

These three (success, warning, danger) were added for UI and are not in the key art;
keep them out of illustrations.

### 2.6 Gradients

| Token | Definition | Use |
|---|---|---|
| `emblem-glow` | `90deg: #2590D9 → #4ADEF6 45% → #9B6BFF 75% → #662DC2` | The V-beam. **Cyan always on the left, violet on the right.** Progress bars, hero rules |
| `night-sky` | `radial at 50% 40%: #201153 → #0B0E24 55% → #05040B` | Splash, app icon, hero backdrop |
| `chrome` | `180deg: #F8F8FB → #DCDFE9 55% → #8E97B3` | Metallic fills: emblem, display type |
| `diamond` | `160deg: #E8F6FC → #79DCF4 35% → #4FA8D9 65% → #2D74C2` | Diamond Beacons |
| `portal` | `radial: #E8F6FC → #4ADEF6 25% → #2590D9 55% → #10386B` | Time rift / portal / Cerebrium core |

### 2.7 Proportion

On any screen or poster aim for roughly:

```
████████████████████████████████████████ 60%  midnight / void / night-navy
██████████████████                       25%  shield-blue / electric-blue / signal-blue
████████                                 10%  chrome / silver
██                                        5%  chase-cyan + ultraviolet glows
```

Glow colours are light sources. Small, bright and few: if more than ~5% of the
frame glows, nothing does.

### 2.8 Accessibility (WCAG 2.2)

Contrast on `midnight #0B0E24`:

| Foreground | Ratio | Body text | Large text / icons |
|---|---|---|---|
| `chrome` | 18.0 : 1 | ✅ | ✅ |
| `silver` | 14.3 : 1 | ✅ | ✅ |
| `crystal` | 12.1 : 1 | ✅ | ✅ |
| `chase-cyan` | 11.9 : 1 | ✅ | ✅ |
| `success` / `warning` | 10.8 / 10.7 : 1 | ✅ | ✅ |
| `horn-gold` | 8.2 : 1 | ✅ | ✅ |
| `steel` | 6.6 : 1 | ✅ | ✅ |
| `signal-blue` / `danger` | 5.5 : 1 | ✅ | ✅ |
| `violet-glow` | 5.4 : 1 | ✅ | ✅ |
| `electric-blue` | 3.2 : 1 | ❌ | ✅ (≥ 18 px bold / icons only) |
| `ultraviolet` | 2.5 : 1 | ❌ | ❌ decoration only |

Filled buttons: `chrome` on `electric-blue` = 5.6 : 1 ✅, `chrome` on `ultraviolet` = 7.3 : 1 ✅,
`midnight` on `chase-cyan` = 11.9 : 1 ✅. Avoid `chrome` on `signal-blue` (3.3 : 1).

---

## 3. Logo

All files are in [`assets/logo/`](assets/logo/) and [`assets/app/`](assets/app/).
The SVG emblem is a clean vector redraw of the key-art logo
(`base-images/PHOTO-2026-02-18-06-48-21*.jpg`).

| File | Use |
|---|---|
| `emblem.svg` | Primary mark with glow, on dark backgrounds |
| `emblem-flat.svg` | Same without blur filters: small sizes, email, print |
| `emblem-mono.svg` | One colour via `currentColor` (inline it and set `color`) |
| `wordmark.svg` / `wordmark-ink.svg` | Text only, for dark / light backgrounds |
| `lockup-horizontal.svg` / `lockup-horizontal-ink.svg` | Emblem + wordmark side by side, dark / light |
| `lockup-stacked.svg` | Emblem over wordmark, matches the key art |
| `app/app-icon.svg` | 1024 × 1024 store icon on `night-sky` |
| `app/favicon.svg` | Simplified emblem for 16–48 px |

### Anatomy

1. **Crown-star shield** in chrome, filled with `shield-blue`.
2. **Mask**: inner star ring, a central blade and two pillars ("II").
3. **Side shards**, one each side.
4. **V-beam**: cyan on the left, violet on the right, meeting at a bright point.
5. **Skyline** glowing inside the V: the city being unlocked.

### Rules

- **Clear space**: the height of the side shard (≈ 1/16 of emblem width) on all sides.
- **Minimum size**: `emblem.svg` 48 px, `favicon.svg` 16 px, wordmark 80 px wide.
- **Backgrounds**: the full-colour logo lives on `void`, `midnight` or `night-sky`.
  On light or photographic backgrounds use the `-ink` lockups or `emblem-mono` in `midnight`.
- **Don't**: recolour the beams, swap cyan/violet sides, add a drop shadow,
  outline the chrome, rotate or skew, set the wordmark in another font, or put the
  full-colour logo on mid-tone blues where the shield disappears.

---

## 4. Typography

| Role | Typeface | Notes |
|---|---|---|
| Logo / display lettering | **Chase Display** — the angular monoline caps generated by `wordmark.py` | Faceted 20% chamfers echo the emblem. All caps, wide tracking. Use for logos, titles on key art, achievement banners. Output is SVG paths, no font file needed |
| Headings (app & web) | **Space Grotesk** 600–700 | Matches the marketing site |
| Body / UI | **DM Sans** 400–600 | Matches the marketing site |
| Numbers / labels | Geist Mono | Timers, coordinates, scores |

Display lettering is always uppercase. Headings in sentence case; never all-caps body text.

---

## 5. Iconography

### UI icons — [`assets/icons/ui/`](assets/icons/ui/)

- 24 × 24 grid, 2 px live-area padding, **2 px stroke**, square caps, **miter joins**.
- No fills, colour only through `currentColor`: they inherit text colour.
- Angular, faceted shapes (diamonds, hexagons, chamfers) instead of circles where it reads.
  The diamond is the recurring motif (pin, scan, coin, search).

Set (124): `aero alert back badge battery beacon block bookmark calendar camera chase-insignia chat check chevron-down chevron-up close coin compass copy coupon crown delete district download edit energy external-link eye eye-off filter finish fog footsteps forward fullscreen gem gift globe grid heart help hint history home image info inventory invite key knowledge landmark layers leaderboard level-up link list location-off location-pin lock login logout mail map medal menu mic minus moon more mr-chase navigation notification offline pause play player-position plus pop-culture portal profile qr-code quest question radar rank recenter refresh report route scan search send settings share shield shield-check shop smartphone sort sparkle star stop streak sun target team telepathy ticket time-machine time-penalty timeline timer trophy unlock upload user-add verified volume volume-off wallet warning wifi zoom-in zoom-out`

### Game icons — [`assets/icons/game/`](assets/icons/game/)

- 64 × 64, full colour, palette tokens only, gradients allowed.
- Every gradient/clip `id` is prefixed with the file name (`gem-…`) so icons can be
  inlined together on one page.
- Top-left light source; a thin `ice` or `aero-shade` outline separates the
  object from any background.

Set (41): `aero beacon beacon-shard cerebrium chase-insignia chest coin coin-stack compass coupon crown district energy event-pass fog gem gem-legendary gem-rare gift hint hourglass key landmark level-up lock-district medal mr-chase portal quest-marker question-card radar rune-stone shield-boost speed-boost streak telepathic-link time-penalty timeline treasure-map trophy xp-star`

### Destination badges — country and city sets

43 additional game icons: `country-belgium city-brussels city-antwerp city-bruges country-netherlands city-amsterdam city-rotterdam country-united-kingdom city-london city-edinburgh country-france city-paris city-lyon country-germany city-berlin city-munich country-italy city-rome city-milan country-spain city-madrid city-barcelona country-portugal city-lisbon city-porto country-india city-new-delhi city-mumbai country-usa city-new-york city-san-francisco country-brazil city-rio-de-janeiro city-sao-paulo country-china city-beijing city-shanghai country-japan city-tokyo city-kyoto country-thailand city-bangkok city-chiang-mai`.

Country badges use hexagonal crests and a representative landmark; city badges use chamfered tiles. Both reuse the original Aero and Diamond Beacon vectors with chrome landmark silhouettes. Source builder: `scripts/build_destination_icons.py`. Browse [the labeled destination gallery](assets/destinations.html); `assets/destinations.json` maps files to places and landmarks.

### Map markers: [`assets/icons/map/`](assets/icons/map/)

- 64 × 64, one shared angular pin (`M32 62 12 34V16L22 4h20l10 12v18z`) filled `midnight`,
  with a 3 px coloured rim and a symbol inside. The tip at (32, 62) is the anchor point.
- **Colour tells you what it is before you read the symbol**:

| Rim | Meaning | Markers |
|---|---|---|
| `chase-cyan` / `crystal` | you, Diamond Beacon (question here) | `marker-player`, `marker-beacon` |
| `violet-glow` | time and telepathy: portals, Aero's clues | `marker-portal`, `marker-aero` |
| `success` | done: beacon collected; friends | `marker-collected`, `marker-friend` |
| `horn-gold` | places, quests, partner businesses with coupons | `marker-landmark`, `marker-quest`, `marker-partner` |
| `steel` | locked / unavailable | `marker-locked` |
| `signal-blue` | grouped markers | `marker-cluster` |

Set (11): `marker-aero marker-beacon marker-cluster marker-collected marker-friend marker-landmark marker-locked marker-partner marker-player marker-portal marker-quest`

### Rarity

Diamond Beacons can come in three tiers (e.g. harder questions give rarer beacons). Use the same colours for rarity frames and labels.

| Tier | Icon | Colours |
|---|---|---|
| Common | `gem` | `diamond` family |
| Rare | `gem-rare` | `violet-glow`, `ultraviolet`, `deep-indigo` |
| Legendary | `gem-legendary` | `gold-light`, `horn-gold`, `horn-shadow` |

---

## 6. Imagery and illustration

- **Style**: painterly, semi-realistic digital illustration; clean cel-shaded characters
  on white for sprites, full scenes with deep perspective for key art.
- **Light**: magic is always cool (cyan → violet). Warm light only comes from the real city
  (sunlight, sandstone, terracotta) and from gold.
- **Motifs**: Diamond Beacons floating over a glowing ring, swirling time rifts in the sky,
  lightning arcs, four-point sparkles, real landmarks seen from above.
- **Characters**: keep proportions and colours consistent with the sheets in
  `base-images/` (Aero: 2 golden horns swept back, beaked snout, purple eyes, cyan rune lines;
  Mr. Chase: slicked dark hair, scar over the right brow, chrome pauldrons with blue light strips).
- **Aero is friendly**: expressive, helpful, a bit theatrical. Show Aero guiding, pointing,
  cheering or holding a beacon, never attacking the player. Mr. Chase is shown in his future
  workshop or via telepathic link, not walking the player's streets.

---

### Destination overview covers

The app overview uses full-bleed **3:2 landscape painted illustrations**, separate from the small SVG game icons. Country covers combine prominent landmarks with a national flag and local food still life. City covers show local landmark buildings and statues or public sculptures. Aero and a cyan Diamond Beacon remain supporting foreground elements. Keep the blue-hour lighting, architectural detail, and character rendering consistent across the collection. These are art-directed landmark panoramas, not geographic maps.

Assets, gallery, scene manifest, and generation briefs: [`assets/covers/`](assets/covers/README.md).

---

## 7. Voice

Short, energetic, second person. Verbs first. Curious and encouraging: the player is the hero,
Aero is their excited guide, Mr. Chase is the brilliant (slightly frantic) inventor.
A wrong answer is a setback, not a failure. Everyone wins something.

- ✅ "Aero senses a Diamond Beacon near the cathedral. Head there!"
- ✅ "Correct! Beacon recovered. The future just got a little brighter."
- ✅ "Not quite. −5 seconds. Aero believes in you, try the next one."
- ✅ "Mission complete. Here's 10% off at a café around the corner."
- ✅ "Mr. Chase: 'The Cerebrium is stabilising. Keep going!'"
- ❌ "Users can collect items by navigating to locations."
- ❌ "Wrong! You lose." (never shame the player; never imply that losing means no prize)
- ❌ "Outrun the Serpent." (Aero is an ally, and not a serpent)

---

## 8. Making new assets

Use the **`chase-brand-assets`** skill in
[`.agents/skills/chase-brand-assets/`](.agents/skills/chase-brand-assets/SKILL.md).
It works with any agent that reads `AGENTS.md` or Agent Skills (Claude Code, Codex,
Cursor, Gemini CLI, Copilot…) and includes:

- `wordmark.py`: brand lettering for any text
- `build_logo_suite.py`: rebuild every logo variant after editing `emblem.svg`
- `check_svg.py`: validate an asset against the rules in this book
- `gallery.py`: preview every asset on dark and light

### Creating more destination covers

Use [`chase-cover-images`](.agents/skills/chase-cover-images/SKILL.md) for new country or city cover illustrations in the existing painted style. It includes image-reference selection, a reusable generation prompt, flag and food rules for countries, local landmark sculptures for cities, and the steps to register new artwork in the overview gallery. Invoke it with `$chase-cover-images`.

### Relation to the marketing site

The website (`../the-chase_web-page`) currently uses a different "night-city glass" palette
(violet / rose / cyan / lime in OKLCH). To align it with this book, map
`--brand-ink → midnight`, `--brand-violet → ultraviolet` / `violet-glow`,
`--brand-cyan → chase-cyan`, and use `electric-blue` as `--primary`.
`rose` and `lime` have no counterpart in the key art.
