# DuoPlayer 版本进展与社区需求征集

这里同步 DuoPlayer 的最新能力进展并收集社区使用场景，具体上架版本的更新日志请以 [App Store 版本记录](https://apps.apple.com/us/app/duoplayer-video-player/id6830926628?l=zh-Hans-CN) 为准。

## 已上线核心里程碑（v2.0 – v2.1）

- **双核原生播放引擎**：`AVPlayer` + `libmpv`（MPVKit / FFmpeg / libass / MoltenVK），直解 MKV / WebM / AVI / TS / DTS / TrueHD / ASS / PGS，支持 OLED HDR/EDR 动态色调映射、`AMD CAS` / `Anime4K` GLSL 着色器、MKV/ASS 系统画中画（PiP）与 AirPlay 自动切换 HLS 接力。
- **全协议片源与大库优化**：Jellyfin / Emby（含 Direct Mode 大库直连、2 秒内外网竞速、401 无感重登、`MediaSegments` 跳片头片尾）、原生 SMB2/3（群晖 / 飞牛 fnOS / 绿联预设）、WebDAV / Alist 与本地离线媒体库。
- **字幕、端侧 AI 与刮削**：智能选轨评分、双语双字幕、Apple `FoundationModels` 端侧离线 AI 双语翻译、免 Key 在线搜字幕、零 Key 弹幕、GB18030/Big5 实时编码切换，以及三层免配置刮削与待识别修复中心。
- **连看、同步与多语言**：下一集提前 60 秒预加载、自定义快进步长（`5/10/15/30s`）与长按倍速（`1.5x–3.0x`）、电影/剧集独立分区与长剧数字选集网格、Trakt.tv / Jellyfin / iCloud 同步、Siri 快捷指令，以及 **8 种界面语言**。
- **折叠屏与视觉美学**：Editorial 暖纸浅色 / 影院纯黑暗色 / 跟随系统三主题，完整适配 iPhone Duo 折叠单屏、90° Tabletop OLED 触控台、180° 展开大屏与 360pt 非遮挡玻璃字幕侧栏。

---

## 社区重点讨论方向

| 讨论方向 | 欢迎分享的信息 |
| :--- | :--- |
| **外接 USB-C 移动硬盘与离线工作流** | 你更常用移动硬盘直接播片，还是把离线影片转存到外接存储？ |
| **更多媒体服务器与网盘协议** | 除 Jellyfin / Emby / SMB2-3 / WebDAV / Alist 外，你最希望优先支持哪类协议（如 Plex / 115 / 夸克等）？ |
| **折叠屏多姿态与大屏交互** | 在 90° 悬停、180° 展开或横屏旋转时，还有哪些高频操作希望更顺手？ |
| **画质增强、字幕与音频进阶** | 对 HDR 色调映射、双语字幕排版、弹幕过滤或外接音频直通有哪些具体诉求？ |

欢迎前往 [需求征集帖](https://github.com/P-bit-display/DuoPlayer-Community/issues/2) 点赞相同场景，或通过 [功能建议模板](https://github.com/P-bit-display/DuoPlayer-Community/issues/new?template=feature_request.md) 描述你的具体使用痛点。
