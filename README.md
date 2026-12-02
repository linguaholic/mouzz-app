<p align="center">
  <img src="assets/icon_512.png" alt="Mouzz app icon" width="160" />
</p>

<h1 align="center">Mouzz — Cursor Highlighter for Mac: Spotlight, Ring, Click Effects and On-Screen Drawing</h1>

<p align="center">
  The presentation toolkit for people who show things on a Mac: in a talk, in a class, or in a YouTube tutorial.<br/>
  The cursor effects are free on the Mac App Store. Mouzz Pro adds keystrokes, live zoom, a screen recorder, a camera bubble and captions.
</p>

<p align="center">
  <a href="https://apps.apple.com/app/id6760307235"><strong>Get Mouzz Free (Mac App Store)</strong></a>&nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://github.com/linguaholic/mouzz-app/releases/latest"><strong>Download Mouzz Pro</strong></a>&nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://mouzz.dev">Website</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/macOS-13%2B-blue?logo=apple&logoColor=white" alt="macOS 13+" />
  <img src="https://img.shields.io/badge/Apple-Signed%20%26%20Notarized-brightgreen?logo=apple&logoColor=white" alt="Signed and notarized" />
  <img src="https://img.shields.io/badge/Architecture-Universal%20(ARM%20%2B%20Intel)-orange" alt="Universal binary" />
  <img src="https://img.shields.io/github/v/release/linguaholic/mouzz-app?label=Latest%20Release" alt="Latest release" />
</p>

---

## What Is Mouzz?

Mouzz is a small menu bar app that makes your cursor easy to follow for an audience. On a projector, in a Zoom or Teams screen share, or in a recording, the macOS pointer is a few pixels wide. Mouzz adds a spotlight, a ring, visible clicks and drawing on the screen, and everyone watching sees them.

There are two editions:

- **Mouzz** (free, Mac App Store): all cursor effects and on-screen drawing. No account, no ads, no network access.
- **Mouzz Pro** (this repository's releases): everything in the free app, plus the tools for making tutorials. A separate app, signed and notarized by Apple, with a 7-day free trial.

This repository hosts the notarized Mouzz Pro installers and their release notes. It contains no source code.

<p align="center">
  <img src="assets/spotlight.jpg" alt="Mouzz spotlight on a dark presentation slide" width="32%" />
  <img src="assets/drawing.jpg" alt="Drawing on screen with Mouzz during a maths lesson" width="32%" />
  <img src="assets/recording.jpg" alt="Mouzz Pro recording with camera bubble and live captions" width="32%" />
</p>

---

## Features

### Mouzz Free

| Feature | Description |
|---------|-------------|
| **Spotlight** | Dims the screen except around your cursor. Circle, or a horizontal or vertical bar for a line of code or a table row. Optionally only while you hold a key, or it clears itself once you move. |
| **Ring Cursor** | A ring that follows your pointer. Color, size, thickness and an optional pulse. |
| **Click Feedback** | 7 effects (single ring, ripple wave, ring burst, color flash, particle burst, glow pulse, scale bounce), on every click or only when you tap a key. |
| **Click Sounds** | The built-in click or your own sound file. |
| **Cursor Trail** | 7 styles: particles, glow, solid line, dots, dashed line, stars, kawaii. |
| **Shake to Locate** | With the ring on, shake the mouse and the ring balloons out so you find your cursor. |
| **Draw on Screen** | Hold Fn and draw freehand, arrows, rectangles, circles and lines. Release to clear. |
| **Hotkeys** | A shortcut for every feature. None are preset; you choose them. |

### Mouzz Pro: $14.99 one-time

Everything in Mouzz Free, plus:

| Feature | Description |
|---------|-------------|
| **Keystroke Visualizer** | Your shortcuts on screen, in 6 styles. |
| **Live Zoom** | Magnify the screen around the cursor with a hotkey, or let every click zoom in and ease back out on its own. |
| **Loupe** | A magnifying glass that follows the cursor. |
| **Focus Mode** | Dims everything except the window you're working in. |
| **Screen Recorder** | Records your display with every Mouzz effect baked in, zoom included. System audio and microphone as separate tracks. MP4 at native, 4K, 1080p or 720p, 30 or 60 fps. |
| **Camera Bubble** | Your webcam in a draggable circle or card, in every recording. |
| **Captions** (macOS 26) | Live captions while you talk, transcribed on your Mac. Or add captions to any video afterwards, edit them, and export an SRT file or a video with styled captions burned in. |
| **More Drawing Tools** | Highlighter, text and numbered callouts. |
| **Presets** | Save which features are on and switch your whole setup in one click. |
| **7-Day Free Trial** | Starts automatically on first launch. No account, no credit card. |

Note: the live zoom appears in Mouzz Pro's own recordings, but not in other apps' screen sharing or recordings.

---

## Installation

**Mouzz Free:** install it from the [Mac App Store](https://apps.apple.com/app/id6760307235).

**Mouzz Pro:**

1. Download the latest `MouzzPro-<version>.pkg` from [Releases](https://github.com/linguaholic/mouzz-app/releases/latest) or from [mouzz.dev](https://mouzz.dev/pro).
2. Open it and follow the installer. Mouzz Pro goes to your Applications folder.
3. Open Mouzz Pro. It lives in the menu bar, and the 7-day trial starts right away.
4. Buy a license at [mouzz.dev/pro](https://mouzz.dev/pro) whenever you're ready. Activation is automatic after checkout, or paste your transaction ID under "Have a transaction ID?" in the app.

Mouzz Pro checks for new versions once a day and shows a banner when one is available. It does not install updates on its own.

---

## Permissions

Mouzz never needs the Accessibility permission. macOS asks only when you use a feature that needs one:

| Permission | Used for |
|------------|----------|
| **Screen Recording** | Screen recorder, Live Zoom, Loupe (Pro) |
| **Input Monitoring** | Keystroke visualizer (Pro); drawing with Right Option instead of Fn (optional, both editions) |
| **Microphone** | Narration in recordings, live captions (Pro) |
| **Camera** | Camera bubble (Pro) |

---

## Privacy

- No account, no telemetry, no analytics.
- The free app has no network access at all.
- Mouzz Pro goes online only to check its license, look for updates, and send feedback when you write some.
- Keystrokes, clicks, audio and video stay on your Mac. Captions are transcribed on-device.

Full privacy policy: [mouzz.dev/privacy](https://mouzz.dev/privacy)

---

## System Requirements

- macOS 13 Ventura or later (captions need macOS 26)
- Apple Silicon or Intel (Mouzz Pro is a universal app)

---

## Links

- Website: [mouzz.dev](https://mouzz.dev)
- Mouzz Pro: [mouzz.dev/pro](https://mouzz.dev/pro)
- Changelog: [mouzz.dev/pro/changelog](https://mouzz.dev/pro/changelog)
- Release notes for every version: [Releases](https://github.com/linguaholic/mouzz-app/releases)
- Support: support@mouzz.dev
- Security: see [SECURITY.md](SECURITY.md)

---

Mouzz is made by Marcel Iseli (Iseli International Commerce), a solo indie developer. See [LICENSE](LICENSE).
