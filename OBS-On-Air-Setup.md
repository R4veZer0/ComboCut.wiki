# OBS On-Air Setup (`v0.2.0` Recommended Workflow)

In **`v0.2.0`**, ComboCut is engineered around **On-Air Mode**, receiving a local, ultra-low-latency RTMP video feed from **OBS Studio** (`rtmp://127.0.0.1:1935/live/program`). You can use this setup whether you are live streaming to Twitch/YouTube or just gaming offline with OBS running in the background.

---

### Step 1: Launch ComboCut in On-Air Standby

1. Open **ComboCut**. It boots directly into **On-Air** mode, displaying an **SMPTE Color Bars & Tone** standby screen while listening on local port `1935`.
2. Confirm your **Pinned / Output Folder** and **Brand Watermark** handle are set the way you want them.

---

### Step 2: Configure OBS Studio

1. Open **OBS Studio** and go to **Settings → Stream**.
2. Set **Service** to **`Custom...`**.
3. Enter the following connection details:
   * **Server:** `rtmp://127.0.0.1:1935/live`
   * **Stream Key:** `program`
4. Click **Apply** and **OK**.

*(Optional — If you also stream live to Twitch, Kick, or YouTube simultaneously: keep your main OBS stream pointed to Twitch/YouTube and use the free **obs-multi-rtmp** plugin to send a second local output to `rtmp://127.0.0.1:1935/live` with key `program`.)*

---

### Step 3: Recommended OBS Video & Audio Settings

For the sharpest `16:9` and `9:16` clips with minimal CPU/GPU overhead:

* **Settings → Video:**
  * **Output (Scaled) Resolution:** `1920x1080`
  * **Common FPS Values:** `60`
* **Settings → Output (Streaming):**
  * **Video Encoder:** `NVIDIA NVENC H.264` (or `AMD HW H.264`)
  * **Rate Control:** `CBR`
  * **Bitrate:** `8000` to `12000 Kbps` *(local loopback uses zero internet upload bandwidth)*
  * **Keyframe Interval:** `2` seconds
* **Audio Mixer:**
  * Ensure your **Desktop / Game Audio**, **Discord**, and **Microphone** tracks are all routed to **Audio Track 1** (your main OBS stream track) and balanced so your voice is clearly audible over gunfire.

---

### Step 4: Start Ingest & Verify Live Telemetry

1. Click **Start Streaming** in OBS Studio.
2. Within 2–3 seconds, ComboCut's `16:9` and `9:16` viewports switch from SMPTE Color Bars to your live OBS gameplay feed, and the rolling DVR buffer begins recording.
3. Check the **AI Approval Queue** header in ComboCut—you should see the live signal meter (`Aud | Voc | Vis`) updating every few seconds as segments are analyzed.