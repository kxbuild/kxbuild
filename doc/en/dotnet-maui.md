# Build .NET MAUI iOS apps with kxbuild

**English** · [简体中文](../zh/dotnet-maui.md)

.NET MAUI and .NET for iOS projects build, run and debug on your iPhone from Windows. You keep using the `dotnet` commands you know: after `kxbuild doctor`, `dotnet build`, `dotnet run` and `dotnet publish` produce signed apps directly. The project itself needs no changes.

## Steps

### 1. Install the .NET SDK and the iOS workload

Install the [.NET 11 SDK](https://dotnet.microsoft.com/download/dotnet/11.0), then the workload:

```shell
dotnet workload install maui-ios
```

For a plain .NET for iOS project (`dotnet new ios`), `dotnet workload install ios` is enough.

### 2. Run doctor

Doctor sets up the .NET iOS workload to build and sign with kxbuild. Run it again after you install or update the .NET SDK.

```shell
kxbuild doctor
```

### 3. Target iOS only

The stock `dotnet new maui` project also targets Android and Mac Catalyst, which need workloads of their own. In the .csproj, keep only the iOS target framework:

```xml
<TargetFrameworks>net11.0-ios</TargetFrameworks>
<RuntimeIdentifier>ios-arm64</RuntimeIdentifier>
```

### 4. Build, install and run on the iPhone

Set up [signing](../../README.md#-signing) in the project folder and connect the iPhone over USB, then:

```shell
dotnet run --list-devices
dotnet run --device <UDID>
```

### 5. Hot reload

```shell
dotnet watch --device <UDID>
```

Save a change to a `.cs` file and it is applied to the running app without a restart.

### 6. Release

```shell
dotnet publish -c Release
```

The signed .ipa is written to `bin/Release/net11.0-ios/ios-arm64/publish/`.

## In VS Code

Install the [KXBuild extension](vscode.md), open the project folder, pick the iPhone in the KXBuild view and press F5 to build, install and stop at your breakpoints in C#. **KXBuild: Hot Reload (.NET)** starts `dotnet watch` for you.

## Sample app

[.NET MAUI Gallery](https://github.com/kxbuild/maui-gallery) has 53 MAUI demos ready to build with the steps above.
