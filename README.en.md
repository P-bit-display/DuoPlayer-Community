# DuoPlayer — Native Dual-Engine Cinema Player for iPhone & iPhone Duo

[中文介绍](README.md) · [Playback Compatibility Guide](docs/jellyfin-webdav-playback-en.md) · [Privacy Policy](docs/PRIVACY_POLICY.md)

DuoPlayer is a native iOS video player built for **iPhone** and the **iPhone Duo** foldable form factor. Powered by a **dual-engine kernel (`AVPlayer` + `libmpv` via MPVKit)**, it connects directly to **Jellyfin, Emby, SMB2/3 NAS shares (Synology / fnOS / UGREEN), WebDAV / Alist**, and local folders via the iOS Files app.

Fold iPhone Duo halfway on a desk and the movie plays on the upper OLED screen while the lower half turns into a distraction-free touch console for scrubbing, audio tracks, and bilingual subtitles.

**[Download on the App Store](https://apps.apple.com/us/app/duoplayer-video-player/id6830926628)** · [Report a Problem](https://github.com/P-bit-display/DuoPlayer-Community/issues/new?template=bug_report.md) · [Submit a Playback Comparison](https://github.com/P-bit-display/DuoPlayer-Community/issues/new?template=playback-comparison.md)

<div align="center">
  <img src="docs/assets/v21-tabletop-cinema.jpg" width="380" alt="iPhone Duo 90-degree tabletop playback layout with video above OLED touch controls" />
  <img src="docs/assets/v21-unfolded-home.jpg" width="380" alt="iPhone Duo 180-degree unfolded home screen with Cinema Spotlight and poster wall" />
</div>

---

## Connect Your Private Library

- **Jellyfin & Emby:** Sign in with your server URL and viewing account. Supports 2-second LAN/WAN endpoint racing, automatic HTTP 401 token refresh, two-way watch progress sync, **Direct Mode** for massive libraries without full local caching, and real `MediaSegments` intro/outro skipping.
- **SMB2/3 NAS (`smb://`):** Direct local-network playback from Synology, fnOS, UGREEN, or any standard SMB2/3 share — with Chinese/space share name support and automatic reading of sidecar `.nfo`, posters, and external subtitles.
- **WebDAV & Alist:** Connect any WebDAV endpoint over HTTP/HTTPS with read credentials.
- **Offline Downloads & Files App:** Download episodes for flights into the dedicated 2:3 Local Media Library poster wall, or mount folders through the system Files app.

> DuoPlayer only plays media you already have permission to access. No media content is bundled or hosted by DuoPlayer.

---

## Key Capabilities (v2.1)

- **Dual-Engine Hardware Playback (`AVPlayer` + `libmpv`):** Uses Apple `AVPlayer` for low-power MP4 / MOV / HLS / Dolby Vision / HDR10 / AirPlay, and seamlessly routes **MKV, WebM, AVI, TS, DTS / DTS-HD MA / TrueHD, ASS/SSA styled subtitles, and PGS bitmap subtitles** to native `libmpv` (`MPVKit` + `FFmpeg` + `libass` + `MoltenVK`) with **true OLED HDR/EDR tone mapping (`bt.2390`)**, real-time **GLSL shaders (`AMD CAS` / `Anime4K`)**, **native Picture-in-Picture (PiP) for MKV/ASS**, and **automatic AirPlay HLS handoff**.
- **Bilingual Subtitles, On-Device AI & Zero-Key Search:** Smart subtitle scoring, native dual-subtitle overlay, **Apple `FoundationModels` on-device offline AI bilingual translation** (no API key, completely private on device), zero-key online subtitle search (Jellyfin remote, Shooter hash, Podnapisi; optional OpenSubtitles / Assrt), real-time encoding switch (`Auto / UTF-8 / GB18030 / Big5 / UTF-16`), and optional zero-key Danmaku overlay.
- **Zero-Config 3-Tier Metadata Matching:** Local `.nfo` + sidecar artwork first → built-in stateless TMDB caching proxy (or your own TMDB API key in Keychain for direct official API access) → Apple iTunes & TVMaze fallback, plus an Unmatched Media repair hub.
- **Binge-Watching & Cross-Device Sync:** 60-second next-episode preload, customizable skip intervals (`5 / 10 / 15 / 30s`) and long-press speed (`1.5x–3.0x`), Chinese Pinyin & initials search, Movies vs. TV Shows separation with compact numbered episode grids, **Trakt.tv two-way sync**, **iCloud KVS sync**, and **Siri / Shortcuts (`AppIntents`)**.
- **Editorial Design & Full Foldable Support:** Choose **Editorial Light (default warm paper)**, **Cinema Dark (pure OLED black)**, or **Follow System**. Built for iPhone Duo folded, 90° Tabletop, 180° Unfolded (50:50 Playbill Zine + non-occluding 360pt side subtitle drawer), landscape rotation, and standard iPhones.
- **8 Interface Languages:** English, Simplified Chinese, Traditional Chinese, Japanese, Korean, Spanish, French, and German.

---

## Screenshots

| Folded / Compact Home | Media Detail & Episodes | Dual-Subtitle Cinema Player |
| :---: | :---: | :---: |
| <img src="docs/assets/v21-folded-home.jpg" width="260" alt="DuoPlayer Editorial Light Home" /> | <img src="docs/assets/v21-item-detail.jpg" width="260" alt="DuoPlayer Media Detail with Backdrop Hero" /> | <img src="docs/assets/v21-dual-subs-player.jpg" width="260" alt="DuoPlayer Dual Subtitles on iPhone" /> |

[More foldable & standard iPhone screenshots (Chinese)](docs/DEVICE_COMPATIBILITY.md) · [Synology SMB & WebDAV guide (Chinese)](docs/synology-webdav-iphone.md)

---

## Common Questions

- **How do I watch videos from a Synology NAS on iPhone?** On home Wi-Fi, connect directly via native **SMB2/3** (`smb://`); for remote access or WebDAV shares, use **WebDAV** with a read-only viewing account. [Synology setup guide (Chinese)](docs/synology-webdav-iphone.md)
- **Can DuoPlayer play MKV, ASS subtitles, and DTS/TrueHD directly?** Yes — DuoPlayer automatically routes MKV, ASS/SSA, PGS, and lossless audio to its built-in `libmpv` engine over Jellyfin, SMB2/3, or WebDAV. [Playback compatibility & comparison guide](docs/jellyfin-webdav-playback-en.md)
- **What does iPhone Duo tabletop mode look like?** The video stays uninterrupted on the upper screen while the lower OLED console holds the scrubber, skip controls, audio/subtitle picker, and dimmer. [Layout screenshots](docs/DEVICE_COMPATIBILITY.md#界面截图)

---

## Help Improve DuoPlayer

When reporting playback trouble, include your app and iOS versions, device posture, media source type (`Jellyfin / Emby / SMB / WebDAV / Local`), container, audio/video codecs, and subtitle format. Remove account details, server addresses, and tokens from screenshots or logs before posting.

[Open a Bug Report](https://github.com/P-bit-display/DuoPlayer-Community/issues/new?template=bug_report.md) · [Support Guide](docs/SUPPORT.md) · [Privacy Policy](docs/PRIVACY_POLICY.md)
