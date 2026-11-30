# 用 kxbuild 构建 .NET MAUI iOS 应用

[English](../en/dotnet-maui.md) · **简体中文**

.NET MAUI 和 .NET for iOS 工程可以在 Windows 上构建、安装到 iPhone 并调试。继续使用熟悉的 `dotnet` 命令即可，运行过 `kxbuild doctor` 后，`dotnet build`、`dotnet run`、`dotnet publish` 直接产出已签名的应用，工程本身无需改动。

## 步骤

### 1. 安装 .NET SDK 和 iOS 工作负载

安装 [.NET 11 SDK](https://dotnet.microsoft.com/download/dotnet/11.0)，再安装工作负载：

```shell
dotnet workload install maui-ios
```

普通的 .NET for iOS 工程（`dotnet new ios`）只需 `dotnet workload install ios`。

### 2. 运行 doctor

doctor 会配置 .NET iOS 工作负载，让它用 kxbuild 构建和签名。安装或升级 .NET SDK 后再运行一次。

```shell
kxbuild doctor
```

### 3. 只保留 iOS 目标

`dotnet new maui` 生成的工程同时面向 Android 和 Mac Catalyst，它们需要各自的工作负载。在 .csproj 里只保留 iOS 目标框架：

```xml
<TargetFrameworks>net11.0-ios</TargetFrameworks>
<RuntimeIdentifier>ios-arm64</RuntimeIdentifier>
```

### 4. 构建并在 iPhone 上运行

在工程目录配置好[签名](../../README_zh.md#-签名)，用 USB 连接 iPhone，然后执行：

```shell
dotnet run --list-devices
dotnet run --device <UDID>
```

### 5. 热重载

```shell
dotnet watch --device <UDID>
```

保存对 `.cs` 文件的修改，改动会直接应用到正在运行的应用，无需重启。

### 6. 发布

```shell
dotnet publish -c Release
```

已签名的 .ipa 生成在 `bin/Release/net11.0-ios/ios-arm64/publish/`。

## 在 VS Code 中使用

安装 [KXBuild 插件](vscode.md)，打开工程目录，在 KXBuild 视图中选择 iPhone，按 F5 即可构建、安装，并在 C# 断点处停下。**KXBuild: Hot Reload (.NET)** 会替你启动 `dotnet watch`。

## 示例应用

[.NET MAUI Gallery](https://github.com/kxbuild/maui-gallery) 包含 53 个 MAUI 示例，按上面的步骤即可构建。
