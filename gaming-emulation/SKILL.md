---
name: gaming-emulation
description: Use ONLY when explicitly invoked with /gaming-emulation or when setting up, optimizing, or playing console emulators (Nintendo NES/SNES/GB/GBC/GBA/N64/GameCube/Wii/Wii U/DS/3DS/Switch/Switch 2; Sony PS1/PS2/PS3/PS4/PS5/PSP/PS Vita) or Android mobile games (Waydroid) on Bazzite OS with 4K HDR couch gamepad ergonomics. Inherits rig and stealth tuning from /gaming-pc and /gaming-optimization. Do not activate for unrelated topics.
---

# Universal Console & Android Emulation Playbook (Bazzite OS)

- **Last Updated:** 2026-12-14
- **Inherits:** Hardware/A/V from `/gaming-pc` and 4K/60+ FPS stealth acoustic/thermal/clarity rules from `/gaming-optimization`. Per-title modding/dev projects (e.g. Fire Emblem FEBuilderGBA & LT-Maker) live in `/game-fe`.

## Hard Emulation Standards [LOCKED]

- **Same Stealth 4K Couch Bar as Native PC:** Target crisp **4K (`3840x2160`)**, locked **60 FPS** (or verified 60 FPS patches on 30 FPS classics), whisper-quiet `100W` LACT acoustics, `kde-inhibit --power --screenSaver`, and 100% mouse-free Xbox Series X / AL-N35 couch gamepad operation.
- **2D Pixel-Art Visual Lock:** Pitch-black letterbox bars for TCL 55R655 Mini-LED local dimming. Use clean Vulkan pixel reconstruction (`mmpx-ex.slangp`). Strictly NO bloom/haze lifting black bars and NO CRT scanline or LCD dot-matrix grids (`crt-sony-megatron`, `lcd3x`, `bsnes-gamma-ramp`, `bloom`, `magicbloom` rejected).
- **3D Console Visual Lock:** Vulkan backend, native **4K internal resolution scaling** (`4x-6x` as appropriate), **`16x` Anisotropic Filtering**, clean aspect/widescreen patches where HUD-safe, async/pre-compiled shader caching to eliminate traversal stutter.
- **Unified Couch Controls Everywhere:** Standardize Xbox `A` = Confirm and `B` = Cancel across all emulator menus and remaps. For Android / touch-first mobile games, map touch controls to Xbox/AL-N35 inputs (or use native controller support) so couch play requires zero keyboard/mouse.
- **Bazzite Immutability:** Install console emulators via Flatpak (preferred) or AppImage/Distrobox; run Android games via **Waydroid** on KDE Wayland (native Linux kernel container, zero VM overhead). Never clutter host `rpm-ostree`.

## Multi-Platform Emulator Matrix (Bazzite / AMD RADV Vulkan)

| Platform Family | Recommended Bazzite Emulator / Core | Target 4K / Tuning Standard | Status on `davidzbox` |
| :--- | :--- | :--- | :--- |
| **NES / SNES / GB / GBC / GBA** | Flatpak **RetroArch** (`Mesen`, `bsnes`, `mGBA`) | Native 4K Gamescope HDR10, `mmpx-ex.slangp`, Run-Ahead 1f | **Verified (GBA/mGBA)** |
| **Nintendo 64** | **RMG** (Simple64/Mupen64Plus-Next Parallel-RDP) | Vulkan, 4K internal res, widescreen/60 FPS patches selectively | Planned |
| **GameCube / Wii** | **Dolphin** (Flatpak) | Vulkan, 4K (6x IR), `16x` AF, Hybrid Ubershaders + pre-compile | Planned |
| **Wii U** | **Cemu** (Flatpak/AppImage) | Vulkan, async shader compile, 4K + 60 FPS graphic packs | Planned |
| **Nintendo DS / 3DS** | **melonDS** / **Azahar** (Citra successor, Flatpak) | Vulkan, 4K IR, single-screen or side-by-side couch layout + R-Stick stylus | Planned |
| **Nintendo Switch** | **Ryujinx** (active fork) / **Eden** | Vulkan, 2x-3x (4K) docked scale, `16x` AF, 60 FPS mods where stable | Planned |
| **PlayStation 1** | **DuckStation** (Flatpak) | Vulkan, 4K (9x-16x IR), PGXP geometry correction, `16x` AF | Planned |
| **PlayStation 2** | **PCSX2** (Flatpak Qt) | Vulkan, 4K (6x IR), `16x` AF, widescreen + 60 FPS patches | Planned |
| **PlayStation 3** | **RPCS3** (Flatpak) | Vulkan, Ryzen 9 8945HX 16C/32T + SPU LLVM, 4K res scale (300%) | Planned |
| **PSP / PS Vita** | **PPSSPP** / **Vita3K** (Flatpak) | Vulkan, 4K (8x-10x IR for PSP; 4x for Vita), `16x` AF | Planned |
| **PlayStation 4** | **shadPS4** (Linux build, selective titles) | Vulkan, early/per-title compatibility check required | Early / Selective |
| **Android / Mobile Games** | **Waydroid** (Bazzite native Wayland container) | Direct AMD Mesa Vulkan passthrough, `libhoudini`/`libndk` ARM bridge, gamepad / touch-mapper profile | Planned |
| **Switch 2 / PS5** | *None (Not yet viable as of Dec 2026)* | Watchlist only (`status=watchlist`, `target_runner=wait_emulator` in `/gaming-watchlist`) | Watchlist Only |

