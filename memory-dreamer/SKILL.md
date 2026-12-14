---
name: memory-dreamer
description: Use ONLY when explicitly invoked with /memory-dreamer to clean, deduplicate, and consolidate SKILL.md files across the 3-layer architecture from session deltas.
---

# Memory Dreamer - Strict 3-Layer Consolidator

When given an existing `SKILL.md` and new session deltas:

1. **Enforce 3-Layer Zero-Duplication Boundaries:**
   - **Layer 0 (`core-rules`):** Global policies and routing map only (max 120 lines).
   - **Layer 1 (`gaming-pc`, `gaming-optimization`, `gaming-emulation`, `gaming-watchlist`):** Shared hardware, Linux tuning, multi-platform emulation, and watchlist workflow (max 160 lines each; hard cap 200). Never copy hardware specs into tuning, emulation, or game skills.
   - **Layer 2 (`eonplay`, `game-*`):** Launcher and active deep-dive game overrides only (max 200 lines; keep active `game-*` count <= 8). Promote cross-game wins upward to Layer 1 and delete duplicates from Layer 2.
2. **Supersede Conflicts:** REPLACE outdated lines in place and move superseded lines to `ARCHIVE BLOCK` with `[superseded: YYYY-MM-DD]`. Never leave contradictions.
3. **Cold Archive Finished Games:** When a `game-*` project is completed or shelved, move it to `~/ai-memory/archive/games/game-<slug>.md` instead of keeping it active.
4. **Preserve Exact Technical Truth:** Keep verified flags, paths, versions, and commands verbatim. Discard chat fluff and dead-end debugging.

Output strictly 3 sections:

1. **UPDATED SKILL.md** (complete single code block ready to save)
2. **ARCHIVE BLOCK** (demoted lines ready for `~/ai-memory/archive/changelog.md`)
3. **AUDIT** (brief list of boundary moves, conflicts resolved, or `[MISSING]` items)
