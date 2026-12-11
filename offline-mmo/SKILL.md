---

## name: jx2-bazzite-offline-remaster
description: Use ONLY when explicitly invoked with /jx2-bazzite-offline-remaster or when the user is working specifically on the offline localhost Justice Xwar 2 (JX2 Sabay) private server, Bazzite OS KVM/Wine setup, 5-sect companion party, or stability-first remaster. Do not activate for unrelated topics.

# JX2 Sabay Offline Remaster (Bazzite OS) — Ground Truth

* **Last Updated:** 2026-12-11

## Hard Constraints [LOCKED]

* **Stability-First "Outside-In Remaster + Zero-Touch Core":** Zero regression risk is top priority. Perform all visual, audio, and controller remastering outside the game engine on Linux; keep all native quest storylines (*Beginner*, *Yan's Gate*, *Dali Kingdom*, *FengXiang*, *Western Point*, *Sect Master* trials, side quests), native PvE content, completionist content, and native 5-party mechanics 100% authentic and intact.
* **Explicitly Cut / Backlogged (Tier 4 — DO NOT IMPLEMENT):** Rewriting/pruning 50–70% of vanilla quests; Warbands or SQL schema edits to `Goddess`/`PaySys`; ESO Stickerbook, salvage sinks, Heroic World Tier auras, custom companion loyalty arcs; 300+ open-world fighting SimBots; external LLM banter, Neural TTS, or World Economy daemons; engine-impossible action dodge-rolls, hit-stop, or physics-gliding mounts.
* **Additive Over Invasive:** Never modify existing quest or drop tables when an additive NPC vendor or `hero_flute.lua` menu works; use 1 toggleable XP/Armory buff scroll rather than mass-editing quest scripts.
* **Bazzite Immutability & Offline Lock:** Avoid unnecessary `rpm-ostree` host layering (use Distrobox for `qemu-img`); bind the server VM strictly to an isolated host-only virtual subnet (`virbr0`) with zero internet access.
* **Mandatory Snapshot & Lint Gate:** Trigger automated VM + DB + Wine prefix snapshots before every edit; run the Python TSV/no-BOM/Lua-4.0 linter before every `?gm ds ReloadAllScript()` hot-reload.
* **Kingsoft JX2 Engine Rules:**
* Embedded Lua 4.0 / early 5.0 only: no Lua 5.3/5.4 operators (`//`, bitwise `&`, `goto`) or unregistered `require`; prefer `getn(t)` over `#t`.
* `/settings/*.txt` files are strictly Tab-Separated Values (`\t`); never convert tabs to spaces.
* Preserve repack legacy single-byte/DBCS encoding (`Windows-1252` / `GBK` / `VISCII`); UTF-8 BOM (`\xef\xbb\xbf`) crashes `gameserver`.
* Client/Server sync: mirror any edit in `/gs/settings/item/` or `/gs/settings/npcs.txt` to client `settings/` or `.pak`.





## Verified Environment, Specs & Configs

* **Host & Peripherals:** All-AMD mini gaming PC on Bazzite OS 44+ (immutable Fedora gaming distro), AMD CPU (SVM Mode in BIOS), AMD Radeon GPU (RADV Mesa Vulkan), 4K HDR TV (OLED / TCL 55R655), 7.1 Samsung soundbar, Xbox Series X & AL-N35 couch gamepads; no macOS/iOS. `[verified: 2026-12-11]`
* **Dev Tooling:** VS Code Agent Mode (parallel subagents, background sessions) + Cline/Continue.dev with multi-model council (Claude, Gemini AI Pro, DeepWiki, GitHub Copilot, OpenRouter). `[verified: 2026-12-11]`
* **Zero-Layering `.vmdk` -> `.qcow2` Conversion (Distrobox):**
* `distrobox create -i fedora:latest -n vm-tools && distrobox enter vm-tools && sudo dnf install -y qemu-img`
* `qemu-img convert -p -f vmdk -O qcow2 <base_descriptor.vmdk> jx2-server.qcow2` (for split VMDKs like `centos-s001.vmdk`, always target the small base descriptor `centos.vmdk`, never `-s001` or `-flat`)
* `qemu-img info jx2-server.qcow2 && qemu-img check jx2-server.qcow2` `[verified: 2026-12-11]`


* **Bazzite 44+ Virtualization (KVM/libvirt removed from base OS):**
* Option A (Flatpak user-session, zero reboot): `flatpak install flathub org.virt_manager.virt-manager org.virt_manager.virt-manager.Extension.Qemu` (`File -> Add Connection -> QEMU/KVM user session`).
* Option B (Host `libvirt` for custom `virbr0` subnets `192.168.122.x` / `192.168.1.x` / `192.168.200.x`): rebase to `bazzite-dx`, OR `rpm-ostree install qemu-kvm libvirt qemu-img && systemctl reboot`, then `ujust setup-virtualization`.
* Crucial CentOS 6/7 boot config: check `Customize configuration before install`, change Disk 1 bus from `VirtIO` to `SATA` or `IDE`, and match NIC MAC/static IP to repack subnet. `[verified: 2026-12-11]`


* **Server & Client Architecture:**
* Server daemons (CentOS/Ubuntu VM): `Goddess`, `Bishop`, `S3Relay`, `GameServer`, plus `PaySys` (native Linux or Windows `PaySys.exe` via Wine on host bridge e.g. `192.168.122.1`).
* Server paths: `/home/jx2/gs/settings/`, `/home/jx2/gs/script/`, `/script/item/hero_flute.lua`, `/script/missions/*` (`cangjian`, `taixu`, `liangshan`, `wanjianzhong`, `taiyi`).
* Client: `so2game.exe` in Lutris/Bottles (Proton-GE/Wine-GE + DXVK for D3D8/D3D9->Vulkan + `corefonts`/Khmer fonts via `winetricks`), pointed to VM IP via `settings/server_list.ini`. `[verified: 2026-12-11]`


* **Approved Tier 1 — Zero-Risk External Remaster (Include 100%):**
* Automated VM + DB + Wine prefix snapshots.
* DXVK + Gamescope (`-S integer` or `-F fsr`) + `vkBasalt` (CAS/SMAA).
* External couch gamepad layer (right-stick cursor, `RT` click, `LT`/`RT` hotbar chords for `F1–F10`, rear AL-N35 shortcuts for Hero's Flute/Escape) + KWin GPU magnifier for 2005 bitmap text on 4K TV.
* PipeWire 7.1 surround mix + isolated host-only `virbr0` networking. `[verified: 2026-12-11]`


* **Approved Tier 2 — Minimal-Risk Authentic Core (Include 100%):**
* Untouched native quests + clean Sabay English `.pak` localization merge.
* Native 5-person party via 4 real background `so2game.exe` clients on `127.0.0.1` under `xvfb-run` in Wine (native Emei *Lotus* buffs, Cui Yan auras, 5-sect dungeon triggers) + `hero_flute.lua` IPC (`/tmp/jx2_bot_stance.cmd`) for summon/warp/follow/hold/dismiss; default roster: Shaolin Tank (`ZenMaster_Huyen`), Emei Healer (`Fairy_ThanhTam`), Cui Yan Support (`Zither_NhuocLan`), Kunlun Control (`Thunder_DaoNhan`), Tang Clan Burst (`Shadow_Duongliet`).
* Exactly 5 surgical F2P->Premium tweaks: (1) dungeon daily `GetTask` caps `2–3` -> `99`, (2) enhancement +1..+15 `100%` no-break with scaled gold/material costs, (3) Living Skill stamina drain `0` + `5x` XP, (4) 1 additive QoL vendor/Flute option selling *Nine-Turn Revival Pills*, *Tianjiao Tokens*, *Shenxing Baojian*, and Golden Chest keys for gold, (5) 1 toggleable XP/Armory buff scroll (~5x–8x quest/dungeon pace, 15x alt Armory lap, 120–160 hr completionist envelope).
* Capped Lua Town SimBots: 40–80 `CreateNpc` entities per main city (*BianJing*, *ChengDu*, *QuanZhou*, *Dali*) with stalls and idle/short-patrol loops. `[verified: 2026-12-11]`


* **Optional Tier 3 — Strictly Post-Golden Baseline:** Additive Sabay V18.1–V18.4 boss backports (*White Tiger King*, *Scorpion King*, *Giant Toad*, *Christmas Snow Monster*) via `Jx2 Resource Manager v3+` on unused IDs; smarter hazard-avoidance bot logic. `[verified: 2026-12-11]`
* **Verified JX2 C-Lua API & Hot-Reload:** `Say`, `Talk`, `Msg2Player`, `AddGlobalNews`, `GetWorldPos`, `NewWorld`, `CreateNpc`, `SetNpcLifeTime`, `SetNpcScript`, `SetCampToNpc`, `GetTeamSize`, `GetTeamMember`, `PlayerIndex`, `SetFightState`, `GetCamp`, `openfile`/`write`/`closefile`; hot-reload command: `?gm ds ReloadAllScript()`. `[verified: 2026-12-11]`
* **Repack & Asset Download Sources:**
* Book of Eopi index: `[https://book.loliteam.net/tong-hop-vo-lam-2](https://book.loliteam.net/tong-hop-vo-lam-2)`
* Primary target (2017 Offline): `[https://book.loliteam.net/tong-hop-vo-lam-2/server-jx2-2017-phien-ban-offline](https://book.loliteam.net/tong-hop-vo-lam-2/server-jx2-2017-phien-ban-offline)`
* Stability fallback (2014 Offline): `[https://book.loliteam.net/tong-hop-vo-lam-2/server-jx2-2014-phien-ban-offline](https://book.loliteam.net/tong-hop-vo-lam-2/server-jx2-2014-phien-ban-offline)`
* Audit-only demo (2021 Offline — missing-script caveats): `[https://book.loliteam.net/tong-hop-vo-lam-2/server-jx2-2021-phien-ban-offline](https://book.loliteam.net/tong-hop-vo-lam-2/server-jx2-2021-phien-ban-offline)`
* Local account registration web tool: `[https://book.loliteam.net/tong-hop-vo-lam-2/website-tai-khoan-choi-offline](https://book.loliteam.net/tong-hop-vo-lam-2/website-tai-khoan-choi-offline)`
* RaGEZONE 1-click Linux thread: `[https://forum.ragezone.com/threads/release-jx2-1-click-full-linux-tutorials.1170962/](https://forum.ragezone.com/threads/release-jx2-1-click-full-linux-tutorials.1170962/)`
* Official Sabay Cambodia client (English `.pak` source): `[https://download.sabay.com.kh/jx2/](https://download.sabay.com.kh/jx2/)` (`/jx2/client/`). `[verified: 2026-12-11]`


* **Lean ETA (Tier 1 + Tier 2 in VS Code Agent Mode):** Playable Act I remaster: 1.5–2.5 days (~6–10 active hrs); verified Golden Baseline: 3–5 days (~14–22 active hrs); optional Tier 3 V18.x bosses: +1–2 days. `[verified: 2026-12-11]`



## Resolved Issues (Working Fixes Only)

* Bazzite 44+ lacks `qemu-img` and `libvirt` in base image -> Run `qemu-img` inside a temporary `fedora:latest` Distrobox container; host VM via Flatpak Virt-Manager + QEMU extension, `bazzite-dx`, or `rpm-ostree install qemu-kvm libvirt qemu-img` + `ujust setup-virtualization`.
* CentOS 6/7 VMware repacks drop to `dracut` emergency shell under KVM -> Switch Disk 1 bus from `VirtIO` to `SATA` or `IDE` before booting.
* Windows `SW_HIDE` background bot method fails on Linux -> Launch the 4 background `so2game.exe` companion clients via `xvfb-run` inside Wine on `127.0.0.1`.
* Starter `verify_jx2_files.py` throws `SyntaxError` on `raw.startswith(b"ï»¿")` and uses raw tab -> Replace with `raw.startswith(b"\xef\xbb\xbf")` and explicit `b"\t"`.
* Starter `hero_flute.lua` has an unescaped literal newline inside `write()` string -> Replace raw line break with `\n`.
* Official Sabay V18.4 (2026) server binaries are proprietary/unavailable offline -> Pair leaked 2017 (or 2014 fallback) Linux server repack with unpacked Sabay English `.pak` client assets.
* Over-scoped *Project Aethelgard* / full MMO overhaul risks crashes and quest softlocks -> Locked scope to Tier 1 + Tier 2 only.



## Open Tasks & Active State

1. Download **Eopi 2017 Offline** (primary) or **Eopi 2014 Offline** (fallback) plus the official Sabay Cambodia PC client (`download.sabay.com.kh/jx2/client/`) into an isolated Bazzite workspace directory.
2. Perform **Day 1 File Audit**: inspect `ls -lh` of extracted VM and client folders to confirm base `.vmdk` descriptor, guest IP subnet, `PaySys` binary type, and `/gs/settings/` + `/gs/script/` completeness.
3. Stand up Phase 1 on Bazzite: convert `.vmdk` -> `.qcow2` via Distrobox, boot offline VM (`SATA`/`IDE` bus, host-only `virbr0`), configure `so2game.exe` in Lutris/Bottles (Proton-GE + DXVK + Gamescope + `server_list.ini`), and capture Snapshot #0.
4. Scaffold the VS Code Agent Mode workspace: `JX2_ENGINE_API.md`, fixed `verify_jx2_files.py`, fixed `hero_flute.lua`, automated VM/DB/prefix snapshot + SFTP hot-reload script, and the 4-client `xvfb-run` companion launcher.
5. Apply Tier 1 + Tier 2 (Gamescope/`vkBasalt`, couch gamepad + KWin zoom, PipeWire 7.1 mix, Sabay English `.pak` merge, 5 surgical rebalance tweaks, 5-sect `xvfb-run` party, 40–80/city Lua SimBots), QA Acts I–IV, and freeze the Golden Baseline snapshot.



## Missing / Unconfirmed Items

* `[MISSING: Downloaded repack selection (Eopi 2017 vs. 2014 vs. 2021) and top-level ls -lh listing of extracted server VM and client directories]`
* `[MISSING: Exact base .vmdk descriptor filename, VM guest OS/login credentials, and repack hardcoded IP subnet (192.168.1.x vs. 192.168.200.x vs. 192.168.122.x)]`
* `[MISSING: Whether the chosen repack uses a native Linux PaySys binary or Windows PaySys.exe via Wine]`
* `[MISSING: Chosen Bazzite virtualization method (Flatpak user-session Virt-Manager vs. bazzite-dx rebase vs. rpm-ostree libvirt layering for virbr0)]`
* `[MISSING: Exact VM server path (assumed /home/jx2/gs/), confirmed Lua runtime version (4.0 vs. 5.0), and exact text table encoding (Windows-1252 / VISCII / GBK)]`
* `[MISSING: Verified compatibility of official Sabay V18.4 English .pak files when merged with the chosen 2017/2014 server binary]`
