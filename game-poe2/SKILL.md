---
name: game-poe2
description: Use ONLY when explicitly invoked with /game-poe2 or when working specifically on Path of Exile 2 v1.0 standalone installation, launch scripts, NeverSink loot filters, couch UI readability, KWin gamepad magnifier, or per-game 4K VRR tuning on Bazzite OS. Inherits rig and global tuning from /gaming-pc and /gaming-optimization. Do not activate for unrelated topics.
---

# Path of Exile 2 v1.0 Standalone (Bazzite 4K VRR)

- **Last Updated:** 2026-12-14
- **Inherits:** Hardware/A/V from `/gaming-pc`, Linux/Proton/FSR 4/MangoHud rules from `/gaming-optimization`, and manifest schema from `/eonplay`.

## Hard Constraints [LOCKED]

- **Standalone Client Only:** Grinding Gear Games standalone `PathOfExile.exe` via `umu-run` + `GE-Proton11-14` (`UMU_RUNTIME_UPDATE=0`). Zero Steam/Epic runtime dependency.
- **Anti-Cheat Safety:** Online live-service client. Never inject ReShade, OptiScaler DLL swaps, `vkBasalt`, or multi-action/turbo/cycle macros (strictly 1 physical press = 1 server action).
- **Direct Wayland Over Nested Gamescope:** Run directly on KWin Wayland (`PROTON_ENABLE_WAYLAND=1`, `gamescope.enabled=false`). Nested Gamescope degraded 1%/0.1% lows and flattened HDR.
- **In-Game HDR Off:** Keep KDE HDR output ON (`940`/`200` nits), but force PoE 2 `hdr=false` because native PoE 2 HDR dims and flattens contrast on both Gamescope and Wayland.

## Verified Paths & Scripts [verified: 2026-12-14]

- **Manifest & Prefix:** `/var/home/davidz/Games/path_of_exile_2/game.json` | `/var/home/davidz/Games/path_of_exile_2/prefix`
- **Target Binary:** `prefix/drive_c/Program Files (x86)/Grinding Gear Games/Path of Exile 2 - poe2_production/PathOfExile.exe` (native 64-bit PE64 despite 32-bit WiX installer default folder).
- **Config & Filters:** `/var/home/davidz/Games/path_of_exile_2/prefix/drive_c/users/steamuser/Documents/My Games/Path of Exile 2/` (`poe2_production_Config.ini`, NeverSink v1.0.0a `1-REGULAR`, `2-SEMI-STRICT`, `3-STRICT`, couch font boosted).
- **Direct Konsole Launcher:** `~/.local/bin/play-poe2-konsole.sh` (`wayland` stealth default, `wayland-hud` for MangoHud, `gamescope` fallback).
- **Config Preset Updater:** `~/.local/bin/update-poe2-config.py` (`quality` or `balanced`, refuses to run while `PathOfExile.exe` is active, creates timestamped `.bak`).
- **Couch Accessibility Setup:** `~/.local/bin/setup-poe2-accessibility.py` (supersedes `optimize-poe2-couch-ui.py`; backs up `.ini` and applies maxed `[UI]`, `[DISPLAY]`, and voice-first `[SOUND]` settings).
- **Filter Updater:** `~/.local/bin/update-poe2-filter.sh` (atomic `curl` download from `NeverSinkDev/NeverSink-Filter-for-PoE2` + automatic couch font size boost).
- **Cursorless Anchor-Locked Magnifier:** `~/.local/bin/gamepad-zoom.py` + `~/.local/bin/zoom-cursor-shield.py` via `~/.config/systemd/user/gamepad-zoom.service` (`WantedBy=plasma-workspace.target`, `After=plasma-kwin_wayland.service`, `PYTHONUNBUFFERED=1`). Clones physical XInput VID/PID/Name (`045e:028e` `Microsoft X-Box 360 pad`) with boot-safe `/dev/uinput` retry; Home (`BTN_MODE`) toggles zoom + transparent non-focusable Wayland OVERLAY pointer shield; Left Stick/D-Pad/face/RS-click stay unlocked; Right Stick pans anchor (`MAX_PAN_PX=340.0`, 120Hz quadratic); LT/RT zooms in place.

## Golden Launch, Graphics, Couch UI & Audio Deltas [verified: 2026-12-14]

