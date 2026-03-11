# iOS 编译 - 参考

## xcodebuild 常用参数

| 参数 | 说明 |
|------|------|
| `-workspace` | 指定 .xcworkspace |
| `-project` | 指定 .xcodeproj |
| `-scheme` | 指定 scheme（必填） |
| `-destination` | 目标设备/模拟器 |
| `-configuration` | Debug / Release |
| `-derivedDataPath` | 自定义 DerivedData 路径 |
| `-archivePath` | 归档输出路径 |
| `-allowProvisioningUpdates` | 自动管理签名（需网络） |

## 导出 IPA

```bash
# 1. 归档
xcodebuild archive -workspace App.xcworkspace -scheme App \
  -archivePath ./build/App.xcarchive \
  -destination 'generic/platform=iOS'

# 2. 导出 IPA（需 Xcode 内配置 Export Options，或使用 xcodebuild -exportArchive）
xcodebuild -exportArchive -archivePath ./build/App.xcarchive \
  -exportPath ./build/ipa \
  -exportOptionsPlist ExportOptions.plist
```

ExportOptions.plist 示例：
```xml
<?xml version="1.0" encoding="UTF-8"?>
<plist version="1.0">
<dict>
    <key>method</key>
    <string>development</string>  <!-- development / ad-hoc / app-store / enterprise -->
    <key>teamID</key>
    <string>YOUR_TEAM_ID</string>
</dict>
</plist>
```

## 构建输出

- 成功：`** BUILD SUCCEEDED **`
- 失败：`** BUILD FAILED **`，查看上方具体错误
- 产物位置：`~/Library/Developer/Xcode/DerivedData/<Project>-<hash>/Build/Products/` 或自定义 `-derivedDataPath`

## 与 ios-empty-project 的关系

- ios-empty-project：创建空工程
- ios-build：对已有工程执行编译
