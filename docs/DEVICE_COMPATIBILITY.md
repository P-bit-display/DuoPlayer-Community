# 设备兼容与折叠屏全形态布局

安装前请在目标设备打开 [DuoPlayer 的 App Store 页面](https://apps.apple.com/us/app/duoplayer-video-player/id6830926628?l=zh-Hans-CN)，查看「兼容性」一栏确认当前版本支持的系统与机型。DuoPlayer 原生支持 **iPhone**、**iPhone Duo 折叠屏**、**iPad** 及 **Apple Silicon Mac**。

## 折叠屏与直板机多形态体验

| 使用形态 | 交互与视觉体验 |
| :--- | :--- |
| **直板 iPhone / 折叠外屏** | 统一 4-Tab 极简导航、Editorial 暖纸浅色（默认）或影院纯黑暗色主题；竖屏/横屏影院支持双语双字幕、纤细进度条、自定义快进步长（`5/10/15/30s`）与长按倍速（`1.5x–3.0x`）。 |
| **iPhone Duo 90° Tabletop 桌面悬停** | 上半屏 OLED `0 nits` 纯黑沉浸播放，下半屏独立 OLED 极简触控台（时间轴、快退/快进、音轨/字幕、独立调光），折合切换采用统一视频视图身份与迟滞防抖，**播放零中断、零重载**。 |
| **iPhone Duo 180° 完全展开** | 首页自动呈现 16:9 Cinema Spotlight 焦点海报与高密度海报墙；详情页呈 50:50 双页场刊布局；播放时打开字幕/音轨设置会从右侧滑出 **360pt 非遮挡玻璃侧栏**，不盖住电影画面。 |
| **全向横屏与系统画中画（PiP）** | 边缘手势分区调节亮度与音量；支持 `AVPlayer` 与 `libmpv`（MKV/ASS）**全格式系统画中画**；`libmpv` 投屏 AirPlay 时可自动切换 HLS 接力。 |

如果某个姿态下的布局与预期不同，请在 [问题反馈](https://github.com/P-bit-display/DuoPlayer-Community/issues/new?template=bug_report.md) 中注明机型、iOS 版本、App 版本、屏幕方向以及折叠/旋转前后的表现。

---

## 界面截图（v2.1 · 2026 年 12 月实景验证）

| 形态 / 页面 | 实机截图 |
| :--- | :---: |
| **iPhone Duo 180° 展开大屏首页**（16:9 焦点海报 + 电影/剧集分区） | <img src="assets/v21-unfolded-home.jpg" width="440" alt="iPhone Duo 180° 展开大屏首页" /> |
| **iPhone Duo 90° Tabletop 桌面悬停影院**（上屏播片 + 下屏 OLED 触控台） | <img src="assets/v21-tabletop-cinema.jpg" width="440" alt="iPhone Duo 90° Tabletop 桌面悬停影院" /> |
| **iPhone Duo 180° 双页场刊详情**（50:50 铰链对齐画册布局） | <img src="assets/v21-unfolded-playbill.jpg" width="440" alt="iPhone Duo 180° 双页场刊" /> |
| **全向横屏沉浸影院**（双核解码 + 边缘手势隔离） | <img src="assets/v21-landscape-cinema.jpg" width="440" alt="全向横屏沉浸影院" /> |
| **折叠外屏 / 紧凑首页**（Editorial 暖纸浅色主题） | <img src="assets/v21-folded-home.jpg" width="320" alt="折叠外屏紧凑首页" /> |
| **影片详情页**（全幅背景海报 + 四图标操作栏 + 选集网格） | <img src="assets/v21-item-detail.jpg" width="320" alt="影片详情页" /> |
| **直板 iPhone（iPhone 17）首页**（Liquid Glass 底栏） | <img src="assets/v21-iphone-home.jpg" width="320" alt="直板 iPhone 首页" /> |
| **直板 iPhone 双语双字幕播放**（内封/外挂双字幕 + 单行胶囊栏） | <img src="assets/v21-dual-subs-player.jpg" width="320" alt="直板 iPhone 双语双字幕播放" /> |

[返回社区首页](../README.md) · [格式、字幕与 HDR 兼容指南](MEDIA_COMPATIBILITY.md) · [连接排障](SUPPORT.md)
