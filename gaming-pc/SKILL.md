---
name: gaming-pc
description: Use ONLY when explicitly invoked with /gaming-pc or when working on davidzbox Minisforum all-AMD gaming PC hardware specs, Bazzite OS display/HDR/audio setup (TCL 55R655, 7.1 Samsung soundbar), controller/couch ergonomics, or 4K HDR 60+ FPS graphics expectations and RDNA 4 capability tuning (Vulkan, DX9-12, FSR, frame generation, ray tracing/GI/RTGI, shaders, shadows, lighting, AA, AF). Do not activate for unrelated topics.
---

# Gaming PC Rig, A/V Setup & Graphics Capabilities — Ground Truth
- **Last Updated:** 2026-12-14

## Hard Constraints [LOCKED]
- **Pure All-AMD Architecture:** Minisforum mini gaming PC (`davidzbox`) with all-AMD CPU + GPU on **Bazzite OS** (immutable Fedora Atomic, KDE Plasma Wayland). Never suggest NVIDIA DLSS/Reflex, macOS, or iOS workflows.
- **Zero-Hallucination Specs Rule:** Never invent unverified Minisforum model numbers, CPU/RAM/VRAM specs, or soundbar models; output `[MISSING FROM CONTEXT]` and ask.
- **4K HDR 60+ FPS Stealth Priority:** Target crisp **4K (`3840x2160`)**, **60+ FPS** (60–120 Hz VRR window), smooth frame pacing (strong 1%/0.1% lows), and quiet thermals (`100W` LACT `Gaming Stealth` envelope). Never sacrifice 60 FPS fluidity for heavy 30 FPS Ray Tracing presets.
- **Visual Clarity Over Post-Processing Smudge:** Disable artificial camera/blur filters (`Motion Blur`, `Blur`, `Depth of Field`, `Chromatic Aberration`, `Vignetting`, `Film Grain`, `Lens Dirt/Droplets`) while keeping clean atmospheric lighting (`Light Shafts`, subtle `Bloom`).
- **Bazzite Immutability & Offline First:** Prefer Flatpak, Distrobox, `.venv`, and `umu-run` over `rpm-ostree` host layering; keep game setups store-agnostic with Btrfs reflink snapshots before risky edits.

