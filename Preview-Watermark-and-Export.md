# Preview, Watermark & Export Workflow

ComboCut provides dual-viewport framing (`16:9` landscape and `9:16` vertical) so every approved clip is ready for YouTube, TikTok, Shorts, and Reels.

---

### 1. Reviewing the AI Approval Queue

Whenever the AI detects a highlight, a card appears in the left-rail **AI Approval Queue** showing:
* **Moment Headline, Contextual Tags & 1-Sentence Summary**
* **Detected Duration Badge** (e.g., `0:22` for a quick clutch or `1:48` for a full Discord story)
* **Confidence Score & Signal Chips** (`Audio`, `Vis`, `Whisper`, `Chat`)

**Card Actions:**
* **Preview:** Loads the pending `.mp4` directly into ComboCut's center `16:9` and `9:16` dual players without removing it from the queue. Use the top banner to **Approve to Clip Bin** or **Dismiss**.
* **Approve (`✓`):** Moves the clip into your **Clip Bin** and reinforces the AI's local scoring weights.
* **Dismiss (`✕`):** Discards the pending clip and teaches the AI to suppress similar false positives.

---

### 2. Manual Highlight Pinning

Click **Mark Highlight** anytime during a live session to immediately slice a micro-clip from the rolling DVR buffer straight into your **Clip Bin**—even if AI auto-clipping is set to **Off**.

---

### 3. Persistent Brand Watermark

1. Enter your creator handle (for example, `@R4veZer0`) in the **Brand Watermark** field.
2. ComboCut automatically saves your watermark to `studio.db` so it persists across restarts.
3. Adjust `16:9` and `9:16` crop/framing controls in the center workspace before exporting your final clips from the **Clip Bin**.