- **Benchmark (`PathOfExile_2026-12-11_23-53-01.csv`):** `Avg: 71.6 FPS`, `1% Low: 63.4 FPS`, `0.1% Low: 51.4 FPS`, `FT P99: 15.8 ms`, `GPU: 88.8%`, `98.7 W`, `68.0C`.
- **Env Overrides (`game.json` & Konsole):** `PROTON_ENABLE_WAYLAND=1`, `PROTON_FSR4_UPGRADE=1`, `RADV_TEX_ANISO=16`, `UMU_RUNTIME_UPDATE=0`, `inhibit_idle=true`, `vkbasalt=false`, `gamescope.enabled=false`, `gamescope.hdr=false`, `gamescope.hdr_itm=false`. Do NOT enable `ENABLE_LAYER_MESA_ANTI_LAG` or `ENABLE_HDR_WSI`.
- **Graphics (`[DISPLAY]`):** `resolution_width=3840`, `resolution_height=2160`, `renderer_type=DirectX12` (required for RDNA 4 FSR 4; Vulkan fallback if freezes), `borderless_windowed_fullscreen=true`, `vsync_mode=Off`, `triple_buffering=false`, `framerate_limit=72`, `framerate_limit_enabled=true`, `background_framerate_limit=30`, `upscale=FSR`, `upscale_quality=Balanced`, `upscale_sharpness=0.25`, `hdr=false`, `texture_quality=High`, `texture_filtering=16`, `shadow_type=Low`, `global_illumination_detail=0`, `light_quality=1`, `screenspace_effects=1`, `water_detail=0`, `bloom_strength=0.25`, `use_dynamic_resolution=false`, `screen_shake_v2=false`.
- **Couch UI (`[UI]`):** `descriptive_text_scale=extra_large`, `world_description_popup_scale=extra_large`, `popup_size_scale=1`, `ground_item_popup_size_scale=1`, `display_quest_tracking_mode=large`, `chat_box_font_size=large`, `chat_box_width.gamepad=1040`, `chat_box_height.gamepad=640`, `output_all_dialogue_to_chat=true`, `show_full_ground_item_descriptions=true`, `always_highlight.gamepad=true`, `always_show_sockets=true`, `show_resistance_icons=true`, `split_life_es_orb=true`, `show_player_mini_life_bar=true`, `show_enemy_mini_life_bars=true`, `pulse_player_life_when_low=true`, `minimap_geometry_alpha=0.65`, `minimap_walkability_alpha=0.15`, `show_global_chat=false`, `show_trade_chat=false`, `show_guild_chat=false`, `reduce_user_interface_animations=true`, `use_stash_affinities=true`, `item_filter=NeverSink's filter 2 - 2-SEMI-STRICT.filter`.
- **Input:** PoE 2 `Options -> Input`: `Input Method = Controller`, `Auto Input Method Detection = Unchecked`. Remap AL-N35 `M1`/`M2` to 1:1 Xbox inputs (e.g. D-Pad Down/Right) so physical `LS`/`RS` stay free.
- **Audio (`[SOUND]`):** `master_volume2=100`, `dialogue_sound_volume2=100`, `item_filter_sound_volume2=100`, `cinematic_sound_volume=100`, `sound_effects_volume2=85`, `ambient_sound_volume2=75`, `music_volume2=65`, `channel_count=medium`, `reverb_enabled2=false`, `audio_device_id=Speakers (Navi 48 HDMI/DP Audio Controller Digital Surround 7.1 (HDMI 3))`.

## Resolved Issues & Gotchas

- `vsync_mode` vs. `vsync`: PoE 2 reads `vsync_mode=Off`, not `vsync=Off` (leaving `Adaptive` capped FPS near 60).
- Brightness keys: Never overwrite `scene_brightness` / `ui_brigthness` with `0.525` (`-2.0`); default `+0.0` is `1` / `0.953`.
- Proton XInput passthrough: Virtual `UInput` pad must clone physical `name`/`vendor`/`product`/`version`/`bustype` and filter `/devices/virtual/`, or PoE 2 ignores the gamepad.
- Bazzite-Deck reboot persistence: Bind `gamepad-zoom.service` to `WantedBy=plasma-workspace.target` (not `graphical-session.target`).
- KWin zoom grid/snap-back: Set `PixelGridZoom=100`, `MouseTracking=1` (`Centered`) + anchor-locked pan + `zoom-cursor-shield.py` OVERLAY.
- No native auto-sort in PoE 2 v1.0: Use couch-boosted NeverSink filters and stash tab affinities.
