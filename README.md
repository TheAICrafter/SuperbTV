<p align="center">
  <img src="log2.jpeg" alt="Superb TV" width="720" height="200" />
</p>

<h1 align="center">Superb IPTV Player</h1>

<p align="center">
  <strong>Ultra-lightweight, native IPTV player for Windows &amp; Android TV / Fire TV.</strong><br/>
  TiviMate-inspired 3-column interface. Native hardware decoding. ~70 MB RAM while streaming. Zero bloat.
</p>

<p align="center">
  <img alt="Platform" src="https://img.shields.io/badge/Platform-Windows%20x64%20%7C%20Android%20TV%20%7C%20Fire%20TV-4FA3FF?style=flat-square" />
  <img alt="Engine" src="https://img.shields.io/badge/Engine-libmpv%20%2B%20Media3%20ExoPlayer-141820?style=flat-square" />
  <img alt="Protocol" src="https://img.shields.io/badge/Protocol-Xtream%20Codes%20%2B%20XMLTV%20EPG-141820?style=flat-square" />
</p>

---

## Why Superb TV Exists

Most IPTV players fall into one of two traps:
- **Heavy Electron / WebView wrappers** that eat 400–800 MB of RAM, lag on large playlists, and silently fail on real broadcast streams (AC-3 / E-AC-3 / MP2 audio, HEVC, MPEG-2, or 50i interlaced channels).
- **Overloaded apps** packed with dozens of nested menus, paywalls, and features you never touch.

**Superb IPTV Player** (*Superb TV*) is built from the ground up with native code on both platforms to deliver one thing extraordinarily well: **instant, rock-solid IPTV playback in a clean TiviMate-style layout.**

- **~70 MB RAM while actively streaming** — no embedded Chromium browser, no JS video shims, no background bloat.
- **Instant startup & channel zapping** — opens in under a second, streams massive playlists without stuttering, and tunes channels immediately in a 16:9 live preview.
- **Zero codec headaches** — plays every broadcast stream your provider sends, including tricky European/Nordic feeds using **AC-3, E-AC-3, MP2, DTS, HEVC (H.265), MPEG-2, 50i interlaced H.264, and embedded DVB subtitles**.
- **Zero external dependencies** — download one installer on Windows or one APK on Android TV and sign in. No separate MPV or VLC installation required.

---

## Design Blueprint

Superb TV follows the cleanest, most intuitive 3-column TV layout — familiar from the very first second:

```
┌──────────────┬───────────────────────┬──────────────────────────────┬─────────────────────────┐
│  Superb TV   │  Categories           │  Channels / Movies / Series  │  16:9 Live Preview      │
│              │                       │                              │  (native hardware video)│
│  🔍 Search   │  ★ Favourites         │  1  SVT1 HD                  │                         │
│  📺 TV       │  All channels         │     Aktuellt ████░░░░        │  2  TV3 Sweden HD       │
│  🎬 Movies   │  SE | Sweden          │  2  TV3 Sweden HD        ▶   │  Lyxfällan              │
│  🎞 Series   │  SE | Sport           │     Lyxfällan ███░░░░░       │  19:00 – 20:00          │
│  ⚙ Settings  │  UK | Entertainment   │  3  TV4 HD                   │  ████░░░░░░░░░░░░░░░░   │
│              │                       │  4  TV6 Sweden HD            │  Programme description  │
│              │  ◄── Drag to resize   │  5  Kanal 8 HD               │                         │
│    19:45     │      (Windows PC)     │                              │  [Watch] [Fullscreen]   │
└──────────────┴───────────────────────┴──────────────────────────────┴─────────────────────────┘
```

---

## Core Architecture

| Platform | UI Stack | Playback Engine | Size |
|---|---|---|---|
| **Windows 10 / 11 (x64)** | Native .NET 10 WPF | Bundled **`libmpv-2.dll`** with **D3D11VA** hardware acceleration & auto-deinterlacing | ~75 MB self-contained `.exe` installer |
| **Android TV / Fire TV** | Native Kotlin & Android Views | **AndroidX Media3 (ExoPlayer)** + bundled **Jellyfin FFmpeg audio decoders** | ~9.8 MB sideload-ready `.apk` |

### Built for Real-World IPTV Streams
- **MPEG-TS first, automatic fallback:** Automatically tries `.ts` → `.m3u8` → root stream URL if a channel or provider prefers another format.
- **Automatic live reconnect:** Recovers cleanly from brief upstream drops without freezing on a black screen.
- **Full broadcast codec coverage:**
  - **Video:** H.264 (progressive & 50i interlaced), HEVC / H.265, MPEG-2, VP9, AV1.
  - **Audio:** AC-3 (Dolby Digital), E-AC-3, MP2, DTS, AAC, MP3 — decoded cleanly even on TVs/Firesticks that lack hardware AC-3 support.
  - **Subtitles & Multi-Audio:** Built-in track picker in the player OSD to switch audio languages and embedded DVB / WebVTT / SRT / ASS subtitles on the fly.
