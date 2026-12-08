# 🐦 Flappy Bird Cam

A browser-based Flappy Bird clone controlled via your webcam—no external libraries or frameworks required. Built entirely with **HTML5 Canvas**, **Vanilla JavaScript**, and the **Web Audio API** in a single HTML file.

## ✨ Features

- **Dual Webcam Control Modes:**
  - **Motion Detection (Jump):** Analyzes frame-by-frame pixel differences in real time. Clap, wave, or nod past the adjustable sensitivity threshold to make the bird flap.
  - **Head / Face Tracking:** Uses YCbCr color-space skin-tone detection to track your vertical head position and map it directly to the bird's altitude.
- **Live Camera Preview (PiP):** Mirrored mini camera feed in the corner with a real-time motion intensity and threshold bar.
- **Fallback Controls:** Play seamlessly using the **Spacebar** or **Mouse Click** if no webcam is connected or camera permission is declined.
- **Retro Sound Effects:** Synthesized sound effects generated on the fly using the Web Audio API (no external audio files needed).
- **Local High Score:** Automatically saves your best score in `localStorage`.

## 🚀 How to Run

### Option 1: Play Online
Visit the live GitHub Pages link: `https://<your-username>.github.io/flappy-bird-cam/`

### Option 2: Run Locally
Because modern browsers restrict webcam access (`getUserMedia`) on `file://` URLs, serve the folder over a local HTTP server:

```bash
# Using Python 3
python -m http.server 8000
