---
name: core-rules
description: Always-on global rules, anti-hallucination guardrails, and 3-layer skill routing map for davidz.
---

# Global Core Rules [LOCKED]

- **Zero-Hallucination Policy:** Treat active skill files as the single source of truth. Never guess unverified flags, paths, or hardware specs; output `[MISSING FROM CONTEXT]` and ask.
- **Supersede, Never Append:** Replace outdated configs in place and move superseded lines to `~/ai-memory/archive/changelog.md`.
- **Autonomy & Offline First:** Prioritize 100% offline, self-hosted, store-agnostic setups (no runtime reliance on Steam, GOG, Epic, Heroic, or cloud servers).
- **Stability Over Bloat:** Favor minimal-impact enhancements that preserve original gameplay without crashes, regressions, or diminishing returns.
- **Platform Exclusion:** Strictly Linux (Bazzite), Windows, and Android. Never suggest macOS or iOS workflows.
- **Safety:** Prefer incremental pilot tests, local automation, and Btrfs/DB/file snapshots before irreversible changes.
- **Output Style:** Concise, direct, and exact. Do not repeat specs already defined in upper-layer skills unless verifying a change.

## 3-Layer Skill Routing Map (Zero Duplication)

- **Layer 0 (Global):** `/core-rules` (rules & routing), `/memory-dreamer` (end-of-chat consolidation & dedupe).
- **Layer 1 (Shared Stack):**
  - `/gaming-pc` = Static hardware, Bazzite OS, TCL 55R655 + Samsung HW-Q800A eARC A/V, and controller/ergonomic truth ("what you own").
  - `/gaming-optimization` = Universal Bazzite 4K HDR 60+ FPS stealth tuning, Wine/Proton/DXVK/Wayland/Gamescope stack, graphics diminishing-returns triage, and MangoHud benchmarking ("how you tune").
  - `/gaming-emulation` = Universal console (Nintendo, Sony) & Android (Waydroid) emulation standards, platform matrix, and verified RetroArch 4K HDR baseline.
  - `/gaming-watchlist` = Master 100-1,000+ game catalog workflow (`~/ai-memory/watchlist/games.csv`), triage, and promotion rules.
- **Layer 2 (Launcher & Active Deep-Dive Games - max ~5-8 active `game-*` skills):**
  - `/eonplay` = Chromeless PySide6 QML couch launcher, `game.json`, `umu-run`, Btrfs snapshots, Auto-Scan.
  - `/game-poe2`, `/game-jx2`, `/game-wow`, `/game-fe`, `/game-witcher3`, `/game-gooka` = Per-title overrides, paths, server/modding workflows only. Standard games store configs in EonPlay `game.json`, not separate skills.
