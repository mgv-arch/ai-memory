---
name: gaming-pc
description: Use ONLY when explicitly invoked with /gaming-pc or when working on davidzbox Minisforum AtomMan G1 Pro-89A6 all-AMD gaming PC hardware specs, Bazzite OS display/HDR/audio setup (TCL 55R655, Samsung HW-Q800A eARC soundbar), controller/couch ergonomics, or 4K HDR 60+ FPS graphics expectations and RDNA 4 capability tuning (Vulkan, DX9-12, FSR 4, frame generation, ray tracing/GI/RTGI, shaders, shadows, lighting, AA, AF). Do not activate for unrelated topics.
---

# Gaming PC Rig, A/V Setup & Graphics Capabilities — Ground Truth
- **Last Updated:** 2026-12-14

## Hard Constraints [LOCKED]
- **Pure All-AMD Architecture:** **MINISFORUM AtomMan G1 Pro-89A6** (`davidzbox`) on **Bazzite OS** (`bazzite-deck:stable`). Never suggest NVIDIA DLSS/Reflex, macOS, or iOS workflows.
- **Zero-Hallucination Specs Rule:** Never invent unverified peripheral/model numbers or paths; output `[MISSING FROM CONTEXT]` and ask.
- **4K HDR 60+ FPS Stealth Priority:** Target crisp **4K (`3840x2160`)**, **60+ FPS** (60–120 Hz VRR window), strong 1%/0.1% lows, and quiet living-room acoustics (`100W` LACT `Gaming Stealth` daily cap; up to `140W` stock GPU TDP headroom when needed). Never trade 60 FPS fluidity for heavy 30 FPS Ray Tracing modes.
- **Visual Clarity Over Post-Processing Smudge:** Disable artificial camera/blur filters (`Motion Blur`, `Blur`, `Depth of Field`, `Chromatic Aberration`, `Vignetting`, `Film Grain`, `Lens Dirt/Droplets`) while keeping clean atmospheric lighting (`Light Shafts`, subtle `Bloom`).
- **A/V Wiring Lock (PC -> TV -> eARC):** Never route the PC through the HW-Q800A's HDMI-IN port (it only passes up to `4K@60Hz` and drops `4K@120Hz`/VRR). Keep `PC (HDMI 2.1) -> TCL 55R655 (HDMI 2.1) -> TV eARC -> HW-Q800A eARC`.
- **Bazzite Immutability & Offline First:** Prefer Flatpak, Distrobox, `.venv`, and `umu-run` over `rpm-ostree` host layering; keep game setups store-agnostic with Btrfs reflink snapshots before risky edits.

