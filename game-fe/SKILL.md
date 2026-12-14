---
name: game-fe
description: Use ONLY when explicitly invoked with /game-fe or when working specifically on Fire Emblem Sacred Stones Reforged FEBuilderGBA modding, the unified Fire Emblem FE4-FE8 Reforged LT-Maker suite, or the backlogged fe-reforged-godot project. Inherits RetroArch/Gamescope 4K HDR baseline from /gaming-emulation. Do not activate for unrelated topics.
---

# Fire Emblem: Sacred Stones Reforged & FE4-FE8 LT-Maker Suite

- **Last Updated:** 2026-12-14
- **Inherits:** Hardware/A/V from `/gaming-pc`, tuning from `/gaming-optimization`, and RetroArch/mGBA 4K HDR baseline from `/gaming-emulation`.

## Hard Constraints [LOCKED]

- **FE8 Modding Stability (Option 1 Only):** Edit *Sacred Stones Reforged* strictly via **FEBuilderGBA data tables & assets** (weapons, icons, stats, existing Reforged skill pool, boss drops). Never stack secondary `.ups`/`.bps` or engine-level ASM patches (separate `SkillSystem` Combat Arts or map UI hooks) onto Reforged. Always duplicate the ROM before editing.
- **No GBA Red Aggro Lines:** Three Houses-style blinking threat lines are out of scope on GBA due to OAM/ASM limits; use Reforged's built-in Map Danger Zone (`Select`).
- **Unified FE4-FE8 Architecture (LT-Maker):** Build ONE reusable **Reforged Core** in modern **Lex Talionis (`LT-Maker`)** (Python 3.11 + `pygame-ce` + `.ltproj`, starting from `default.ltproj` FE8 Ch. 1-6) and load FE4-FE8 as modular data packs via Python extractors. Never build 4 separate GBA ARM-assembly forks.
- **Host & Project Separation:** Keep active GBA modding separate from backlogged Godot (`/var/home/davidz/projects/fe-reforged-godot`). Run `LT-Maker` inside `lt-fe-dev` Distrobox; never store `.ltproj` in OneDrive/cloud folders.
- **Zero-ACU AI Council (LT-Maker):** Strictly ban ACU-billed autonomous agents and parallel multi-model voting. Use 4-tier escalation: Tier 0 DeepWiki ($0) -> Tier 1 VS Code Agent + GitHub Copilot ($0) -> Tier 2 Gemini AI Pro ($0) -> Tier 3 OpenRouter ($50 credit, Claude only after 2 failed retries). Keep a 1-page `ARCHITECTURE.md`, use Python batch scripts for bulk JSON edits, and Git tag + `.tar.zst` snapshots before major refactors.

## Track A: FE8 Sacred Stones Reforged (Active GBA Play & FEBuilderGBA) [verified: 2026-12-11]

- **ROM Path:** `/home/davidz/Games/emulation/Fire Emblem - the Sacred Stones (patched).GBA`
- **One-Click Launcher & Shortcuts:** `~/.local/bin/play-fe-sacred-stones.sh`, `~/.local/share/applications/fe-sacred-stones-4k-hdr.desktop`, `~/Desktop/Fire Emblem - The Sacred Stones.desktop`.
- **Launch Command:** Wrapped in `kde-inhibit --power --screenSaver` (fallback `systemd-inhibit --what=idle:sleep`): `gamescope -w 3840 -h 2160 -W 3840 -H 2160 -r 60 --hdr-enabled --fullscreen -- flatpak run org.libretro.RetroArch -L "$CORE" "$ROM"`.
- **Option 1 Hybrid Mod Plan:**
  1. Backup ROM to `Fire Emblem - Sacred Stones Reforged (Custom).gba` and open in FEBuilderGBA (Windows PC preferred, or Bazzite Bottles with Wine 10/11+).
  2. Inspect Iron Sword in `Item Editor` to confirm whether Reforged infinite durability uses per-item `Unbreakable` flags (safe selective durability restore) or a global ASM patch.
  3. Add **Rarity Weapons** (`Sieglinde Proto`, colored `16x16` rarity borders; Rare `+1 Mt/+5 Hit/+1 stat`, Epic `+2 Mt/+10 Crit/+2 stat` `25` uses, Legendary unique skill + `+2/+3` stats `20-25` uses) and **Combat Art Weapons** (`Knightkneeler` `+5 Mt`, Cav-eff, `14-16` Wt, `6` uses; `Sunder` high Mt + `+20` Crit, 1-range, `-10` Avoid, `5` uses; `Thunder` 1-2 range magic, `6-8` uses).
  4. Distribute via Boss/Commander drops, chests, and District Armories balanced for Hard/Lunatic; update `ROM=` in `play-fe-sacred-stones.sh` and test on a fresh save.
