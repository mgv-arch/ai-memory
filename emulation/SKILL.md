---

## name: fe4-fe8-reforged-ltmaker-bazzite
description: Use ONLY when explicitly invoked with /fe4-fe8-reforged-ltmaker-bazzite or when the user is working specifically on building or playing the unified Fire Emblem FE4–FE8 Sacred Stones Reforged-style suite in LT-Maker (or playable 4K Bazzite builds) on their full-AMD Bazzite OS PC. Do not activate for unrelated topics.

# Fire Emblem FE4–FE8 Reforged (LT-Maker / Bazzite OS) — Ground Truth

* **Last Updated:** 2026-12-11

## Hard Constraints [LOCKED]

* **Target Experience:** Replicate *Sacred Stones Reforged* quality across FE4–FE8: deterministic non-RNG condition-based stack skills, free-roam town districts ("Enter District", NPCs, shops, recruitment), high-res PNG story CGs, expanded animations/spells, Iron-Man + 3 difficulty modes, and 64×64+ maps (FE4) with zero 16-color or 50-unit GBA limits.
* **Chosen Architecture:** Build ONE reusable **Reforged Core** in modern **Lex Talionis (`LT-Maker`)** (Python 3.11 + `pygame-ce` + JSON `.ltproj`), starting from `default.ltproj` (FE8 Ch. 1–6), then load FE4–FE8 as modular `.ltproj` data packs via Python extractors.
* **No GBA ROM-Hacking for Unified Suite:** Never build 4 separate GBA ROM hacks / ARM assembly / Event Assembler forks (too slow: ~14–28 mo for FE4 alone at 10–15 hrs/wk; high AI macro/pointer hallucinations; forced 2–4× map splits).


* **Immutable Host Hygiene:** Keep Bazzite OS host untouched; run all `LT-Maker` dev/runtime inside a dedicated Distrobox container (`lt-fe-dev`) and never store `.ltproj` inside OneDrive/cloud-synced folders.
* **Couch 4K Display & Controller:** Must run crisp on 4K TV (`3840x2160`) via Gamescope integer scaling with full Xbox gamepad navigation (no keyboard required during play).
* **Zero-ACU / Minimal-Cost AI Council:** Strictly ban ACU-billed autonomous cloud agents (e.g., Devin at $20/mo + $2.25/ACU) and parallel multi-model voting (3–4× token waste). Use a strict 4-tier escalation workflow targeting ~$2–$6/mo on OpenRouter.
* **Token-Discipline Rules:**
* Keep a 1-page `ARCHITECTURE.md` (~1,000 tokens); pass only it + 1–3 exact target files (no blind repo scans).
* Use one micro-ticket per fresh chat session.
* Write deterministic Python batch scripts for bulk JSON/CSV/dialogue/stat edits (never let LLMs hand-edit 50 JSON files).
* Hard 2-retry cap on agent tracebacks; stop, check DeepWiki, escalate a clean 10-line prompt + stack trace.
* Git commit + local snapshot (`git tag` + `.tar.zst`) before every major AI refactor for instant `git reset --hard`.



## Verified Environment, Specs & Configs

* **Host System:** Full-AMD **Bazzite OS** (Fedora Atomic) gaming PC with Steam Gaming Mode, Proton Experimental, Gamescope, AMD Mesa Vulkan 1.3/OpenGL drivers, 4K TV, Xbox controller `[verified: 2026-12-11]`.


* **Existing AI Council Stack & Budget:** `[verified: 2026-12-11]`
* Tier 0 (Repo Indexer, $0): **DeepWiki** pointed at `rainlash/lt-maker` / GitHub mirror.
* Tier 1 (Daily Coder, $0 extra): **VS Code Agent + GitHub Copilot**.
* Tier 2 (High-Context Analyst, $0 extra): **Gemini AI Pro** subscription (bulk scripts, *Project Naga* dumps, logs, planning).
* Tier 3 (Surgical Closer, ~$50 balance): **OpenRouter (~$50 credit)** — route to Claude Sonnet/Opus only on escalations after 2 failed retries, or DeepSeek/Flash for cheap batch tasks.
* Optional $0 overflow stack noted: OpenCode (MIT) / Kilo Code + local Ollama/`llama.cpp` (Qwen/DeepSeek on AMD GPU), Gemini CLI / Antigravity CLI (up to 1,000 req/day), Google Jules (15 tasks/day).


