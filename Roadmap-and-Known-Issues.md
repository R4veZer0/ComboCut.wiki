# Roadmap & Known Issues

### Known Issues in `v0.2.0` (Pre-Release)

* **Off-Air Capture Mode (`v0.3.0 Preview`):** Direct screen/capture-card + USB webcam capture without OBS is experimental in `v0.2.0`. Standard USB webcams may fail DirectShow initialization or display tiny/laggy previews, and switching capture sources requires a restart. **Workaround:** Use **On-Air Mode** with OBS Studio (`rtmp://127.0.0.1:1935/live/program`) for all recording and clipping in `v0.2.0`.
* **Custom Logo & Font Watermarks:** `v0.2.0` supports text handle watermarks (`@YourHandle`). Custom `.png`/`.webp` logo uploads and font selection are scheduled for `v0.3.0`.

---

### Planned Release Roadmap

#### `v0.3.0` — Off-Air Engine Overhaul, Custom Branding & Editor Foundation
* **Rebuilt Off-Air Capture Engine:**
  * Instant (`< 100 ms`) native screen, window, capture card, and webcam preview decoupled from background FFmpeg encoding.
  * Hot-swappable video and audio sources with zero app restarts.
  * DirectShow capability probing (`MJPEG` + native YUV formats) and clean device handoff so standard USB webcams and Elgato capture cards record reliably at 60 FPS alongside separated 3-track audio (**Game**, **Discord**, **Mic**).
* **Off-Air Facecam Studio:** Properly scaled default overlay (`24%` width on `16:9`) with interactive drag-to-move, corner resize handles, zoom/center-crop (`1.0x–2.0x`), horizontal mirror flip, and `Rectangle` / `Rounded` / `Circle` frame masks.
* **Custom Watermark Studio:** Upload transparent `.png` / `.webp` creator logos, choose custom fonts, and adjust opacity, drop-shadow/pill backdrops, and independent `16:9` vs. `9:16` placement.
* **Clip Editor (Phase 1 Foundation):** Frame-accurate timeline scrubber, In/Out trim handles, segment split/delete, per-track audio volume/mute mixer, and static text overlays.
* **Pre-Release Auto-Updater:** In-app update notifications for beta testers running `v0.2.0+`.

#### `v0.4.0` — Full Multi-Track Video Editor Suite
* Multi-track video and B-roll overlay layers
* Transitions, keyframe zoom/pan effects, and speed ramps
* Animated word-by-word vertical captions (`9:16`)
* Multi-clip compilation builder and batch export queue