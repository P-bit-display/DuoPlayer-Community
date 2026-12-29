# 双引擎解码、MKV、字幕与 HDR 兼容指南

DuoPlayer 内置 **`AVPlayer` + `libmpv`（MPVKit / FFmpeg / libass / libdovi / MoltenVK）双核原生解码引擎**，会根据视频容器、编码与字幕格式自动选择最优播放路径：

| 播放引擎 | 适用场景 | 核心能力 |
| :--- | :--- | :--- |
| **`AVPlayer`（Apple 原生硬解）** | MP4 / MOV / M4V / HLS、Dolby Vision / HDR10 直出、AirPlay 投屏 | 极低功耗硬件解码，支持原生 AirPlay 与系统画中画（PiP）。 |
| **`libmpv`（MPVKit 原生直解）** | **MKV、WebM、AVI、TS、FLV**；**DTS / DTS-HD MA / TrueHD** 音轨；**ASS/SSA 特效字幕、PGS / VobSub 图形字幕** | 无需服务器转码即可直接播放；支持 **OLED HDR/EDR（`bt.2390` 动态色调映射）**、**`AMD CAS` / `Anime4K` 实时 GLSL 画质增强着色器**、**MKV/ASS 系统画中画**及 2–3 小时超长片防音画漂移加固。 |

> 即使在 **SMB2/3** 或 **WebDAV** 直连场景（没有 Jellyfin 服务端转码），DuoPlayer 也能通过 `libmpv` 直接播放绝大多数 MKV、ASS 特效字幕与高规格音轨。当 `libmpv` 播放时开启 **AirPlay**，若来源为 Jellyfin / Emby，App 会自动接力切换至 HLS 以便投屏。

---

## 字幕、AI 翻译与弹幕能力

- **智能选轨**：优先选择 **双语 > 简体中文 > 繁体中文 > 英文**，自动降权 Forced（强制）、SDH（听障）与导演评论音轨/字幕。
- **双语双字幕**：支持 `libmpv` 内封双字幕（`secondary-sid`）及外挂双字幕居中叠加，可调节字号、垂直位置与时间轴偏移。
- **端侧离线 AI 双语翻译**：基于 **Apple `FoundationModels`** 在设备本地将外语字幕实时翻译为中英双语，无需填写 API Key，数据不出设备。
- **免 Key 在线搜字幕**：一键搜索 Jellyfin 远程字幕、射手网（4 点 MD5 哈希精确匹配）与 Podnapisi 公开库，也支持在设置中选填 OpenSubtitles 或 Assrt 令牌扩展。
- **中文乱码修复与本地导入**：内置 **自动 / UTF-8 / GB18030 / Big5 / UTF-16** 实时重解码切换，并支持从系统「文件」App 直接导入本地 `.srt` / `.ass` 字幕。
- **零 Key 弹幕**：支持按文件前 16MB MD5 哈希自动匹配弹弹play 弹幕叠加（可在播放器内随时开关）。

---

## 遇到播放异常时的排查对照

| 你遇到的情况 | 建议先做的验证 |
| :--- | :--- |
| 第一次连接片库 | 先播一段 H.264 + AAC 的 MP4 确认网络与账号正常，再测试 MKV / 4K HDR / 特效字幕。 |
| 同一部 MKV 在 Jellyfin 与 SMB/WebDAV 表现不同 | 在 Jellyfin 控制台查看该会话是 `Direct Play`、`Remux` 还是 `Transcode`；SMB/WebDAV 始终读取原始文件。 |
| 某些老旧中文外挂字幕显示乱码 | 打开播放器字幕面板，将编码从「自动」切换为 **GB18030** 或 **Big5** 即可即时重解码。 |
| HDR / Dolby Vision 偏灰或过曝 | 核对影片 HDR 格式（HDR10 / HLG / DV Profile 5/7/8）与所用引擎（可在播放信息栏查看），并播放一段已知正常的 SDR/HDR 视频对照。 |
| 离线下载后准备飞行模式观看 | 离线下载支持完整性校验；下载完成后建议切飞行模式，从「资源库 → 本地媒体库」试播并拖动一次进度条确认字幕。 |

如需 [报告兼容性问题](https://github.com/P-bit-display/DuoPlayer-Community/issues/new?template=bug_report.md) 或 [提交同文件对比测试](https://github.com/P-bit-display/DuoPlayer-Community/issues/new?template=playback-comparison.md)，请提供容器、视频编码、音频编码、字幕格式与当前引擎信息即可，无需上传原片。
