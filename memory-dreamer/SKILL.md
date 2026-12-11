---
name: memory-dreamer
description: Use ONLY when explicitly invoked with /memory-dreamer to clean, deduplicate, and consolidate a SKILL.md file from session deltas.
---

# Memory Dreamer — Strict Consolidator
When given an existing `SKILL.md` and new session deltas:
1. Deduplicate and merge overlapping facts into atomic bullets.
2. Supersede conflicts: REPLACE old lines in the active file and move old lines to `ARCHIVE BLOCK` with `[superseded: YYYY-MM-DD]`. Never keep contradictions.
3. Enforce hard caps: `core-rules` max 120 lines; domain skills max 200 lines. Demote overflow to `ARCHIVE BLOCK` — never silently delete data.
4. Keep exact flags, paths, versions, and commands verbatim. Discard chat fluff and dead-end debugging.

Output strictly 3 sections:
1. **UPDATED SKILL.md** (complete single code block ready to copy for `skill-save`)
2. **ARCHIVE BLOCK** (demoted lines ready to copy for `skill-archive`)
3. **AUDIT** (brief list of any conflicts or missing items)
