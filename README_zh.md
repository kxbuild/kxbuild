<div align="center">

<img src="images/kxbuild-icon.svg" width="96" alt="kxapp" />

# kxapp

[English](README.md) · **简体中文**

**在 Windows、Linux、macOS 上开发 iOS App，用 Swift、Flutter、React Native 等你熟悉的技术**

编写、构建、真机调试到上架 App Store，在 VS Code、命令行或 AI 编程助手里完成。<br/>
支持 Swift、Objective-C、Flutter、React Native、Expo、uni-app、Kotlin Multiplatform、.NET MAUI、Unity、Godot、Cocos、Cordova 工程。<br/>
现有 .xcodeproj / .xcworkspace / Package.swift 无需改动直接构建，兼容 xcodebuild 命令行语法。

<br/>

![Windows](https://img.shields.io/badge/Windows_10_/_11-0078D4?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA4OCA4OCI+PHBhdGggZmlsbD0iI2ZmZiIgZD0iTTAgMTIuNCAzNS43IDcuNXYzNC41SDB6TTQwIDYuOSA4Ny4zIDB2NDEuOEg0MHpNMCA0NS43aDM1Ljd2MzQuNkwwIDc1LjN6TTQwIDQ1LjdoNDcuM1Y4OEw0MCA4MS4zeiIvPjwvc3ZnPgo=)
![Linux](https://img.shields.io/badge/Linux_/_WSL-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![macOS](https://img.shields.io/badge/macOS-000000?style=for-the-badge&logo=apple&logoColor=white)

[安装](#-安装) · [工程类型](#-支持的工程类型) · [VS Code 插件](#-vs-code-插件) · [问题反馈](../../issues)

</div>

## ✨ 亮点

| | |
|---|---|
| 🖥️ **跨平台** | 在 Windows、Linux、macOS 上原生构建 |
| 📂 **工程零改动** | 按 Xcode 的规则读取编译设置、Scheme、Target 依赖和编译参数 |
| 🔧 **兼容 xcodebuild** | 自带同名的 `xcodebuild`、`xcrun`、`codesign`，各框架的构建脚本无需修改 |
| 🔏 **内置签名** | 把 .p12 和 .mobileprovision 放进 `keychain` 文件夹，每次构建自动签名 |
| 📦 **一条命令出 .ipa** | Release 构建直接生成可上传 App Store 的 .ipa，包含 SwiftSupport |
| 📱 **装到真机** | 加 `--install` 一步完成构建、签名并安装到 USB 连接的 iPhone |
| 🤖 **适合脚本和 CI** | `--json` 每行输出一个 JSON 事件，退出码遵循 0 成功、非 0 失败 |
| ✍️ **任意编辑器** | 在终端、CI 流水线或任何你习惯的编辑器里使用，工程里不需要额外配置 |

## 🧱 支持的工程类型

每篇文档介绍如何用 `kxapp` 命令行准备并构建该类工程。

| 工程类型 | 文档 |
|---|---|
| <img src="https://cdn.simpleicons.org/swift/F05138" width="18" /> **Swift / SwiftUI / UIKit** 与 **Swift Package** | [doc/zh/swift.md](doc/zh/swift.md) |
| <img src="https://cdn.simpleicons.org/apple/438EFF" width="18" /> **Objective-C**（含 Objective-C / Swift 混编） | [doc/zh/objective-c.md](doc/zh/objective-c.md) |
| <img src="https://cdn.simpleicons.org/cocoapods/EE3322" width="18" /> **CocoaPods** | [doc/zh/cocoapods.md](doc/zh/cocoapods.md) |
| <img src="https://cdn.simpleicons.org/flutter/02569B" width="18" /> **Flutter** | [doc/zh/flutter.md](doc/zh/flutter.md) |
| <img src="https://cdn.simpleicons.org/react/61DAFB" width="18" /> **React Native** | [doc/zh/react-native.md](doc/zh/react-native.md) |
| <img src="https://cdn.simpleicons.org/expo/000020" width="18" /> **Expo** | [doc/zh/expo.md](doc/zh/expo.md) |
| 🟢 **uni-app（HBuilderX）** | [doc/zh/uni-app.md](doc/zh/uni-app.md) |
| <img src="https://cdn.simpleicons.org/kotlin/7F52FF" width="18" /> **Kotlin Multiplatform / Compose** | [doc/zh/kotlin-multiplatform.md](doc/zh/kotlin-multiplatform.md) |
| <img src="https://cdn.simpleicons.org/dotnet/512BD4" width="18" /> **.NET MAUI / .NET for iOS**（Windows） | [doc/zh/dotnet-maui.md](doc/zh/dotnet-maui.md) |
| <img src="https://cdn.simpleicons.org/unity/000000" width="18" /> **Unity**（导出的 Xcode 工程） | [doc/zh/unity.md](doc/zh/unity.md) |
| <img src="https://cdn.simpleicons.org/godotengine/478CBF" width="18" /> **Godot**（导出的 Xcode 工程） | [doc/zh/godot.md](doc/zh/godot.md) |
| <img src="https://cdn.simpleicons.org/cocos/55C2E1" width="18" /> **Cocos Creator / cocos2d-x** | [doc/zh/cocos2d-x.md](doc/zh/cocos2d-x.md) |
| 🔌 **开发服务器走 USB**（Metro、livereload，任何框架） | [doc/zh/dev-server.md](doc/zh/dev-server.md) |
| <img src="https://cdn.simpleicons.org/apachecordova/35434F" width="18" /> **Cordova** | [doc/zh/cordova.md](doc/zh/cordova.md) |

以上工程中的 C / C++ 源码随工程一起编译。

## 🧩 VS Code 插件

**KXApp** 插件把同样的构建能力带进 VS Code：按 F5 就能构建、签名、装到 iPhone，并停在你设的断点上。插件还提供不用先编译的代码补全，Info.plist、String Catalog、资源目录和工程设置的可视化编辑，以及 React Native 热更新。Windows、Linux、macOS 都能用。

![按 F5：应用在 iPhone 上启动，点一下就停在 VS Code 的断点上](images/vscode/hero.gif)

安装方式任选其一：

- **VS Code**：把 `vscode:extension/kxbuild.kxbuild` 粘贴到浏览器地址栏，会直接在 VS Code 中打开插件页；也可以在扩展视图（`Ctrl+Shift+X`）搜索 **KXApp**，点击“安装”。
- **Cursor、Windsurf、VSCodium 等使用 Open VSX 的编辑器**：从 [open-vsx.org/extension/kxapp/kxapp](https://open-vsx.org/extension/kxapp/kxapp) 安装，或在编辑器的扩展视图搜索 **KXApp**。

功能介绍、截图、命令行用法和 AI 提示词见 [doc/zh/vscode.md](doc/zh/vscode.md)。

## 🤖 AI 编码代理

Claude Code、GitHub Copilot、Cursor、Codex、Windsurf 都能构建应用、装到你的 iPhone 上运行、读日志、截图、逐屏点按、用断点调试，还能上架到 App Store Connect：`kxapp mcp` 和 `kxdevice mcp` 是 MCP 服务器，每条命令都有 `--json`，新建的项目自带 `AGENTS.md`，`kxstore skill --install user` 把上架命令（上传、元数据、截图、提审、TestFlight）教给代理。各代理的接入方法见 [doc/zh/ai-agents.md](doc/zh/ai-agents.md)。

## 📥 安装

1. **准备 iOS SDK 和 Swift。** 按[安装页](https://www.kxapp.com/zh/install.html)的“准备工作”下载 iOS SDK，并安装 Swift。
2. **复制安装命令。** 登录[安装页](https://www.kxapp.com/zh/install.html)（没有账号可以免费注册），复制对应系统的命令，在终端执行，再根据提示操作。

命令的格式如下，`YOUR_INSTALL_CODE` 的位置是你的安装码，登录后安装页会自动填好。安装码有有效期，过期了就回安装页重新复制。

**Linux / macOS / WSL**

```shell
curl -fsSL 'https://www.kxapp.com/install.sh?code=YOUR_INSTALL_CODE' | bash
```

**Windows（PowerShell）**

```powershell
irm 'https://www.kxapp.com/install.ps1?code=YOUR_INSTALL_CODE' | iex
```

- 默认安装到 `~/kxapp`（Windows 为 `%USERPROFILE%\kxapp`），安装时会先询问，可输入其他绝对路径。安装脚本会设置 `KXAPP_HOME` 并把其中的 `bin` 加入 `PATH`。
- Windows 上推荐在 WSL（Ubuntu）里安装。直接装在 Windows 上需要额外安装 Visual Studio C++ 生成工具（占用 10–20 GB），且 Windows 默认 260 字符的路径长度限制可能导致层级很深的工程编译失败。

装完后**新开一个终端**检查环境，全部检查通过即可开始使用。

```shell
kxapp doctor
```

以后升级再执行一次 `kxapp doctor`，它会安装最新版 kxapp，再更新 SDK 和各组件。

## ⌨️ 快速开始

**1. 创建工程**（已有工程可跳过）

```shell
kxapp project create -t app-swiftui -n MyApp -b com.example.myapp -o D:\projects
```

`kxapp project templates` 列出全部模板：SwiftUI、UIKit、Objective-C、CocoaPods、Flutter、React Native、Expo、Framework 和静态库。

**2. 配置签名**

把 .p12 证书和 .mobileprovision 描述文件放到工程根目录的 `keychain` 文件夹，并写好 `password.properties`。详见[签名](#-签名)。

**3. 构建并安装到 iPhone**

用 USB 连接 iPhone，点「信任此电脑」，并打开开发者模式（设置 → 隐私与安全性 → 开发者模式），然后执行：

```shell
kxapp build D:\projects\MyApp\MyApp.xcodeproj --install
```

**4. 构建 App Store .ipa**

把 Apple Distribution 证书（.p12）和这个应用的 App Store 描述文件放到工程的 `keychain` 文件夹，然后：

```shell
kxapp build D:\projects\MyApp\MyApp.xcodeproj -c Release --export app-store
```

安装包生成在工程目录下的 `build\MyApp.ipa`。用 kxstore（`kxstore build upload build\MyApp.ipa`）上传到 App Store Connect，TestFlight 和审核流程照常进行。

## 🛠️ kxapp 命令

| 命令 | 作用 |
|---|---|
| `kxapp doctor [工程]` | 升级 kxapp 及其组件，然后检查并修复构建环境。带工程路径时还会准备该工程（Flutter、React Native、Expo、Kotlin Multiplatform、Cocos Creator、cocos2d-x 首次构建前必须执行） |
| `kxapp build <工程>` | 编译、链接、签名并打包 .xcodeproj、.xcworkspace 或含 Package.swift 的目录，可选安装到设备 |
| `kxapp run <工程>` | 构建应用，装到已连接的 iPhone 上并启动，可选收集应用日志、截图和视图层级 |
| `kxapp test <工程>` | 构建 Scheme 的测试并在已连接的 iOS 17+ 设备上运行（XCTest 与 Swift Testing） |
| `kxapp project resolve <工程>` | 解析 Swift Package 依赖 |
| `kxapp project …` | 查看、创建、编辑、转换 Xcode 工程：`info`、`templates`、`create`、`settings`、`add-setting`、`add-package`、`add-target`、`add-folder`、`add-resource`、`localization`、`spm2app`、`to-spm` |
| `kxapp license …` | 查看授权状态、申请试用或激活这台电脑：`status`、`trial`、`activate`、`refresh`、`deactivate` |
| `kxapp mcp` | 给 AI 编码代理用的 MCP 服务器，见 [doc/zh/ai-agents.md](doc/zh/ai-agents.md) |
| `kxapp version` | 显示版本信息 |
| `kxstore …` | 命令行上架 App Store Connect：`login` 用 API 密钥登录，`cert` / `profile` / `device` / `bundle` 签名资源，`build upload` 上传 ipa，`metadata`、`screenshot`、`review submit`、`testflight`、`iap`、`pricing`，或者一条 `kxstore release` 跑完整个流程；见 [doc/zh/ai-agents.md](doc/zh/ai-agents.md#5-用-kxstore-上架-app-store) |

每个命令都支持 `--help`，可查看完整参数。

### `kxapp build` 参数

```text
kxapp build <project.xcodeproj|project.xcworkspace|package dir> [flags]
```

| 参数 | 说明 |
|---|---|
| `-s, --scheme NAME` / `-t, --target NAME` | 要构建的 Scheme 或 Target，都不指定时构建默认 Scheme |
| `-c, --config NAME` | 构建配置，默认取 Scheme 的配置，否则为 Debug |
| `--sdk NAME`、`--arch ARCH`、`--toolchain NAME` | SDK（`iphoneos`、`iphonesimulator`、`macosx`）、架构和工具链 |
| `-D, --setting KEY=VALUE` | 覆盖编译设置，可重复，优先级与 xcodebuild 的 `KEY=VALUE` 相同 |
| `--xcconfig PATH` | 应用一个 .xcconfig 文件，同 xcodebuild `-xcconfig` |
| `-o, --ipa PATH` / `--no-ipa` | 指定 .ipa 输出路径，或不打包 |
| `--export app-store` | 用 `keychain` 里的 Apple Distribution 证书和 App Store 描述文件签名，生成可上传 App Store Connect 的 .ipa（也可以是 `ad-hoc`、`enterprise`、`development`） |
| `-i, --install` | 构建成功后把签好名的 App 安装到已连接的 iPhone |
| `--derivedDataDir DIR`、`--clean` | 构建输出根目录（默认 `~/DerivedData`），以及构建前清空它 |
| `--ignoreDependence` | 只构建指定的 Target，跳过其依赖 |
| `-j, --jobs N`、`--explain`、`--timing`、`-v, --verbose`、`--no-cache` | 并行度与诊断 |
| `--emit-commands-only` | 只生成供编辑器代码补全用的 `compile_commands.json`，不编译 |
| `--skip-package-updates`、`--only-use-versions-from-resolved-file`、`--disable-package-repository-cache`、`--package-cache-path DIR` | Swift Package 解析选项，与 xcodebuild 同义选项一致 |

### 构建产物

| 产物 | 位置 |
|---|---|
| .app 与中间文件 | `~/DerivedData/<Name>-<hash>/`（可用 `--derivedDataDir` 修改） |
| .ipa | Release 为 `<工程目录>/build/<App>.ipa`，其他配置为 `<App>-<Config>.ipa` |

### 常用命令

| 目标 | 命令 |
|---|---|
| Debug 构建并装到 iPhone | `kxapp build .\MyApp.xcodeproj --install` |
| 生成上架用的 Release .ipa | `kxapp build .\MyApp.xcodeproj -c Release --export app-store` |
| 命令行指定发布证书 | `kxapp build .\MyApp.xcodeproj -c Release -D CODE_SIGN_IDENTITY="Apple Distribution"` |
| 本次构建指定版本号和 Build 号 | `kxapp build .\MyApp.xcodeproj -D MARKETING_VERSION=1.2.0 -D CURRENT_PROJECT_VERSION=45` |
| 只检查能否编译，不签名 | `kxapp build .\MyApp.xcodeproj -D CODE_SIGNING_ALLOWED=NO` |
| 用模拟器 SDK 检查编译 | `kxapp build .\MyApp.xcodeproj --sdk iphonesimulator -D CODE_SIGNING_ALLOWED=NO` |
| 只构建某个库 Target | `kxapp build .\MyApp.xcodeproj -t MyKit --ignoreDependence` |
| 重置 Swift Package 缓存 | `kxapp project resolve .\MyApp.xcworkspace --force` |
| 列出 Scheme、Target 和 Bundle ID | `kxapp project info .\MyApp.xcodeproj` |

### `kxapp run` 参数

`kxapp run` 的构建参数与 `kxapp build` 相同（`-s`、`-c`、`-D`、`--clean`、`-j`、`--explain`、`--no-cache` 和 Swift Package 参数），另外还有：

| 参数 | 说明 |
|---|---|
| `--udid UDID`、`--connection-type USB\|Network` | 在哪台设备上运行、怎么连接。默认第一台已连接的设备，优先 USB |
| `--no-build` / `--no-install` | 安装并启动上次构建的应用 / 直接启动设备上已有的应用 |
| `--kill-existing`、`--args "…"`、`--launch-timeout D` | 先结束正在运行的应用、传启动参数、等待应用启动的时间（默认 60s） |
| `--wait-logs D`、`--log-file FILE` | 启动后收集这么长时间的应用日志（os_log、Logger、NSLog），可写进每行一条 JSON 的文件 |
| `--screenshot FILE`、`--view-hierarchy FILE` | 启动后截图保存为 PNG，视图层级保存为 JSON |

### `kxapp test` 参数

`kxapp test` 在已连接的 iOS 17 及以上设备上运行，构建参数与 `kxapp build` 相同，同样支持上面的 `--udid` 和 `--connection-type`，另外还有：

| 参数 | 说明 |
|---|---|
| `--test-plan NAME` / `--test-target NAME` | 使用 scheme 中的这个测试计划 / 运行这些测试 target，代替 scheme 的测试动作 |
| `--only-testing T[/C[/m]]`、`--skip-testing T[/C[/m]]` | 只运行 / 跳过这些测试，可重复，同 xcodebuild |
| `--build-only` / `--xctestrun FILE` | 只构建并生成 .xctestrun，不运行 / 不构建，直接运行 .xctestrun |

## 🔁 脚本与 CI

所有命令成功时退出码为 0，失败时为非 0。典型的 CI 发布构建命令：

```shell
kxapp build MyApp.xcworkspace -s MyApp -c Release --export app-store --clean --derivedDataDir ./out --skip-package-updates --ipa ./out/MyApp.ipa --json
```

加 `--json` 后，stdout 每行是一个 JSON 事件（`log`、`progress`、`diagnostic`，最后一个是 `result`）：

```json
{"type":"progress","phase":"CompileSwiftSources","current":12,"total":42,"target":"MyApp"}
{"type":"result","command":"build","schemaVersion":1,"data":{"success":true,"duration":"1m12s","output":"…","products":["…"],"ipa":["out/MyApp.ipa"],"schemaVersion":1}}
```

排查问题时不要加 `--json`，错误详情只在普通输出里显示。在 CI 中可设置环境变量 `KXAPP_NO_UPDATE_CHECK` 关闭升级提示。

## 🔧 兼容 xcodebuild

安装目录的 `bin` 下有与 macOS 同名的 `xcodebuild`、`xcrun`、`codesign`。React Native、Expo、Flutter、Cordova 的构建脚本以及你自己的脚本调用它们时，运行的就是 kxapp 提供的版本，脚本无需修改。macOS 上系统自带的命令在 `PATH` 中优先，请直接使用 `kxapp build`。

```shell
xcodebuild -workspace ios/MyApp.xcworkspace -scheme MyApp -configuration Debug -sdk iphoneos
xcodebuild -list -json
xcodebuild -showBuildSettings -project MyApp.xcodeproj
xcrun --sdk iphoneos --show-sdk-path
```

| 支持 | |
|---|---|
| 动作 | `build`（默认）、`clean`、`install`、`installhdrs`、`installapi`、`installsrc`、`archive`（最小、未签名的 .xcarchive）、`build-for-testing`、`test`、`test-without-building`（测试在已连接的 iOS 17+ 设备上运行） |
| 选择 | `-project`、`-workspace`、`-scheme`、`-target`、`-alltargets`、`-configuration`、`-sdk`、`-arch`、`-toolchain`、`-destination` |
| 设置 | `-xcconfig PATH`、`KEY=VALUE` |
| 输出 | `-derivedDataPath`、`-archivePath`、`-clonedSourcePackagesDirPath`、`-resolvePackageDependencies` |
| 查询 | `-list`、`-showBuildSettings`、`-showsdks`、`-showdestinations`、`-version`，均可加 `-json` |
| 控制 | `-jobs`、`-quiet`、`-verbose`、`-hideShellScriptEnvironment` |

`-exportArchive` 按 ExportOptions.plist 的 `method`（`app-store-connect`、`release-testing`、`enterprise`、`debugging`，旧名字也认）用 `keychain` 里的证书和描述文件签名，把 .ipa 导出到 `-exportPath`。

不支持：`analyze`、`docbuild`、`-create-xcframework`、本地化导入导出、平台组件下载。其他 xcodebuild 选项会被接受并忽略。退出码与 xcodebuild 一致：64 用法错误，65 构建失败或不支持的动作，66 输入文件不存在。要生成用于分发的 .ipa，请用 `kxapp build -c Release --export app-store`。

`xcrun` 查找并运行 SDK 和工具链中的工具（`--show-sdk-path`、`--show-sdk-version`、`-f TOOL`、`xcrun clang …`）。`codesign` 的签名与校验参数、输出和退出码都与 macOS 一致。

## 🔏 签名

需要从 Apple 开发者账号获取 .p12 证书（含私钥）和 .mobileprovision 描述文件：开发测试用 Apple Development 证书 + 包含 iPhone UDID 的开发描述文件；上架用 Apple Distribution 证书 + App Store 描述文件。

把它们放进 `keychain` 文件夹。工程根目录下的只对该工程生效，`KXAPP_HOME` 下的对所有工程共享，两处的证书会合并；macOS 上还会使用系统钥匙串。

```text
keychain/
├─ development.p12
├─ distribution.p12
├─ MyApp_Dev.mobileprovision
├─ MyApp_AppStore.mobileprovision
└─ password.properties
```

`password.properties` 每个证书一行，格式为 `文件名=密码`（文件名与磁盘上完全一致，密码不加引号）：

```properties
development.p12=123456
distribution.p12=123456
```

与 Xcode 一样，由工程的签名设置决定使用哪个证书和描述文件：`CODE_SIGN_IDENTITY`、`DEVELOPMENT_TEAM`，以及按 Bundle ID 和团队自动匹配或按 `PROVISIONING_PROFILE_SPECIFIER` 指定。单次构建可用 `-D` 覆盖。没有证书时工程照样能构建，但产物未签名，无法安装到 iPhone。

## 📱 安装到设备

kxapp 会一并安装用于通过 USB 与 iPhone 通信的 `kxdevice`。

```shell
kxdevice doctor                   # 检查并修复设备支持（usbmuxd）
kxdevice device list              # 第一列是 UDID
kxapp build .\MyApp.xcodeproj --install
kxdevice install .\build\MyApp.ipa
```

| 系统 | `kxdevice doctor` 做什么 |
|---|---|
| Windows | 启动 Apple Mobile Device Service（需一次管理员授权）；未安装时请先从 Microsoft Store 安装并打开「Apple 设备」 |
| WSL | 通过中继使用 Windows 侧的服务。iPhone 插在 Windows 上即可，不要用 usbipd 直通 |
| Linux | 安装并启动 usbmuxd 及 udev 规则（需要 sudo） |
| macOS | 无需安装 |

连接了多台设备时，`--install` 使用第一台；用 `kxdevice` 的 `--udid` 参数指定设备。

## 🔍 排查问题

**安装后提示 `kxapp: command not found`**

新开一个终端让 `PATH` 生效。仍然不行时，检查安装目录下的 `bin` 是否在 `PATH` 中。

**构建时找不到 Pods 里的头文件或模块**

你构建的是 .xcodeproj。先执行 `pod install`，然后构建生成的 .xcworkspace。

**Debug 构建链接失败：`undefined symbol: …vpfi`**

开源 Swift 编译器逐文件编译时的已知问题。设置环境变量 `KXAPP_SWIFT_WHOLE_MODULE=all`（或单次构建加 `-D KXAPP_SWIFT_WHOLE_MODULE=all`），所有 Swift Target 改为整模块编译。

**`No signing certificate matching '…' found`**

keychain 文件夹里没有工程要求的类型或团队的证书。补上对应的 .p12，或用 `-D CODE_SIGN_IDENTITY=… -D DEVELOPMENT_TEAM=…` 指定已有的证书。

**其他问题**

执行 `kxapp doctor -v`（与工程有关时带上工程路径）。它能修复大多数环境问题，其输出也是反馈问题时最有用的信息。

## 🗂️ 示例应用与模板

下面的示例应用都可以在 Windows、Linux、macOS 上用 kxapp 直接编译并安装到 iPhone；新建项目用的模板也在单独的仓库里，欢迎提建议：

| 仓库 | 内容 |
| --- | --- |
| [SwiftUI Gallery](https://github.com/kxbuild/swift-gallery) | 15 个 SwiftUI 示例：控件、列表、动画、手势、Swift Charts、MapKit、SwiftData |
| [UIKit Gallery（Objective-C）](https://github.com/kxbuild/objc-gallery) | 14 个 Objective-C 编写的 UIKit 示例，所有视图都在代码里创建 |
| [Flutter Gallery](https://github.com/kxbuild/flutter-gallery) | Material 与 Cupertino 组件，外加四个完整示例应用 |
| [React Native Gallery](https://github.com/kxbuild/react-native-gallery) | 16 个 React Native 内置组件与 API 示例 |
| [Expo Gallery](https://github.com/kxbuild/expo-gallery) | 22 个 Expo SDK 模块：相机、传感器、定位、SQLite 等 |
| [Kotlin Multiplatform Gallery](https://github.com/kxbuild/kotlin-multiplatform-gallery) | 21 个 Compose Multiplatform 示例：Material 3、列表、动画、Canvas、UIKit 与 MapKit 互操作、Ktor |
| [.NET MAUI Gallery](https://github.com/kxbuild/maui-gallery) | 53 个 .NET MAUI 示例：布局、控件、CollectionView、图形、Blazor Hybrid、传感器、触感反馈、定位 |
| [Godot Gallery](https://github.com/kxbuild/godot-gallery) | 10 个 Godot 4 示例，导出为 iOS 工程 |
| [Unity Gallery](https://github.com/kxbuild/unity-gallery) | 10 个 Unity 6 示例，导出为 iOS 工程 |
| [KXApp 应用模板](https://github.com/kxbuild/kxbuild-app-templates) | `kxapp project create` 和 `add-target` 使用的项目与 target 模板 |

## 📣 反馈

<div align="center">

🐛 发现问题或有建议？[提交 Issue](../../issues/new)<br/>
请附上 `kxapp version` 和 `kxapp doctor -v` 的输出，以及出错命令的完整日志。<br/>
⭐ 觉得有用？欢迎 [Star](../../stargazers) 本仓库，或 Watch 关注后续版本。


</div>
