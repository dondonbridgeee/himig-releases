<div align="center">

# Himig

**Your Music. Your Mood.**

Official public APK releases for **Himig Android** — crafted by **Dondon Devs**.

[![Latest Release](https://img.shields.io/github/v/release/dondonbridgeee/himig-releases?style=flat-square&color=FF6B4A&label=Latest)](https://github.com/dondonbridgeee/himig-releases/releases/latest)
[![Total Downloads](https://img.shields.io/github/downloads/dondonbridgeee/himig-releases/total?style=flat-square&color=1DB954&label=Downloads)](https://github.com/dondonbridgeee/himig-releases/releases)
![Android](https://img.shields.io/badge/Android-7.0%2B%20(API%2024%E2%80%9335)-3DDC84?style=flat-square&logo=android&logoColor=white)
![Package](https://img.shields.io/badge/Package-com.dondondevs.himig-24292F?style=flat-square)

[**Download Latest APK**](https://github.com/dondonbridgeee/himig-releases/releases/latest/download/app-release.apk) · [**All Releases**](https://github.com/dondonbridgeee/himig-releases/releases) · [**Installation**](#installation--updates) · [**Release History**](#release-history) · [**Report an Issue**](https://github.com/dondonbridgeee/himig-releases/issues)

</div>

---

## Overview

**Himig** is a modern native Android music streaming app built around expressive artwork-driven design, fluid motion, official music videos, word-synced karaoke lyrics, and social listening.

> **Repository Note:** This repository distributes **official signed APK builds only**. The Himig source code is maintained in a private repository. Only download builds from this repository or through the app's built-in updater.

---

## Latest Release

| Field | Details |
| :--- | :--- |
| **Version** | [`v1.6.7-stable`](https://github.com/dondonbridgeee/himig-releases/releases/tag/v1.6.7-stable) (`versionCode 1067`) |
| **Release Date** | December 30, 2026 |
| **Package ID** | `com.dondondevs.himig` |
| **Asset** | [`app-release.apk`](https://github.com/dondonbridgeee/himig-releases/releases/latest/download/app-release.apk) |
| **File Size** | `26.2 MB` (`26,221,338` bytes) |
| **Minimum Android** | Android 7.0 Nougat (API 24) |
| **Target Android** | Android 15 (API 35) |
| **SHA-256** | `cce47e615e752b9e3d68558e1c5d90d9b4a806ca42e2613c3d8ff3fb07a550d7` |

### What's New in `v1.6.7-stable`

**Feature/s Added**
- Music Videos now keep playing smoothly even when you minimize to the mini player or switch to the **Queue** tab.
- The mini player now shows live video progress, spinning cover art, and working play/pause controls while a Music Video is playing.
- Opening a Music Video smoothly moves the album art down beside the song title (matching the Queue and Lyrics view) and returns cleanly when switching back to Audio.
- Switching to the **Lyrics** tab during a Music Video automatically moves back to studio audio so lyrics stay perfectly synced.

**Bug Fixes**
- Fixed pressing **Next** or switching songs during a Music Video causing the next song to continue from the previous song's timestamp instead of starting at `0:00`.
- Fixed the Music Video disappearing and staying on album art after minimizing and reopening the player.

---

## Key Features

### Playback & Queue
- **Background & Lock-Screen Controls:** Full media session integration with notification and lock-screen playback controls.
- **Smart Queue Management:** Play next, add to queue, reorder, remove, shuffle, repeat, and automatic queue restoration.
- **Audio Controls:** Selectable audio quality tiers, sleep timer with smooth audio fade-out, and automatic playback recovery.
- **Skip Non-Music Sections:** Built-in SponsorBlock skipping (enabled by default) for cleaner listening.
- **Keep Screen Awake:** Keeps the display active while using the fullscreen player.

### Music Video Mode
- **Seamless Audio / Video Switching:** Toggle between studio audio and official music videos or performance videos blended directly into the top of the player.
- **Adaptive Quality & Smooth Seeking:** Adjusts video quality to your connection speed and handles seeking forward/backward smoothly.
- **Persistent Playback Across Views:** Videos continue playing in the mini player and **Queue** tab, with synchronized mini-player progress and controls.
- **Lyrics-Safe Switching:** Automatically transitions back to studio audio when opening the **Lyrics** tab so timing stays locked in.
- **Clear Availability Indicator:** Video toggle stays dimmed when a track has no official music video or performance video available.

### Synchronized & Karaoke Lyrics
- **Hybrid Lyrics Engine:** Combines word-by-word synced karaoke lyrics, line-synced lyrics, and plain-text fallbacks.
- **Animated Styles & Wave Scroll:** Selectable lyrics animation styles with steady line-glow highlighting and centered short lines.
- **Tap-to-Seek & Auto-Scroll:** Follows playback smoothly and handles instrumental or unavailable lyrics cleanly.

### Discovery, Charts & Visual Polish
- **Infinite-Scrolling Home Feed:** Dynamically loads additional recommendation shelves with smooth skeleton placeholders as you scroll.
- **Expressive Carousel Motion:** Tilted card scrolling across pinned playlists, mixes, and recommended stations.
- **Curated Chart Playlists:** Top 3 artwork fan headers with adaptive color palettes driven by the #1 track.
- **Full-Bleed Hero Artwork:** Dissolving hero headers across Artists, Albums, Library, and curated playlists.
- **Zero-Flash Official Covers:** Loads official album artwork cleanly without flashing placeholder or mismatched images.
- **Light, Dark & Landscape Modes:** Full light/dark palettes plus a dedicated **Landscape Mode** player layout.

### Social, Personalization & Updates
- **Himig Jam (Listen Together):** Share a 6-character room code to listen in real time with live playback sync and a shared queue.
- **Himig DJ:** Personalized editorial commentary and curated radio card in Library.
- **Optional Google Sign-In & Cloud Sync:** Automatically sync favorites, playlists, library metadata, and personalization across sessions.
- **In-App Updater:** Built-in update checker and downloader notifies you when a newer release is available.
- **Refined Settings:** Organized bottom-sheet pickers, smooth submenu transitions, and thick capsule sliders.

---

## Installation & Updates

### First-Time Install
1. Download the latest [`app-release.apk`](https://github.com/dondonbridgeee/himig-releases/releases/latest/download/app-release.apk) on your Android device.
2. Open the downloaded file from your notification shade or file manager.
3. If prompted, allow **Install unknown apps** for your browser or file manager.
4. Tap **Install**, then launch **Himig**.

### Updating an Existing Installation
- You can update directly through the **in-app updater** or by installing the newer `app-release.apk` over your existing app.
- **No need to uninstall first.** Official releases share the same signing certificate, so your local library, queue, and settings are preserved automatically.

### Verifying File Integrity (SHA-256)
Compare the downloaded file's checksum against the SHA-256 listed in the [Latest Release](#latest-release) table:

```powershell
# Windows (PowerShell)
Get-FileHash .\app-release.apk -Algorithm SHA256
```

```bash
# macOS
shasum -a 256 app-release.apk

# Linux
sha256sum app-release.apk
```

---

## Requirements

| Requirement | Minimum / Recommended |
| :--- | :--- |
| **Operating System** | Android 7.0 (API 24) or newer; targets Android 15 (API 35) |
| **Storage** | ~30 MB for installation; 100 MB+ recommended for artwork & stream caching |
| **Network** | Active internet connection required for streaming, music videos, lyrics, charts, Jam, and cloud sync |
| **Permissions** | Network access, notifications/foreground playback (for background audio controls), optional install packages (for in-app updates) |

---

## Release History

| Version | Date | Highlights |
| :--- | :--- | :--- |
| [`v1.6.7-stable`](https://github.com/dondonbridgeee/himig-releases/releases/tag/v1.6.7-stable) | Dec 30, 2026 | Persistent MV playback in Queue & mini player, synced-audio handoff in Lyrics, album-art transition beside title, fixed Next-track `0:00` seekbar & minimize restore |
| [`v1.6.6-stable`](https://github.com/dondonbridgeee/himig-releases/releases/tag/v1.6.6-stable) | Dec 30, 2026 | Home infinite scroll, tilted carousels, upgraded Music Video mode & seeking, zero-flash covers, capsule sliders, screen-awake player, SponsorBlock on by default |
| [`v1.6.5-stable`](https://github.com/dondonbridgeee/himig-releases/releases/tag/v1.6.5-stable) | Dec 30, 2026 | Smooth Library DJ card toggle, preserved View Artist/Album back stack, fixed dropped playlist covers |
| [`v1.6.4-stable`](https://github.com/dondonbridgeee/himig-releases/releases/tag/v1.6.4-stable) | Dec 29, 2026 | Clamped per-line karaoke highlight clip to prevent bleed onto wrapped lyric lines |
| [`v1.6.3-stable`](https://github.com/dondonbridgeee/himig-releases/releases/tag/v1.6.3-stable) | Dec 29, 2026 | Replaced per-syllable blinking with steady line glow in synced lyrics |
| [`v1.6.2-stable`](https://github.com/dondonbridgeee/himig-releases/releases/tag/v1.6.2-stable) | Dec 29, 2026 | Soft unclipped text glow for active karaoke lyric lines |
| [`v1.6.1-stable`](https://github.com/dondonbridgeee/himig-releases/releases/tag/v1.6.1-stable) | Dec 29, 2026 | Centered short lyric lines, unified smooth playback clock, removed white flash & artificial wipe |
| [`v1.6.0-stable`](https://github.com/dondonbridgeee/himig-releases/releases/tag/v1.6.0-stable) | Dec 29, 2026 | Word-synced karaoke lyrics, wave scroll animation, and lyrics style picker |
| [`v1.5.2-stable`](https://github.com/dondonbridgeee/himig-releases/releases/tag/v1.5.2-stable) | Dec 29, 2026 | Smooth slide/fade Settings submenu transitions and cleaner UI copy |
| [`v1.5.1-stable`](https://github.com/dondonbridgeee/himig-releases/releases/tag/v1.5.1-stable) | Dec 29, 2026 | Hybrid lyrics pipeline (word/line synced → LRCLIB → plain fallback) |
| [`v1.5.0-stable`](https://github.com/dondonbridgeee/himig-releases/releases/tag/v1.5.0-stable) | Dec 29, 2026 | Major playback engine upgrade for improved long-session reliability |
| [`v1.4.3-stable`](https://github.com/dondonbridgeee/himig-releases/releases/tag/v1.4.3-stable) | Dec 29, 2026 | Improved playback stream selection stability |
| [`v1.4.2-stable`](https://github.com/dondonbridgeee/himig-releases/releases/tag/v1.4.2-stable) | Dec 29, 2026 | Fixed crash caused by unhandled playback verification errors |
| [`v1.4.1-stable`](https://github.com/dondonbridgeee/himig-releases/releases/tag/v1.4.1-stable) | Dec 29, 2026 | Automatic playback profile rotation and mid-stream resume recovery |
| [`v1.4.0-stable`](https://github.com/dondonbridgeee/himig-releases/releases/tag/v1.4.0-stable) | Dec 29, 2026 | **Himig Jam** (Listen Together), audio quality picker, SponsorBlock, sleep fade & queue toggles |
| [`v1.3.3-stable`](https://github.com/dondonbridgeee/himig-releases/releases/tag/v1.3.3-stable) | Dec 29, 2026 | Unified full-bleed dissolving hero artwork across Artists, Albums, Library & playlists |
| [`v1.3.2-stable`](https://github.com/dondonbridgeee/himig-releases/releases/tag/v1.3.2-stable) | Dec 29, 2026 | Soft-bleeding radial feather edges and adaptive palette for chart cover fans |
| [`v1.3.1-stable`](https://github.com/dondonbridgeee/himig-releases/releases/tag/v1.3.1-stable) | Dec 29, 2026 | Top 3 Songs Cover Fan for chart playlists |
| [`v1.3.0-stable`](https://github.com/dondonbridgeee/himig-releases/releases/tag/v1.3.0-stable) | Dec 29, 2026 | Redesigned Settings with bottom sheets and refreshed Artist & Playlist views |

> Older builds can be browsed anytime on the [**Releases**](https://github.com/dondonbridgeee/himig-releases/releases) page.

---

## Feedback & Bug Reports

Found a bug, a missing/mismatched Music Video, or have a feature suggestion? Please open an issue on the [**Issues page**](https://github.com/dondonbridgeee/himig-releases/issues) and include:
- Your **Himig version** (e.g. `v1.6.7-stable`)
- Your **Android version & device model**
- Short **steps to reproduce** (plus song title & artist for Music Video or lyrics issues)
- Screenshots or screen recordings, if helpful

---

## Third-Party Notices & Disclaimer

Himig builds on open-source software and public community services. Full license texts and attributions are packaged inside every APK under `assets/licenses/`:

- **[AndroidX Media3](https://developer.android.com/media/media3)** — Apache License 2.0
- **[InnerTubeX](https://github.com/MetrolistGroup/innertubex)** & **QuackJS** — GNU GPL v3.0
- **[LRCLIB](https://lrclib.net/)** — Synchronized lyrics lookup
- **[SponsorBlock](https://sponsor.ajay.app/)** — Crowd-sourced non-music segment skipping
- **[SoundHelix Audio Examples](https://www.soundhelix.com/audio-examples)** — by T. Schürger

**Disclaimer:** Himig is an independent application developed by **Dondon Devs** and is not affiliated with, endorsed by, or sponsored by Google, YouTube, or Spotify. Users are responsible for complying with applicable laws and service terms in their region.

---

<div align="center">

Made with ❤️ by **Dondon Devs** · **Himig** © 2026

</div>
