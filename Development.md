## 开发与发布

共享界面和业务逻辑使用 Flutter，Android 播放核心为 Media3 / ExoPlayer，Windows 为 media_kit / libmpv。代码按职责组织：

| 路径 | 职责 |
| --- | --- |
| `lib/app/` | 启动、依赖组装、路由、全局状态、主题与语言 |
| `lib/core/` | 持久化、平台网关、共享媒体模型与通用组件 |
| `lib/features/` | Library、Player、ASMR、Settings 与 Data Support，按 `domain` / `application` / `presentation` 分层 |
| `android/` | 播放服务、Channel、扫描、存储、元数据、字幕与更新 |
| `windows/runner/desktop/` | 窗口、托盘、系统媒体控制、悬浮字幕与定时任务 |
| `test/`、`integration_test/` | 单元、Widget 与平台集成测试 |
| `tool/` | 校验、依赖准备、构建与安装包脚本 |

### 本地验证

```powershell
flutter pub get
flutter analyze
flutter test
$tag = dart tool/verify_release.dart --print-tag
dart run tool/verify_release.dart --tag $tag
```

### Android Release 构建

配置 `android/key.properties` 与对应 keystore 后构建。缺少正式签名信息时会终止，不回退至 debug 签名。

```powershell
flutter build apk --release --obfuscate --split-debug-info=build/app/outputs/symbols
flutter build apk --release --split-per-abi --target-platform android-arm,android-arm64,android-x64 --obfuscate --split-debug-info=build/app/outputs/symbols
```

### Windows 构建

安装 Flutter 3.41.6、Visual Studio 的“使用 C++ 的桌面开发”组件和 Windows SDK，然后运行：

```bat
tool\build_windows.bat
```

统一脚本支持从任意工作目录调用，下载并校验固定版本的媒体工具和 Inno Setup，构建 Release 后在 `dist/windows/` 输出安装包与 `.sha256`。安装包包含所需 DLL、Flutter 资源和媒体工具，不能只复制主 EXE；默认未进行 Windows 代码签名。

直接运行 `flutter run -d windows` 前，先执行 `tool\build_windows.bat -PrepareOnly` 准备媒体工具。`-SkipBuild` 仅复用已构建的 Release，不替代构建验证。Debug 与安装版分别保持单实例，调试定时任务也相互隔离。

### GitHub Release

[GitHub Actions](https://github.com/NameIess-art/Doujin-Audio/blob/main/.github/workflows/flutter.yml) 负责静态分析、全量 Flutter 测试、Android JVM 测试、双端验证构建和正式打包。正式 Release 包含 Android universal、arm64、armv7、x64 APK 与 Windows x64 安装包，每个资产附带同名 `.sha256`。

Flutter 检查、Android 验证与 Windows 打包并行执行；Android 基础验证完成后，模拟器测试与正式 APK 构建并行，共用本次流水线已编译并校验的字幕原生库。Gradle 依赖和 Windows 工具下载也会缓存。正式发布仍等待所有必需检查通过，再统一发布双端资产。

创建 tag 前，确认版本与 `pubspec.yaml` 一致，并等待对应提交的主分支 CI 全部成功：

```powershell
$tag = dart tool/verify_release.dart --print-tag
dart run tool/verify_release.dart --tag $tag
git push origin main
# 等待该提交的主分支 CI 全部成功后，再创建并推送 tag。
git tag $tag
git push origin $tag
```

Tag 流水线使用正式签名密钥构建 Android 资产，验证签名、ABI 和校验和，生成 Windows 安装包；全部构建成功后创建 Draft Release，流水线校验上传的资产清单后自动公开发布。当前版本说明见 [更新记录](https://github.com/NameIess-art/Doujin-Audio/blob/main/release_notes.md)，历史版本见 [GitHub Releases](https://github.com/NameIess-art/Doujin-Audio/releases)。
