---
name: gaming-watchlist
description: Use ONLY when explicitly invoked with /gaming-watchlist or when adding, triaging, prioritizing, querying, or promoting games in the user's master game watchlist and preservation catalog (~/ai-memory/watchlist/games.csv). Do not activate for unrelated topics.
---

# Gaming Watchlist & Preservation Catalog Workflow

- **Last Updated:** 2026-12-14
- **Catalog Source of Truth:** `~/ai-memory/watchlist/games.csv` (stored in private GitHub repo `mgv-arch/ai-memory`).

## Hard Constraints [LOCKED]

- **Never Store Game Rows Inside This Skill:** A 100-1,000+ game watchlist belongs strictly in `~/ai-memory/watchlist/games.csv`, never inside `SKILL.md` (prevents prompt bloat across chats).
- **Skill Promotion Threshold (Max ~5-8 `game-*` Skills):** Do NOT create a dedicated `game-<slug>` skill for ordinary games. Standard PC/emulated games store their verified config in EonPlay's portable `game.json`. Promote to `game-<slug>` ONLY for deep multi-session projects (private servers, heavy modding, complex custom scripts).
- **Cold Archive Rule:** When a `game-<slug>` project is finished or shelved, move its `SKILL.md` to `~/ai-memory/archive/games/game-<slug>.md`, push to GitHub, and remove it from active Gemini Skills (zero lost config, zero active tokens).

## CSV Schema (`~/ai-memory/watchlist/games.csv`)

Header row (strictly 8 comma-separated columns; quote fields containing commas):

```csv
slug,title,platform,status,acquisition,preservation_priority,target_runner,notes
```

- `slug`: Lowercase underscore ID matching EonPlay (`the_witcher_3_wild_hunt`, `path_of_exile_2`).
- `title`: Full display title.
- `platform`: `pc`, `nes`, `snes`, `gba`, `n64`, `gc`, `wii`, `wiiu`, `ds`, `3ds`, `switch`, `switch2`, `ps1`, `ps2`, `ps3`, `ps4`, `ps5`, `psp`, `vita`, `android`.
- `status`: `watchlist` | `owned` | `installed` | `playing` | `completed` | `archived`.
- `acquisition`: `gog` | `steam` | `standalone` | `rom` | `disc` | `private_server` | `android_apk` | `unowned`.
- `preservation_priority`: `P1` (must preserve offline forever) | `P2` (high interest) | `P3` (backlog/wait for emulator or DRM-free release).
- `target_runner`: `umu` | `flatpak_retroarch` | `dolphin` | `pcsx2` | `rpcs3` | `duckstation` | `cemu` | `azahar` | `switch_emu` | `waydroid` | `script` | `wait_emulator`.
- `notes`: Concise verified notes (e.g. `4K HDR 60FPS`, `Wait for Switch 2 emu`, `DRM-free GOG installer`).

## Workflow Commands (Konsole)

- **Append new rows cleanly:** Output ready-to-paste `cat << 'EOF' >> ~/ai-memory/watchlist/games.csv` lines without rewriting existing rows, followed by `git -C ~/ai-memory add watchlist/games.csv && git -C ~/ai-memory commit -m "Update watchlist" && skill-push`.
- **Triage / Filter locally:** Use `column -s, -t < ~/ai-memory/watchlist/games.csv | less -S` or a 1-line Python `csv.DictReader` filter by `status`, `platform`, or `preservation_priority`.
- **When User Asks to Add/Evaluate Games:** Check offline/DRM-free availability, Bazzite 4K/60+ FPS feasibility (via `/gaming-pc` + `/gaming-optimization` or `/gaming-emulation`), assign `target_runner` and `preservation_priority`, and emit ready-to-append CSV lines.
