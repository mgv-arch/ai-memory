---
name: eonplay
description: Use ONLY when explicitly invoked with /eonplay or when working specifically on the EonPlay offline game preservation launcher, PySide6 QML couch UI, umu-run runners, or Btrfs reflink snapshots. Do not activate for unrelated topics.
---

# EonPlay - Chromeless Offline Game Preservation Launcher

- **Last Updated:** 2026-12-12
- **Repo:** `/var/home/davidz/src/eonplay` (GitHub: `mgv-arch/eonplay`, branch `main`)

## Hard Constraints [LOCKED]

- **Zero Storefront Lock-In:** No runtime dependency on Steam, GOG, Epic, or Heroic. Each game is self-contained via portable `game.json`.
- **Zero Chrome UI:** Python 3.12 (`.venv`) + `PySide6-Essentials>=6.7.0` (Qt Quick/QML + Vulkan RHI + Wayland). Strictly NO Electron, Chromium, QtWebEngine, or QWidgets for couch UI.
- **Stdlib Core Boundary:** `eonplay_core/` and `mcp/` MUST stay 100% Python stdlib with zero third-party imports. Every `.py` and `.qml` file stays under 400 lines.
- **Controller Pause & Release:** On live launch, immediately pause SDL2 polling and hide the QML window; restore fullscreen + SDL2 focus on child process exit.
- **Safety:** Never touch `preservation_vault`; use reversible Btrfs `cp --reflink=auto -a` snapshots (`pre-rollback` backup before restore).

## Verified Architecture & Runtime [verified: 2026-12-12]

- **Host:** `davidzbox` (Bazzite OS, AMD RX 9060 XT LP RADV Mesa 26.3.1, Vulkan 1.4, Btrfs reflink supported, `libSDL2-2.0.so.0`, `umu-run`, `gamescope`, `kde-inhibit`, `systemd-inhibit`).
- **Pinned Proton:** `~/.eonplay/runtimes/proton/GE-Proton11-14`.
- **Launcher Command:** `eonplay-couch` (`bin/eonplay-couch` -> `.venv/bin/python -m eonplay_ui.app`) + `~/.local/share/applications/eonplay-couch.desktop`.
- **Library Config:** `~/.eonplay/couch_roots.json` scanned by `eonplay_core/manifests.py` (`schema: 1`, runners: `umu`, `flatpak_retroarch`, `script`).
- **Runner Rules (`eonplay_core/runners.py`):** 4K 120Hz HDR VRR Gamescope + idle inhibit; auto-injects `DXVK_HDR=1` and `ENABLE_HDR_WSI=1` when `gamescope.hdr` is true; never forces `PROTON_ENABLE_WAYLAND=1` inside Gamescope; defaults `UMU_RUNTIME_UPDATE=0` offline (`allow_runtime_update=True` only for installers). When bypassing Gamescope for direct Wayland (`gamescope.enabled: false`), also set `gamescope.hdr: false` to prevent HDR env-var injection.
- **UI & Controller (`eonplay_ui/`):** `app.py`, `controller.py` (SDL2 Xbox/AL-N35 worker thread, 0.35 deadzone, hold-repeat, hot-plug), `library_model.py`, `launcher_bridge.py`, `manage_bridge.py`, `art_cache.py` (`.webp`), `qml/` (`Main`, `GameTile`, `HeroBackdrop`, `ManageDrawer`, `InstallWizardDialog`, `AddGameDialog`, `SnapshotDialog`, `ControllerRouter`, `ControllerHintBar`, `FeedbackDialog`).
- **Installer & Snapshots:** `eonplay_core/installer.py` (`PathOfExile2Installer.exe` provisioning, `.exe` candidate auto-ranking, in-place registration) + `eonplay_core/snapshots.py` (snapshots saved under `/home/davidz/.eonplay/snapshots/<slug>/`).
- **Auto-Scan (`eonplay_core/autoscan.py`):** One-button `Auto-Scan Drives (A)` on empty state and Manage Drawer scans local/media drives, registers offline games in-place (with non-moving wrappers for multi-ROM folders), and updates `~/.eonplay/couch_roots.json`.

## Resolved Issues

- **Stale Hero & Snapshot Dialog Title After Library Changes (`f1c6f4a`):** Fixed `eonplay_ui/qml/Main.qml` by removing imperative `currentGame = g` assignment inside `syncBackdrop()`, making `currentGame` a reactive binding (`libraryModel.count > 0 ? libraryModel.get(currentIndex) : ({})`) with `onCurrentIndexChanged: syncBackdrop()`.

## Verification Gate

- `.venv/bin/python -m eonplay_ui.app --preview --smoke-test`
- `.venv/bin/python -m pytest -q -m "not live_api"` (`158 passed`)
- `eonplay-ai` distrobox: `ruff`, `mypy`, `pytest`, `shellcheck`, `shfmt`, `bats` (`bin/eonplay-gamemode` kept intact).
