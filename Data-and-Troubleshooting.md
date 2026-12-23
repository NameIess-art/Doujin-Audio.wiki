[首页](https://github.com/NameIess-art/Doujin-Audio/wiki/Home)　/　**备份、设置与排障**　 · 　[下载](https://github.com/NameIess-art/Doujin-Audio/releases/latest)

## 换设备前先选方式

| 目标 | 使用方式 | 生效时间 |
| --- | --- | --- |
| 同平台替换整库 | 导入兼容的 `.dabackup`，选完整恢复 | 下次冷启动 |
| 保留本机媒体库并补充记录 | 同平台选择「仅合并同步」 | 无需重启 |
| Android 与 Windows 互转 | 自动增量合并，跳过本地路径与目录授权 | 无需重启 |
| 多设备持续使用 | [局域网双向同步或 WebDAV](https://github.com/NameIess-art/Doujin-Audio/wiki/Remote-Libraries) | 连接或同步时 |

## 导出与恢复

1. 在「设置 → 数据与存储」导出备份，另行复制媒体目录。备份含媒体库索引、设置、历史、播放会话和标记，可能含未加密的 ASMR.ONE 凭据。**请勿把备份附在公开问题中。**
2. 在目标端先备份现有数据，再选择导入。应用检查文件完整性、来源平台和数据库版本。完整恢复只接受同平台、兼容格式且数据库版本不高于目标应用的备份。
3. 增量合并按 **RJ 号与作品内相对路径** 匹配进度和单曲收藏，并合并作品评价、状态、时长、时间轴标记和兴趣。可另选导入 ASMR.ONE 账号与可迁移设置。
4. 在目标设备添加媒体目录并检查一部作品的进度。Android 重新授予目录访问权。若选择完整恢复，请彻底退出后再启动，Windows 需从托盘退出。

完整恢复失败时会回滚。较新的本地收听时长、历史和兴趣偏好会保留。若只想找回某部作品，请先查看[收藏与历史](https://github.com/NameIess-art/Doujin-Audio/wiki/Collections-and-History)。

## 个性化与网络

- **网络服务** 测试 DLsite、ASMR 镜像和 Japanese ASMR 的连通性，选择镜像；支持系统/VPN、HTTP、SOCKS5（可选账户认证）与自定义 DNS。配置用于应用内网络请求，包括在线播放、下载、更新和翻译；新连接生效，当前任务继续。代理密码加密保存在本机，不随普通设置备份。
- 浅色、深色或跟随系统主题，支持纯黑主题与菜单栏毛玻璃效果，自选主题色、启动页面、转场速度、减少动画与封面解码质量；界面支持简体中文、英语和日语。
- Android 可调整耳机断开、短暂焦点丢失与通话结束后的行为，并选择独占焦点或与其他应用混音。

## 缓存与诊断

- Android 可按类别清理临时缓存。清理保留媒体源文件、手选封面、收藏、历史和播放状态。封面缓存可跨重启使用。
- Windows 在「数据与存储」显示作品所在盘的容量。手机专用的后台权限和缓存清理入口仅在 Android 提供。
- 遇到启动或播放错误，先记下平台、版本、复现步骤和提示，再导出诊断报告。提交前检查报告与截图中是否包含个人路径或账号信息。

## 常见问题

| 现象 | 处理方式 |
| --- | --- |
| Android 提示降级或更新失败 | 从 Release 下载与当前安装类型相同的 APK。若提示签名不匹配，先确认旧应用和 APK 的来源。卸载前先导出并保管兼容的备份。 |
| 新增文件未出现在本地作品库 | 刷新已添加的目录。若文件位于库外或下载目录，先手动添加该目录。Android 可在系统选择器重新授予媒体目录访问。 |
| Android 字幕能读但无法保存 | 重新授权字幕所在的整个目录，并确认文档提供方允许创建和重命名文件。保存失败时原字幕保留。 |
| Windows 关窗后仍有播放声音 | 主窗口关闭后应用驻留托盘。要结束进程，请用托盘菜单中的「退出」。 |
| 跨设备导入后需要重新添加媒体目录 | 跨平台合并跳过本地路径和目录授权。在目标设备添加相应目录，让本地作品按 RJ 编号和作品内相对路径匹配。 |
| 在线作品库或下载报错 | 在网络设置中测试相关服务的连通性。若问题持续，可附上应用版本、平台、复现步骤及应用导出的诊断报告。 |

[提交问题](https://github.com/NameIess-art/Doujin-Audio/issues) · [隐私说明](https://github.com/NameIess-art/Doujin-Audio/blob/main/PRIVACY.md) · [安全问题报告](https://github.com/NameIess-art/Doujin-Audio/blob/main/SECURITY.md)

---

[首页](https://github.com/NameIess-art/Doujin-Audio/wiki/Home)　 · 　[应用截图](https://github.com/NameIess-art/Doujin-Audio/wiki/Screenshots)
