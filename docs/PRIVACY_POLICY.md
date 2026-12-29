# DuoPlayer Privacy Policy · 隐私政策

Updated December 29, 2026

DuoPlayer is a read-only video player for media from sources you configure. The app's privacy manifest declares **no tracking and no collected user data**. DuoPlayer has no separate user account, no advertising SDKs, and no behavioral analytics or crash-reporting telemetry. The table below explains what stays on your device and which optional network requests occur when you use specific features.

| Feature | What happens |
| :--- | :--- |
| **Connect & Play (Jellyfin / Emby / SMB2-3 / WebDAV)** | The app uses your configured server address and credentials to read your media. Compatible servers (Jellyfin / Emby) may receive playback start, stop, and resume progress for your viewing account. Local Network permission is used only to reach devices on your LAN. |
| **Posters & Metadata Matching** | Local `.nfo` files and sidecar artwork are read directly from your source with zero external requests. When an item lacks metadata (or when you manually match a title), DuoPlayer queries our stateless caching proxy (`tmdb.dobajia.cn`) sending only the cleaned title, release year, or IMDb ID — no user identity or account is sent or logged. You may optionally enter your own TMDB API key (stored in Keychain) to query Official TMDB (`api.themoviedb.org`) directly, use zero-key Apple iTunes / TVMaze fallback, or disable automatic matching in Settings. |
| **Online Subtitles & Danmaku (Optional)** | When you explicitly trigger online subtitle search or enable Danmaku, the app sends the title or a partial file hash (such as Shooter 4-point MD5 or DanDanPlay 16MB MD5) to the selected public subtitle or danmaku provider (Jellyfin remote, Shooter, Podnapisi, optional OpenSubtitles / Assrt, or DanDanPlay). |
| **On-Device AI Subtitle Translation** | Powered by Apple `FoundationModels` directly on your device. Subtitle text is processed locally and is never transmitted to external AI servers. |
| **Cross-Device Sync (Optional)** | Release builds can sync playback progress and favorites across your own Apple devices via Apple's iCloud Key-Value Store (`NSUbiquitousKeyValueStore`), governed by Apple's iCloud Privacy Policy. If you sign in to **Trakt.tv** via OAuth Device Code, watch history and progress sync directly with Trakt under your Trakt account. |
| **Purchases** | In-app purchases and subscriptions are handled entirely by Apple StoreKit. DuoPlayer never receives your payment details or Apple ID and only reads the purchase entitlement reported by StoreKit on device. |
| **On-Device Storage & Logs** | Passwords and API tokens are stored in the iOS Keychain. Settings, resume positions, offline downloads, and cached artwork stay in local app storage. Local diagnostic logs automatically redact credentials and sensitive URLs and are never uploaded unless you explicitly choose to share them. |

You can remove configured media sources, disconnect Trakt, manage offline downloads, and clear artwork/metadata caches at any time inside the app. Removing a server also deletes its saved password from the iOS Keychain.

---

**中文摘要**：DuoPlayer 为纯只读客户端，**零遥测、零广告、不收集个人数据**。密码与令牌均保存在系统 Keychain 中；媒体刮削优先读取本地 `.nfo` 与封面，缺失时仅发送清洗后的片名与年份至无状态缓存代理（`tmdb.dobajia.cn`，不记录身份），也可填写个人 TMDB Key 直连官方或关闭自动刮削；端侧 AI 双语字幕翻译完全在设备本地完成，数据不出设备；在线搜字幕、弹幕、iCloud 同步与 Trakt.tv 均为按需或用户主动开启功能；应用内诊断日志已自动脱敏且仅存本地。

Privacy questions: support@p-bit-display.com · General support: [Community Support Guide](SUPPORT.md). Please avoid posting credentials or personal server URLs in public issues.
