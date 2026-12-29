# DuoPlayer · iPhone 与折叠屏原生私人影院播放器

[English](README.en.md) · [English Playback Guide](docs/jellyfin-webdav-playback-en.md)

DuoPlayer 是一款专为 **iPhone** 与 **iPhone Duo 折叠屏** 打造的原生私人影库播放器，采用 **`AVPlayer` + `libmpv`（MPVKit）双核解码引擎**，原生支持连接 **Jellyfin、Emby、SMB2/3（群晖 / 飞牛 fnOS / 绿联 NAS）、WebDAV / Alist** 以及系统「文件」目录。

把 iPhone Duo 半折放在桌上，上半屏以 OLED 纯黑沉浸观影，下半屏作为触控台拖进度、切音轨、调双语字幕——手指留在控制区，画面留给电影。

**[在 App Store 下载 DuoPlayer](https://apps.apple.com/us/app/duoplayer-video-player/id6830926628?l=zh-Hans-CN)** · [连接 Jellyfin / Emby](docs/MOVIEPILOT_JELLYFIN_SOP.md) · [连接群晖 SMB / WebDAV](docs/synology-webdav-iphone.md) · [反馈问题](https://github.com/P-bit-display/DuoPlayer-Community/issues/new?template=bug_report.md)

<div align="center">
  <img src="docs/assets/v21-tabletop-cinema.jpg" width="380" alt="iPhone Duo 90° 桌面悬停影院模式：上半屏播放影片，下半屏 OLED 触控台" />
  <img src="docs/assets/v21-unfolded-home.jpg" width="380" alt="iPhone Duo 180° 展开大屏首页：16:9 焦点海报与电影/剧集分区海报墙" />
  <p><em>▲ 左：iPhone Duo 90° Tabletop 桌面悬停影院 ｜ 右：180° 展开大屏首页（Editorial 暖纸浅色主题）</em></p>
</div>

---

## 你的片库放在哪里？

| 已有的片源 | 在 DuoPlayer 中如何连接 |
| :--- | :--- |
| **Jellyfin / Emby** | 添加服务器并登录观影账号，支持内外网 2 秒自动竞速、401 无感重登、双向播放进度同步、**Direct Mode 大库直连**（超大片库无需全量缓存）与 `MediaSegments` 自动跳过片头/片尾。 |
| **群晖 / 飞牛 fnOS / 绿联 NAS（SMB2/3）** | 原生 `smb://` 局域网直连，内置常见 NAS 预设，支持中文/空格共享名，自动读取同目录 `.nfo`、海报封面与外挂字幕。 |
| **WebDAV / Alist** | 填写 WebDAV 服务地址与目录，支持 HTTPS 与账号密码鉴权，可浏览群晖 WebDAV、Alist 聚合目录等片库。 |
| **系统「文件」与离线媒体库** | 可授权挂载系统「文件」目录；也可在影片详情页一键离线下载，在飞行模式下通过「本地媒体库」2:3 海报墙离线观影。 |

> DuoPlayer 仅用于播放你拥有合法访问权限的私有媒体，不提供、不托管也不内置任何影视片源。

---

## 核心特性（v2.1 最新进展）

- **真双核原生硬解与 OLED HDR/EDR**：`AVPlayer`（MP4 / MOV / HLS / Dolby Vision / HDR10 / AirPlay）+ **`libmpv`（MPVKit / FFmpeg / libass / MoltenVK）** 双引擎无缝协作，原生直播 **MKV、WebM、AVI、TS、DTS / DTS-HD MA / TrueHD 音轨、ASS/SSA 特效字幕与 PGS 图形字幕**；支持真 OLED HDR/EDR 动态色调映射、**`AMD CAS` 锐化 / `Anime4K` 实时画质增强着色器**、**MKV/ASS 全格式画中画（PiP）** 与 `libmpv` 投屏 **AirPlay 自动切换 HLS 接力**。
- **双语双字幕、端侧离线 AI 翻译与零 Key 弹幕**：
  - 智能选轨评分（双语 > 简中 > 繁中 > 英文，自动降权强制/听障/导评轨），支持内封与外挂双字幕居中叠加；
  - 集成 **Apple `FoundationModels` 端侧离线 AI 双语字幕翻译**（无需 API Key，隐私不出设备）；
  - **免 Key 在线搜字幕**（Jellyfin 远程字幕 + 射手 Hash + Podnapisi，可选 OpenSubtitles / Assrt）与**零 Key 弹幕叠加**（弹弹play 哈希匹配）；
  - 支持 **自动 / UTF-8 / GB18030 / Big5 / UTF-16** 实时编码切换与系统「文件」App 本地导入字幕。
- **开箱即用的三层免配置刮削**：优先读取同目录 `.nfo` 与本地封面 → 自动使用免 Key TMDB 边缘缓存代理（填写个人 TMDB Key 可直连官方接口）→ 自动兜底 Apple iTunes + TVMaze；资源库内置「待识别媒体」集中修复中心。
- **更顺手的连看与跨端同步**：支持**下一集提前 60 秒预加载无缝秒切**、**自定义快进步长（`5 / 10 / 15 / 30s`）与长按倍速（`1.5x–3.0x`）**、**拼音全拼 / 首字母快搜**、**电影与电视节目独立分区**（长剧支持紧凑数字选集网格），以及 **Jellyfin / Emby 双向同步、Trakt.tv 双向同步、iCloud 跨设备进度同步** 与 **Siri / 快捷指令**。
- **折叠屏全形态与杂志级视觉**：提供 **Editorial 暖纸浅色（默认）** / **影院纯黑暗色** / **跟随系统** 三种主题（播放影院始终保持 OLED 纯黑）；完整适配 **iPhone Duo 折叠单屏、90° 桌面悬停、180° 双页场刊（含右侧非遮挡玻璃字幕面板）、全向横屏** 与 **直板 iPhone**。
- **8 种界面语言**：原生支持 **简体中文、繁体中文、English、日本語、한국어、Español、Français、Deutsch**。

---

## 最新界面截图

| 折叠 / 直板首页 | 影片详情与多季选集 | 双语双字幕影院播放 |
| :---: | :---: | :---: |
| <img src="docs/assets/v21-folded-home.jpg" width="260" alt="Editorial 暖纸浅色首页与电影/剧集分区" /> | <img src="docs/assets/v21-item-detail.jpg" width="260" alt="全幅电影背景海报详情页与四图标操作栏" /> | <img src="docs/assets/v21-dual-subs-player.jpg" width="260" alt="直板机双语双字幕播放与纤细影院进度条" /> |

[查看全形态折叠屏与直板机截图对比](docs/DEVICE_COMPATIBILITY.md)

---

## iPhone 播放器常见问题

- **iPhone 怎么连接 Jellyfin 或 Emby 片库？** 在添加媒体源填入服务器地址与观影账号并测试连接。[Jellyfin / Emby 连接教程](docs/MOVIEPILOT_JELLYFIN_SOP.md)
- **群晖 / 飞牛 / 绿联 NAS 上的电影怎么在 iPhone 上播放？** 局域网推荐原生 SMB2/3 直连，远程或目录挂载可使用 WebDAV。[群晖 NAS（SMB / WebDAV）连接教程](docs/synology-webdav-iphone.md)
- **iPhone 上 Jellyfin 能看到海报却无法播放，或出门后连不上？** [排查连接、内外网竞速与播放异常](docs/SUPPORT.md)
- **MKV、ASS 特效字幕、DTS 音轨与 HDR/Dolby Vision 支持情况如何？** [双引擎格式、字幕与 HDR 兼容指南](docs/MEDIA_COMPATIBILITY.md)

---

## 文档与社区

[设备与折叠屏布局](docs/DEVICE_COMPATIBILITY.md) · [格式、字幕与 HDR 兼容](docs/MEDIA_COMPATIBILITY.md) · [连接与排障指南](docs/SUPPORT.md) · [隐私政策](docs/PRIVACY_POLICY.md) · [功能路线与需求征集](docs/ROADMAP.md) · [需求征集帖](https://github.com/P-bit-display/DuoPlayer-Community/issues/2)

**English** — DuoPlayer is a dual-engine (`AVPlayer` + `libmpv`) iPhone and iPhone Duo video player for Jellyfin, Emby, SMB2/3 NAS (Synology / fnOS / UGREEN) and WebDAV / Alist libraries, featuring OLED HDR/EDR, dual subtitles with on-device AI translation, Trakt/iCloud sync, and 8 interface languages. [Read the English README](README.en.md) · [Download on the App Store](https://apps.apple.com/us/app/duoplayer-video-player/id6830926628) · [Support](docs/SUPPORT.md)
