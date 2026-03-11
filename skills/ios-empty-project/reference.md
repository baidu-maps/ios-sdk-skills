# iOS 空工程 - 参考

## XcodeGen（推荐）

使用 XcodeGen 生成的项目格式与 Xcode 更兼容，便于版本管理与 CI。

- **安装**：`brew install xcodegen`；或 [Mint](https://github.com/yonaskolb/mint) 下 `mint install yonaskolb/XcodeGen`
- **用法**：在包含 `project.yml` 的目录执行 `xcodegen generate` 生成 `.xcodeproj`
- **文档**：[xcodegen.com](https://xcodegen.com)、[ProjectSpec](https://github.com/yonaskolb/XcodeGen/blob/master/Docs/ProjectSpec.md)
- **与 CocoaPods**：可在 `project.yml` 的 `options.postGenCommand` 中写 `pod install`，生成后自动执行

## Xcode 图形界面创建步骤

1. **File → New → Project**
2. 选择 **iOS → App**
3. 配置：
   - Product Name: 项目名
   - Team: 选择或添加
   - Organization Identifier: 如 `com.example`
   - Interface: **SwiftUI** 或 **Storyboard**（选 Storyboard 后可手动删除）
   - **Language: Swift 或 Objective-C**（按需选择）
   - 取消勾选 "Include Tests"（空工程不需要）

4. **若需 UIKit 纯代码**：选 Storyboard 创建后：
   - 删除 `Main.storyboard` 和 `Main` 的引用
   - 在 Info.plist 删除 `UIMainStoryboardFile`、`UISceneStoryboardFile`
   - **保留或添加 Launch Screen**（`LaunchScreen.storyboard` + Info.plist 中 `UILaunchStoryboardName`），否则刘海屏设备上会出现非全屏（黑边）
   - 添加 SceneDelegate 和上述 Scene 配置

## 关键 Build Settings

| 设置项 | 建议值 |
|--------|--------|
| SWIFT_VERSION | 5.0 |
| IPHONEOS_DEPLOYMENT_TARGET | 15.0 |
| TARGETED_DEVICE_FAMILY | 1,2（iPhone + iPad） |
| PRODUCT_BUNDLE_IDENTIFIER | com.yourcompany.$(PRODUCT_NAME:rfc1034identifier) |

## 文件命名约定

| 语言 | App 入口 | 根视图 |
|------|----------|--------|
| Swift (SwiftUI) | `<ProjectName>App.swift` | `ContentView.swift` |
| Swift (UIKit) | `AppDelegate.swift` | `ViewController.swift` |
| Objective-C | `main.m` + `AppDelegate.m` | `ViewController.m` |

保持与 Xcode 默认模板一致，便于协作。

## 百度地图集成前置

若空工程将用于集成百度地图 SDK：

- **Info.plist**：必须配置 `CFBundleDisplayName`；使用定位时配置 `NSLocationWhenInUseUsageDescription`
- **语言**：推荐 Objective-C（SDK 为 OC，CocoaPods 集成更顺畅）
- **后续**：参考 baidu-map-ios-sdk 技能的 Podfile、AppDelegate 初始化、地图生命周期