## Verified Hardware, OS & A/V Pipeline [verified: 2026-12-14]
- **Host / OS:** `davidz@davidzbox` (`/var/home/davidz`), **Minisforum** all-AMD mini gaming PC, **Bazzite OS** (KDE Plasma 6.8 Wayland), Btrfs `/var/home` (zero-copy `cp --reflink=auto` supported).
- **GPU & Drivers:** `AMD Radeon RX 9060 XT LP (RADV GFX1200)` (RDNA 4), Mesa `26.3.1`, Vulkan `1.4.363`, LACT `Gaming Stealth` `100W` profile (verified sustained `98.7W`, `68.0C`).
- **Runtime Stack:** `gamescope 3.17.0-ogc1+`, `umu-run`, pinned `~/.eonplay/runtimes/proton/GE-Proton11-14`, `libSDL2-2.0.so.0`, `kde-inhibit`, `systemd-inhibit`, Flatpak, Distrobox, MangoHud (`Shift_L+F12` HUD, `Shift_L+F2` CSV logs -> `/var/home/davidz/mangologs/`).
- **Primary Display:** **TCL 55R655** (55" 4K Mini-LED QLED HDR10, 120 Hz, HDMI 2.1 ports 1–2 with VRR/ALLM, Game Mode `ON`, Local Contrast `High`, TV Brightness `Brighter`, ~1,300 nits panel peak).
- **KDE Plasma Display / HDR Calibration:** `3840x2160@120` (`output.HDMI-A-1`), `Vrr: Automatic`, `Overscan: 0`, Desktop Brightness `100%`, `HDR: enabled`, `uMaxLum: 940 cd/m²` peak override, `uRefLum: 200 cd/m²` SDR paper white, `100%` SDR gamut wideness, `Assume Windows HDR applications are calibrated for this screen` = `Checked`.
- **Secondary Display:** 4K OLED smart TV (`[MISSING: brand/model]`, lossless 4K HDR Plex target).
- **Audio:** **7.1 Samsung Soundbar** (`[MISSING: exact model & eARC/HDMI wiring]`) via PipeWire (`Navi 48 HDMI/DP Audio Controller Digital Surround 7.1 (HDMI 3)`), `7.1 Uncompressed` LPCM preferred (avoid spatial/Atmos formats that muffle dialogue; voice-first mix: Master/Dialogue `100`, Music `65–75`).
- **Controllers & Couch Ergonomics:** Xbox Series X wireless controller + AL-N35 gamepad (XInput/Xbox mode; `A` Confirm / `B` Back; AL-N35 rear `M1`/`M2` remappable 1:1 via `M`+paddle or `AOLION GO`); `kde-inhibit --power --screenSaver` prevents idle HDR dimming; KWin GPU magnifier (`gamepad-zoom.service` + `zoom-cursor-shield.py`, `MouseTracking=1`, `PixelGridZoom=100`) for couch UI text readability.
- **Storage Pool:** 4 TB WD HDD + 2x 2 TB SanDisk SSDs (`[MISSING: internal NVMe model/capacity & mount paths]`).

## Graphics Expectations & RX 9060 XT LP (100W) Capability Matrix
- **Resolution, FPS & HDR:** Native/upscaled **4K (`3840x2160`)**, locked **60+ FPS** (60–120 Hz VRR; e.g., 72 FPS cap on heavy ARPGs, 60 FPS on cinematic AAA/emulation). Prefer native HDR10 when clean (`940` nits KDE / `200–250` paper white, pitch-black Mini-LED bars); disable broken in-game HDR (as in PoE 2) in favor of calibrated SDR over KDE HDR output.
- **Graphics APIs (Vulkan, DX9/10/11/12):**
  - **Vulkan (Native / RADV):** Preferred when performant and stable (low overhead, great frame pacing).
  - **DirectX 12 (`vkd3d-proton`):** Required when leveraging RDNA 4 **FSR 4** (`PROTON_FSR4_UPGRADE=1`) or DX12-only RT/HDR features.
  - **DirectX 9 / 10 / 11 (`DXVK` -> Vulkan):** Standard high-speed translation layer via GE-Proton.
  - **Legacy DX8 / DDraw:** Wrap via `dgVoodoo2` + `DXVK` (`WINEDLLOVERRIDES`).
  - **Compositor Routing:** Use direct KWin Wayland (`PROTON_ENABLE_WAYLAND=1`, `gamescope.enabled=false`) when nested Gamescope hurts 1%/0.1% lows or HDR; use Gamescope (`-w 3840 -h 2160 -W 3840 -H 2160`) when integer scaling, Auto-HDR (`--hdr-itm-enabled`), or isolated scaling is required.
- **Upscaling (FSR) & Frame Generation:**
  - **FSR 4 (RDNA 4 ML Upscaling):** Primary 4K upscaler (`PROTON_FSR4_UPGRADE=1` on DX12; **Quality** or **Balanced** mode) — vastly cleaner foliage/shimmering than FSR 2/3.
  - **Frame Generation (FSR 3.1 FG):** Use selectively in single-player/cinematic titles ONLY when base framerate is >= 50–60 FPS to keep couch gamepad latency snappy; keep OFF in fast-reaction or online games.
- **3D Textures, Filtering & Sharpening:** Keep Texture Quality **High** (respect VRAM cap to prevent stutter); enable **`16x` Anisotropic Filtering** (`RADV_TEX_ANISO=16`, virtually zero cost); apply subtle **CAS / FSR Sharpness** (`0.20–0.30`) for crisp 4K texture detail without ringing. `vkBasalt` (CAS/SMAA) is strictly for offline/classic games—never inject into online/anti-cheat clients.
- **Anti-Aliasing:** Prefer FSR 4 Native AA / FSR 4 upscaling or clean TAA/SMAA; avoid muddy temporal smearing or heavy post-AA blur.
- **Lighting, Shadows, Reflections, Bloom ("Gloom") & Shaders:**
  - Keep atmospheric **Lighting** (`Light Shafts`, subtle `Bloom` ~`0.25`) that enhances Mini-LED contrast without washing out dark scenes or letterbox bars.
  - Tune **Shadows**, **Shading**, and **Volumetrics** to Medium–High first when chasing 60+ FPS; prefer **SSR / cube-map Reflections** over expensive RT reflections at 4K 100W.
  - For 2D/retro pixel art, use clean Vulkan `.slangp` pixel-reconstruction shaders (see `/gaming-emulation`), never CRT/LCD scanline grids or bloom haze.
- **Ray Tracing, GI & RTGI (Reality Check at 4K / 100W):** RDNA 4 handles lightweight/selective RT well, but full **Path Tracing** or stacked **RTGI + RT Reflections + RT Shadows** at 4K within a `100W` thermal budget will drop below 60 FPS. Default to clean rasterized **GI / SSGI** + **Light Shafts**, or enable **one selective RT effect** (e.g., RT Shadows or light RTGI) paired with FSR 4 Balanced/Performance ONLY if 1% lows hold near 60 FPS.

## Missing / Unconfirmed Rig Details
- `[MISSING: Exact Minisforum mini PC model number (e.g., AtomMan / MS-A / UM / HX series) and chassis/cooling specs]`
- `[MISSING: Exact AMD CPU model (cores/X3D/iGPU), RAM capacity/speed (DDR5), and RX 9060 XT LP VRAM size (8GB vs. 16GB)]`
- `[MISSING: Internal NVMe SSD specs and exact mount paths for the 4 TB WD HDD and 2x 2 TB SanDisk SSDs]`
- `[MISSING: Exact Samsung 7.1 soundbar model number and HDMI eARC vs. direct passthrough wiring topology]`
- `[MISSING: Exact secondary 4K OLED smart TV brand and model]`
- `[MISSING: Exact Bazzite rebase image tag (e.g., bazzite-deck vs. bazzite-kde) and BIOS SVM/Resizable BAR confirmation]`