- **Backlog Godot Project:** `/var/home/davidz/projects/fe-reforged-godot` (6 finalized portraits: `seth`, `eirika`, `franz`, `gilliam`, `breguet`, `ephraim` in `768x768` painted & `178x222` hi-bit).

## Track B: Unified FE4-FE8 Reforged Suite (LT-Maker) [verified: 2026-12-11]

- **Engine Repo:** `https://gitlab.com/rainlash/lt-maker.git` (Python 3.11, `pygame-ce`, `run_editor.py` / `run_engine.py`, ships `default.ltproj` FE8 Ch. 1-6; key paths: `app/engine/skill_components/`, `app/engine/roam/`, `.ltproj/game_data/`, `.ltproj/resources/`).
- **Data & Asset Sources:** `Klokinator/FE-Repo`, `ulti-mage/FireEmblem4`, *Project Naga* script, `Enjin2004/Project-Baldr` (reference only).
- **Planned Distrobox (`lt-fe-dev`):** `distrobox create --name lt-fe-dev --image registry.fedoraproject.org/fedora:41` -> `sudo dnf install -y git python3.11 python3.11-devel python3.11-pip SDL2 SDL2_image SDL2_mixer SDL2_ttf qt5-qtbase-gui`; path `~/projects/fe-reforged-lt/lt-maker` (`.venv`).
- **4K Integer Scaling & Gamepad Spec:** `gamescope -W 3840 -H 2160 -S integer -F nearest -- ...`; D-Pad/L-Stick cursor/roam, `A`/`B` Confirm/Cancel, `X` Unit Info (`C`), `Y` End Turn/Quick Menu, `LB`/`RB` Cycle Units (`L`/`R`), `RT` Hold Fast-Forward (`S`), `LT` Tap Turnwheel/Rewind, R-Stick+RT mouse fallback.
- **Parallel Playable FE4-FE8 Lineup (Play Now):**
  - **FE4:** *Native FE4 PC Port 1.0* (*Project Naga*) or *Jugdral Saga* v1.18 (Proton/Lutris), SNES *Project Naga* on RetroArch; Axelloid's *FE IV-V: The Holy War* is a legacy Python 3.7 hiatus demo (asset salvage only).
  - **FE5:** SNES *Lil' Manster* on RetroArch or WIP *FE5AD* (FE8 engine, Ch. 14x, Combat Arts).
  - **FE6:** *Project Ember* (stable overhaul) or *FE6 in FE8* (FEBuilderGBA parity).
  - **FE7:** *RE7 (FE7 in FE8)*, *FE7 Legacy*, or *The Lightning Hack*.
  - **FE8:** *Sacred Stones Reforged* (gold standard).
- **Roadmap (Phase 0 -> 3):** Phase 0: `lt-fe-dev` Distrobox + `snapshot.sh` + 1-page `ARCHITECTURE.md` + Axelloid asset audit -> Phase 1: `reforged_core.ltproj` (`StackCounterComponent`, Free-Roam District, PNG CG macros, `FE-Repo` importer) -> Phase 2: FE4 Holy War extractor & Gen 2 inheritance -> Phase 3: FE8 Ch. 7+, FE6/FE7 GBA extractor, FE5 Fatigue/Capture/Dismount. Exported plan: `fe4-fe8-reforged-ltmaker-bazzite-plan.md`.

## Missing / Unconfirmed Items

- `[MISSING: FEBuilderGBA verification of Reforged infinite durability (per-item Unbreakable flag vs. global ASM) and Windows vs. Bottles host choice]`
- `[MISSING: Live test of lt-fe-dev Distrobox, local Git root for reforged_core.ltproj, snapshot.sh, and ARCHITECTURE.md]`
- `[MISSING: Asset audit of Axelloid's legacy FE IV-V demo and concrete StackCounterComponent skill spec]`
