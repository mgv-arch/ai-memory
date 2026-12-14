---
name: game-gooka
description: Use ONLY when explicitly invoked with /game-gooka or when working specifically on Gooka The Mystery of Janatris offline PC preservation, launch scripts, graphics wrappers, or couch gamepad setup on Bazzite OS. Inherits rig and tuning defaults from /gaming-pc and /gaming-optimization. Do not activate for unrelated topics.
---

# Gooka: The Mystery of Janatris (Bazzite OS)

- **Last Updated:** 2026-12-14
- **Status:** Installed and verified working on `davidzbox` (offline standalone).
- **Inherits:** Hardware/A/V from `/gaming-pc`, Linux/Wine/DXVK/Gamescope/vkBasalt rules from `/gaming-optimization`, and launcher schema from `/eonplay`.

## Hard Constraints [LOCKED]

- **Offline Preservation:** Keep standalone and store-agnostic with zero DRM/launcher reliance.
- **Snapshot Before Changes:** Take a Btrfs reflink snapshot of the game prefix/folder before modifying wrappers, DLL overrides, or configs since the current build is working cleanly.
- **Zero-Hallucination Rule:** Do not assume unverified paths, wrapper versions, or launch flags; confirm from local `game.json` and launch scripts first.

## Verified Setup & Active State [verified: 2026-12-14]

- **State:** Confirmed working end-to-end on Bazzite OS (`davidzbox`).

## Missing / Unconfirmed Local Details (Paste From `davidzbox` To Lock In)

- `[MISSING: Exact install directory, prefix path, and EonPlay game.json manifest]`
- `[MISSING: Exact launch script / runner (umu-run vs. script), Proton/Wine version, and env vars]`
- `[MISSING: Active graphics wrapper stack (dgVoodoo2 / DXVK / Gamescope / vkBasalt) and resolution/aspect flags]`
- `[MISSING: Verified gamepad/controller mapping and any audio or cutscene fixes]`
