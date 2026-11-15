Welcome to the ComboCut wiki!
# Welcome to the ComboCut Wiki

**ComboCut** is a local, GPU-accelerated AI gameplay clipping studio for Windows. It monitors your live gameplay feed in real time, automatically detects clutch plays, multi-kills, funny moments, and full Discord/mic stories, and slices ready-to-review `16:9` and `9:16` clips—without uploading raw footage to the cloud or charging subscriptions.

> **Current Release Status (`v0.2.0` Pre-Release):** ComboCut is currently in public beta. **On-Air Mode (OBS RTMP)** is the recommended and fully supported capture workflow in `v0.2.0`. Direct **Off-Air** screen/webcam capture is marked as a `v0.3.0 Preview` and is currently being rebuilt (see [Roadmap & Known Issues](Roadmap-and-Known-Issues)).

---

### Quick Start in 3 Minutes

1. **Install ComboCut:** Download and run **`ComboCut-Setup.exe`** from the [`v0.2.0` Release Page](https://github.com/R4veZer0/ComboCut/releases/tag/v0.2.0) *(ignore `.blockmap`, `.yml`, and `SHA256SUMS.txt`)*.
2. **Connect OBS Studio:** Point OBS Custom Stream output to `rtmp://127.0.0.1:1935/live` with stream key `program` (see [OBS On-Air Setup](OBS-On-Air-Setup)).
3. **Play & Review:** Start streaming in OBS, play normally, and inspect auto-detected clips inside ComboCut's **AI Approval Queue** using the built-in **Preview** player.

---

### Wiki Contents

| Page | What It Covers |
| :--- | :--- |
| **[Installation & Requirements](Installation-and-System-Requirements)** | Windows & GPU hardware specs, Visual C++ runtime prerequisite, and installer guide |
| **[OBS On-Air Setup](OBS-On-Air-Setup)** | Connecting OBS Studio (`rtmp://127.0.0.1:1935/live/program`) and recommended encoder settings |
| **[AI Clipping & Scoring Guide](AI-Clipping-and-Scoring-Guide)** | How the Visual + Audio + Whisper AI works, hardware modes, sensitivity presets, and score meanings |
| **[Preview, Watermark & Export](Preview-Watermark-and-Export)** | In-app `16:9` + `9:16` clip previewing, manual highlight pinning, and persistent brand watermarks |
| **[Troubleshooting & FAQ](Troubleshooting-and-FAQ)** | Fixing `ORT load error`, tuning AI clip frequency, and finding local app/database files |
| **[Roadmap & Known Issues](Roadmap-and-Known-Issues)** | Current `v0.2.0` limitations and planned features for `v0.3.0` and `v0.4.0` |