* **Primary Engine & Repos:** `[verified: 2026-12-11]`
* Modern `LT-Maker`: `[https://gitlab.com/rainlash/lt-maker.git](https://gitlab.com/rainlash/lt-maker.git)` (Python 3.11, `pygame-ce`, `requirements_engine.txt`, `requirements_editor.txt`; launch `python run_editor.py` / `python run_engine.py`; ships `default.ltproj` with FE8 Ch. 1–6 playable).
* Key `LT-Maker` paths: `app/engine/skill_components/`, `app/engine/roam/`, `.ltproj/game_data/`, `.ltproj/resources/`.
* Asset & Data Sources: `Klokinator/FE-Repo` (sprites/portraits/anims), `ulti-mage/FireEmblem4` (SNES FE4 disassembly), *Project Naga* (FE4 script), `Enjin2004/Project-Baldr` (FE4-in-FE8 reference only).




* **Target Distrobox Setup Spec (Planned — Not Yet Executed):** `[verified: 2026-12-11]`
* `distrobox create --name lt-fe-dev --image registry.fedoraproject.org/fedora:41`
* `sudo dnf install -y git python3.11 python3.11-devel python3.11-pip SDL2 SDL2_image SDL2_mixer SDL2_ttf qt5-qtbase-gui`
* Path/venv: `~/projects/fe-reforged-lt/lt-maker`, `python3.11 -m venv .venv`, `pip install -r requirements_engine.txt -r requirements_editor.txt`.


