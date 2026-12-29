# 连接、播放与字幕排障指南

| 遇到的问题 | 优先检查项 |
| :--- | :--- |
| **家里也连不上服务器 / NAS** | 先确认系统「设置 → DuoPlayer → 本地网络」已开启；Jellyfin / Emby 可先用同一台手机浏览器打开登录页核对协议、端口与账号，再在 App 内点「测试连接」。 |
| **家里能播，出门连不上** | 局域网地址仅限家庭 Wi-Fi 或已连接 VPN（如 WireGuard / Tailscale）使用；可在 Jellyfin / Emby 媒体源中同时配置**局域网地址 + 远程地址**，DuoPlayer 会自动 2 秒并发竞速切换。 |
| **SMB / WebDAV 连上了但看不到文件** | 核对共享名 / 目录路径以及该账号对目标目录的读取权限。[查看 NAS（SMB / WebDAV）连接步骤](synology-webdav-iphone.md)。 |
| **海报显示正常，个别影片无法播放** | 先用一段 H.264/AAC MP4 确认通道正常，再核对容器、音视频编码与字幕格式。[查看双引擎格式与字幕兼容指南](MEDIA_COMPATIBILITY.md)。 |
| **中文字幕乱码或未自动加载** | 在播放器字幕菜单将编码切换为 **GB18030** 或 **Big5**；也可点击「在线搜索字幕」（免 Key）或开启端侧 AI 双语翻译。 |
| **部分影片未匹配到海报或片名错误** | 进入「资源库 → 待识别媒体」集中手动匹配，或在影片详情页点击「手动匹配」修正（剧集单集修正后整季自动联动）。 |

---

## Jellyfin / Emby 能看到海报，视频却播不了

1. 在同一台 iPhone、同一网络下，用浏览器登录同一个账号尝试播放同一影片，先排除服务端或网络代理问题。
2. 确认播放器当前所用引擎（`AVPlayer` 或 `libmpv`），若开启了外挂字幕或特效字幕，可尝试临时关闭字幕对比排查。
3. 在 Jellyfin / Emby 控制台查看该会话显示的是 `Direct Play`、`Remux` 还是 `Transcode`，并在提交反馈时附上该信息。

## 查看应用内诊断日志

可在 App 内 **设置 → 实时网络与诊断日志** 查看脱敏后的近期运行日志（不含账号密码与完整敏感地址），便于快速定位超时、401 鉴权或解码报错。

[连接 Jellyfin / Emby](MOVIEPILOT_JELLYFIN_SOP.md) · [连接 NAS（SMB / WebDAV）](synology-webdav-iphone.md) · [在 App Store 下载 DuoPlayer](https://apps.apple.com/us/app/duoplayer-video-player/id6830926628?l=zh-Hans-CN)

[提交播放或连接问题](https://github.com/P-bit-display/DuoPlayer-Community/issues/new?template=bug_report.md) · [提交同文件对比测试](https://github.com/P-bit-display/DuoPlayer-Community/issues/new?template=playback-comparison.md) · [提交功能建议](https://github.com/P-bit-display/DuoPlayer-Community/issues/new?template=feature_request.md)

---

**English Support** — Include your device model, iOS and DuoPlayer versions, posture (folded / tabletop / unfolded / landscape), media source type (`Jellyfin / Emby / SMB / WebDAV / Local`), and steps to reproduce. For playback issues, include container, video/audio codecs, subtitle format, and active engine (`AVPlayer` / `libmpv`). Remove passwords, tokens, private server URLs, and personal filenames from screenshots or logs before posting.

Direct inquiries: support@p-bit-display.com
