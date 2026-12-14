
## 2026-12-14 - poe2-bazzite-4k
- Superseded `optimize-poe2-couch-ui.py` with `setup-poe2-accessibility.py` (added voice-first `[SOUND]` mix and full `[UI]`/`[DISPLAY]` accessibility keys).
- Superseded `MoveZoom*` D-Bus panning and `graphical-session.target` unit binding with cloned-ID XInput anchor-locked `gamepad-zoom.py`, `zoom-cursor-shield.py` Wayland OVERLAY, KWin `MouseTracking=1`/`PixelGridZoom=100`, and `WantedBy=plasma-workspace.target`.
