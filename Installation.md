[首页](https://github.com/NameIess-art/Doujin-Audio/wiki/Home)　/　**安装与升级**　 · 　[下载](https://github.com/NameIess-art/Doujin-Audio/releases/latest)

## 选择安装包

Android 设备架构不确定时可选择 universal。Windows 支持 Windows 10/11 x64，运行依赖随包提供。每个安装包均附带同名 `.sha256` 校验文件。[下载最新版](https://github.com/NameIess-art/Doujin-Audio/releases/latest)

| 平台 | 安装包 | 适用设备 |
| --- | --- | --- |
| Android universal | `DoujinAudio-android-universal-<tag>.apk` | 包含 arm64-v8a、armeabi-v7a、x86_64，适合不确定架构的用户 |
| Android arm64-v8a | `DoujinAudio-android-arm64-<tag>.apk` | 大多数现代 64 位 Android 设备，体积更小 |
| Android armeabi-v7a | `DoujinAudio-android-armv7-<tag>.apk` | 旧款 32 位 ARM Android 设备 |
| Android x86_64 | `DoujinAudio-android-x64-<tag>.apk` | x86_64 平板、模拟器及兼容设备 |
| Windows x64 | `DoujinAudio-windows-x64-<tag>-setup.exe` | Windows 10/11，当前用户安装 |

手动覆盖更新 Android 时，请下载与已安装包相同的类型。分架构 APK 的版本号带有架构偏移，从分架构 APK 改装 universal 时，即使发布版本更新，系统也可能将其判为降级。

## 手动验证 SHA-256

从同一个 GitHub Release 下载安装包和与之同名的 `.sha256` 文件。将下面的路径替换为实际文件名，APK 也可用同样的命令在 Windows 上校验。

```powershell
$installer = '.\实际下载的安装包.exe'
$expected = ((Get-Content -LiteralPath "$installer.sha256" -Raw).Trim() -split '\s+')[0]
$actual = (Get-FileHash -LiteralPath $installer -Algorithm SHA256).Hash
$actual -eq $expected
```

输出 `True` 表示校验一致。若输出 `False`，请重新下载同一版本的两个文件并校验后再安装。

官方仅通过 GitHub Release 分发，不提供应用商店 AAB 或 iOS 版本。当前版本以 [`pubspec.yaml`](https://github.com/NameIess-art/Doujin-Audio/blob/main/pubspec.yaml) 为准。

## 升级前备份

> **0.40 数据迁移** 数据库从 30 升至 31。保留旧版导出的备份，避免回退时无法恢复。

当前 Android 应用 ID 为 `com.doujin.audio`，作为独立应用安装，不能覆盖更名前的版本，也不会继承其私有数据。`.dabackup` 完整恢复限同平台，Android 与 Windows 可增量合并。导入需要兼容的备份格式和数据库版本。更名前的数据和旧格式备份不自动迁移。

## 第一次使用

1. 安装对应平台的安装包。Android 如提示安装受限，请允许打开 APK 的浏览器或文件管理器安装未知应用；Windows 按安装向导完成当前用户安装。
2. 在“本地作品库”添加媒体目录、子文件夹或单个文件。Android 通过 SAF 系统选择器授权，Windows 选择本地文件夹。
3. 点击作品进入详情，点击音频或视频条目开始播放；也可在“在线作品库”浏览 ASMR.ONE 与 Japanese ASMR 资源，ASMR.ONE 账号同步功能需登录。

## 多选与退出

Android 可长按本地作品库或播放列表中的可选条目进入多选，也可左滑播放队列条目打开编辑操作。在线作品库可点开作品查看操作。

Windows 使用右键菜单，在本地／在线作品库或播放列表中右键选择“多选”，即可选中当前条目并继续选择其他条目。Windows 关闭主窗口后仍在托盘运行，结束播放并退出时请选择托盘“退出”。

## 应用内更新与隐私

下载更新时，点「后台下载」可收起进度窗口继续使用应用。请保持应用运行。校验失败时不会启动安装。

应用在启动时或设置页手动检查 GitHub Latest Release，按平台与 CPU 架构选择安装包，展示下载进度，并在 **SHA-256 校验通过后**启动 Android 系统安装器或 Windows 安装向导。Android 无法判断架构时选择 universal，Windows 选择 x64 安装包。Windows 安装向导在用户确认安装时请求退出播放器。

媒体库索引、设置和播放状态保存在设备本地。网络用于在线目录和元数据、GitHub 更新、按需下载本地语音识别和台本对齐模型、用户发起的翻译，以及用户配置的远程库和同步。语音识别及台本对齐在本机处理。Android 和 Windows 的局域网共享均默认关闭，局域网服务使用 HTTP。文件及悬浮窗权限在使用相应功能时申请。 [隐私说明](https://github.com/NameIess-art/Doujin-Audio/blob/main/PRIVACY.md)

## Android 权限

[查看权限用途、桌面小组件和息屏播放排障](https://github.com/NameIess-art/Doujin-Audio/wiki/Android)

---

[首页](https://github.com/NameIess-art/Doujin-Audio/wiki/Home)　 · 　[本地与在线作品库](https://github.com/NameIess-art/Doujin-Audio/wiki/Media-Library)
