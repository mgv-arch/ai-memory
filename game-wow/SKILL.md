---
name: game-wow
description: Use ONLY when explicitly invoked with /game-wow or when working specifically on building, updating, optimizing, or playing the locally hosted offline World of Warcraft Forever server (TrinityCore + Playerbots, Windows PowerShell updater/snapshot/rollback pipeline, and ConsolePort). Do not activate for unrelated topics.
---

# WoW Forever Local Offline Server (TrinityCore + Playerbots)

- **Last Updated:** 2026-12-14
- **Inherits:** Global offline/snapshot principles from `/core-rules` and A/V/couch standards from `/gaming-pc`.

## Hard Constraints [LOCKED]

- **Build Locally From Scratch:** Compile C++ server (`TrinityCore` + Playerbots), configs, and MySQL DBs locally; use concurrent Cloud AI (never a local LLM during dev/play so 100% of CPU/GPU/VRAM drives the client and server, supporting `.server reload` / `.db reload`).
- **Pay-As-You-Go Cloud AI & Human-in-the-Loop:** VS Code (`Continue.dev` / `Cline`) + `OpenRouter.ai` API (or Cursor Pro). Never run unsupervised autonomous compile loops.
- **Pre-Update Atomic Snapshot & 2-Option Failure Flow:** Capture Git commit hash, compiled binaries/configs, and `auth`/`characters`/`world` MySQL dumps before every update. On MSBuild failure: `[1]` copy `build_errors.log` to clipboard + open AI IDE + retry loop, or `[2]` auto-rollback code, DBs, binaries, and frozen client, then launch stable game.
- **Decouple Client From Battle.net:** Never patch on Blizzard patch day; wait for TrinityCore opcode support and freeze the stable client via zero-copy `Rename-Item` before Battle.net installs a new build.
- **One-Click Self-Elevated UX:** `WoW_Ultimate_Updater.ps1` must auto-elevate to Administrator (UAC) from a single desktop shortcut.
- **Target Experience:** Retail-like living bot world (roaming, leveling, AH economy, dungeons/raids), 4K HDR 60+ FPS, native couch gamepad via `ConsolePort`.

## Verified Toolchain, Configs & Pipeline [verified: 2026-12-11]

- **Target Future Rig Note:** Scoped for Windows PC / future AMD Ryzen 10000X3D + RX 10000-series + 4K OLED HDMI 2.2 (current home theater: TCL 55R655 + Samsung HW-Q800A + Xbox Series X pad).
- **Windows Toolchain:** Visual Studio 2022 Community (Desktop C++), CMake, Git, MySQL Server, HeidiSQL, VS Code (`Cline`/`Continue.dev` + OpenRouter) or Cursor IDE.
- **Client, Add-Ons & Repos:** WoW Forever client (Beta `1.60.1.70450` / Nov 2026 build); `ConsolePort` in `_forever_\Interface\AddOns` (Interact on `A`/`X`); reference repack `Karrz-playerbots-wow-forever` (`C:\WoWForever`, `/fb` UI); repos: `mod-playerbots`, `TrinityCore-NPCBots`.
- **Graphics & Console Overrides:** DX12, Ray Traced Shadows `High`, AMD FSR `Native/Quality`:

```text
/console groundEffectDensity 256
/console groundEffectDist 320
/console horizonStart 4000
/console shadowMode 4
/console RenderScale 1
```

- **Updater Script Core (`WoW_Ultimate_Updater.ps1`):**

```powershell
# Self-elevation header (shortcut: powershell.exe -ExecutionPolicy Bypass -File "C:\Users\YourName\Desktop\WoW_Ultimate_Updater.ps1")
if (-Not ([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)) {
    Start-Process powershell.exe -ArgumentList "-ExecutionPolicy Bypass -File `"$PSCommandPath`"" -Verb RunAs
    exit
}
$WoWDevFolder = "C:\WoWDev\TrinityCore"; $BuildFolder = "C:\WoWDev\TrinityCore\build"
$ServerFolder = "C:\WoWServer"; $SnapshotBase = "C:\WoWDev\Snapshots"; $GameClientFolder = "C:\Games\WoWForever"
$Timestamp = Get-Date -f "yyyyMMdd_HHmmss"; $CurrentSnapshot = "$SnapshotBase\Snapshot_$Timestamp"
$ClientBackupName = "WoWForever_Backup_$Timestamp"; $IsMajorUpdate = $false

# Phase 1 (On major update Y): Rename-Item -Path $GameClientFolder -NewName $ClientBackupName
# Phase 2 (Snapshot): $SafeCommitHash = git rev-parse HEAD; Copy-Item "$ServerFolder\*" "$CurrentSnapshot\ServerFiles" -Recurse -Force; mysqldump auth/characters/world
# Phase 3 (Build): git pull origin master; cmake ../ -DCMAKE_INSTALL_PREFIX=$ServerFolder; msbuild TrinityCore.sln /p:Configuration=Release /m /fl /flp:logfile=build_errors.log;errorsonly
# Phase 4 (Rollback [2]): git reset --hard $SafeCommitHash; restore SQL dumps + ServerFiles; if ($IsMajorUpdate) restore $ClientBackupName
# Phase 5 (Launch): Start-Process "$ServerFolder\worldserver.exe"; Start-Process "C:\Games\WoWForever\Wow.exe"
```

## Resolved Issues (Working Fixes Only)

- Local LLM VRAM starvation -> Use concurrent Cloud AI (OpenRouter PAYG).
- Battle.net client version lockout -> Zero-copy `Rename-Item` freeze gated behind interactive `Y/N` major-patch prompt.
- Silent MySQL/permission errors -> Admin UAC self-elevation + MSBuild `errorsonly` log auto-copied to clipboard.

## Open Tasks & Missing Items

- Replace placeholders (`YourName`, `yourpassword`, paths, IDE binary), replace PowerShell 5.1 `Pause "..."` with `Read-Host`, and add `INSTALL` target copy + `bnetserver.exe`/`authserver.exe` startup + 30-day snapshot pruning.
- Clone TrinityCore + Playerbots, compile, initialize MySQL DBs, tune `playerbots.conf`/`worldserver.conf`, and build class `ConsolePort` layout.
- `[MISSING: Actual Windows username, MySQL root password, verified local paths, exact Git repo URLs/branches/CMake flags, and selected player class/spec]`