## Verified Hardware, OS & A/V Pipeline [verified: 2026-12-14]
- **Chassis & Power:** **MINISFORUM AtomMan G1 Pro-89A6** (board `F1WAA`, 3.8L vertical tower, built-in `350W` PSU, 3rd-Gen Glacier Cooling `300W` dissipation w/ 5 copper heat pipes, max `240W` CPU+GPU dual load).
- **CPU:** `AMD Ryzen 9 8945HX` (16C/32T, up to `5.4 GHz`, 80 MB L2+L3 cache, TSMC 5nm, `AMD-V` virtualization confirmed ON, integrated Radeon Graphics).
- **RAM:** `32 GB` DDR5-5200 MHz SO-DIMM (`31 GiB` usable; dual SO-DIMM expandable up to `96 GB`).
- **GPU & Drivers:** `AMD Radeon RX 9060 XT` (Navi 44 `1002:7590`, RDNA 4, 2048 SPs, **`16 GB GDDR6`** / `15.9 GB` reported, 128-bit, 320 GB/s, `140W` stock TDP; daily LACT `Gaming Stealth` `100W` profile verified at `98.7W`, `68.0C`); Mesa `26.3.1`, RADV Vulkan `1.4.363`.
- **Storage & I/O:** Internal `nvme0n1` Crucial `CT1000E100SSD8` (`1 TB` / `931.5 GB` PCIe 4.0 NVMe) + 1 free M.2 2230/2280 PCIe 4.0 x4 slot (up to 4 TB/slot, 8 TB total); `zram0` `15.5G` swap; external pool: 4 TB WD HDD + 2x 2 TB SanDisk SSDs. Ports: `5GbE` RJ45, `Wi-Fi 7`, `BT 5.4`, `HDMI 2.1`, `DP 1.4a`, USB 3.2 Gen 2 A/C.
- **OS & Runtime Stack:** `ostree-image-signed:docker://ghcr.io/ublue-os/bazzite-deck:stable` (`45.20261207`), KDE Plasma 6.8 Wayland, Btrfs `/var/home` (`cp --reflink=auto` supported), `gamescope 3.17.0-ogc1+`, `umu-run`, pinned `~/.eonplay/runtimes/proton/GE-Proton11-14`, `libSDL2-2.0.so.0`, `kde-inhibit`, `systemd-inhibit`, Flatpak, Distrobox, MangoHud (`Shift_L+F12` HUD, `Shift_L+F2` CSV -> `/var/home/davidz/mangologs/`).
- **Primary Display:** **TCL 55R655** (55" 4K Mini-LED QLED HDR10, 120 Hz, HDMI 2.1 ports 1–2 with VRR/ALLM, Game Mode `ON`, Local Contrast `High`, TV Brightness `Brighter`, ~1,300 nits panel peak).
- **KDE Display / HDR Calibration:** `3840x2160@120` (`output.HDMI-A-1`), `Vrr: Automatic`, `Overscan: 0`, Brightness `100%`, `HDR: enabled`, `uMaxLum: 940 cd/m²`, `uRefLum: 200 cd/m²`, `100%` SDR gamut wideness, `Assume Windows HDR applications are calibrated for this screen` = `Checked`.
- **Audio & Wiring:** **Samsung HW-Q800A** (3.1.2ch bar + `PS-WA85B` 160W wireless subwoofer, 330W total; supports `LPCM 8Ch`, Dolby TrueHD/Atmos, DTS-HD MA/DTS:X; optional `SWA-9500S` rear kit for 5.1.4ch). Wired `PC (HDMI 2.1) -> TCL 55R655 -> TV eARC -> HW-Q800A HDMI TO TV (eARC/ARC)` (TV eARC ON / Passthrough). PipeWire sink: `alsa_output.pci-0000_03_00.1.hdmi-surround71-extra2` (`s32le 8ch 48000Hz`, 7.1/8ch Uncompressed LPCM). Q800A tuning: `GAME PRO` or `SURROUND` (3.1.2ch) / `STANDARD` (unprocessed + 7-band EQ), `CENTER LEVEL` (`-6..+6`) & `AVA` for dialogue clarity, `WOOFER` (`-12, -6..+6`), `SYNC` (`0–300 ms`); auto-powers down after 18 min with no signal; voice-first in-game mix (Master/Dialogue `100`, Music `65–75`).
- **Controllers & Couch Ergonomics:** Xbox Series X controller + AL-N35 gamepad (XInput/Xbox mode; `A` Confirm / `B` Back; rear `M1`/`M2` remappable 1:1 via `M`+paddle or `AOLION GO`); `kde-inhibit --power --screenSaver` blocks idle HDR dimming; KWin GPU magnifier (`gamepad-zoom.service` + `zoom-cursor-shield.py`, `WantedBy=plasma-workspace.target`) for couch UI text readability.
- **Secondary Display:** 4K OLED smart TV (`[MISSING: brand/model]`, lossless 4K HDR Plex target).

## Graphics Expectations & RX 9060 XT (16 GB) Capability Matrix
- **Resolution, FPS & HDR:** **4K (`3840x2160`)**, locked **60+ FPS** (60–120 Hz VRR; e.g., 72 FPS cap on heavy ARPGs, 60 FPS on cinematic AAA/emulation). Prefer native HDR10 when clean (`940` nits KDE / `200–250` paper white, pitch-black Mini-LED bars); disable broken in-game HDR (as in PoE 2) for calibrated SDR over KDE HDR output.
- **Graphics APIs (Vulkan, DX9/10/11/12):**
  - **Vulkan (Native / RADV):** Preferred when stable and fast (low overhead, smooth frame pacing).
  - **DirectX 12 (`vkd3d-proton`):** Required for RDNA 4 **FSR 4** (`PROTON_FSR4_UPGRADE=1`) or DX12-only RT/HDR paths.
  - **DirectX 9 / 10 / 11 (`DXVK` -> Vulkan):** Standard high-speed translation via GE-Proton.
  - **Legacy DX8 / DDraw:** Wrap via `dgVoodoo2` + `DXVK` (`WINEDLLOVERRIDES`).
  - **Compositor Routing:** Direct KWin Wayland (`PROTON_ENABLE_WAYLAND=1`, `gamescope.enabled=false`) when nested Gamescope degrades 1%/0.1% lows or HDR; Gamescope (`-w 3840 -h 2160 -W 3840 -H 2160`) when integer scaling, Auto-HDR (`--hdr-itm-enabled`), or isolated scaling is needed.
- **Upscaling (FSR 4) & Frame Generation:**
  - **FSR 4 (RDNA 4 ML):** Primary 4K upscaler (`PROTON_FSR4_UPGRADE=1` on DX12; **Quality** or **Balanced** mode) — clean foliage/shimmering without FSR 2/3 artifacts.
  - **Frame Generation (FSR 3.1 FG):** Single-player/cinematic titles ONLY when base FPS >= 50–60 so couch gamepad latency stays snappy; OFF in fast-reaction or online games.
- **3D Textures, Filtering & Sharpening:** **16 GB VRAM** comfortably holds **High/Ultra 4K textures** without VRAM-spill stutter (mind 128-bit / 320 GB/s memory bandwidth on heavy post-processing). Always run **`16x` Anisotropic Filtering** (`RADV_TEX_ANISO=16`, near-zero cost) and subtle **CAS / FSR Sharpness** (`0.20–0.30`). `vkBasalt` (CAS/SMAA) is strictly for offline/classic games—never online/anti-cheat clients.
- **Anti-Aliasing:** Prefer FSR 4 Native AA / FSR 4 upscaling or clean TAA/SMAA; avoid muddy temporal blur.
- **Lighting, Shadows, Reflections, Bloom ("Gloom") & Shaders:** Keep atmospheric **Lighting** (`Light Shafts`, subtle `Bloom` ~`0.25`) that pops on Mini-LED without lifting dark scenes or black bars; tune **Shadows**, **Shading**, and **Volumetrics** to Medium–High first for 60+ FPS; favor **SSR / cube-map Reflections** over costly RT reflections at 4K. For 2D/retro pixel art, use Vulkan `.slangp` pixel-reconstruction shaders (see `/gaming-emulation`), never CRT/LCD scanlines or bloom haze.
- **Ray Tracing, GI & RTGI (4K Reality Check):** 16 GB VRAM avoids RT OOM crashes, but 2048 SPs / 128-bit bus at `100W` stealth (or `140W` stock) cannot hold 60 FPS with full **Path Tracing** or stacked **RTGI + RT Reflections + RT Shadows** at 4K. Default to rasterized **GI / SSGI** + **Light Shafts**, or enable **one selective RT effect** (e.g., RT Shadows or light RTGI) with FSR 4 Balanced/Performance (and optionally raising LACT cap toward `125–140W`) ONLY if 1% lows hold near 60 FPS.

## Missing / Unconfirmed Minor Peripheral Details
- `[MISSING: Exact secondary 4K OLED smart TV brand/model]`
- `[MISSING: External drive mount paths when 4 TB WD HDD / 2x 2 TB SanDisk SSDs are attached]`
- `[MISSING: Whether optional SWA-9500S wireless rear speakers are paired with the HW-Q800A (default assumed: bar + PS-WA85B sub only)]`
