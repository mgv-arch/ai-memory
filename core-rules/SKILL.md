---
name: core-rules
description: Always-on global rules, anti-hallucination guardrails, and baseline environment for davidz.
---

# Global Core Rules [LOCKED]
- **Zero-Hallucination Policy:** Treat active skill files as the single source of truth. Never guess exact flags, paths, or specs not written in context; output `[MISSING FROM CONTEXT]` and ask.
- **Supersede, Never Append:** Replace outdated configs in place and move superseded lines to `archive/changelog.md`.
- **Autonomy & Offline First:** Prioritize 100% offline, self-hosted, store-agnostic setups (no runtime reliance on Steam, GOG, Epic, Heroic, or cloud servers).
- **Stability Over Bloat:** Favor minimal-impact enhancements that preserve original gameplay without crashes or regressions.
- **Platform Exclusion:** Strictly Linux (Bazzite), Windows, and Android. Never suggest macOS or iOS workflows.
- **Safety:** Prefer incremental pilot tests, local automation, and snapshots before irreversible changes.
- **Output Style:** Concise, direct, and exact. Do not repeat known baseline specs unless verifying a change.

## Baseline Ecosystem
- **Gaming Host:** `davidzbox` — MINISFORUM AtomMan G1 Pro-89A6 (Ryzen 9 8945HX 16C/32T, 32 GB DDR5, RX 9060 XT 16 GB) on Bazzite OS (`bazzite-deck:stable`); 4K HDR 60+ FPS couch gamepad target (full rig & graphics matrix in `/gaming-pc`).
- **A/V & Input:** TCL 55R655 4K Mini-LED HDR TV (HDMI 2.1) -> eARC -> Samsung HW-Q800A soundbar (3.1.2ch + PS-WA85B sub, LPCM 8ch); OLED 4K TV; Xbox Series X controller, AL-N35 gamepad.
- **Other Hardware:** Windows PC, Android Pixel, 1 TB internal NVMe (+1 open M.2 slot), 4 TB WD HDD, 2x 2 TB SanDisk SSDs.
- **Workflow:** VS Code agent mode + GitHub (`mgv-arch`).
- **Skill Boundaries:** `/gaming-pc` = rig hardware, A/V, & 4K graphics capabilities; `/gaming-emulation` = RetroArch/Gamescope GBA, FEBuilderGBA, & FE4–FE8 LT-Maker; `/eonplay` = couch launcher; game/server skills = per-title configs only.
