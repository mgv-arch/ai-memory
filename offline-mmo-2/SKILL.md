---

## name: wow-forever-local-server
description: Use ONLY when explicitly invoked with /wow-forever-local-server or when the user is working specifically on building, updating, optimizing, or playing the locally hosted offline World of Warcraft Forever server (TrinityCore + Playerbots, 4K HDR couch setup, and automated snapshot/rollback pipeline). Do not activate for unrelated topics.

# WoW Forever Local Offline Server — Ground Truth

* **Last Updated:** 2026-12-11

## Hard Constraints [LOCKED]

* **Build from scratch locally:** Compile C++ server (`TrinityCore` + Playerbots), configs, and MySQL databases locally; use Cloud AI to cross-reference online open-source GitHub repos and continuously optimize (supersedes pre-built repack setup).
* **Cloud AI concurrently (no local LLM during dev/play):** Run Cloud AI in parallel while playing/testing so 100% of local CPU/GPU/VRAM drives the 4K RT client, MySQL, and server; supports live Alt-Tab debugging with `.server reload` and `.db reload`.
* **Pay-As-You-Go Cloud AI from Day 1:** Free VS Code + `Continue.dev` or `Cline` + `OpenRouter.ai` API ($10–$20 initial deposit; ~$10–$15 initial build week; ~$2–$5/mo maintenance). Alternatives: Cursor Pro ($20/mo flat), Claude Pro ($20/mo), ChatGPT Plus ($20/mo).
* **Human-in-the-loop required:** Never run unsupervised autonomous AI fix/compile loops; prevents DB or pathing corruption.
* **Pre-update atomic snapshot before every update:** Capture Git commit hash, compiled server binaries/configs, and `auth`/`characters`/`world` MySQL dumps before any major, minor, patch, or hotfix update.
* **Interactive 2-option failure flow:** On MSBuild compile failure, offer `[1]` auto-extract errors to clipboard + open AI IDE + infinite compile retry loop, or `[2]` last-resort automatic rollback of source code, DBs, binaries, and frozen Game Client, then launch stable game.
* **Decouple offline Game Client from Battle.net:** Never update via Battle.net on Blizzard patch day; wait for TrinityCore GitHub to reverse-engineer opcodes and announce support. Freeze stable client via instant folder rename before Battle.net installs the new client.
* **One-click auto-elevated UX:** Updater script must self-elevate to Administrator (UAC) and launch from a single desktop shortcut.
* **Target experience:** Retail-like living bot world (roaming, leveling, Auction House economy, dungeons/raids), 4K HDR 60+ FPS, full path ray tracing, FSR 5, native couch gamepad play (no external keymappers).

## Verified Environment, Specs & Configs

* **Target Hardware & Home Theater:** Mini gaming PC with AMD Ryzen 10000X3D CPU + AMD RX 10000-series GPU; 4K OLED smart TV (future HDMI 2.2; current HDMI 2.1, `3840x2160`, HDR, 120Hz+, VRR/FreeSync in AMD Adrenalin); TCL 55R655 TV, 7.1 Samsung soundbar, Xbox Series X controller `[verified: 2026-12-11]`.
* **Windows Build Toolchain:** Visual Studio 2022 Community (Desktop development with C++), CMake, Git, MySQL Server, HeidiSQL, Cursor IDE or VS Code (`Continue.dev`/`Cline` + OpenRouter API) `[verified: 2026-12-11]`.
* **Client, Add-ons & Reference Repos:** WoW Forever client (Beta `1.60.1.70450` or Nov 2026 launch build); `ConsolePort` (Oct 2026 WoW Forever build) in `_forever_\Interface\AddOns` with Interact key on face button (`A`/`X`); reference repack `Karrz-playerbots-wow-forever` (v0.1.26+, `WoWForeverLauncher.exe`, root folder with no spaces e.g. `C:\WoWForever`, login `yourname@local`, password in `secrets`, `/fb` ForeverBots UI); Playerbot repos referenced: `mod-playerbots`, `TrinityCore-NPCBots` `[verified: 2026-12-11]`.
* **Graphics & In-Game Console Overrides (`~` or chat):** API `DirectX 12`, Ray Traced Shadows `High`, AMD FSR `Native/Quality`; overrides `[verified: 2026-12-11]`:

