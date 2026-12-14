---
name: game-witcher3
description: Use ONLY when explicitly invoked with /game-witcher3 or when working specifically on The Witcher 3 Wild Hunt Remastered (v5.01b) in-game settings, HUD, controls, difficulty, or Accessibility options. Inherits rig and tuning defaults from /gaming-pc and /gaming-optimization. Do not activate for unrelated topics.
---

# The Witcher 3: Wild Hunt - Remastered (v5.01b)

- **Last Updated:** 2026-12-14
- **Inherits:** Hardware/A/V from `/gaming-pc` (TCL 55R655 + Samsung HW-Q800A eARC) and 4K/60+ FPS clarity rules from `/gaming-optimization`.

## Hard Constraints [LOCKED]

- **Target Build:** *The Witcher 3: Wild Hunt - Remastered* `v 5.01b`.
- **Frame-Rate Lock:** Mandatory **Performance Mode (60 FPS)**; never use 30 FPS Ray Tracing mode.
- **Visual Clarity:** Disable all artificial camera/blur filters (`Motion Blur`, `Blur`, `Depth of Field`, `Chromatic Aberration`, `Vignetting`, `Camera Lens Effects`), while keeping Patch 5.01 `Bloom` and `Light Shafts` `ON`.
- **Gameplay & HUD Philosophy:** Authentic developer-intended Remastered difficulty with low-friction couch QoL, `LARGE` HUD/subtitles, Dynamic HUD hiding clutter during exploration, and reduced HUD opacity to prevent dark-room Mini-LED blooming.

## Verified In-Game Settings [verified: 2026-12-11]

- **Menus:** `SOUND`, `CONTROLS`, `CONTROLLER SCHEME`, `GAMEPLAY`, `DISPLAY`, `LANGUAGE`, `ACCESSIBILITY`, `INSTALLED`, `BACK`.
- **Sound:** `Dynamic Range = Home Theater`, `Master Volume = 100`, `Dialogue Volume = 100`, `Music Volume = 75` (range `75-80`). System audio: `7.1 / 8ch Uncompressed LPCM` over eARC (avoid Dolby Atmos spatial formats; boost HW-Q800A `CENTER LEVEL` `+1` to `+3` if needed).
- **Controls & Scheme:** `Movement Response = Alternative`, `Controller Vibration = ON`, `Hold to Sprint = OFF` (stick-click to sprint), `Quick Sign Casting = ON` (hold `RT` + `A`/`B`/`X`/`Y`).
- **Gameplay & Difficulty:** Recommended `BLOOD AND BROKEN BONES!` (strict survival alternative: `DEATH MARCH!`, meditation does not heal). `Auto-Apply Oils = ON`, `Grouped Nearby Loot = ON`, `Enemy Upscaling = ON` (toggle `OFF` temporarily for known bugged encounters: Djinn, rat swarms).
- **Display & Post-Processing:** `Performance Mode (60 FPS)`, `HDR Peak Brightness = 1300` (nits), `HDR Paper White = 250-300`, `Light Shafts = ON`, `Bloom = ON`, `Motion Blur / Blur / Depth of Field / Chromatic Aberration / Vignetting / Camera Lens Effects = OFF`, `Exploration Camera = Close`, `Combat Camera = Close`.
- **Interface / HUD:** `Hide Minimap During Exploration = ON`, `Hide Objectives During Exploration = ON` (reappear via Witcher Senses), `Action Log = OFF`, `Control Hints = OFF`, `Show Herbs / Undiscovered POIs / Corpse Icons on Minimap = OFF`, `Enemy & Boss Health Bars = ON`, `HUD Size = LARGE`, `Subtitle Size = LARGE`, `HUD Backgrounds = OFF`, `HUD Opacity / HDR Brightness = 70-80%`.
- **Accessibility (v5.01b):**
  - Core QoL: `Toggle Witcher Sense = ON` (single `LT` click), `Witcher Senses Fish-Eye Effect = OFF`, `Automatically Apply Blade Oils = ON`, `Quick Corpse Looting = ON`, `Ignore Item Weight = ON`, `Unlimited Item Durability = ON`.
  - Optional `Bard's Ballad` preset (`Settings > Accessibility`, changeable anytime): adds `Vitality Regeneration Boost` (`<50%` threshold, `50` multiplier, adjustable), `Infinite Breath = ON`, `Faster Boats = ON`, `Unlimited Boat Durability = ON`.

## Resolved Issues (Working Fixes Only)

- Muffled dialogue on next-gen patches -> Use 8ch Uncompressed LPCM over eARC (no Atmos), `Home Theater` dynamic range, Dialogue `100`, Music `75`.
- Blinding HUD / Mini-LED blooming -> `HDR Paper White = 250-300`, `HUD Backgrounds = OFF`, `HUD Opacity = 70-80%`.
- Trigger fatigue / motion sickness -> `Toggle Witcher Sense = ON`, `Fish-Eye Effect = OFF`.
- Enemy Upscaling damage bugs (Djinn, rat swarms) -> Toggle `Enemy Upscaling = OFF` for those fights only.

## Open Tasks & Missing Items

- Apply settings in `v 5.01b`, lock in final difficulty (`BLOOD AND BROKEN BONES!` vs. `DEATH MARCH!`), and choose individual Accessibility toggles vs. full `Bard's Ballad` preset.
- `[MISSING: TCL 55R655 per-input Game Mode picture tweaks (Local Dimming, Color Temp, Gamma, DTM)]`
- `[MISSING: LANGUAGE submenu preferences, INSTALLED content list, and stick sensitivity/deadzone preferences]`
