# Installation & System Requirements

ComboCut runs 100% locally on your Windows PC using hardware-accelerated FFmpeg, DirectML GPU vision inference, and GPU-accelerated Whisper transcription.

---

### System Requirements

| Component | Minimum / Lightweight Mode | Recommended (`Audio + Visual` Full AI) |
| :--- | :--- | :--- |
| **OS** | Windows 10 (64-bit) | Windows 10 / Windows 11 (64-bit) |
| **GPU** | NVIDIA GTX 10-series, AMD RX 580, or modern iGPU *(use **Audio Only** mode)* | NVIDIA RTX 2060 – RTX 5050+ or AMD Radeon RX 5700+ *(DirectML)* |
| **VRAM** | ~400 MB free (`Audio Only`) | 1.5–2.0 GB free (`Audio + Visual`) |
| **RAM** | 8 GB | 16 GB or higher |
| **Storage** | 2 GB for app + models, plus space for rolling DVR buffer and saved clips | SSD with 10+ GB free for smooth DVR segment writes |
| **Runtime** | **Microsoft Visual C++ 2015–2022 Redistributable (x64)** | **Microsoft Visual C++ 2015–2022 Redistributable (x64)** |

---

### How to Install `v0.2.0`

1. Open the [ComboCut `v0.2.0` Release Page](https://github.com/R4veZer0/ComboCut/releases/tag/v0.2.0).
2. Under **Assets**, download **`ComboCut-Setup.exe`**.
   * *Note:* You do **not** need to download `ComboCut-Setup.exe.blockmap`, `latest.yml`, or `SHA256SUMS.txt`—those files are only used by the background updater and checksum verification.
3. Run **`ComboCut-Setup.exe`** and follow the Windows installer prompts.
   * If Windows SmartScreen displays a publisher warning because ComboCut is an unsigned beta build, click **More info → Run anyway**.
4. Launch **ComboCut** from your Desktop or Start Menu. On first boot, ComboCut automatically extracts its bundled vision model and initializes DirectML GPU acceleration in the background.

---

### Updating an Existing Installation

1. Right-click the **ComboCut** icon in your Windows System Tray (bottom-right taskbar) and select **Quit** so no background processes are holding files open.
2. Run the newer **`ComboCut-Setup.exe`** installer—it will update your installation in place while preserving your local database (`studio.db`), learned AI weights, and saved brand watermark.