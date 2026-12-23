[首页](https://github.com/NameIess-art/Doujin-Audio/wiki/Home)　/　**开发与发布**　 · 　[下载](https://github.com/NameIess-art/Doujin-Audio/releases/latest)

## 代码结构

共享界面和业务逻辑使用 Flutter，Android 播放核心为 Media3 / ExoPlayer，Windows 为 media_kit / libmpv。代码按职责组织。

| 路径 | 职责 |
| --- | --- |
| `lib/app/` | 启动、依赖组装、路由、全局状态、主题与语言 |
| `lib/core/` | 持久化、平台网关、共享媒体模型与通用组件 |
| `lib/features/` | 作品库、播放器、在线作品、收藏夹、设置与数据维护，按 `domain` / `application` / `presentation` 分层 |
| `android/` | 播放服务、Channel、扫描、存储、元数据、字幕与更新 |
| `windows/runner/desktop/` | 窗口、托盘、系统媒体控制、悬浮字幕与定时任务 |
| `test/`、`integration_test/` | 单元、Widget 与平台集成测试 |
| `tool/` | 校验、依赖准备、构建与安装包脚本 |

## 本地验证

```powershell
flutter pub get
flutter analyze
flutter test --no-pub --coverage --concurrency=1
dart run tool/verify_coverage.dart
$tag = dart tool/verify_release.dart --print-tag
dart run tool/verify_release.dart --tag $tag
```

## Android Release 构建

配置 `android/key.properties` 与对应 keystore 后构建。缺少正式签名信息时会终止，不回退至 debug 签名。

```powershell
flutter build apk --release --obfuscate --split-debug-info=build/app/outputs/symbols
flutter build apk --release --split-per-abi --target-platform android-arm,android-arm64,android-x64 --obfuscate --split-debug-info=build/app/outputs/symbols
```

## Windows 构建

安装 Flutter 3.41.6、Visual Studio 的“使用 C++ 的桌面开发”组件和 Windows SDK，然后运行：

```bat
tool\build_windows.bat
```

统一脚本支持从任意工作目录调用，下载并校验固定版本的媒体工具和 Inno Setup，构建 Release 后在 `dist/windows/` 输出安装包与 `.sha256`。安装包包含所需 DLL、Flutter 资源和媒体工具，不能只复制主 EXE；默认未进行 Windows 代码签名。

直接运行 `flutter run -d windows` 前，先执行 `tool\build_windows.bat -PrepareOnly` 准备媒体工具。`-SkipBuild` 仅复用已构建的 Release，不替代构建验证。Debug 与安装版分别保持单实例，调试定时任务也相互隔离。

## GitHub Release

[GitHub Actions](https://github.com/NameIess-art/Doujin-Audio/blob/main/.github/workflows/flutter.yml) 负责静态分析、全量 Flutter 测试、Android JVM 测试、双端验证构建和正式打包。正式 Release 包含 Android universal、arm64、armv7、x64 APK 与 Windows x64 安装包，每个资产附带同名 `.sha256`。

## 按事件核对 CI

| 触发方式 | 重点检查 |
| --- | --- |
| 主分支 | Flutter 分析与覆盖率、Android JVM 测试、Lint 与 Debug 构建、Windows 定向测试、集成验证与打包 |
| Pull Request | 增加模拟器应用冒烟测试。先构建测试 APK，再由 `flutter drive` 在模拟器上运行。 |
| 版本标签 | 增加 Android 原生冒烟测试、正式签名、ABI 与校验和验证，汇总双端资产后发布。 |

### 本地平台检查

在仓库根目录执行。Android 命令需要 JDK 和 Android SDK，Windows 命令需要上文的桌面工具链。

```powershell
Push-Location android
.\gradlew.bat testDebugUnitTest :app:lintDebug
Pop-Location
.\tool\build_windows.bat -PrepareOnly
flutter test -d windows --dart-define=WINDOWS_TEST_NULL_AUDIO=true integration_test/windows_platform_test.dart
```

此 Windows 基线跳过硬件渲染验证。涉及硬件视频路径时，在有可用音频设备和硬件渲染环境的 Windows 机器上去掉该参数单独验证。

### 发布前后

1. 核对 `pubspec.yaml`、版本标签、README 和[更新说明](https://github.com/NameIess-art/Doujin-Audio/blob/main/release_notes.md)。发布前确认目标提交已进入 `main`，并且该 SHA 的主分支流水线全部成功。
2. 标签工作流验证 APK 签名和架构、Windows 安装包，以及每个安装文件的同名 `.sha256`。
3. 所有必需检查通过后，工作流创建草稿并复核资产，再公开发布。到 [Releases](https://github.com/NameIess-art/Doujin-Audio/releases) 核对四个 APK、一个安装程序和五份校验文件。

---

[首页](https://github.com/NameIess-art/Doujin-Audio/wiki/Home) · [GitHub Actions](https://github.com/NameIess-art/Doujin-Audio/actions/workflows/flutter.yml)
