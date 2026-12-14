---
name: gaming-optimization
description: Use ONLY when explicitly invoked with /gaming-optimization or when tuning Bazzite Linux gaming performance, 4K HDR 60+ FPS fluidity, Xbox Series X-quiet LACT thermal/fan stealth, Wine/Proton/umu-run/winetricks/DXVK/Vulkan/Wayland/Gamescope/vkBasalt setup, graphics diminishing-returns settings, or MangoHud 1%/0.1% low benchmarking. Pairs with /gaming-pc. Do not activate for unrelated topics.
---

# Bazzite 4K HDR Stealth Gaming Optimization Playbook ("How You Tune")

- **Last Updated:** 2026-12-14
- **Inherits:** Physical rig, KDE HDR (`940`/`200` nits), HW-Q800A eARC, and KWin zoom hardware from `/gaming-pc`.

## Non-Negotiable Experience Targets [LOCKED]

- **4K HDR 60+ FPS Fluidity:** Target **4K (`3840x2160`)**, rock-solid **60+ FPS** inside the 60-120 Hz VRR window, prioritizing flat frame-time graphs and high **1% / 0.1% lows** over vanity peak FPS. Never accept stutter or 30 FPS modes.
- **Xbox Series X-Level Stealth Acoustics & Thermals:** Maintain whisper-quiet living-room fan acoustics via **LACT `Gaming Stealth` (`100W` GPU cap, ~`68C`)** as the daily ceiling. Only raise GPU power toward `125-140W` if it unlocks a clean 60 FPS lock without loud fan ramp or diminishing returns.
- **Visual Clarity Over Smudge:** Always disable artificial camera/blur filters (`Motion Blur`, `Blur`, `Depth of Field`, `Chromatic Aberration`, `Vignetting`, `Film Grain`, `Lens Dirt/Droplets`). Retain clean atmospheric lighting (`Light Shafts`, subtle `Bloom` ~`0.25`) that pops on Mini-LED without lifting black levels.
- **Zero Diminishing Returns:** Dial back ultra-costly, low-visual-payoff settings (Ultra shadows, maxed volumetrics, heavy SSR/water, stacked RT) first to maximize visual fidelity per watt and preserve 1% lows.
- **Bazzite Immutability & Reversibility:** Never pollute host OS via unnecessary `rpm-ostree` layering. Isolate each game in its own prefix (`<game>/prefix`) and take a Btrfs `cp --reflink=auto` snapshot before risky runtime, DLL, or mod changes.

## Linux / Bazzite Runtime & API Stack

- **Runners & Prefixes:** Launch standalone Windows games via `umu-run` + pinned `GE-Proton11-14` (`UMU_RUNTIME_UPDATE=0` offline; `1` only during initial installer runs). Use `winetricks` selectively inside isolated prefixes (e.g. `corefonts`, needed runtimes) after snapshotting.
- **Graphics APIs:**
  - **Native Vulkan (RADV):** Preferred when stable and fast (minimal CPU overhead, clean pacing).
  - **DirectX 12 (`vkd3d-proton`):** Use when leveraging RDNA 4 **FSR 4** (`PROTON_FSR4_UPGRADE=1`) or DX12-only features.
  - **DirectX 9 / 10 / 11 (`DXVK` -> Vulkan):** Default high-speed translation via GE-Proton.
  - **Legacy DX8 / DDraw:** Wrap via `dgVoodoo2` + `DXVK` (`WINEDLLOVERRIDES`).
- **Compositor Routing (Direct Wayland vs. Gamescope):**
  - **Direct KWin Wayland (`PROTON_ENABLE_WAYLAND=1`, `gamescope.enabled=false`):** Prefer for modern 3D/ARPG titles when nested Gamescope hurts 1%/0.1% lows or flattens HDR. When bypassing Gamescope in EonPlay, also set `gamescope.hdr=false` to avoid injecting HDR env vars unexpectedly.
  - **Gamescope (`-w 3840 -h 2160 -W 3840 -H 2160`):** Use when integer scaling, Auto-HDR (`--hdr-itm-enabled`), isolated resolution/refresh locks, or cursor containment is required. Never force `PROTON_ENABLE_WAYLAND=1` inside Gamescope.
