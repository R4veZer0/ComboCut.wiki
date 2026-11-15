# AI Clipping & Scoring Guide

ComboCut uses a **2-stage autonomous multi-modal AI pipeline** that fuses visual scene analysis, vocal-band audio isolation, and GPU Whisper speech transcription to capture highlights without cloud uploads.

---

### How the AI Pipeline Works

1. **Stage 1 — Real-Time Multi-Modal Detection (Every 2-Second Segment):**
   * **Center-Screen Combat & HUD Zone Delta:** Compares frames inside the center combat zone (muzzle flashes, hitmarkers, explosions) and top-right/top-center HUD regions (kill-feed popups, round-won banners) while discounting whole-screen camera panning—so sprinting and turning around does not trigger false clips.
   * **DirectML GPU Vision Classifier (`CLIP`):** Evaluates candidate frames on your GPU for firefights, victory banners, physics chaos, and webcam reactions while automatically suppressing pause menus, inventory screens, and lobbies.
   * **Vocal-Bandpass Isolation (`300 Hz – 3.4 kHz`) & 25th-Percentile Noise Floor:** Isolates human voice commentary and laughter over loud FPS gunfire (such as Call of Duty) and tracks a 60-second quiet-floor baseline so sustained combat noise does not desensitize the trigger.
2. **Stage 2 — Autonomous Arc Slicing & Async GPU Whisper:**
   * **Dynamic Clip Lengths (`15s – 180s`):** When sustained vocal activity indicates a Discord/mic story or joke setup, the slicer traces backward to the natural conversational pause (up to 3 minutes) so the full setup and punchline stay intact. When pure gameplay action triggers without a long spoken setup, it slices tightly (`~12s` pre-peak to `8s` post-peak).
   * **Contextual Tag & Summary Synthesis:** Runs `whisper-cli.exe` asynchronously on the sliced `.mp4` to generate a custom headline, 2–3 contextual tags (across 25+ gameplay, chaos, comedy, and reaction categories plus quote hooks), and a 1-sentence summary.

---

### Hardware-Aware AI Detection Modes

Switch modes anytime from the dropdown at the top of the **AI Approval Queue** based on your GPU headroom:

| AI Mode | Active Engines | Est. VRAM & GPU Load | Recommended Hardware |
| :--- | :--- | :--- | :--- |
| **Audio + Visual (Default)** | HUD/Combat Zone Delta + DirectML CLIP + Vocal/Audio Peaks + GPU Whisper | **~1.2–1.8 GB VRAM** · **10–15% GPU** | RTX 2060 – RTX 5050+ / RX 5700+ |
| **Audio Only (Lightweight)** | Vocal-bandpass + Full Audio Peaks + Whisper *(skips all vision models)* | **~250–400 MB VRAM** · **< 3% GPU** | Older GPUs (GTX 10-series, RX 580, iGPUs) or heavy competitive titles |
| **Visual Only** | HUD/Combat Zone Delta + DirectML CLIP *(skips audio/Whisper)* | **~900 MB–1.3 GB VRAM** · **8–12% GPU** | No-mic gameplay or music streams |
| **Off (Manual Only)** | Background scanner paused; manual **Mark Highlight** remains active | **0 MB VRAM** · **0% Load** | Ultra-low-end systems or 100% manual clipping |

---

### Understanding Scores & Live Telemetry

* **Live Header Telemetry (`Aud | Voc | Vis -> Combined / Threshold`):** Shows real-time scores for the latest 2-second DVR segment alongside your active trigger threshold. Hover over **`Vis`** to inspect the visual engine status (`DirectML GPU + HUD Active`).
* **Sensitivity Presets:**
  * **High Recall (`0.85`):** Catches subtle jokes, quiet reactions, and quick plays.
  * **Balanced (`1.05`):** Default sweet spot for FPS gameplay + voice commentary.
  * **Strict Highlights (`1.25`):** Triggers only on major clutches, loud reactions, and big plays.
* **Signal Chips on Queue Cards (`0.0 – 1.0` scale):**
  * **`Audio`:** Full-spectrum volume/impact energy spike.
  * **`Vis`:** Center-screen combat, HUD/kill-feed flash, and DirectML scene score.
  * **`Whisper`:** Spoken excitement, laughter cues, and callout density.
  * **`Chat`:** Live chat message burst velocity (`0.0` when chat isn't connected).
* **Local Weight Training:** Clicking **Approve (`✓`)** or **Dismiss (`✕`)** updates your local signal weights in `studio.db` so future scores adapt to the exact style of clips you prefer.