# Build Objective-C iOS apps with kxapp

**English** · [简体中文](../zh/objective-c.md)

kxapp builds Objective-C iOS projects on Windows, Linux and macOS, signs them and installs them on your iPhone. Your .xcodeproj and .xcworkspace build as is: build settings, target dependencies and compiler flags are read by Xcode's rules. Mixed Objective-C and Swift, and C / C++ sources, are supported. For projects that use CocoaPods, see [CocoaPods](cocoapods.md).

## Steps

### 1. Create a project

Skip this step for an existing project. Otherwise create one from the Objective-C template (`app-objc`), or `app-objc-swift` for a mixed Objective-C + Swift project.

```shell
kxapp project create -t app-objc -n MyApp -b com.example.myapp -o D:\projects
```

### 2. Run doctor

Doctor checks the build environment and fixes anything missing.

```shell
kxapp doctor .\MyApp.xcodeproj
```

### 3. Build and install on the iPhone

Set up [signing](../../README.md#-signing), connect the iPhone over USB, then:

```shell
kxapp build .\MyApp.xcodeproj --install
```

### 4. Release

Build with the Release configuration to get `build\MyApp.ipa` in the project folder.

**.xcodeproj project**

```shell
kxapp build .\MyApp.xcodeproj -c Release
```

**.xcworkspace workspace**

```shell
kxapp build .\MyApp.xcworkspace -c Release
```

## Tips

- List schemes, targets and bundle IDs with `kxapp project info .\MyApp.xcodeproj`, then choose one with `-s` or `-t`.
- Change a build setting for one build with `-D KEY=VALUE`, or in the project file with `kxapp project add-setting`.
- Want code completion in your editor? `kxapp build .\MyApp.xcodeproj --emit-commands-only` writes `compile_commands.json` for clangd without compiling anything.
