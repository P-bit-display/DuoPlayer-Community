# 群晖 / 飞牛 / 绿联 NAS 在 iPhone 上怎么播放视频？（SMB2/3 与 WebDAV）

如果你的电影和剧集存在 **群晖 Synology、飞牛 fnOS、绿联或其他 NAS** 上，DuoPlayer 同时支持 **原生 SMB2/3（局域网首选）** 与 **WebDAV / Alist（适合远程与聚合目录）** 两种直连方式。

[在 App Store 下载 DuoPlayer](https://apps.apple.com/us/app/duoplayer-video-player/id6830926628?l=zh-Hans-CN)

---

## 方式一：原生 SMB2/3 局域网直连（推荐）

无需在 NAS 额外安装套件，支持中文/空格共享目录名，并自动读取同目录 `.nfo`、本地海报和外挂字幕：

1. **确认 NAS 已开启 SMB 服务。** 在群晖 DSM（控制面板 → 文件服务 → SMB）、飞牛 fnOS 或绿联后台确认已启用 SMB2/SMB3，并给观影账号授予目标共享文件夹的**只读权限**（DuoPlayer 为纯只读客户端，绝不会修改或删除你的 NAS 文件）。
2. **在 DuoPlayer 添加 SMB 媒体源。** 进入「资源库 → 添加媒体源 → SMB 共享」，选择对应 NAS 预设（群晖 / 飞牛 fnOS / 绿联 / 通用 SMB），填入 NAS 局域网 IP、共享名与观影账号密码，点击「测试连接」后保存。
3. **免配置刮削与播放。** 保存后，DuoPlayer 会优先读取同目录 `.nfo` 与本地封面，未整理的影片会自动通过免 Key 刮削匹配海报与演职员；MKV、ASS 特效字幕与 DTS 音轨由内置 `libmpv` 引擎直接解码播放。

---

## 方式二：群晖 WebDAV / Alist 连接（适合外网或已有 WebDAV）

1. **准备 WebDAV 服务。** 在群晖 DSM 套件中心启用 **WebDAV Server**，记下协议与端口（例如 HTTPS 端口 `5006`），并授予观影账号共享文件夹读取权限。
2. **填写媒体源。** 在 DuoPlayer「添加媒体源」中选择 **WebDAV / Alist**，填入完整地址与账号密码。例如 NAS 为 `192.168.1.100`、HTTPS 端口 `5006`、共享目录 `video`，地址可填写 `https://192.168.1.100:5006/video`（请以实际配置为准；使用 HTTPS 时证书需与域名匹配）。
3. **测试连接后保存。** 建议先试播一段 H.264/AAC MP4 确认通道畅通，再播放 4K HDR / MKV 影片。

---

## 连不上或看不到影片？快速排查

| 现象 | 优先检查项 |
| :--- | :--- |
| 连接超时 | iPhone 是否与 NAS 在同一 Wi-Fi；系统「设置 → DuoPlayer → 本地网络」权限是否已开启；SMB（445）或 WebDAV 端口是否正确。 |
| 提示证书错误（WebDAV HTTPS） | 核对访问域名与 SSL 证书是否匹配，或确认 iPhone 已信任该证书。 |
| 提示 401 / 403 或权限拒绝 | 核对观影账号密码，以及该账号对目标共享文件夹是否具备**读取**权限。 |
| 连接成功但列表为空 | 检查 SMB 共享名或 WebDAV URL 路径大小写与子目录层级，确认该目录下存在视频文件。 |
| 出门后连不上家里的 NAS | 局域网 IP 仅限家庭 Wi-Fi 或已连通 VPN（如 Tailscale / WireGuard）访问；外网直连请配置公网域名 + HTTPS（WebDAV / Jellyfin）。 |

[双引擎格式与字幕指南](MEDIA_COMPATIBILITY.md) · [Jellyfin / Emby 连接教程](MOVIEPILOT_JELLYFIN_SOP.md) · [返回社区首页](../README.md) · [反馈问题](https://github.com/P-bit-display/DuoPlayer-Community/issues/new?template=bug_report.md)

**English** — DuoPlayer connects to Synology, fnOS, UGREEN, and standard NAS devices via native **SMB2/3** on your local network (recommended, with automatic local `.nfo` / artwork / subtitle reading) or **WebDAV / Alist** for remote access. Grant a read-only viewing account and make sure Local Network permission is enabled in iOS Settings.