- **Post-Processing (`vkBasalt`):** Offline / classic games ONLY (subtle `CAS` sharpening + `SMAA`). Strictly forbidden on online or anti-cheat clients (never inject ReShade, OptiScaler DLL swaps, or `vkBasalt` into live-service games).
- **Idle & Power Hygiene:** Wrap launches with `kde-inhibit --power --screenSaver` (fallback `systemd-inhibit --what=idle:sleep`) so KDE never dims HDR during controller-only play.

## Graphics Settings & Diminishing-Returns Triage (RX 9060 XT 16 GB)

- **HDR Calibration:** Use native HDR10 when clean (`940` nits KDE / `200-250` paper white, pitch-black Mini-LED bars, HUD opacity `70-80%`). If a game's native HDR is washed out or dims highlights (e.g. PoE 2), set in-game `HDR = OFF` and run calibrated SDR over KDE's HDR output.
- **Upscaling (FSR 4) & Frame Generation:**
  - **FSR 4 (RDNA 4 ML):** Primary 4K upscaler (`PROTON_FSR4_UPGRADE=1` on DX12; **Quality** or **Balanced**, sharpness `0.20-0.30`).
  - **Frame Generation (FSR 3.1 FG):** Single-player/cinematic games ONLY when base FPS >= `50-60` so couch gamepad latency stays snappy; keep OFF in fast-reaction or online games.
- **Textures, Filtering & AA:** Leverage **16 GB VRAM** for **High/Ultra 4K textures** without VRAM-spill stutter (watch 128-bit / 320 GB/s bandwidth on heavy post-processing). Always force **`16x` Anisotropic Filtering** (`RADV_TEX_ANISO=16`, near-zero cost). Prefer FSR 4 Native AA / FSR 4 upscaling or clean TAA/SMAA; avoid temporal smear.
- **Shadows, Volumetrics, Reflections & Shaders:** Drop **Shadows**, **Volumetrics/Fog**, **Water**, and **Screenspace Effects** from Ultra to Medium-High first (biggest 1% low & watt savings for minimal visual loss). Prefer **SSR / cube-map reflections** over costly RT reflections at 4K.
- **Ray Tracing, GI & RTGI Reality Check:** At 4K within `100W` stealth (`140W` max), full Path Tracing or stacked RTGI + RT Reflections + RT Shadows will break 60 FPS. Default to clean rasterized **GI / SSGI + Light Shafts**, or enable **at most one selective RT effect** (e.g. RT Shadows or light RTGI) paired with FSR 4 Balanced/Performance ONLY if 1% lows hold near 60 FPS and fan noise stays stealth.
- **VRR & Frame Cap:** Keep KDE `Vrr: Automatic`, in-game V-Sync `OFF`, Triple Buffering `OFF`, and cap FPS cleanly inside the VRR sweet spot (e.g. `60` or `72` FPS) for flat frame pacing and lower thermals.
- **Voice-First Couch Audio:** Uncompressed 8ch/7.1 LPCM over eARC (avoid spatial/Atmos downmixes that muffle voices); Master/Dialogue `100`, SFX `85`, Music `65-75`.

## Iterative Benchmarking & Verification Loop

1. **Baseline Capture:** Run MangoHud (`~/.config/MangoHud/MangoHud.conf`, stealth `no_display`, `Shift_L+F12` toggle HUD, `Shift_L+F2` toggle CSV log -> `/var/home/davidz/mangologs/`, skip `*_summary.csv`) on a repeatable heavy scene.
2. **Evaluate 5 Metrics Together:** `Avg FPS`, `1% Low`, `0.1% Low`, `Frame Time P99 (ms)`, and `GPU Watts / Temp C / Fan Noise`.
3. **Iterate One Lever at a Time:** API (DX12+FSR 4 vs. Vulkan) -> Compositor (Direct Wayland vs. Gamescope) -> Heavy shaders/shadows/volumetrics -> FPS cap (`60`/`72`) -> Lock config & snapshot prefix.
