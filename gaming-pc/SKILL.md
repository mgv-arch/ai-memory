---

## name: bazzite-fe-gba-4k-hdr
description: Use ONLY when explicitly invoked with /bazzite-fe-gba-4k-hdr or when the user is working specifically on the Bazzite 4K HDR RetroArch/Gamescope GBA setup (Fire Emblem: The Sacred Stones Reforged) or FEBuilderGBA hybrid modding for FE4-FE8. Do not activate for unrelated topics.

# Bazzite 4K HDR GBA & Fire Emblem Modding — Ground Truth

* **Last Updated:** 2026-12-11

## Hard Constraints [LOCKED]

* **Visual Target:** Native 4K (`3840x2160`) HDR10 at locked 60 FPS, zero highlight clipping, pitch-black letterbox bars for Mini-LED local dimming. No bloom/haze lifting black bars; no CRT scanlines or LCD dot-matrix grids (`crt-sony-megatron`, `lcd3x`, `bsnes-gamma-ramp`, `bloom`, `magicbloom` all rejected).
* **Upscaler Locked:** Standalone `mmpx-ex.slangp` (`Shader Passes: 1`, `Nearest`, `2x`).
* **HDR Headroom:** Keep KDE Desktop Brightness Slider at `100%` during HDR gaming; match RetroArch Peak Luminance to KDE/Gamescope `uMaxLum` (`940`) and Paper White to `200`–`250`.
* **Gamescope Native 4K:** Always pass both `-w 3840 -h 2160` and `-W 3840 -H 2160` so UI and shaders render natively at 4K (not 720p/800p upscaled).
* **Modding Stability (Option 1 Only):** Edit *Sacred Stones Reforged* strictly via **FEBuilderGBA data tables & assets** (weapons, icons, stats, skills from Reforged's existing pool, boss drops). Never stack secondary `.ups`/`.bps` or engine-level ASM patches (e.g., separate `SkillSystem` Combat Arts or map UI hooks) onto Reforged. Always duplicate the ROM before editing.
* **No GBA Red Aggro Lines:** Three Houses-style blinking enemy-to-ally threat lines are out of scope on GBA due to OAM/ASM limits; use Reforged's built-in Map Danger Zone (`Select`).
* **Project Separation:** Keep active GBA play/modding separate from the backlogged Godot remake (`fe-reforged-godot`).
* **Controls:** Couch Xbox Series X gamepad with Xbox layout (`A` = OK/Confirm, `B` = Back/Cancel in both menus and in-game).

## Verified Environment, Specs & Configs

* **Host / OS:** `davidz@davidzbox` (`/var/home/davidz`), Bazzite OS (KDE Plasma, Wayland), all-AMD mini PC `[verified: 2026-12-11]`
* **GPU:** `AMD Radeon RX 9060 XT LP (RADV GFX1200)` `[verified: 2026-12-11]`
* **Display:** TCL 55R655 (55" 4K Mini-LED HDR10; Game Mode `ON`, Dark/Normal HDR, TV Brightness `Brighter`, Local Contrast `High`, 120Hz capable, run at `-r 60` for GBA) `[verified: 2026-12-11]`
* **Audio & Input:** 7.1 Samsung Soundbar via HDMI; Xbox Series X wireless controller `[verified: 2026-12-11]`
* **KDE HDR Calibration:** `uMaxLum: 940` (`940 cd/m²` saved; `974 cd/m²` also tested), `uRefLum: 200` (`200 cd/m²` paper white), `Assume Windows HDR applications are calibrated for this screen` = `Checked` `[verified: 2026-12-11]`
* **Gamescope:** `3.17.0-ogc1+` (`gcc 16.2.1`); swapchain `VK_FORMAT_A2B10G10R10_UNORM_PACK32`, `VK_COLOR_SPACE_HDR10_ST2084_EXT`, `minImageCount: 2`, `16.67ms` cycle `[verified: 2026-12-11]`
* **RetroArch & Core:** Flatpak `org.libretro.RetroArch` `1.22.2`; core `mGBA (0.11-199-0756cfb)` at `/home/davidz/.var/app/org.libretro.RetroArch/config/retroarch/cores/mgba_libretro.so` `[verified: 2026-12-11]`
* **RetroArch Config (`~/.var/app/org.libretro.RetroArch/config/retroarch/retroarch.cfg`):**
* `video_shader_dir = "~/.var/app/org.libretro.RetroArch/config/retroarch/shaders"` `[verified: 2026-12-11]`
* **Drivers:** Video = `vulkan`, Audio = `pipewire` (fallback `pulse`), Controller = `sdl2`, Input = `x`, Menu = `ozone` `[verified: 2026-12-11]`
* **HDR (`Settings -> Video -> HDR`):** Enable HDR = `ON`, Peak Luminance = `940.0x`, Paper White = `200.0x`–`250.0x`, Contrast = `5.00x`, Expand Gamut = `ON` (`OFF` if grass clips neon) `[verified: 2026-12-11]`
* **Latency & Sync:** `Max Swapchain Images = 2`, `Run-Ahead = Second Instance Mode` (`1` frame), `Automatic Frame Delay = OFF`, `Frame Delay = OFF`, `Audio Latency = 64 ms`, `Game Mode = OFF`; `Settings -> Video -> Synchronization`: V-Sync `ON` (or `Sync to Exact Content Framerate` `ON` if VRR active) `[verified: 2026-12-11]`
* **Shader & Core:** `shaders_slang/edge-smoothing/scalenx/mmpx-ex.slangp` (`Shader Passes: 1`, `Nearest`, `2x`); mGBA `Color Correction = Auto` (or `GBA`) `[verified: 2026-12-11]`
* **UI & Controls:** `Menu Swap OK and Cancel Buttons = ON`; Port 1 Core Remap swaps GBA `A`/`B` to match Xbox `A`/`B`; `Menu Screensaver Timeout = OFF (0s)`, `Suspend Screensaver = ON` `[verified: 2026-12-11]`


* **ROM & BIOS Paths:**
* ROM: `/home/davidz/Games/emulation/Fire Emblem - the Sacred Stones (patched).GBA` `[verified: 2026-12-11]`
* Flatpak FS Override: `flatpak override --user --filesystem="/home/davidz/Games/emulation:ro" org.libretro.RetroArch` `[verified: 2026-12-11]`
* BIOS dir: `/home/davidz/.var/app/org.libretro.RetroArch/config/retroarch/system` (`gba_bios.bin` MD5 `a860e8c0b6d573d191e4ec7db1b1e4f6` missing; optional, mGBA HLE BIOS works identically) `[verified: 2026-12-11]`


* **One-Click Launcher & Shortcuts:**
* Script: `~/.local/bin/play-fe-sacred-stones.sh` (executable) `[verified: 2026-12-11]`
* Desktop Entries: `~/.local/share/applications/fe-sacred-stones-4k-hdr.desktop` and `~/Desktop/Fire Emblem - The Sacred Stones.desktop` `[verified: 2026-12-11]`
* Launch Command (wrapped in `kde-inhibit --power --screenSaver`, fallback `systemd-inhibit --what=idle:sleep`):
`gamescope -w 3840 -h 2160 -W 3840 -H 2160 -r 60 --hdr-enabled --fullscreen -- flatpak run org.libretro.RetroArch -L "$CORE" "$ROM"` `[verified: 2026-12-11]`


* **Backlog Godot Project:** `/var/home/davidz/projects/fe-reforged-godot` (6 unified portraits finalized: `seth`, `eirika`, `franz`, `gilliam`, `breguet`, `ephraim` in `768x768` painted & `178x222` hi-bit) `[verified: 2026-12-11]`

## Resolved Issues (Working Fixes Only)

* **Blurry 720p/800p RetroArch UI in Gamescope** -> Passed both `-w 3840 -h 2160` and `-W 3840 -H 2160` (and Steam Properties `Native`/`3840x2160` if launched in Game Mode).
* **HDR capped at `644` nits & clipped yellow skin / neon grass** -> Calibrated KDE HDR to `940 cd/m²` peak / `200 cd/m²` paper white, enabled mGBA `Color Correction = Auto`/`GBA`, matched RetroArch HDR Peak `940.0x` / Paper White `200.0x`–`250.0x`.
* **Automatic screen dimming during controller-only play (`uMaxLum: 940 -> 728`, `uRefLum: 200 -> 155`)** -> Wrapped launcher in `kde-inhibit --power --screenSaver` and disabled RetroArch `Menu Screensaver Timeout`.
* **`Failed to apply shader preset: retroarch.slangp` (passes reset to `0`)** -> Copied bundled Flatpak shaders from `/app/share/libretro/shaders` to `~/.var/app/org.libretro.RetroArch/config/retroarch/shaders` and updated `video_shader_dir` in `retroarch.cfg`.
* **Bloom washing out Mini-LED black bars** -> Removed bloom; locked standalone `mmpx-ex.slangp`.
* **Backwards Xbox `A`/`B` controls & accidental `rgui` menu selection** -> Set `Menu Swap OK and Cancel Buttons = ON`, saved Core Remap swapping GBA `A`/`B`, and set Menu Driver to `ozone`.
* **Audio driver set to `sdl2**` -> Switched `Settings -> Drivers -> Audio` to `pipewire` (fallback `pulse`).

## Open Tasks & Active State

* **Active Task — Step-by-Step FEBuilderGBA Option 1 Hybrid Mod on *Sacred Stones Reforged*:**
1. Backup ROM: `cp "$HOME/Games/emulation/Fire Emblem - the Sacred Stones (patched).GBA" "$HOME/Games/emulation/Fire Emblem - Sacred Stones Reforged (Custom).gba"`.
2. Open `(Custom).gba` in **FEBuilderGBA** (Windows native preferred, or Bazzite Bottles with Wine 10/11+).
3. Inspect **Iron Sword** in `Item Editor` to confirm whether Reforged infinite durability is per-item `Unbreakable` flag (safe to restore durability selectively) or global ASM patch (test carefully before reverting).
4. Add **Rarity Weapons** (e.g., `Sieglinde Proto`; colored `16x16` rarity borders; tight stat bonuses: Rare `+1 Mt/+5 Hit/+1 stat`, Epic `+2 Mt/+10 Crit/+2 stat` `25` uses, Legendary unique skill + `+2/+3` stats `20–25` uses) and **Combat Art Weapons** (`Knightkneeler`: `+5 Mt`, Cav effective, `14–16` Wt, `6` uses; `Sunder`: high Mt + `+20` Crit, 1-range, `-10` Avoid/high Wt, `5` uses; `Thunder`: 1–2 range magic, `6–8` uses).
5. Distribute custom gear via Boss/Commander drops, chests, and District Armories; balance around Reforged `Hard`/`Lunatic` (optionally `+5–10%` generic enemy class growths or `+2` boss HP/Def/Res for Ch. 5+).
6. Update `ROM=` in `~/.local/bin/play-fe-sacred-stones.sh` to `(Custom).gba` and test on a fresh save.


* **Future FE4–FE7 Consistency Roadmap (after FE8 Hybrid):**
* **FE6:** *The Binding Blade 'Remake' (FE6 in FE8)* — full FEBuilderGBA parity.
* **FE7:** *RE7 (FE7 in FE8)* or *FE7 OK Redux* — FEBuilderGBA weapon/art editable.
* **FE5:** *FE5AD* (WIP demo to Ch. 14x, FE8 decomp/buildfile, built-in Combat Arts) or complete SNES *Lil' Manster* on RetroArch 4K HDR.
* **FE4:** Watch *Project Baldr* (WIP); play complete SNES *Project Naga* (or LT Maker) on RetroArch 4K HDR.


* **Planned Separate Child Chat:** Path of Exile 2 4K HDR installation/tuning on Bazzite using the verified hardware/HDR/Gamescope specs above.

## Missing / Unconfirmed Items

* `[MISSING: Verification in FEBuilderGBA whether Reforged infinite durability uses per-item Unbreakable flags or a global ASM patch]`
* `[MISSING: Confirmation that RetroArch Audio driver = pipewire outputs cleanly to the Samsung 7.1 soundbar inside Flatpak (or requires pulse fallback)]`
* `[MISSING: Confirmation that Menu Driver is saved on ozone (not rgui) and standalone mmpx-ex.slangp + Color Correction = Auto/GBA is saved as mGBA Core Preset]`
* `[MISSING: Confirmation that KDE System Settings -> Power Management -> Dim automatically is disabled globally alongside kde-inhibit]`
* `[MISSING: Confirmation of TCL 55R655 VRR status in Bazzite Display Settings and whether Sync to Exact Content Framerate is ON or standard V-Sync ON]`
* `[MISSING: Confirmation of whether Xbox View/Select toggles Reforged Map Danger Zone without conflicting with RetroArch Hotkey Enable]`
* `[MISSING: Choice of FEBuilderGBA host (Windows PC vs. Bazzite Bottles) and creation of Sacred Stones Reforged (Custom).gba backup]`