- **Configurable User-Agent & Stream Format:** Switch between MPEG-TS / HLS, VLC / mpv / Browser User-Agent, and hardware/software decoding right inside Settings.

---

## Features

- **Xtream Codes Support:** Fast streaming JSON parser built for playlists with tens of thousands of channels, movies, and series.
- **Live TV + Live Preview + EPG:**
  - Instant 16:9 live preview right beside the channel list.
  - Full XMLTV EPG parsing plus automatic `get_short_epg` fallback — displays current show, progress bar, description, and what's on next.
  - ★ Favourites group for quick access to your go-to channels.
- **Movies & Series (VOD):**
  - Fast virtualized poster grid — smoothly handles thousands of titles with zero lag.
  - **Sorting per section:** Sort by **Most recently updated**, **Name (A–Z)**, **Name (Z–A)**, **Rating (High–Low)**, or **Default order** (remembered separately for Movies and Series).
  - Full movie details, series season/episode selector, and automatic **Resume playback** where you left off.
- **Windowed & Fullscreen Playback (Windows PC):**
  - Watch live TV, movies, and series inside a resizable desktop window so you can multitask freely.
  - Dedicated **Fullscreen / Exit Fullscreen** button in the bottom-right OSD (or press `F` / double-click) that toggles monitor fullscreen seamlessly without interrupting playback.
  - **Resizable category sidebar:** Drag the divider between Categories and Content to fit long category names (saved automatically).
- **Unified Search:** Instant search across Live TV channels, Movies, and Series from one bar.
- **Private & Local:** Your credentials, favourites, sort order, and resume positions stay 100% local on your device. No telemetry, no accounts, no cloud sync.

---

## Controls

### Windows PC
| Action | Shortcut / Mouse |
|---|---|
| Tune channel in preview | Single-click channel |
| Open channel in windowed player | Double-click channel / click **Watch** / click preview |
| Toggle Fullscreen ↔ Windowed (keeps playing) | Click **⛶** icon (bottom-right OSD), `F`, `F11`, or double-click video |
| Exit fullscreen → windowed → back to list | `Esc` or `Backspace` |
| Zap previous / next channel | `↑` / `↓` or `Page Up` / `Page Down` |
| Seek −15s / +15s (Movies & Series) | `←` / `→` (or drag seekbar) |
| Play / Pause | `Space` |
| Volume | Mouse scroll wheel or OSD slider |
| Toggle ★ Favourite | Right-click channel |
| Resize category column | Drag the divider edge |

### Android TV / Fire TV Remote
| Action | Button |
|---|---|
| Navigate Rail ↔ Categories ↔ Content | `D-Pad Left / Right` |
| Tune channel in preview | `OK` once |
| Enter Fullscreen | `OK` again on playing channel |
| Toggle ★ Favourite | Hold `OK` on any channel |
| Zap previous / next channel (Fullscreen) | `▲` / `▼` or `CH+` / `CH-` |
| Seek −15s / +15s (Movies & Series) | `◄` / `►` |
| Open Controls (Pause, Audio, Subtitles, Aspect) | `OK` |
| Return to previous screen / guide | `Back` (or `◄` in Live TV) |

---

## Installation

### Windows (10 / 11, 64-bit)
1. Download **`Superb-IPTV-Player-Setup.exe`** from the [Releases](../../releases) page.
2. Run the installer (per-user install — no administrator prompt required).
   > **Note:** Because the installer is not yet signed with a paid code-signing certificate, Windows SmartScreen may show *"Windows protected your PC"* once on first run. Click **More info → Run anyway**.
3. Launch **Superb IPTV player** and sign in with your Xtream Codes credentials.

### Android TV / Fire TV
1. Download **`Superb-IPTV-Player-TV.apk`** from the [Releases](../../releases) page.
2. Sideload the APK via **Downloader**, **Send Files to TV**, or `adb install Superb-IPTV-Player-TV.apk`.
3. Open **Superb IPTV player** from your TV launcher and sign in with your Xtream Codes credentials.

---

## Disclaimer

**Superb IPTV Player** is strictly a media player. It does **not** include, host, sell, or provide any TV channels, playlists, EPG sources, or copyrighted media content. Users must supply their own Xtream Codes playlist from a legitimate IPTV service provider.