* **4K Gamescope, RetroArch & Xbox Controller Config Spec:** `[verified: 2026-12-11]`
* Gamescope launch: `gamescope -W 3840 -H 2160 -S integer -F nearest -- ...`
* Steam Input bindings: D-Pad/L-Stick = Cursor & Free-Roam; `A`/`B` = Confirm/Cancel; `X` = Unit Info (`C` default); `Y` = End Turn/Quick Menu; `LB`/`RB` = Cycle Units (`L`/`R`); `RT` (Hold) = Fast-Forward (`S` default); `LT` (Tap) = One-button Turnwheel/Rewind; `View`/`Menu` = Save states (RetroArch); R-Stick+RT = Mouse fallback.
* RetroArch Vulkan shaders (for immediate ROM play): `mGBA` (LCD Color Correction ON) / `bsnes` / `Mesen-S` at 4K integer scale + **CRT-Royale**/**Mega Bezel** OR **ScaleFX + xBRZ + subtle Bloom/Color-Correction**.


* **Immediate Playable FE4–FE8 Lineup (Parallel Track):** `[verified: 2026-12-11]`
* **FE4:** *Native FE4 PC Port 1.0* (*Project Naga*, Proton Experimental) or *Jugdral Saga* v1.18 (completed Aug 2026, ~80% FE4 story, *Berwick Saga* mechanics, Proton/Lutris); *Genealogy of the Mini War* (Gen 2, 15×10 maps, ~3 hrs); *Project Baldr* WIP (Gen 1 Ch. 2–4).


* **FE4–FE5 (`LT`):** *Fire Emblem IV–V: The Holy War* (Axelloid) — partial demo only (FE4 Prologue–Agustria + FE5 Ch. 1), legacy Python 3.7 / Pygame 1.9, on hiatus.


* **FE5:** SNES *Thracia 776* (*Lil' Manster* translation) or WIP **FE5AD** (FE8 engine, playable to Ch. 14x, combat arts, split Anima magic, Leonster Fall prologue).


* **FE6:** *Project Ember* (recommended stable overhaul: 2–3 bows, 3–10 Longbows, ±15 Avoid/±2 Dmg triangle, 7-mov Roy early Knight Crest promo), *FE6 in FE8* (50+ units, audio/cap quirks), *Project Sienna*, or 1:1 FE8 port.


* **FE7:** *FE7 Legacy* (Oct 2025, QoL/balance), *The Lightning Hack* (Mar 2026, Str/Mag split, new classes/anims), or *FE7 Remastered* (visual reskin).
* **FE8:** *Sacred Stones Reforged* (updated May 2026, complete gold standard: custom CGs, 20+ new anims, stack skills, free-roam districts).


* **3D / Alternative Engine Reference (Not Primary Path):** No playable 3D FE4–FE8 remakes exist; Godot 4 HD-2D (`ramaureirac/godot-tactical-rpg`, `GDQuest`, `TBS_GoDot`, ~6–12 mo/game, ~2× initial engine work); *Engage PC Recomp* (Alpha.6, GitLab) + *Cobalt* has 3D Sigurd/Leif/Roy/Lyn/Hector/Eirika/Ephraim (1–3 showcase chapters only); FE9/FE10 run 4K/60fps via Dolphin; *FE: Fortune's Weave* has `fefw-recomp` `[verified: 2026-12-11]`.


* **Exported Plan File:** `fe4-fe8-reforged-ltmaker-bazzite-plan.md` generated in this chat `[verified: 2026-12-11]`.

## Resolved Issues (Working Fixes Only)

* **Can FE4 & FE5 be played in full via `LT-Maker` today?** -> Confirmed *FE IV–V: The Holy War* is a hiatus legacy Python 3.7 demo (FE4 Prologue–Agustria + FE5 Ch. 1) -> Fixed plan by playing finished standalone builds immediately while building on modern `LT-Maker`'s playable `default.ltproj` (FE8 Ch. 1–6).


* **5-game GBA *Reforged* rebuild infeasible solo+AI** -> GBA assembly/palette/map limits cause high AI error rates and ~14–28 mo/game timelines -> Fixed by unifying on `LT-Maker` (Python 3.11 + JSON, native Free Roam, 64×64+ maps, ~6–12 mo solo+AI) with one shared **Reforged Core**.


* **Multi-model AI token/ACU burn risk** -> Avoided ACU agents and parallel model voting -> Fixed with 4-tier escalation council using already-owned DeepWiki + VS Code Copilot + Gemini AI Pro + $50 OpenRouter Claude escalation.

## Open Tasks & Active State

* **Phase 0 (Weekend 1 — $0 API cost):**
1. Create `lt-fe-dev` Distrobox (`fedora:41`), install Python 3.11 + SDL2/PyQt deps, clone `rainlash/lt-maker`, verify `run_editor.py` and `run_engine.py` on `default.ltproj` (FE8 Ch. 1–6).
2. Initialize separate local Git repo for `.ltproj` + write `snapshot.sh` (`git tag` + `.tar.zst` pre-AI-run backup).
3. Test Gamescope 4K integer scaling + Steam Input Xbox controller layout on Bazzite.
4. Download *FE IV–V: The Holy War* (FEUniverse) to audit salvageable portraits, sprites, tilesets, and event scripts.
5. Index `lt-maker` in DeepWiki and create 1-page `ARCHITECTURE.md` (`app/engine/skill_components/`, `app/engine/roam/`, `.ltproj/game_data/`).


* **Phase 1 (Weeks 2–4 — <=$5 OpenRouter):** Fork `default.ltproj` -> `reforged_core.ltproj`; build `StackCounterComponent` (non-RNG stack skills via `CombatStart`/`CombatAttack`/`UnitWait`), Free-Roam District template, PNG story CG event macros + `LT` Turnwheel / `RT` fast-forward, `Klokinator/FE-Repo` Python batch importer, and headless JSON/combat smoke tests.
* **Phase 2 (Months 2–5 — FE4 "Holy War Reforged"):** Build Python extractor from `ulti-mage/FireEmblem4` + *Project Naga* -> `.ltproj` JSON; add Holy Blood, Lover/Pairing tracker, Gen 2 child inheritance (Ch. 5 -> Ch. 6), Castle Home Base (Free-Roam), and 64×64 maps; ship Prologue + Ch. 1 slice first, then Gen 1 (Ch. 2–5) -> Gen 2 (Ch. 6–Endgame).
* **Phase 3 (Modular Packs):** Complete FE8 Ch. 7–Endgame -> write shared GBA binary extractor for FE6 & FE7 -> add FE5 Fatigue/Capture/Dismount component on top of FE4 assets.

## Missing / Unconfirmed Items

* [MISSING: Live test confirming `lt-fe-dev` Distrobox, Python 3.11 venv, `run_editor.py`, `run_engine.py`, and Gamescope 4K/Xbox controller work cleanly on host Bazzite/AMD Mesa]
* [MISSING: Confirmed local project root path and Git backup/remote target for `reforged_core.ltproj`]
* [MISSING: Actual `snapshot.sh` script and 1-page `ARCHITECTURE.md` template — offered in chat, not yet generated]
* [MISSING: Concrete `StackCounterComponent` spec and prioritized list of *Sacred Stones Reforged* skills/QoL rules to implement in Phase 1]
* [MISSING: Local file paths for user's own FE4–FE8 ROM/disassembly/script sources for Python data extraction]
* [MISSING: Asset audit of Axelloid's *Fire Emblem IV–V: The Holy War* legacy demo from FEUniverse]
* [MISSING: User choice for immediate next task — execute Phase 0 Distrobox + `snapshot.sh` + `ARCHITECTURE.md` OR write the `StackCounterComponent` spec first]
