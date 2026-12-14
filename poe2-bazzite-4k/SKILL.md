---
name: poe2-bazzite-4k
description: Use ONLY when explicitly invoked with /poe2-bazzite-4k or when working specifically on Path of Exile 2 v1.0 standalone installation, 4K VRR tuning, direct Wayland vs Gamescope benchmarking, NeverSink loot filters, couch UI readability, KWin gamepad magnifier, or EonPlay integration on Bazzite OS (RX 9060 XT, TCL 55R655). Do not activate for unrelated topics.
---

# Path of Exile 2 v1.0 Standalone - Bazzite 4K VRR Golden Setup

- **Last Updated:** 2026-12-14
- **Host / Hardware:** `davidzbox` (Bazzite OS KDE Plasma 6.8 Wayland, AMD RX 9060 XT LP on LACT `Gaming Stealth` 100W profile, TCL 55R655 4K 120Hz Mini-LED, 7.1 Samsung soundbar, Xbox/AL-N35 controller).

## Hard Constraints [LOCKED]

- **Standalone Client Only:** Use Grinding Gear Games standalone `PathOfExile.exe` via `umu-run` + `GE-Proton11-14` (`UMU_RUNTIME_UPDATE=0`). Zero Steam/Epic runtime dependency.
- **Anti-Cheat Safety:** Online live-service client. Never inject ReShade, OptiScaler DLL swaps, `vkBasalt`, or multi-action/turbo/cycle macros (strictly 1 physical press = 1 server action).
- **Direct Wayland Over Nested Gamescope:** Run PoE 2 directly on KWin Wayland (`PROTON_ENABLE_WAYLAND=1`, `gamescope.enabled=false`). Nested Gamescope degraded 1%/0.1% lows and flattened HDR.
- **Display & HDR Rule:** Keep KDE output at `3840x2160@120`, `HDR: enabled` (`940` nits peak override, `200` nits SDR brightness, `100%` SDR gamut wideness), `Vrr: Automatic`, `Overscan: 0`, `Brightness: 100%`. Keep PoE 2 in-game `hdr=false`.

## Verified Paths & Scripts [verified: 2026-12-14]

- **Manifest & Prefix:** `/var/home/davidz/Games/path_of_exile_2/game.json` | `/var/home/davidz/Games/path_of_exile_2/prefix`
- **Target Binary:** `prefix/drive_c/Program Files (x86)/Grinding Gear Games/Path of Exile 2 - poe2_production/PathOfExile.exe` (native 64-bit PE64)
- **Proton Runtime:** `/home/davidz/.eonplay/runtimes/proton/GE-Proton11-14`
- **Config & Filters:** `/var/home/davidz/Games/path_of_exile_2/prefix/drive_c/users/steamuser/Documents/My Games/Path of Exile 2/` (`poe2_production_Config.ini`, NeverSink v1.0.0a couch-boosted `.filter` tiers)
- **Scripts:** `~/.local/bin/play-poe2-konsole.sh` (`wayland` | `wayland-hud` | `gamescope`), `~/.local/bin/update-poe2-config.py`, `~/.local/bin/setup-poe2-accessibility.py`, `~/.local/bin/update-poe2-filter.sh`
- **Cursorless Magnifier:** `~/.local/bin/gamepad-zoom.py` + `~/.local/bin/zoom-cursor-shield.py` via `~/.config/systemd/user/gamepad-zoom.service` (`WantedBy=plasma-workspace.target`, `After=plasma-kwin_wayland.service`, `PYTHONUNBUFFERED=1`). Clones XInput VID/PID/Name (`045e:028e`) with boot-safe `/dev/uinput` retry; Home toggles zoom + non-focusable Wayland OVERLAY pointer shield; Left Stick/D-Pad/buttons/RS click stay unlocked; Right Stick glides anchor (`MAX_PAN_PX=340.0`); LT/RT zooms in place.
- **MangoHud:** `~/.config/MangoHud/MangoHud.conf` (stealth `no_display`, `Shift_L+F12` HUD, `Shift_L+F2` CSV) -> `/var/home/davidz/mangologs/`

## Golden Launch, Graphics, Couch UI & Magnifier Config [verified: 2026-12-14]

