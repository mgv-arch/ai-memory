---
name: gaming-pc
description: Use ONLY when explicitly invoked with /gaming-pc or when working on davidzbox MINISFORUM AtomMan G1 Pro-89A6 all-AMD hardware specs, Bazzite OS host details, TCL 55R655 display/HDR calibration, Samsung HW-Q800A eARC audio wiring, storage, or couch controller/ergonomic hardware. Pairs with /gaming-optimization for software and graphics tuning. Do not activate for unrelated topics.
---

# Gaming PC Hardware, OS & A/V Ground Truth ("What You Own")

- **Last Updated:** 2026-12-14
- **Pairs With:** `/gaming-optimization` (4K HDR 60+ FPS tuning, Wine/Proton/API rules, graphics triage, thermal targets) and `/gaming-emulation` (console & Android emulators).

## Hardware & Wiring Locks [LOCKED]

- **Pure All-AMD Mini PC:** **MINISFORUM AtomMan G1 Pro-89A6** (`davidzbox`, board `F1WAA`) on **Bazzite OS** (`bazzite-deck:stable`). Never suggest NVIDIA DLSS/Reflex, macOS, or iOS workflows.
- **A/V Wiring Lock (PC -> TV -> eARC):** Never route the PC through the HW-Q800A HDMI-IN port (capped at `4K@60Hz`, drops `4K@120Hz`/VRR). Keep `PC (HDMI 2.1) -> TCL 55R655 (HDMI 2.1 port 1/2) -> TV eARC -> Samsung HW-Q800A HDMI TO TV (eARC/ARC)`.

## Verified Specs & Host Stack [verified: 2026-12-14]

- **Chassis, Cooling & Power:** **MINISFORUM AtomMan G1 Pro-89A6** (3.8L vertical tower, built-in `350W` PSU, 3rd-Gen Glacier Cooling `300W` dissipation w/ 5 copper heat pipes, max `240W` CPU+GPU dual load).
- **CPU:** `AMD Ryzen 9 8945HX` (16C/32T, up to `5.4 GHz`, 80 MB L2+L3 cache, TSMC 5nm, `AMD-V` hardware virtualization confirmed ON, integrated Radeon Graphics).
- **RAM:** `32 GB` DDR5-5200 MHz SO-DIMM (`31 GiB` usable; dual SO-DIMM expandable up to `96 GB`).
- **GPU & Drivers:** `AMD Radeon RX 9060 XT` (Navi 44 `1002:7590`, RDNA 4, 2048 SPs, **`16 GB GDDR6`** / `15.9 GB` reported, 128-bit, `320 GB/s`, `140W` stock TDP; daily LACT `Gaming Stealth` `100W` profile verified at `98.7W`, `68.0C`); Mesa `26.3.1`, RADV Vulkan `1.4.363`.
- **Storage & I/O:** Internal `nvme0n1` Crucial `CT1000E100SSD8` (`1 TB` / `931.5 GB` PCIe 4.0 NVMe) + 1 free M.2 2230/2280 PCIe 4.0 x4 slot (up to 4 TB/slot, 8 TB total); `zram0` `15.5G` swap; external pool: 4 TB WD HDD + 2x 2 TB SanDisk SSDs. Ports: `5GbE` RJ45, `Wi-Fi 7`, `BT 5.4`, `HDMI 2.1`, `DP 1.4a`, USB 3.2 Gen 2 A/C.
- **OS & Installed Tools:** `ostree-image-signed:docker://ghcr.io/ublue-os/bazzite-deck:stable` (`45.20261207`), KDE Plasma 6.8 Wayland, Btrfs `/var/home` (`cp --reflink=auto` supported), `gamescope 3.17.0-ogc1+`, `umu-run`, pinned `~/.eonplay/runtimes/proton/GE-Proton11-14`, `libSDL2-2.0.so.0`, `kde-inhibit`, `systemd-inhibit`, Flatpak, Distrobox, LACT, MangoHud (`/var/home/davidz/mangologs/`).
- **Primary Display:** **TCL 55R655** (55" 4K Mini-LED QLED HDR10, 120 Hz, HDMI 2.1 ports 1-2 w/ VRR/ALLM, Game Mode `ON`, Local Contrast `High`, TV Brightness `Brighter`, ~1,300 nits panel peak).
- **KDE Display & HDR Calibration:** `3840x2160@120` (`output.HDMI-A-1`), `Vrr: Automatic`, `Overscan: 0`, Desktop Brightness `100%`, `HDR: enabled`, `uMaxLum: 940 cd/m²`, `uRefLum: 200 cd/m²`, `100%` SDR gamut wideness, `Assume Windows HDR applications are calibrated for this screen` = `Checked`.
- **Audio Pipeline:** **Samsung HW-Q800A** (3.1.2ch bar + `PS-WA85B` 160W wireless subwoofer, 330W total; `LPCM 8Ch`, Dolby TrueHD/Atmos, DTS-HD MA/DTS:X; optional `SWA-9500S` rear kit for 5.1.4ch) via eARC. PipeWire sink: `alsa_output.pci-0000_03_00.1.hdmi-surround71-extra2` (`s32le 8ch 48000Hz`, 7.1/8ch Uncompressed LPCM). Q800A controls: `GAME PRO` / `SURROUND` (3.1.2ch) or `STANDARD` (unprocessed + 7-band EQ), `CENTER LEVEL` (`-6..+6`), `AVA`, `WOOFER` (`-12, -6..+6`), `SYNC` (`0-300 ms`); auto-powers off after 18 min with no signal.
- **Controllers & Couch Ergonomics:** Xbox Series X wireless controller + AL-N35 gamepad (XInput/Xbox mode; `A` Confirm / `B` Back; rear `M1`/`M2` remappable 1:1 via `M`+paddle or `AOLION GO`); `kde-inhibit --power --screenSaver` blocks idle HDR dimming; KWin GPU magnifier (`gamepad-zoom.service` + `zoom-cursor-shield.py`, `WantedBy=plasma-workspace.target`, `MouseTracking=1`, `PixelGridZoom=100`) for 4K couch text readability.
- **Secondary Devices:** 4K OLED smart TV (Plex 4K HDR target), Windows PC, Android Pixel phone.

## Missing / Unconfirmed Minor Details

- `[MISSING: Exact secondary 4K OLED smart TV brand/model]`
- `[MISSING: External drive mount paths when 4 TB WD HDD / 2x 2 TB SanDisk SSDs are attached]`
- `[MISSING: Whether optional SWA-9500S rear speakers are paired with HW-Q800A (assumed bar + PS-WA85B sub only)]`
