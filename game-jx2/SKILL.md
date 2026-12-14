---
name: game-jx2
description: Use ONLY when explicitly invoked with /game-jx2 or when working specifically on the offline localhost Justice Xwar 2 (JX2 Sabay) private server, Bazzite KVM/Wine setup, 5-sect companion party, or stability-first remaster. Inherits rig and tuning rules from /gaming-pc and /gaming-optimization. Do not activate for unrelated topics.
---

# JX2 Sabay Offline Localhost Remaster (Bazzite OS)

- **Last Updated:** 2026-12-14
- **Inherits:** Hardware/A/V (`AMD-V` already ON) from `/gaming-pc`, DXVK/Gamescope/vkBasalt/KWin zoom rules from `/gaming-optimization`, and launcher integration from `/eonplay`.

## Hard Constraints [LOCKED]

- **Stability-First "Outside-In Remaster + Zero-Touch Core":** Zero regression risk is top priority. Perform all visual, audio, and controller remastering outside the engine on Linux; keep all native quest storylines (*Beginner*, *Yan's Gate*, *Dali Kingdom*, *FengXiang*, *Western Point*, *Sect Master* trials, side quests), native PvE, and 5-party mechanics 100% authentic.
- **Explicitly Cut (Tier 4 - DO NOT IMPLEMENT):** Rewriting/pruning vanilla quests; Warbands or SQL schema edits to `Goddess`/`PaySys`; ESO Stickerbook, Heroic World Tier auras, custom loyalty arcs; 300+ open-world fighting SimBots; external LLM banter, Neural TTS, or economy daemons; engine-impossible dodge-rolls or physics-gliding mounts.
- **Additive Over Invasive:** Never edit existing quest/drop tables when an additive NPC vendor or `hero_flute.lua` works; use 1 toggleable XP/Armory buff scroll.
- **Isolated Offline Subnet:** Bind server VM strictly to host-only `virbr0` with zero internet access; use Distrobox for `qemu-img` to avoid unnecessary host layering.
- **Mandatory Snapshot & Lint Gate:** Snapshot VM + DB + Wine prefix before every edit; run Python TSV/no-BOM/Lua-4.0 linter before every `?gm ds ReloadAllScript()` hot-reload.
- **Kingsoft JX2 Engine Rules:**
  - Embedded Lua 4.0 / early 5.0 only: no Lua 5.3/5.4 operators (`//`, `&`, `goto`) or unregistered `require`; prefer `getn(t)` over `#t`.
  - `/settings/*.txt` files are strictly Tab-Separated Values (`	`); never convert tabs to spaces.
  - Preserve legacy encoding (`Windows-1252` / `GBK` / `VISCII`); UTF-8 BOM (`ï»¿`) crashes `gameserver`.
  - Mirror any edit in `/gs/settings/item/` or `/gs/settings/npcs.txt` to client `settings/` or `.pak`.

## Verified Server, VM & Client Architecture [verified: 2026-12-11]

- **Zero-Layering `.vmdk` -> `.qcow2` (Distrobox):**
  - `distrobox create -i fedora:latest -n vm-tools && distrobox enter vm-tools && sudo dnf install -y qemu-img`
  - `qemu-img convert -p -f vmdk -O qcow2 <base_descriptor.vmdk> jx2-server.qcow2` (for split VMDKs, always target the small base descriptor, never `-s001` or `-flat`)
  - `qemu-img info jx2-server.qcow2 && qemu-img check jx2-server.qcow2`
- **Bazzite Virtualization Options:**
  - Option A (Flatpak user-session, zero reboot): `flatpak install flathub org.virt_manager.virt-manager org.virt_manager.virt-manager.Extension.Qemu` (`QEMU/KVM user session`).
  - Option B (Host `libvirt` for custom `virbr0` subnets `192.168.122.x` / `192.168.1.x` / `192.168.200.x`): rebase to `bazzite-dx`, OR `rpm-ostree install qemu-kvm libvirt qemu-img && systemctl reboot`, then `ujust setup-virtualization`.
  - **CentOS 6/7 Boot Fix:** Check `Customize configuration before install`, change Disk 1 bus from `VirtIO` to `SATA` or `IDE` (prevents `dracut` shell), and match NIC MAC/static IP to repack subnet.
- **Daemons & Paths:** CentOS/Ubuntu VM running `Goddess`, `Bishop`, `S3Relay`, `GameServer`, plus `PaySys` (native Linux or Windows `PaySys.exe` via Wine on host bridge e.g. `192.168.122.1`). Server paths: `/home/jx2/gs/settings/`, `/home/jx2/gs/script/`, `/script/item/hero_flute.lua`, `/script/missions/*` (`cangjian`, `taixu`, `liangshan`, `wanjianzhong`, `taiyi`).
- **Client:** `so2game.exe` via `umu-run` / Lutris / Bottles (GE-Proton + DXVK D3D8/D3D9->Vulkan + `corefonts`/Khmer fonts via `winetricks`), pointed to VM IP via `settings/server_list.ini`.
- **Approved Tier 1 (External Remaster):** Automated VM+DB+prefix snapshots, DXVK + Gamescope (`-S integer` or `-F fsr`) + `vkBasalt` (CAS/SMAA), couch gamepad profile (R-Stick cursor, `RT` click, `LT`/`RT` chords for `F1-F10`, AL-N35 rear buttons for Hero's Flute/Esc) + KWin GPU magnifier, PipeWire 7.1, isolated `virbr0`.
- **Approved Tier 2 (Authentic Core):** Untouched native quests + Sabay English `.pak` merge; 4 background `so2game.exe` clients on `127.0.0.1` via `xvfb-run` in Wine (native Emei *Lotus*, Cui Yan auras, 5-sect triggers) + `hero_flute.lua` IPC (`/tmp/jx2_bot_stance.cmd`); roster: Shaolin (`ZenMaster_Huyen`), Emei (`Fairy_ThanhTam`), Cui Yan (`Zither_NhuocLan`), Kunlun (`Thunder_DaoNhan`), Tang (`Shadow_Duongliet`); 5 surgical tweaks (daily dungeon caps -> `99`, +1..+15 `100%` no-break w/ scaled costs, Living Skill `0` stamina + `5x` XP, 1 additive QoL gold vendor/Flute menu, 1 toggleable XP/Armory scroll); 40-80 Lua Town SimBots/city (*BianJing*, *ChengDu*, *QuanZhou*, *Dali*).
- **Optional Tier 3 (Post-Golden Baseline Only):** Additive Sabay V18.1-V18.4 boss backports via `Jx2 Resource Manager v3+` on unused IDs.
- **Verified C-Lua API:** `Say`, `Talk`, `Msg2Player`, `AddGlobalNews`, `GetWorldPos`, `NewWorld`, `CreateNpc`, `SetNpcLifeTime`, `SetNpcScript`, `SetCampToNpc`, `GetTeamSize`, `GetTeamMember`, `PlayerIndex`, `SetFightState`, `GetCamp`, `openfile`/`write`/`closefile`; hot-reload: `?gm ds ReloadAllScript()`.
- **Repack & Asset Sources:**
  - Index: `https://book.loliteam.net/tong-hop-vo-lam-2`
  - Primary (2017 Offline): `https://book.loliteam.net/tong-hop-vo-lam-2/server-jx2-2017-phien-ban-offline`
  - Fallback (2014 Offline): `https://book.loliteam.net/tong-hop-vo-lam-2/server-jx2-2014-phien-ban-offline`
  - Audit-only (2021 Offline): `https://book.loliteam.net/tong-hop-vo-lam-2/server-jx2-2021-phien-ban-offline`
  - Local registration web tool: `https://book.loliteam.net/tong-hop-vo-lam-2/website-tai-khoan-choi-offline`
  - RaGEZONE Linux thread: `https://forum.ragezone.com/threads/release-jx2-1-click-full-linux-tutorials.1170962/`
  - Official Sabay English client (`.pak` source): `https://download.sabay.com.kh/jx2/` (`/jx2/client/`).

## Resolved Issues (Working Fixes Only)

- Starter `verify_jx2_files.py` BOM/tab bugs -> Use `raw.startswith(b"\xef\xbb\xbf")` and explicit `b"\t"`.
- Starter `hero_flute.lua` literal newline bug -> Use escaped `\n` inside `write()`.
- Windows `SW_HIDE` bots fail on Linux -> Run 4 background `so2game.exe` clients under `xvfb-run` in Wine.
- Official Sabay V18.4 server binaries unavailable offline -> Pair 2017 (or 2014) Linux repack with unpacked Sabay English `.pak` assets.

## Open Tasks & Missing Items

1. Download Eopi 2017 (or 2014) repack + Sabay Cambodia client into an isolated Bazzite workspace and run Day 1 `ls -lh` audit.
2. Convert `.vmdk` -> `.qcow2` via Distrobox, boot offline VM (`SATA`/`IDE`, `virbr0`), connect `so2game.exe`, and capture Snapshot #0.
3. Scaffold VS Code Agent workspace (`JX2_ENGINE_API.md`, fixed linter, `hero_flute.lua`, snapshot+SFTP script, 4-client `xvfb-run` launcher) and apply Tier 1 + Tier 2.

- `[MISSING: Chosen repack (2017 vs. 2014), base .vmdk filename, VM credentials, guest subnet, and PaySys type]`
- `[MISSING: Chosen Bazzite virtualization method (Flatpak Virt-Manager vs. bazzite-dx vs. rpm-ostree libvirt)]`
- `[MISSING: Verified VM server path, Lua version (4.0 vs. 5.0), text encoding, and Sabay V18.4 .pak compatibility]`
