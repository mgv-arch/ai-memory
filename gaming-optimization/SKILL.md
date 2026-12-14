---
name: gaming-optimization
description: Use ONLY when explicitly invoked with /gaming-optimization or when working specifically on The Witcher 3: Wild Hunt — Remastered (v5.01b) settings for couch gamepad gameplay on a TCL 55R655 TV and Samsung HW-Q800A soundbar. Do not activate for unrelated topics.
---

# The Witcher 3: Wild Hunt — Remastered (v5.01b) Couch Optimization — Ground Truth

  * **Last Updated:** 2026-12-14

## Hard Constraints [LOCKED]

  * Target game build: *The Witcher 3: Wild Hunt — Remastered* `v 5.01b`.
  * Target hardware/playstyle: Couch gameplay with Xbox Series X controller, **TCL 55R655** (55-inch Mini-LED QLED) TV, and **Samsung HW-Q800A** soundbar (3.1.2ch + `PS-WA85B` sub, wired `PC -> TV HDMI 2.1 -> eARC -> HW-Q800A`, 8ch/7.1 LPCM).
  * Frame-rate lock: Prioritize buttery-smooth **60 FPS** (`Performance Mode` mandatory; do not use 30 FPS Ray Tracing mode).
  * Visual clarity rule: Disable all artificial camera/blur filters (`Motion Blur`, `Blur`, `Depth of Field`, `Chromatic Aberration`, `Vignetting`, `Camera Lens Effects`), while retaining Patch 5.01 atmospheric lighting (`Bloom` and `Light Shafts` `ON`).
  * Gameplay philosophy: Developer-intended next-gen Remastered authenticity balanced with smooth, low-friction couch quality of life.
  * UI/TV readability rule: Use `LARGE` HUD/subtitles for couch viewing, minimize exploration clutter via Dynamic HUD, and dial back HUD opacity to prevent dark-room Mini-LED blooming.

## Verified Environment, Specs & Configs

  * **Build & Menus**
    * Game version: `The Witcher 3: Wild Hunt — Remastered v 5.01b` `[verified: 2026-12-11]`
    * Settings menu categories: `SOUND`, `CONTROLS`, `CONTROLLER SCHEME`, `GAMEPLAY`, `DISPLAY`, `LANGUAGE`, `ACCESSIBILITY`, `INSTALLED`, `BACK` `[verified: 2026-12-11]`
    * Fresh Start difficulties: `JUST THE STORY!`, `STORY AND SWORD!`, `BLOOD AND BROKEN BONES!` (highlighted; caption: `"You're a Seasoned, Demanding Gamer"`), `DEATH MARCH!` `[verified: 2026-12-11]`
  * **Hardware & System Pipeline (TCL 55R655 + Samsung HW-Q800A)**
    * TV panel: `TCL 55R655` (55-inch Mini-LED QLED, ~`1,300` nits peak brightness) `[verified: 2026-12-11]`
    * Wiring: `PC (HDMI 2.1) -> TCL 55R655 HDMI port 1 or 2 (4K @ 120Hz + VRR) -> TV eARC -> Samsung HW-Q800A HDMI TO TV (eARC/ARC)` `[verified: 2026-12-14]`
    * System video flags: `VRR = ON`, `ALLM = ON` (auto-triggers TV Game Mode) `[verified: 2026-12-11]`
    * System audio output: `7.1 / 8ch Uncompressed LPCM` over eARC (HW-Q800A `LPCM 8Ch` supported; avoid spatial formats such as Dolby Atmos that muffle dialogue; use Q800A `CENTER LEVEL` / `AVA` if extra vocal lift is needed) `[verified: 2026-12-14]`
  * **SOUND**
    * `Dynamic Range`: `Home Theater` `[verified: 2026-12-11]`
    * `Master Volume`: `100`; `Dialogue Volume`: `100`; `Music Volume`: `75` (acceptable range `75–80`) `[verified: 2026-12-11]`
  * **CONTROLS & CONTROLLER SCHEME**
    * `Movement Response`: `Alternative`; `Controller Vibration`: `ON`; `Hold to Sprint`: `OFF` (stick-click to sprint); `Quick Sign Casting`: `ON` (hold `RT` + `A`/`B`/`X`/`Y`) `[verified: 2026-12-11]`
  * **GAMEPLAY & DIFFICULTY**
    * Recommended difficulty: `BLOOD AND BROKEN BONES!` (authentic Bestiary/Sign/alchemy balance without one-hit-kill tedium); strict survival alternative: `DEATH MARCH!` (meditation does not heal) `[verified: 2026-12-11]`
    * `Auto-Apply Oils` / `Automatically Apply Blade Oils`: `ON`; `Grouped Nearby Loot`: `ON`; `Enemy Upscaling`: `ON` (temporarily set `OFF` for known bugged encounters: Djinn, rat swarms) `[verified: 2026-12-11]`
  * **DISPLAY & POST-PROCESSING**
    * `Graphics/Performance Mode`: `Performance Mode` (`60 FPS`, VRR-assisted) `[verified: 2026-12-11]`
    * `HDR Peak Brightness`: `1300` (nits); `HDR Paper White`: `250–300` `[verified: 2026-12-11]`
    * `Light Shafts`: `ON` (Patch 5.01 volumetric god rays; negligible FPS cost); `Bloom`: `ON` (clean with local dimming) `[verified: 2026-12-11]`
    * `Motion Blur`: `OFF`; `Blur`: `OFF`; `Depth of Field`: `OFF`; `Chromatic Aberration`: `OFF`; `Vignetting`: `OFF`; `Camera Lens Effects`: `OFF` `[verified: 2026-12-11]`
    * `Exploration Camera`: `Close`; `Combat Camera`: `Close` `[verified: 2026-12-11]`
  * **INTERFACE / HUD**
    * `Hide Minimap During Exploration`: `ON`; `Hide Objectives During Exploration`: `ON` (reappear via Witcher Senses) `[verified: 2026-12-11]`
    * `Action Log`: `OFF`; `Control Hints`: `OFF`; `Show Herbs on Minimap`: `OFF`; `Show Undiscovered POIs on Minimap`: `OFF`; hide corpse icons on minimap `[verified: 2026-12-11]`
    * `Enemy Health Bars` / `Boss Health Bars`: `ON`; `HUD Size`: `LARGE`; `Subtitle Size`: `LARGE`; `HUD Backgrounds`: `OFF`; `HUD Opacity / HDR Brightness`: `70–80%` `[verified: 2026-12-11]`
  * **ACCESSIBILITY (v5.01b)**
    * Essential QoL toggles: `Toggle Witcher Sense = ON` (single `LT` click), `Witcher Senses Fish-Eye Effect = OFF`, `Automatically Apply Blade Oils = ON`, `Quick Corpse Looting = ON`, `Ignore Item Weight = ON`, `Unlimited Item Durability = ON` `[verified: 2026-12-11]`
    * Optional toggles: `Color-Blind Friendly Witcher Senses` (as needed), `Manual Sword Draw/Sheathing` (optional manual override) `[verified: 2026-12-11]`
    * Optional `Bard's Ballad` preset (`Settings > Accessibility`, changeable anytime): enables `Vitality Regeneration Boost` (default `<50%` Vitality threshold, `50` multiplier), `Infinite Breath = ON`, `Faster Boats = ON`, `Unlimited Boat Durability = ON`, plus `Toggle Witcher Sense`, `Ignore Item Weight`, and `Unlimited Item Durability` `[verified: 2026-12-11]`

