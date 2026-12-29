# 把家里的 Jellyfin / Emby 片库接到 DuoPlayer

如果手机浏览器已经能打开家里的 Jellyfin 或 Emby，直接从第 2 步开始即可。

1. **先确认片库可用。** 手机连接家庭 Wi-Fi，用浏览器打开自己的 Jellyfin / Emby 地址并登录观影账号，确认可以看到媒体库。
2. **在 DuoPlayer 添加服务器。** 进入「资源库 → 添加媒体源」，选择 **Jellyfin / Emby 影音服务器**。填入服务器地址（支持同时配置**局域网地址 + 外网远程地址**，App 会以 2 秒并发竞速自动走最快线路）、账号与密码，点「测试连接」后保存。
   - 💡 **超大片库提示**：若服务器拥有数千上万部影片，可开启 **Direct Mode（大库直连模式）**，按需浏览与远端搜索，无需全量拉取本地缓存。
3. **开始观影与连看。** 首页已自动区分**电影**与**电视节目**；播放剧集时支持真实 **`MediaSegments` 自动跳过片头/片尾**、**下一集提前 60 秒无缝预加载**，并可双向同步进度到 Jellyfin / Emby 与 Trakt.tv / iCloud。
4. **出差或飞行模式离线看。** 在影片详情页点击下载，完成后可在「资源库 → 本地媒体库」以 2:3 海报墙离线观影；建议出发前切换飞行模式试播一次确认字幕正常。

<div align="center">
  <img src="assets/v21-unfolded-home.jpg" width="520" alt="连接 Jellyfin 媒体源后的 DuoPlayer 大屏首页" />
</div>

---

### 如果你已经在用 MoviePilot / TMM / Kodi 整理媒体库

保留现有的整理流程即可：
- **通过 Jellyfin / Emby 连接**：新增影片后先在服务端扫描入库，再在 DuoPlayer 下拉刷新。
- **通过 SMB2/3 或 WebDAV 直连**：DuoPlayer 的三层刮削会**优先读取同目录 `.nfo`、`poster.jpg`、`fanart.jpg` 与外挂字幕**（零网络开销），缺失部分再通过内置免 Key 代理或 iTunes / TVMaze 自动补全；识别不准的影片可在「资源库 → 待识别媒体」一键手动匹配，单集修正后整季自动联动。

### 如果你用的是群晖 / 飞牛 fnOS / 绿联 NAS

局域网内强烈推荐直接使用原生 **SMB2/3**（免装 WebDAV 套件、直读同目录 NFO 与外挂字幕），远程访问则可使用 WebDAV。详见：[群晖 / NAS（SMB & WebDAV）连接教程](synology-webdav-iphone.md)。

[在 App Store 下载 DuoPlayer](https://apps.apple.com/us/app/duoplayer-video-player/id6830926628?l=zh-Hans-CN) · [连接失败时逐步排查](SUPPORT.md) · [分享你的搭建经验](https://github.com/P-bit-display/DuoPlayer-Community/issues/3)
