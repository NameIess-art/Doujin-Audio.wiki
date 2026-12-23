[首页](https://github.com/NameIess-art/Doujin-Audio/wiki/Home)　/　**Android 后台与小组件**　 · 　[下载](https://github.com/NameIess-art/Doujin-Audio/releases/latest)

## 把播放控件放到桌面

1. 长按系统桌面空白处，打开小组件列表，找到 Doujin Audio。
2. 从「播放控制」选择 **标准、迷你或方形**，拖到桌面。不同启动器的小组件入口可能不同。
3. 开始播放后，使用上一曲、播放或暂停、下一曲。点卡片背景进入播放详情。没有可控制的会话时，播放按钮会隐藏。

## 息屏播放与耳机

| 目标 | 操作 |
| --- | --- |
| 避免外放 | 在「设置 → 播放」开启「仅耳机播放」。无法开始时，确认已连接耳机并选为音频输出。 |
| 处理蓝牙断开或来电 | 在「音频与恢复」分别设置设备断开、短暂丢失焦点和通话结束后的行为。可按需选择与其他应用混音。 |
| 隐藏系统媒体信息 | 开启「隐私播放模式」隐藏系统媒体控件中的标题、字幕和封面。进度记忆由「记忆播放进度」单独控制。 |
| 息屏一段时间后停止 | 在「权限与后台」检查后台运行、电池优化和厂商的睡眠待机限制。前台服务无法绕过系统限制。 |
| 到点没有恢复 | 核对倒计时、恢复时刻、精确闹钟权限和后台限制。设备重启后应用会尝试恢复待处理任务。 |

## 睡眠模式

先播放一段音频，再到播放列表点月亮按钮。没有正在播放的音频会话时，按钮不可用。也可在 **设置 → 播放 → 睡眠模式** 选择播放开始 5 分钟后，或倒计时开始 5 分钟后自动进入。

自动进入时，应用须在前台并且仍有音频在播放。选择倒计时触发时，计时也必须仍在进行。

双击黑色界面暂停或继续，长按 2 秒后确认退出。退出保留播放和定时设置。需要在指定时间停止声音时，另设[睡眠倒计时](https://github.com/NameIess-art/Doujin-Audio/wiki/Playback-and-Subtitles)。

## 权限按需开启

需要通知栏控制时，请到「设置 → 更新与权限 → 权限与后台」检查通知栏权限。通过系统文件选择器授权媒体目录时，无需开放全部文件访问。要编辑字幕，建议授权整个目录。

| 权限 | 用途 |
| --- | --- |
| `READ_MEDIA_AUDIO` / `READ_EXTERNAL_STORAGE` | 直接文件系统扫描与传统文件选择 |
| `MANAGE_EXTERNAL_STORAGE` | 可选的完整存储访问，使用 SAF 时无需此权限 |
| `FOREGROUND_SERVICE_MEDIA_PLAYBACK` / `WAKE_LOCK` | 后台与息屏播放 |
| `SYSTEM_ALERT_WINDOW` | 系统悬浮字幕 |
| `SCHEDULE_EXACT_ALARM` / `RECEIVE_BOOT_COMPLETED` | 精确定时与重启后任务恢复 |
| `REQUEST_INSTALL_PACKAGES` | 下载更新后调用系统安装器 |
| `INTERNET` | 在线资源、元数据查询与更新 |
| `POST_NOTIFICATIONS` | Android 13 及以上的通知授权，按系统提示设置 |

---

[首页](https://github.com/NameIess-art/Doujin-Audio/wiki/Home)　 · 　[Windows 悬浮窗与快捷键](https://github.com/NameIess-art/Doujin-Audio/wiki/Windows)
