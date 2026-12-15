# Vision CAM

[![Release v2.1.1](https://img.shields.io/badge/Release-v2.1.1-brightgreen)](https://github.com/mithunt6438/Vision-CAM-Installer/releases/latest)
[![Platform: Windows 10/11](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078D6)](#requirements)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)

**Vision CAM** (solely built, owned, and published by **MITHUN6438**) turns your built-in laptop webcam, external USB camera, or **pre-recorded looping video** into a virtual camera (**DirectShow Softcam**) for Google Meet, Microsoft Teams, Zoom, Discord, and OBS—complete with GPU-accelerated AI background replacement and **17 teleport animations**.

> **Official Installer Distribution:** This repository distributes the compiled, standalone Windows installer for **Vision CAM**.

---

## Download & Install (Windows 10/11 x64)

### Latest Release — `v2.1.1`

👉 **[Download Vision-CAM-Setup-2.1.1.exe (103.86 MB)](https://github.com/mithunt6438/Vision-CAM-Installer/releases/latest/download/Vision-CAM-Setup-2.1.1.exe)**  
📦 Browse all releases on the **[Releases](https://github.com/mithunt6438/Vision-CAM-Installer/releases)** page.

- **Self-Contained Setup:** Includes the `.NET 10` runtime, AI matting model, built-in backgrounds, and `softcam.dll` (no separate SDK or runtime downloads required).
- **One-Click Installation:** Automatically registers **DirectShow Softcam** with Windows and configures local private-network rules.
- **SmartScreen Notice:** If Windows Defender SmartScreen displays a prompt on first launch, click **More info → Run anyway**.
- **SHA-256 (`Vision-CAM-Setup-2.1.1.exe`):**
  ```text
  b4cfd990da27b77c0341eade00f33e9664ece609425039f995bab4e93beb7ad9
  ```

---

## Key Features

- **Pre-Recorded Video Mode (`P`):** One-click toggle between your live camera and any looping `.mp4`, `.mov`, `.avi`, `.mkv`, or `.webm` video file (supports Unicode/OneDrive paths via automatic short-path resolution).
- **Local Webcams:** Use built-in laptop cameras or external USB webcams alongside rotate (`90°` left/right) and mirror controls.
- **Virtual Camera Output (`1280×720 @ 30 fps`):** Exposes **DirectShow Softcam** directly to video-calling and streaming apps with live *Ready* / *In use* status.
- **AI Background Replacement:** Real-time person segmentation powered by **ONNX Runtime + DirectML (GPU)** or CPU fallback, bundled with **11 curated studio/office/scenic backgrounds** plus custom image/video background uploads.
- **17 Teleport Effects (`T`):** Disappear and reappear with cinematic effects across anime, comics, and sci-fi—including **4 custom effects** (**Quantum Glitch**, **Ember Snap**, **Voxel Dissolve**, **Transporter Beam**) plus 13 classic styles.
- **11 UI Languages:** Instant language switching without restarting (English, Polish, French, German, Spanish, Portuguese, Italian, Czech, Turkish, Japanese, Simplified Chinese).

---

## Built-in Backgrounds

Vision CAM ships ready to use with 11 curated `1280×720` backgrounds (plus `black.png`):
`Modern Office`, `Home Workspace`, `Glass Conference`, `Minimal Studio`, `Studio Loft`, `Lounge Library`, `Cozy Living Room`, `Tech Desk`, `City Night`, `Mountain Valley`, and `Ocean Sunset`.

---

## Teleport Animations (17 Styles)

| Effect | Style | Inspiration |
|---|---|---|
| **Quantum Glitch** *(New)* | Chromatic RGB split + scanline slices | Spider-Verse |
| **Ember Snap** *(New)* | Diagonal ember & ash disintegration | Avengers: Infinity War |
| **Voxel Dissolve** *(New)* | 8-bit pixel mosaic + glowing voxel burst | Tron |
| **Transporter Beam** *(New)* | Shimmering cyan/gold energy column | Star Trek |
| Instant Transmission | Rapid blink vanish | Dragon Ball Z |
| Karasu Bunshin | Crow flock burst | Naruto |
| Ranger Teleport | Vertical beam (6 selectable colors) | Power Rangers |
| Kawarimi no Jutsu | Smoke + substitution log | Naruto |
| Kamui | Spiral vortex distortion | Naruto |
| BAMF! | Purple smoke burst | X-Men |
| Hiraishin no Jutsu | Golden flash dash | Naruto |
| Sling Ring | Rotating spark portal | Doctor Strange |
| Shunshin no Jutsu | Swirling leaf storm | Naruto |
| Apparition | Twist & snap vanish | Harry Potter |
| Mjölnir | Lightning strike | Thor |
| Speed Force | Speed trail streak | The Flash |
| Jack Out | Digital rain dissolve | The Matrix |

---

## Requirements

| Component | Requirement |
|---|---|
| **Operating System** | Windows 10 or Windows 11 (64-bit) |
| **GPU Background Matting** | DirectX 12 compatible GPU (falls back to CPU automatically if unavailable) |
| **Camera Apps** | 64-bit apps (Google Meet, Microsoft Teams, Zoom, Discord, OBS, browsers) |

---

## Quick Start & Browser Setup

1. Install and launch **Vision CAM**.
2. Select your built-in/USB camera or click **Pre-recorded (`P`)** to pick a looping video file.
3. Open your video-calling or streaming app and select **DirectShow Softcam** as your camera.

### Using **DirectShow Softcam** in Google Meet & Microsoft Teams (Windows 11)

Modern Chromium browsers (Chrome / Edge) on Windows 11 default to MediaFoundation capture, which hides DirectShow-only virtual cameras:

1. Open `chrome://flags/#enable-media-foundation-video-capture` (or `edge://flags/#enable-media-foundation-video-capture`).
2. Set **MediaFoundation Video Capture** to **Disabled**.
3. Fully close and reopen Chrome/Edge **while Vision CAM is running**, then select **DirectShow Softcam** in Google Meet or Teams Web video settings.

*(OBS, Zoom, Discord, and Firefox detect DirectShow Softcam without changing browser flags.)*

---

## Keyboard Shortcuts & Controls

- **`P`** — Toggle **Pre-recorded** looping video mode on/off (click the folder icon next to it to pick/change the video file).
- **`T`** — Trigger **Teleport** animation (requires an active background).
- **Floating Preview Bar** — Rotate (`90°` left/right), mirror horizontally, or reset framing.

---

## Troubleshooting

- **"Camera is in use by another app":** Only one app can read a physical webcam at a time. Select **DirectShow Softcam** in Teams/Zoom/Meet instead of the physical webcam, and ensure desktop camera access is enabled in *Windows Settings → Privacy & security → Camera*.
- **"DirectShow Softcam not listed":** Restart your calling app (including closing Discord from the system tray) while Vision CAM is running. For Chrome/Edge on Windows 11, disable the `MediaFoundation Video Capture` flag above. Note that 32-bit apps cannot load 64-bit DirectShow virtual cameras.

---

## Support

If you find **Vision CAM** useful, you can support **MITHUN6438** directly via instant UPI inside **Settings → ☕ Buy me a coffee**, or online at:  
**[https://vision-coffee-pay.vercel.app](https://vision-coffee-pay.vercel.app)**

---

## Owner & License

© 2026 **MITHUN6438** — Sole Author, Owner & Publisher.

**Vision CAM** is licensed under the **[GNU General Public License v3.0](LICENSE)**.

Third-party library and model notices are provided in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