## Verified Golden Baseline: RetroArch 4K HDR (GBA / mGBA) [verified: 2026-12-11]

- **Package & Core:** Flatpak `org.libretro.RetroArch 1.22.2`; core `mGBA (0.11-199-0756cfb)` at `/home/davidz/.var/app/org.libretro.RetroArch/config/retroarch/cores/mgba_libretro.so`.
- **Flatpak Access:** `flatpak override --user --filesystem="/home/davidz/Games/emulation:ro" org.libretro.RetroArch`.
- **BIOS Dir:** `/home/davidz/.var/app/org.libretro.RetroArch/config/retroarch/system` (`gba_bios.bin` MD5 `a860e8c0b6d573d191e4ec7db1b1e4f6` optional; mGBA HLE BIOS works identically).
- **Config (`~/.var/app/org.libretro.RetroArch/config/retroarch/retroarch.cfg`):**
  - `video_shader_dir = "~/.var/app/org.libretro.RetroArch/config/retroarch/shaders"` (copy `/app/share/libretro/shaders` here to fix `Failed to apply shader preset: retroarch.slangp`).
  - Drivers: Video `vulkan`, Audio `pipewire` (fallback `pulse`), Controller `sdl2`, Input `x`, Menu `ozone`.
  - HDR: Enable HDR `ON`, Peak Luminance `940.0x`, Paper White `200.0x-250.0x`, Contrast `5.00x`, Expand Gamut `ON` (`OFF` if greens clip neon).
  - Latency & Sync: `Max Swapchain Images = 2`, `Run-Ahead = Second Instance Mode` (`1` frame), `Automatic Frame Delay = OFF`, `Frame Delay = OFF`, `Audio Latency = 64 ms`, `Game Mode = OFF`, V-Sync `ON` (or `Sync to Exact Content Framerate = ON` with VRR).
  - Shader & Core: `shaders_slang/edge-smoothing/scalenx/mmpx-ex.slangp` (`1` pass, `Nearest`, `2x`); mGBA `Color Correction = Auto` (or `GBA`).
  - Controls & Idle: `Menu Swap OK and Cancel Buttons = ON`, Core Remap swapping GBA `A`/`B` to match Xbox `A`/`B`, `Menu Screensaver Timeout = OFF (0s)`, `Suspend Screensaver = ON`.
- **Gamescope 4K Native Rule:** Always pass both `-w 3840 -h 2160` and `-W 3840 -H 2160 -r 60 --hdr-enabled --fullscreen` wrapped in `kde-inhibit --power --screenSaver` (swapchain `A2B10G10R10`, `HDR10_ST2084`, `16.67ms`) so RetroArch UI and shaders render natively at 4K.

## Missing / Unconfirmed Items

- `[MISSING: Confirmation that Flatpak RetroArch Audio = pipewire outputs cleanly to HW-Q800A over eARC (or needs pulse fallback) and ozone + mmpx-ex Core Preset saved]`
- `[MISSING: Verified per-emulator install paths and configs for Dolphin, PCSX2, RPCS3, DuckStation, Cemu, Azahar, Switch, and Waydroid (add only once installed & tested)]`
