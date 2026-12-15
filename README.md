# Vision CAM

[![Release v2.1.1](https://img.shields.io/badge/Release-v2.1.1-brightgreen)](https://github.com/mithunt6438/Vision-CAM-Installer/releases/latest)
[![Platform: Windows 10/11](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078D6)](#requirements)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)

**Vision CAM** (solely built, owned, and published by **MITHUN6438**) turns your built-in laptop webcam, external USB camera, or **pre-recorded looping video** into a virtual camera (**DirectShow Softcam**) for Google Meet, Microsoft Teams, Zoom, Discord, and OBS—complete with GPU-accelerated AI background replacement (**50+ built-in backgrounds**) and **55 teleport animations**.

> **Official Installer Distribution:** This repository distributes the compiled, standalone Windows installer for **Vision CAM**.

---

## Download & Install (Windows 10/11 x64)

### Latest Release — `v2.1.1`

👉 **[Download Vision-CAM-Setup-2.1.1.exe (99.98 MB)](https://github.com/mithunt6438/Vision-CAM-Installer/releases/latest/download/Vision-CAM-Setup-2.1.1.exe)**  
📁 Also available directly in this repository: **[`Vision-CAM-Setup-2.1.1.exe`](Vision-CAM-Setup-2.1.1.exe)** | 📦 **[All Releases](https://github.com/mithunt6438/Vision-CAM-Installer/releases)**

- **Self-Contained Setup:** Includes the `.NET 10` runtime, AI matting model, built-in backgrounds, and `softcam.dll` (no separate SDK or runtime downloads required).
- **One-Click Installation:** Automatically registers **DirectShow Softcam** with Windows and configures local private-network rules.
- **SmartScreen Notice:** If Windows Defender SmartScreen displays a prompt on first launch, click **More info → Run anyway**.
- **SHA-256 (`Vision-CAM-Setup-2.1.1.exe`):**
  ```text
  91d69be35d49abfdd696461c003a95c5245c6a72e0895b0772bbc1fd195b8830
  ```

---

## Key Features

- **Pre-Recorded Video Mode (`P`):** One-click toggle between your live camera and any looping `.mp4`, `.mov`, `.avi`, `.mkv`, or `.webm` video file (supports Unicode/OneDrive paths via automatic short-path resolution).
- **Local Webcams:** Use built-in laptop cameras or external USB webcams alongside rotate (`90°` left/right) and mirror controls.
- **Virtual Camera Output (`1280×720 @ 30 fps`):** Exposes **DirectShow Softcam** directly to video-calling and streaming apps with live *Ready* / *In use* status.
- **AI Background Replacement:** Real-time person segmentation powered by **ONNX Runtime + DirectML (GPU)** or CPU fallback, bundled with **57 built-in backgrounds** (`56` curated widescreen `16:9` office, studio, city, nature & space scenes + `black.png`) plus custom image/video background uploads.
- **55 Teleport Effects (`T`):** Disappear and reappear with cinematic anime, sci-fi, warp, particle burst, HUD, and elemental strike animations—including **Energy Auras**, **Slice Wipes**, **Particle Bursts**, **Spatial Warps**, **Holo HUD/Thermal/X-Ray**, and **Elemental Strikes**.
- **11 UI Languages:** Instant language switching without restarting (English, Polish, French, German, Spanish, Portuguese, Italian, Czech, Turkish, Japanese, Simplified Chinese).

---

## Built-in Backgrounds (57 Total)

Vision CAM ships ready to use with **56** curated widescreen (`16:9`) scenes (plus `black.png`) spanning offices, studios, cozy interiors, neon cities, alpine peaks, oceans, forests, aurora skies, and deep-space backdrops, plus custom `.jpg/.png/.mp4` background uploads.

---

## Teleport Animations (55 Styles)

Includes **55 distinct teleport animations** across 7 effect families:
- **Classic & Sci-Fi (17):** Instant Transmission, Karasu Bunshin, Ranger Teleport (6 beam colors), Kawarimi no Jutsu, Kamui, BAMF!, Hiraishin no Jutsu, Sling Ring, Shunshin no Jutsu, Apparition, Mjölnir, Speed Force, Jack Out, Quantum Glitch, Ember Snap, Voxel Dissolve, Transporter Beam.
- **Energy Auras (6):** Supernova, Energy Wave, Spirit Aura, Neon Synthwave, Emerald Surge, Void Implosion.
- **Geometric Slice Wipes (6):** Laser Scan, Prism Split, Phase Curtain, Aperture Snap, Shutter Blinds, Comic Halftone.
- **Particle Bursts (7):** Party Confetti, Blizzard Freeze, Sakura Petals, Cosmic Stardust, Quantum Bubbles, Firefly Swarm, Phantom Mist.
- **Distortion Warps (8):** CRT Power Off, Aqua Ripple, Heat Mirage, Rubber Warp, Hyperspace Spin, Seismic Shatter, Mirror Shatter, Afterimage Echo.
- **Holo HUD & Vision Modes (7):** Radar Ping, Bio-Helix Scan, Wireframe Mesh, Thermal Cloak, X-Ray Phase, CAD Blueprint, Night Ops.
- **Elemental Strikes (4):** Blade Slash, Meteor Impact, Cyclone Spin, Midas Gold.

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