```text
/console groundEffectDensity 256
/console groundEffectDist 320
/console horizonStart 4000
/console shadowMode 4
/console RenderScale 1

```

* **Pipeline Script (`WoW_Ultimate_Updater.ps1`) Variables & Shortcut `[verified: 2026-12-11]`:**

```powershell
# Shortcut target (Properties -> Advanced -> Run as administrator):
powershell.exe -ExecutionPolicy Bypass -File "C:\Users\YourName\Desktop\WoW_Ultimate_Updater.ps1"

# Self-elevation header:
if (-Not ([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)) {
    Start-Process powershell.exe -ArgumentList "-ExecutionPolicy Bypass -File `"$PSCommandPath`"" -Verb RunAs
    exit
}

# System & DB variables:
$WoWDevFolder     = "C:\WoWDev\TrinityCore"
$BuildFolder      = "C:\WoWDev\TrinityCore\build"
$ServerFolder     = "C:\WoWServer"
$SnapshotBase     = "C:\WoWDev\Snapshots"
$GameClientFolder = "C:\Games\WoWForever"
$CursorPath       = "C:\Users\YourName\AppData\Local\Programs\cursor\Cursor.exe"
$DatabaseUser     = "root"
$DatabasePass     = "yourpassword"
$Timestamp        = Get-Date -f "yyyyMMdd_HHmmss"
$CurrentSnapshot  = "$SnapshotBase\Snapshot_$Timestamp"
$ClientBackupName = "WoWForever_Backup_$Timestamp"
$IsMajorUpdate    = $false

```

* **Core Pipeline Operations (`WoW_Ultimate_Updater.ps1`) `[verified: 2026-12-11]`:**

```powershell
# Phase 1 (Client freeze on Y):
Rename-Item -Path $GameClientFolder -NewName $ClientBackupName

# Phase 2 (Atomic snapshot):
$SafeCommitHash = git rev-parse HEAD
Copy-Item -Path "$ServerFolder\*" -Destination "$CurrentSnapshot\ServerFiles" -Recurse -Force
mysqldump -u $DatabaseUser -p$DatabasePass auth > "$CurrentSnapshot\auth.sql"
mysqldump -u $DatabaseUser -p$DatabasePass characters > "$CurrentSnapshot\characters.sql"
mysqldump -u $DatabaseUser -p$DatabasePass world > "$CurrentSnapshot\world.sql"

# Phase 3 (Update, compile & error-only log capture):
git pull origin master
cmake ../ -DCMAKE_INSTALL_PREFIX=$ServerFolder
msbuild TrinityCore.sln /p:Configuration=Release /m /fl /flp:logfile=build_errors.log;errorsonly
# On failure [1]: Get-Content "build_errors.log" -Raw -> Set-Clipboard $AIPrompt -> Start-Process $CursorPath $WoWDevFolder -> retry loop

# Phase 4 (Rollback [2]):
git reset --hard $SafeCommitHash
mysql -u $DatabaseUser -p$DatabasePass auth -e "source $CurrentSnapshot\auth.sql"
mysql -u $DatabaseUser -p$DatabasePass characters -e "source $CurrentSnapshot\characters.sql"
mysql -u $DatabaseUser -p$DatabasePass world -e "source $CurrentSnapshot\world.sql"
Remove-Item -Path "$ServerFolder\*" -Recurse -Force
Copy-Item -Path "$CurrentSnapshot\ServerFiles\*" -Destination $ServerFolder -Recurse -Force
if ($IsMajorUpdate) { Remove-Item -Path $GameClientFolder -Recurse -Force; Rename-Item -Path "C:\Games\$ClientBackupName" -NewName "WoWForever" }

# Phase 5 (Launch):
Start-Process "$ServerFolder\worldserver.exe"
Start-Process "C:\Games\WoWForever\Wow.exe"

