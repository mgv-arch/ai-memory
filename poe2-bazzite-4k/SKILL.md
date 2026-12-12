---
name: poe2-bazzite-4k
description: Use ONLY when explicitly invoked with /poe2-bazzite-4k or when working specifically on Path of Exile 2 v1.0 standalone installation, 4K VRR tuning, direct Wayland vs Gamescope benchmarking, NeverSink loot filters, or EonPlay integration on Bazzite OS (RX 9060 XT, TCL 55R655). Do not activate for unrelated topics.
---

# Path of Exile 2 v1.0 Standalone - Bazzite 4K VRR Golden Setup

- **Last Updated:** 2026-12-12
- **Host / Hardware:** `davidzbox` (Bazzite OS KDE Plasma Wayland, AMD RX 9060 XT LP on LACT `Gaming Stealth` 100W profile, TCL 55R655 4K 120Hz Mini-LED, 7.1 Samsung soundbar, Xbox/AL-N35 controller).

## Hard Constraints [LOCKED]

- **Standalone Client Only:** Use Grinding Gear Games standalone `PathOfExile.exe` via `umu-run` + `GE-Proton11-14` (`UMU_RUNTIME_UPDATE=0`). Zero Steam/Epic runtime dependency.
- **Anti-Cheat Safety:** Online live-service client. Never inject ReShade, OptiScaler DLL swaps, `vkBasalt`, or multi-action automated inventory-sorting macros.
- **Direct Wayland Over Nested Gamescope:** Run PoE 2 directly on KWin Wayland (`PROTON_ENABLE_WAYLAND=1`, `gamescope.enabled=false`). Nested Gamescope degraded 1%/0.1% lows and flattened HDR.
- **Display & HDR Rule:** Keep KDE output at `3840x2160@120`, `HDR: enabled` (`940` nits peak override, `200` nits SDR brightness, `100%` SDR gamut wideness), `Vrr: Automatic`, `Overscan: 0`, `Brightness: 100%`. Keep PoE 2 in-game `hdr=false` because native PoE 2 HDR dims and flattens contrast on both Gamescope and Wayland.

## Verified Paths & Scripts [verified: 2026-12-12]

- **Manifest:** `/var/home/davidz/Games/path_of_exile_2/game.json`
- **Isolated Prefix:** `/var/home/davidz/Games/path_of_exile_2/prefix`
- **Target Binary:** `prefix/drive_c/Program Files (x86)/Grinding Gear Games/Path of Exile 2 - poe2_production/PathOfExile.exe` (native 64-bit PE64 despite 32-bit WiX installer default folder)
- **Proton Runtime:** `/home/davidz/.eonplay/runtimes/proton/GE-Proton11-14`
- **Game Config:** `/var/home/davidz/Games/path_of_exile_2/prefix/drive_c/users/steamuser/Documents/My Games/Path of Exile 2/poe2_production_Config.ini`
- **Loot Filter Directory:** `/var/home/davidz/Games/path_of_exile_2/prefix/drive_c/users/steamuser/Documents/My Games/Path of Exile 2/` (NeverSink v1.0.0a `1-REGULAR`, `2-SEMI-STRICT`, `3-STRICT`)
- **Direct Konsole Launcher:** `~/.local/bin/play-poe2-konsole.sh` (`wayland` stealth default, `wayland-hud` for MangoHud, `gamescope` fallback)
- **Config Preset Updater:** `~/.local/bin/update-poe2-config.py` (`quality` or `balanced`, refuses to run while `PathOfExile.exe` is active, creates timestamped `.bak`)
- **Filter Updater:** `~/.local/bin/update-poe2-filter.sh` (atomic `curl` download from `NeverSinkDev/NeverSink-Filter-for-PoE2`)
- **MangoHud Config & Logs:** `~/.config/MangoHud/MangoHud.conf` (stealth `no_display`, `Shift_L+F12` toggle HUD, `Shift_L+F2` toggle CSV logging) -> `/var/home/davidz/mangologs/`

## Golden Launch & Graphics Config [verified: 2026-12-12]

- **Verified Benchmark (`PathOfExile_2026-12-11_23-53-01.csv`):** `Avg: 71.6 FPS`, `1% Low: 63.4 FPS`, `0.1% Low: 51.4 FPS`, `FT P99: 15.8 ms`, `GPU: 88.8%`, `98.7 W`, `68.0C`.
- **Environment (`game.json` & Konsole):** `PROTON_ENABLE_WAYLAND=1`, `PROTON_FSR4_UPGRADE=1`, `RADV_TEX_ANISO=16`, `UMU_RUNTIME_UPDATE=0`, `inhibit_idle=true`, `vkbasalt=false`, `gamescope.enabled=false`, `gamescope.hdr=false`, `gamescope.hdr_itm=false`. Do NOT enable `ENABLE_LAYER_MESA_ANTI_LAG` or `ENABLE_HDR_WSI`.
- **Graphics (`[DISPLAY]`):** `resolution_width=3840`, `resolution_height=2160`, `renderer_type=DirectX12` (required for RDNA 4 FSR 4; Vulkan is fallback if freezes occur), `borderless_windowed_fullscreen=true`, `vsync_mode=Off`, `triple_buffering=false`, `framerate_limit=72`, `framerate_limit_enabled=true`, `background_framerate_limit=30`, `upscale=FSR`, `upscale_quality=Balanced`, `upscale_sharpness=0.25`, `hdr=false`, `texture_quality=High`, `texture_filtering=16`, `shadow_type=Low`, `global_illumination_detail=0`, `light_quality=1`, `screenspace_effects=1`, `water_detail=0`, `bloom_strength=0.25`, `use_dynamic_resolution=false`, `screen_shake_v2=false`.
- **Audio (`[SOUND]`):** `channel_count=medium`, `reverb_enabled2=false`, `audio_device_id=Speakers (Navi 48 HDMI/DP Audio Controller Digital Surround 7.1 (HDMI 3))`.

## Resolved Issues & Gotchas

- **`vsync_mode` vs `vsync`:** PoE 2 reads `vsync_mode=Off`, not `vsync=Off`. Leaving `Adaptive` capped FPS near 60.
- **Brightness Keys:** Never overwrite `scene_brightness` / `ui_brigthness` with `0.525` (maps to `-2.0` in-game); default `+0.0` is `1` / `0.953`.
- **KDE VRR & Overscan:** Must set `kscreen-doctor output.HDMI-A-1.vrrpolicy.automatic` and `output.HDMI-A-1.overscan.0` or VRR stays disabled (`Never`).
- **MangoHud CSV Parser:** Always skip `*_summary.csv` files when parsing `/var/home/davidz/mangologs/*.csv`; remove `no_display` while actively benchmarking so the `LOGGING` badge is visible.
- **No Native Auto-Sort:** PoE 2 v1.0 has no inventory auto-sort button; rely on strict NeverSink filters, stash tab affinities, and v1.0 hybrid mouse-in-controller-menu support.
