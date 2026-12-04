<div align="center">

  <a href="https://github.com/Rohankapoor1904/streamer-releases">
    <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=0,2,2&height=220&section=header&text=🎬%20ADM%20Streamer&fontSize=42&fontColor=ffffff&animation=fadeIn&fontAlignY=38" alt="ADM Streamer Banner" width="100%"/>
  </a>

  <p align="center">
    <b>Advanced Media Streaming & Background Download Manager for Android</b>
  </p>

  <p align="center">
    <a href="https://github.com/Rohankapoor1904/streamer-releases/releases/latest">
      <img src="https://img.shields.io/github/v/release/Rohankapoor1904/streamer-releases?color=6366f1&label=LATEST%20RELEASE&style=for-the-badge" alt="Latest Release" />
    </a>
    <img src="https://img.shields.io/badge/Android-7.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android 7.0+" />
    <img src="https://img.shields.io/badge/Engine-VLC_%2B_Torrent_Gateway-e11d48?style=for-the-badge" alt="Engine" />
    <a href="https://github.com/Rohankapoor1904/streamer-releases/issues">
      <img src="https://img.shields.io/badge/Bug_Reports-Submit_Issue-10b981?style=for-the-badge&logo=github" alt="Issues" />
    </a>
  </p>

</div>

---

## 📥 Downloads (Latest Stable v1.3.12)

Choose the package that matches your device architecture:

| Architecture | Recommended Devices | Download Link |
|---|---|---|
| **ARM64-v8a (Recommended)** | Most modern Android devices (2016+) | [⬇️ Download ARM64 APK](https://github.com/Rohankapoor1904/streamer-releases/releases/download/v1.3.12/app-arm64-v8a-release.apk) |
| **ARMeabi-v7a** | Older 32-bit smartphones and tablets | [⬇️ Download ARMv7 APK](https://github.com/Rohankapoor1904/streamer-releases/releases/download/v1.3.12/app-armeabi-v7a-release.apk) |
| **Universal (All-in-One)** | Works on all Android CPUs | [⬇️ Download Universal APK](https://github.com/Rohankapoor1904/streamer-releases/releases/download/v1.3.12/app-universal-release.apk) |

---

## 🆕 What's New in v1.3.12

- 🛠️ **Fixed Player Screen Crash on Open**: Fixed a hook/ref initialization-order crash in `PlayerScreen` (`progressTicksRef` accessed before `useRef` declaration) that threw `TypeError: Cannot read property 'current' of undefined` when opening the player.
- 🛡️ **Automatic Background Verification (No Repeated Modals)**: Restored silent background WebView execution (`isBackground: true` default) with an `8s` quiet window, extended 10-minute per-author cookie-jar reuse, non-challenge HTML auto-resolve, and scoped per-domain cooldowns so verification runs automatically without popping up repeated dialogs.
- ✅ **Full Vega-Parity Streaming Stack Included**: Includes the native parallel-range stream proxy (`LocalStreamProxyModule`), VLC source memoization (`mActiveSourceKey`), zero-stutter debounce tuning, chronological Next Episode engine, and Continue Watching episode advancement.

---

---

---

---

---

---

---

---

---

---

---

---

---

---

---

---

---

## 🌟 Key Highlights & Exclusive Capabilities

### 🎬 Unified Cinemeta & Media Catalog
- **Rich Metadata Discovery**: Real-time trending catalogs, high-res posters, episode guides, and IMDb integration.
- **Instant Search**: Lightning-fast query resolution across movies, series, and anime.

### ⚡ Embedded Local Torrent Gateway
- **Zero Cloud Buffer Wait**: Built-in background Node.js BitTorrent engine converting P2P torrents into direct local HTTP streams on-the-fly.
- **Sequential Downloading**: Streams video files piece-by-piece from start to finish with instant playback seeking.

### 🚀 Hardware-Accelerated Native VLC Player
- **Universal Codec Support**: Plays HLS, DASH, MKV, MP4, and HEVC without transcoding.
- **Track Selector**: On-the-fly multi-audio channel switching and embedded subtitle track injection.

### 📥 High-Speed Background Download Engine
- **Resumable Downloads**: Reliable chunk downloading with auto-retry and pause/resume support.
- **Battery & Network Guard**: Efficient background service prioritizing Wi-Fi transfers.

---

## 📋 Installation Guide

1. Download the preferred APK from the [Releases Tab](https://github.com/Rohankapoor1904/streamer-releases/releases/latest) or from the table above.
2. Open the downloaded APK on your Android device.
3. Allow installation from unknown sources if prompted.
4. Launch **ADM Streamer** and enjoy seamless streaming and downloading!

---

## 💬 Community, Feedback & Support

- **Bug Reports & Feature Requests**: Open an issue on our [Official Public Issue Tracker](https://github.com/Rohankapoor1904/streamer-releases/issues).
- **Developed & Maintained by**: [Rohan Kapoor](https://github.com/Rohankapoor1904)