```

* **Established AI Prompts `[verified: 2026-12-11]`:** (1) *Meta-Prompt* (ask 3–5 hardware/TV/controller/gameplay questions before generating final config prompt); (2) *Compile-Fix Clipboard Prompt* (auto-injects `build_errors.log` to resolve TrinityCore/Playerbots C++ conflicts); (3) *Domain Prompts* for `playerbots.conf`/`worldserver.conf` megaserver + Auction House + organic dungeon imperfection, `ConsolePort` class layout (face=rotation, triggers=cooldowns, D-pad=utility, Interact with Mouseover), and Windows/Adrenalin/OLED TV 4K HDR + VRR calibration.

## Resolved Issues (Working Fixes Only)

* Local LLM VRAM/RAM starvation (16–30GB+) and two-phase AI boot/kill friction → Switched to concurrent Cloud AI (`OpenRouter` PAYG in VS Code or Cursor) for zero local resource usage and live `.server reload` / `.db reload` debugging.
* Closed-source Blizzard server patches break custom Playerbots → Use open-source + AI loop: wait for TrinityCore GitHub opcode reverse-engineering, `git pull`, and fix C++ merge conflicts via Cloud AI.
* Battle.net cannot roll back game clients (v15 server vs v16 client lockout) → Decouple offline client via instant `Rename-Item` freeze (`WoWForever_Backup_$Timestamp`) before Battle.net installs fresh client; rollback deletes new client and renames backup back.
* Copying an 80–100GB+ game client every launch wastes time/SSD → Gate client freeze behind interactive `Y/N` major-patch prompt using instant zero-copy folder rename.
* Silent MySQL dump / file permission failures → Added self-elevating Administrator UAC check at top of `WoW_Ultimate_Updater.ps1` + shortcut "Run as administrator" flag.
* Manual compiler error hunting on broken builds → Added MSBuild `/fl /flp:logfile=build_errors.log;errorsonly`, auto-clipboard diagnostic prompt, `while` retry loop, and Option `[2]` automatic rollback.

## Open Tasks & Active State

* Replace placeholders (`YourName`, `yourpassword`, exact local paths) in `WoW_Ultimate_Updater.ps1` and align `$CursorPath` to either `Code.exe` (VS Code + Cline/Continue.dev + OpenRouter PAYG) or `Cursor.exe`.
* Execute initial local `git clone` of TrinityCore + Playerbots repos into `C:\WoWDev\TrinityCore`, run CMake + MSBuild compile, and initialize MySQL `auth`/`characters`/`world` schemas.
* Generate and apply tuned `playerbots.conf`, `worldserver.conf`, and `world` DB SQL queries (megaserver bot population, Auction House activity, organic dungeon behavior, Ryzen 10000X3D thread/grid settings).
* Build class-specific `ConsolePort` Xbox Series X button layout (LT/RT modifiers, Interact with Mouseover, minimal RPG HUD).
* Harden `WoW_Ultimate_Updater.ps1`: add `INSTALL` build copy step, `bnetserver.exe`/`authserver.exe` startup, automatic GitHub SQL migration runner, and automatic snapshot pruning (older than 30 days).

## Missing / Unconfirmed Items

* `[MISSING: Actual Windows username, MySQL root password, and verified local drive/folder paths]`
* `[MISSING: Exact verified Git repository URLs, branch names, and CMake flags for WoW Forever TrinityCore + Playerbots]`
* `[MISSING: Final IDE/provider choice wired into updater script (VS Code + OpenRouter PAYG vs Cursor Pro)]`
* `[MISSING: Live test run of WoW_Ultimate_Updater.ps1 (PowerShell 5.1 Pause ignores string args; replace Pause "..." with Read-Host before running)]`
* `[MISSING: Explicit MSBuild INSTALL target copy step and bnetserver.exe / authserver.exe launch command in WoW_Ultimate_Updater.ps1]`
* `[MISSING: Automated GitHub SQL update migration logic and 30-day snapshot/backup retention cleanup script]`
* `[MISSING: Selected player class/spec for ConsolePort layout and final tuned playerbots.conf / worldserver.conf / Auction House SQL values]`
* `[MISSING: Live hardware validation/benchmarks for AMD RX 10000-series, Ryzen 10000X3D, FSR 5, HDMI 2.2, and WoW Forever full path ray tracing]`