- **Benchmark (`PathOfExile_2026-12-11_23-53-01.csv`):** `Avg: 71.6 FPS`, `1% Low: 63.4 FPS`, `0.1% Low: 51.4 FPS`, `FT P99: 15.8 ms`, `GPU: 88.8%`, `98.7 W`, `68.0C`.
- **Env (`game.json` & Konsole):** `PROTON_ENABLE_WAYLAND=1`, `PROTON_FSR4_UPGRADE=1`, `RADV_TEX_ANISO=16`, `UMU_RUNTIME_UPDATE=0`, `inhibit_idle=true`, `vkbasalt=false`, `gamescope.enabled=false`, `gamescope.hdr=false`, `gamescope.hdr_itm=false`. Do NOT enable `ENABLE_LAYER_MESA_ANTI_LAG` or `ENABLE_HDR_WSI`.
- **Graphics (`[DISPLAY]`):** `3840x2160`, `renderer_type=DirectX12` (Vulkan fallback if freezes), `borderless_windowed_fullscreen=true`, `vsync_mode=Off`, `triple_buffering=false`, `framerate_limit=72`, `framerate_limit_enabled=true`, `background_framerate_limit=30`, `upscale=FSR`, `upscale_quality=Balanced`, `upscale_sharpness=0.25`, `hdr=false`, `texture_quality=High`, `texture_filtering=16`, `shadow_type=Low`, `global_illumination_detail=0`, `light_quality=1`, `screenspace_effects=1`, `water_detail=0`, `bloom_strength=0.25`, `use_dynamic_resolution=false`, `screen_shake_v2=false`.
- **Couch UI (`[UI]`):** `descriptive_text_scale=extra_large`, `world_description_popup_scale=extra_large`, `popup_size_scale=1`, `ground_item_popup_size_scale=1`, `display_quest_tracking_mode=large`, `chat_box_font_size=large`, `chat_box_width.gamepad=1040`, `chat_box_height.gamepad=640`, `output_all_dialogue_to_chat=true`, `show_full_ground_item_descriptions=true`, `always_highlight.gamepad=true`, `always_show_sockets=true`, `show_resistance_icons=true`, `split_life_es_orb=true`, `show_player_mini_life_bar=true`, `show_enemy_mini_life_bars=true`, `pulse_player_life_when_low=true`, `minimap_geometry_alpha=0.65`, `minimap_walkability_alpha=0.15`, `show_global_chat=false`, `show_trade_chat=false`, `show_guild_chat=false`, `reduce_user_interface_animations=true`, `use_stash_affinities=true`, `item_filter=NeverSink's filter 2 - 2-SEMI-STRICT.filter`.
- **Input & Controller:** PoE 2 `Options -> Input`: `Input Method = Controller`, `Auto Input Method Detection = Unchecked`. AL-N35 rear paddles (`M1`/`M2`) default to hardware `LS`/`RS`; remap onboard (`M` + `M1`/`M2`) or via Android `AOLION GO` app to single 1:1 Xbox inputs (e.g., D-Pad Down / D-Pad Right) to keep physical `LS`/`RS` free.
- **KDE KWin Zoom (`~/.config/kwinrc` `[Effect-zoom]`):** `MouseTracking=1` (`Centered`), `ZoomFactor=1.1`, `PixelGridZoom=100`, `UsePatternUpscaler=false`, text caret tracking disabled.
- **Audio (`[SOUND]`):** `master_volume2=100`, `dialogue_sound_volume2=100`, `item_filter_sound_volume2=100`, `cinematic_sound_volume=100`, `sound_effects_volume2=85`, `ambient_sound_volume2=75`, `music_volume2=65`, `channel_count=medium`, `reverb_enabled2=false`, `audio_device_id=Speakers (Navi 48 HDMI/DP Audio Controller Digital Surround 7.1 (HDMI 3))`.

## Resolved Issues & Gotchas

- **`vsync_mode` vs `vsync`:** PoE 2 reads `vsync_mode=Off`, not `vsync=Off`.
- **Brightness Keys:** Never overwrite `scene_brightness` / `ui_brigthness` with `0.525` (`-2.0`); default `+0.0` is `1` / `0.953`.
- **KDE VRR & Overscan:** Set `kscreen-doctor output.HDMI-A-1.vrrpolicy.automatic` and `output.HDMI-A-1.overscan.0`.
- **Bazzite-Deck Reboot Persistence:** Bind `gamepad-zoom.service` to `plasma-workspace.target`, never `graphical-session.target` (stopped on Gamescope-to-Plasma handoff).
- **Proton XInput Passthrough:** Virtual `UInput` pad must clone physical `name`/`vendor`/`product`/`version`/`bustype` and filter virtual nodes via `/devices/virtual/`, or PoE 2 ignores controller input.
- **KWin Zoom Grid & Snap-Back:** `PixelGridZoom=0` draws a dim grid (set `100`); `MouseTracking=3` (`Disabled`) still snaps zoom to the parked cursor—use `MouseTracking=1` (`Centered`) + anchor-locked pan + `zoom-cursor-shield.py` OVERLAY.
- **MangoHud CSV Parser:** Skip `*_summary.csv`; remove `no_display` while actively benchmarking.
- **No Native Auto-Sort:** PoE 2 v1.0 has no auto-sort button; use couch-boosted NeverSink filters and stash tab affinities.
