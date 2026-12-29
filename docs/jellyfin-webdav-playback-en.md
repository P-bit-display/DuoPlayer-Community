# Dual-Engine Playback: Jellyfin, SMB2/3 & WebDAV on iPhone

DuoPlayer uses a **dual-engine native kernel (`AVPlayer` + `libmpv` via MPVKit)**:

- **`AVPlayer`** handles low-power hardware playback for MP4, MOV, HLS, Dolby Vision, HDR10, and AirPlay.
- **`libmpv` (`FFmpeg` + `libass` + `libdovi` + `MoltenVK`)** directly decodes **MKV, WebM, AVI, TS, DTS / DTS-HD MA / TrueHD audio, ASS/SSA styled subtitles, and PGS bitmap subtitles** — with OLED HDR/EDR tone mapping (`bt.2390`), optional `AMD CAS` / `Anime4K` GLSL shaders, native Picture-in-Picture (PiP), and automatic AirPlay HLS handoff on Jellyfin/Emby.

Because `libmpv` plays raw MKV containers directly on device, most MKV files play smoothly over **Jellyfin**, **Emby**, **SMB2/3**, and **WebDAV** without server-side transcoding.

## Repeatable Source Comparison

When diagnosing a tricky file across Jellyfin and SMB2/3 or WebDAV, compare the same file under identical conditions:

| Test case | What to compare |
| :--- | :--- |
| H.264 + AAC in MP4 | Verify playback starts, audio plays, and seeking works on both sources. |
| The same MKV (HEVC / DTS / TrueHD) | Note which engine is active (`AVPlayer` vs `libmpv`), whether playback starts cleanly, and whether the Jellyfin dashboard reports Direct Play, Remux, or Transcode. |
| Subtitles (ASS / PGS / SRT / Dual subs) | Record subtitle format, encoding (`UTF-8` / `GB18030` / `Big5`), whether dual subtitles or on-device AI translation render cleanly, and whether seeking stays in sync. |
| HDR10 / Dolby Vision | Note the HDR profile (e.g. HDR10, DV Profile 5/7/8) and compare tone mapping across sources. |

Use the same iPhone, app version, network, and file for both runs. Record each result as `Pass`, `Fail`, or `Untested`. If playback fails, share the codec details and error message instead of the video file.

[English Overview](../README.en.md) · [Submit a Playback Comparison](https://github.com/P-bit-display/DuoPlayer-Community/issues/new?template=playback-comparison.md) · [Download DuoPlayer](https://apps.apple.com/us/app/duoplayer-video-player/id6830926628)
