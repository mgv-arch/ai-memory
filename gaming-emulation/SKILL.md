---
name: gaming-emulation
description: Use ONLY when explicitly invoked with /gaming-emulation or when working specifically on RetroArch/Gamescope 4K HDR GBA emulation (Fire Emblem: The Sacred Stones Reforged), FEBuilderGBA hybrid modding, or the unified Fire Emblem FE4–FE8 Reforged LT-Maker suite on Bazzite OS. Do not activate for unrelated topics.
---

# Emulation, RetroArch 4K HDR & Fire Emblem FE4–FE8 Modding — Ground Truth
- **Last Updated:** 2026-12-14
- **Rig Baseline:** Inherits hardware, Bazzite OS, TCL 55R655 HDR, and audio/controller pipeline from `/gaming-pc`.

## Hard Constraints [LOCKED]
- **RetroArch 4K HDR Visual Target:** Native 4K (`3840x2160`) HDR10 at locked 60 FPS, pitch-black letterbox bars for Mini-LED local dimming. Strictly NO bloom/haze lifting black bars and NO CRT/LCD scanline grids (`crt-sony-megatron`, `lcd3x`, `bsnes-gamma-ramp`, `bloom`, `magicbloom` rejected).
- **GBA Upscaler Locked:** Standalone `mmpx-ex.slangp` (`Shader Passes: 1`, `Nearest`, `2x`). Always pass both `-w 3840 -h 2160` and `-W 3840 -H 2160` to Gamescope so UI and shaders render natively at 4K. Keep KDE Desktop Brightness at `100%` (`Peak 940.0x`, `Paper White 200–250`).
- **FE8 Modding Stability (Option 1 Only):** Edit *Sacred Stones Reforged* strictly via **FEBuilderGBA data tables & assets** (weapons, icons, stats, skills from Reforged's existing pool, boss drops). Never stack secondary `.ups`/`.bps` or ASM `SkillSystem` patches onto Reforged. Always duplicate the ROM before editing. No GBA red aggro lines (use Reforged Map Danger Zone via `Select`).
- **Unified FE4–FE8 Architecture (LT-Maker):** Build ONE reusable **Reforged Core** in modern **Lex Talionis (`LT-Maker`)** (Python 3.11 + `pygame-ce` + `.ltproj`, starting from `default.ltproj` FE8 Ch. 1–6) and load FE4–FE8 as modular data packs via Python extractors. Never build 4 separate GBA ARM-assembly forks.
- **Host & Project Hygiene:** Keep Bazzite host untouched (`LT-Maker` runs in `lt-fe-dev` Distrobox; never store `.ltproj` in cloud/OneDrive folders). Keep GBA play/modding separate from the backlogged Godot project (`/var/home/davidz/projects/fe-reforged-godot`).
- **Zero-ACU AI Council (LT-Maker):** Ban ACU-billed cloud agents and parallel model voting. Use 4-tier escalation (DeepWiki -> VS Code Copilot -> Gemini AI Pro -> $50 OpenRouter Claude only after 2 retries), 1-page `ARCHITECTURE.md`, Python batch scripts for bulk JSON edits, and Git + `.tar.zst` snapshots before major refactors.
- **Controls:** Couch Xbox/AL-N35 gamepad (`A` = Confirm, `B` = Cancel in both RetroArch menus and in-game).

## Track A: RetroArch 4K HDR GBA (*Sacred Stones Reforged*) & FEBuilderGBA [verified: 2026-12-11]
- **RetroArch & Core:** Flatpak `org.libretro.RetroArch 1.22.2`; core `mGBA (0.11-199-0756cfb)` at `/home/davidz/.var/app/org.libretro.RetroArch/config/retroarch/cores/mgba_libretro.so`.
- **Config (`~/.var/app/org.libretro.RetroArch/config/retroarch/retroarch.cfg`):**
  - `video_shader_dir = "~/.var/app/org.libretro.RetroArch/config/retroarch/shaders"`
  - Drivers: Video `vulkan`, Audio `pipewire` (fallback `pulse`), Controller `sdl2`, Input `x`, Menu `ozone`.
  - HDR: Enable HDR `ON`, Peak Luminance `940.0x`, Paper White `200.0x–250.0x`, Contrast `5.00x`, Expand Gamut `ON` (`OFF` if grass clips neon).
  - Latency & Sync: `Max Swapchain Images = 2`, `Run-Ahead = Second Instance Mode` (`1` frame), `Automatic Frame Delay = OFF`, `Frame Delay = OFF`, `Audio Latency = 64 ms`, `Game Mode = OFF`, V-Sync `ON` (or `Sync to Exact Content Framerate = ON` if VRR active).
  - Shader & Core: `shaders_slang/edge-smoothing/scalenx/mmpx-ex.slangp` (`1` pass, `Nearest`, `2x`); mGBA `Color Correction = Auto` (or `GBA`).
  - UI & Controls: `Menu Swap OK and Cancel Buttons = ON`; Port 1 Core Remap swaps GBA `A`/`B` to match Xbox `A`/`B`; `Menu Screensaver Timeout = OFF (0s)`, `Suspend Screensaver = ON`.
- **ROM, BIOS & Flatpak Override:**
  - ROM: `/home/davidz/Games/emulation/Fire Emblem - the Sacred Stones (patched).GBA`
  - Override: `flatpak override --user --filesystem="/home/davidz/Games/emulation:ro" org.libretro.RetroArch`
  - BIOS dir: `/home/davidz/.var/app/org.libretro.RetroArch/config/retroarch/system` (`gba_bios.bin` MD5 `a860e8c0b6d573d191e4ec7db1b1e4f6`, optional; mGBA HLE BIOS works identically).
- **One-Click Launcher & Shortcuts:** `~/.local/bin/play-fe-sacred-stones.sh`, `~/.local/share/applications/fe-sacred-stones-4k-hdr.desktop`, `~/Desktop/Fire Emblem - The Sacred Stones.desktop`.
  - Command (wrapped in `kde-inhibit --power --screenSaver`, fallback `systemd-inhibit --what=idle:sleep`): `gamescope -w 3840 -h 2160 -W 3840 -H 2160 -r 60 --hdr-enabled --fullscreen -- flatpak run org.libretro.RetroArch -L "$CORE" "$ROM"` (swapchain `A2B10G10R10`, `HDR10_ST2084`, `16.67ms`).
- **Backlog Godot Project:** `/var/home/davidz/projects/fe-reforged-godot` (6 finalized portraits: `seth`, `eirika`, `franz`, `gilliam`, `breguet`, `ephraim` in `768x768` painted & `178x222` hi-bit).

## Track B: Unified Fire Emblem FE4–FE8 Suite (LT-Maker) [verified: 2026-12-11]
- **Primary Engine:** `https://gitlab.com/rainlash/lt-maker.git` (Python 3.11, `pygame-ce`, `run_editor.py` / `run_engine.py`, ships `default.ltproj` FE8 Ch. 1–6; key paths: `app/engine/skill_components/`, `app/engine/roam/`, `.ltproj/game_data/`, `.ltproj/resources/`).
- **Data & Asset Sources:** `Klokinator/FE-Repo`, `ulti-mage/FireEmblem4`, *Project Naga* script, `Enjin2004/Project-Baldr` (reference only).
- **Planned Distrobox (`lt-fe-dev`):** `distrobox create --name lt-fe-dev --image registry.fedoraproject.org/fedora:41` -> `sudo dnf install -y git python3.11 python3.11-devel python3.11-pip SDL2 SDL2_image SDL2_mixer SDL2_ttf qt5-qtbase-gui`; path `~/projects/fe-reforged-lt/lt-maker` (`.venv`).
- **4K Integer Scaling & Gamepad Spec:** `gamescope -W 3840 -H 2160 -S integer -F nearest -- ...`; D-Pad/L-Stick cursor/roam, `A`/`B` Confirm/Cancel, `X` Unit Info (`C`), `Y` End Turn/Quick Menu, `LB`/`RB` Cycle Units (`L`/`R`), `RT` Hold Fast-Forward (`S`), `LT` Tap Turnwheel/Rewind, R-Stick+RT mouse fallback.
- **Parallel Playable FE4–FE8 Lineup (Play Now):**
  - **FE4:** *Native FE4 PC Port 1.0* (*Project Naga*) or *Jugdral Saga* v1.18 (Proton/Lutris), SNES *Project Naga* on RetroArch 4K HDR; *FE IV–V: The Holy War* (Axelloid) is a legacy Python 3.7 hiatus demo (asset salvage only).
  - **FE5:** SNES *Lil' Manster* on RetroArch 4K HDR or WIP *FE5AD* (FE8 engine, Ch. 14x, Combat Arts).
  - **FE6:** *Project Ember* (stable overhaul) or *FE6 in FE8* (FEBuilderGBA parity).
  - **FE7:** *RE7 (FE7 in FE8)*, *FE7 Legacy*, or *The Lightning Hack*.
  - **FE8:** *Sacred Stones Reforged* (gold standard).
- **Exported Plan:** `fe4-fe8-reforged-ltmaker-bazzite-plan.md`.

## Resolved Issues (Working Fixes Only)
- Blurry 720p/800p RetroArch UI in Gamescope -> Pass both `-w 3840 -h 2160` and `-W 3840 -H 2160`.
- HDR capped at `644` nits & clipped skin/neon grass -> Calibrate KDE HDR (`940`/`200`), enable mGBA `Color Correction = Auto/GBA`, match RetroArch Peak `940.0x` / Paper White `200–250`.
- Screen dimming during controller play (`940 -> 728` nits) -> Wrap in `kde-inhibit --power --screenSaver` + disable RetroArch `Menu Screensaver Timeout`.
- `Failed to apply shader preset: retroarch.slangp` -> Copy `/app/share/libretro/shaders` to `~/.var/app/org.libretro.RetroArch/config/retroarch/shaders` and point `video_shader_dir` there.
- Bloom washing out black bars -> Removed bloom; locked standalone `mmpx-ex.slangp`.
- Backwards Xbox `A`/`B`, `rgui` menu, `sdl2` audio -> Set `Menu Swap OK and Cancel = ON`, Core Remap `A`/`B`, Menu `ozone`, Audio `pipewire` (`pulse` fallback).
- 5-game GBA ROM-hack rebuild infeasible solo+AI -> Unified on modern `LT-Maker` (`default.ltproj`) for FE4–FE8 suite.

## Open Tasks & Active State
- **Track A (FEBuilderGBA Option 1 Hybrid on FE8):**
  1. Copy ROM to `Fire Emblem - Sacred Stones Reforged (Custom).gba` and open in FEBuilderGBA (Windows native or Bazzite Bottles).
  2. Check Iron Sword in `Item Editor` (per-item `Unbreakable` flag vs. global ASM durability patch).
  3. Add Rarity Weapons (`Sieglinde Proto`, colored `16x16` borders; Rare `+1 Mt/+5 Hit/+1 stat`, Epic `+2 Mt/+10 Crit/+2 stat` `25` uses, Legendary unique skill + `+2/+3` stats `20–25` uses) and Combat Art Weapons (`Knightkneeler` `+5 Mt` Cav-eff `14–16` Wt `6` uses; `Sunder` high Mt/`+20` Crit/`-10` Avo `5` uses; `Thunder` 1–2 range `6–8` uses) via Boss drops, chests, and Armories balanced for Hard/Lunatic; point `play-fe-sacred-stones.sh` to `(Custom).gba`.
- **Track B (LT-Maker Phase 0 -> 3):** Stand up `lt-fe-dev` Distrobox + `snapshot.sh` + `ARCHITECTURE.md` -> fork `reforged_core.ltproj` (`StackCounterComponent`, Free-Roam District, PNG CG macros, `Klokinator/FE-Repo` importer) -> FE4 Holy War extractor & Gen 2 inheritance -> FE8/FE6/FE7/FE5 packs.

## Missing / Unconfirmed Items
- `[MISSING: FEBuilderGBA check on whether Reforged infinite durability is per-item Unbreakable flag or global ASM; choice of Windows vs. Bottles host]`
- `[MISSING: Confirmation of RetroArch Audio = pipewire vs. pulse fallback, ozone + mmpx-ex Core Preset saved, and Xbox View/Select Map Danger Zone hotkey conflict]`
- `[MISSING: Live test of lt-fe-dev Distrobox (Python 3.11 venv, run_editor/run_engine, Gamescope 4K/Xbox controller) and local Git root for reforged_core.ltproj]`
- `[MISSING: Asset audit of Axelloid's legacy FE IV–V demo and concrete StackCounterComponent skill spec]`