## Resolved Issues (Working Fixes Only)

  * Muffled character dialogue on next-gen patches with HW-Q800A -> Use `7.1 / 8ch Uncompressed LPCM` over eARC (avoid Dolby Atmos spatial formats), set `Dynamic Range = Home Theater`, `Dialogue Volume = 100`, `Music Volume = 75`, and adjust HW-Q800A `CENTER LEVEL` (`+1` to `+3`) if needed.
  * Blinding UI elements and Mini-LED blooming on TCL 55R655 in dark rooms -> Set `HDR Peak Brightness = 1300`, `HDR Paper White = 250–300`, `HUD Backgrounds = OFF`, and `HUD Opacity / HDR Brightness = 70–80%`.
  * Smudgy panning, lens flare clutter, and artificial water droplets on 4K TV -> Disable `Motion Blur`, `Blur`, `Depth of Field`, `Chromatic Aberration`, `Vignetting`, and `Camera Lens Effects` while leaving `Light Shafts = ON` and `Bloom = ON`.
  * Trigger finger fatigue and motion sickness during investigations -> Enable `Toggle Witcher Sense = ON` and set `Witcher Senses Fish-Eye Effect = OFF`.
  * Heavy indoor movement and radial-menu combat interruptions on controller -> Set `Movement Response = Alternative`, `Quick Sign Casting = ON`, `Auto-Apply Oils = ON`, and `Grouped Nearby Loot` / `Quick Corpse Looting = ON`.
  * Bugged extreme damage spikes with `Enemy Upscaling = ON` (Djinn, rat swarms) -> Temporarily toggle `Enemy Upscaling = OFF` for those specific encounters.

## Open Tasks & Active State

  * Apply the verified Sound, Controls, Controller Scheme, Gameplay, Display, Interface/HUD, and Accessibility values inside `v 5.01b`.
  * Confirm Fresh Start difficulty (`BLOOD AND BROKEN BONES!` currently highlighted) and begin playthrough.
  * Decide whether to keep only individual Accessibility QoL toggles or enable the full `Bard's Ballad` preset.
  * Visually dial in exact `HDR Paper White` (`250–300`) and `HUD Opacity` (`70–80%`) in dark-room lighting on the TCL 55R655.

## Missing / Unconfirmed Items

  * `[MISSING: TCL 55R655 on-TV Game Mode picture settings (Local Dimming, Color Temperature, Gamma, Dynamic Tone Mapping)]`
  * `[MISSING: Final decision on individual Accessibility QoL toggles vs full Bard's Ballad preset]`
  * `[MISSING: Final difficulty lock-in (BLOOD AND BROKEN BONES! vs DEATH MARCH!)]`
  * `[MISSING: LANGUAGE submenu preferences and INSTALLED content list]`
  * `[MISSING: Controller stick sensitivity and deadzone preferences]`
