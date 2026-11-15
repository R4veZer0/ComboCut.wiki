# Troubleshooting & FAQ

### `Vis` stays at `0.00` or shows `ORT load error`
Native DirectML GPU inference (`onnxruntime-node`) requires the **Microsoft Visual C++ 2015–2022 Redistributable (x64)** on Windows.
1. Download and install **`vc_redist.x64.exe`** from Microsoft's official Visual C++ Redistributable page.
2. Fully quit ComboCut from the Windows System Tray and relaunch it.
3. Hover over **`Vis`** in the AI Approval Queue header—it should update to **`Vis Engine: DirectML GPU + HUD Active`**. *(Note: Even if DirectML falls back, Layer 1 HUD & Center-Screen Combat scoring continues running automatically.)*

---

### No AI clips are being generated during a match
1. **Verify OBS Ingest:** Confirm ComboCut's center viewport shows your live game instead of SMPTE Color Bars, and that OBS is streaming to `rtmp://127.0.0.1:1935/live` with key `program`.
2. **Check the Live Signal Meter:** Look at `Aud | Voc | Vis -> Combined / Threshold` in the AI Approval Queue header while talking or fighting.
3. **Lower Sensitivity:** If your voice is calm or game volume is low, switch the sensitivity dropdown from `Balanced (1.05)` to **`High Recall (0.85)`**.

---

### My game loses FPS while AI clipping is running
Switch the AI Detection Mode dropdown in the **AI Approval Queue** from **`Audio + Visual (Default)`** to **`Audio Only (Lightweight)`**. This cuts VRAM usage to ~300 MB and GPU load to under 3% while still catching vocal reactions, laughter, and loud combat moments.

---

### OBS says "Failed to connect to server" on `rtmp://127.0.0.1:1935/live`
1. Make sure **ComboCut** is open and in **On-Air** mode before clicking **Start Streaming** in OBS.
2. Check that no other local RTMP server (such as Nginx-RTMP or MonaServer) is already occupying port `1935`.

---

### Where does ComboCut store settings, models, and logs?
Press `Win + R`, type `%APPDATA%\ComboCut`, and press **Enter**:
* `studio.db` — Local SQLite database storing settings, watermark handle, learned AI weights, and clip metadata.
* `models/` — Cached quantized CLIP vision ONNX model (`vision_model_quantized.onnx`).

---

### How do I report a bug or suggest a feature?
Click the **Beta Feedback** button inside ComboCut's top bar to submit a report directly, or open an issue on [GitHub Issues](https://github.com/R4veZer0/ComboCut/issues) with your GPU model and a screenshot of the AI Approval Queue telemetry.