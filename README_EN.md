# Workspace

[中文](README.md)

This repository contains three skills for creating empty iOS projects, building iOS projects, and integrating the Baidu Map iOS SDK.

## Skill index

| Skill | Path | Description |
|-------|------|-------------|
| **Baidu Map iOS SDK** | [skills/baidu-map-ios-sdk/](skills/baidu-map-ios-sdk/) | Integration and development guidelines for BaiduMapKit, BMKLocationKit, and BaiduWalkNaviKit: map, location, walk/cycle navigation, search, routing, annotations, and overlays. See “Baidu Map SDK” below and [SKILL.md](skills/baidu-map-ios-sdk/SKILL.md). |
| **iOS build** | [skills/ios-build/](skills/ios-build/) | Build iOS projects via xcodebuild for local builds, scripts, and CI/CD. Keywords: iOS 编译、构建、build. See [SKILL.md](skills/ios-build/SKILL.md). |
| **iOS empty project** | [skills/ios-empty-project/](skills/ios-empty-project/) | Create minimal iOS project structure from scratch; generates .xcodeproj directly. Supports Swift (SwiftUI/UIKit) and Objective-C (UIKit). Keywords: iOS 空工程、新建 App、脚手架. See [SKILL.md](skills/ios-empty-project/SKILL.md). |

---

## Baidu Map SDK (baidu-map-ios-sdk)

Integration and development guidelines for Baidu Map iOS SDK, location, and walk/cycle navigation.

### When to use

- Map display, location (single/continuous/background), walk/cycle real-time navigation
- Search (Sug, POI, geocoding), route planning and drawing, annotations and overlays
- CocoaPods integration, Info.plist, privacy, Launch Screen, BD09 coordinate system

### Document index (references)

Documents live in [skills/baidu-map-ios-sdk/references/](skills/baidu-map-ios-sdk/references/):

| Topic | Document |
|-------|----------|
| Doc picker & scope | [reference.md](skills/baidu-map-ios-sdk/references/reference.md) |
| CocoaPods & Podfile | [cocoapods.md](skills/baidu-map-ios-sdk/references/cocoapods.md) |
| Project config, privacy, Launch Screen | [project-config.md](skills/baidu-map-ios-sdk/references/project-config.md) |
| Location & auth | [location.md](skills/baidu-map-ios-sdk/references/location.md) |
| Map view | [mapview.md](skills/baidu-map-ios-sdk/references/mapview.md) |
| Annotations & clustering | [annotations.md](skills/baidu-map-ios-sdk/references/annotations.md) |
| Overlays, Marker, trajectory | [overlays.md](skills/baidu-map-ios-sdk/references/overlays.md) |
| UI standards (Logo, padding, route fit) | [ui-standards.md](skills/baidu-map-ios-sdk/references/ui-standards.md) |
| Search (Sug, POI, geocoding) | [search.md](skills/baidu-map-ios-sdk/references/search.md) |
| Route search & draw (BMKRouteSearch) | [route.md](skills/baidu-map-ios-sdk/references/route.md) |
| Walk/Cycle navigation | [navi.md](skills/baidu-map-ios-sdk/references/navi.md) |
| Utils (coord transform, geometry) | [utils.md](skills/baidu-map-ios-sdk/references/utils.md) |
| Assets (icons, textures) | [assets.md](skills/baidu-map-ios-sdk/references/assets.md) |
| Class index | [class-index.md](skills/baidu-map-ios-sdk/references/class-index.md) |

### Quick start

1. Pick documents by need in [reference.md](skills/baidu-map-ios-sdk/references/reference.md).
2. CocoaPods: map `pod 'BaiduMapKit'`, location `pod 'BMKLocationKit'`, walk/cycle `pod 'BaiduWalkNaviKit'`. See [cocoapods.md](skills/baidu-map-ios-sdk/references/cocoapods.md).
3. Apply for an iOS AK in Baidu LBS console; set Bundle Identifier to match your app. Configure Info.plist: CFBundleDisplayName, location usage description, Launch Screen. See [project-config.md](skills/baidu-map-ios-sdk/references/project-config.md).
4. Before first use, obtain user consent for the privacy policy, then call `[BMKMapManager setAgreePrivacy:YES]` and initialize the SDK.

---

## iOS build (ios-build)

- **When to use**: Building iOS projects, running xcodebuild, CI/CD, or when “iOS 编译 / 构建 / build” is mentioned.
- **Notes**: Use `.xcworkspace` for CocoaPods projects; use `.xcodeproj` for plain projects. Example commands in [skills/ios-build/SKILL.md](skills/ios-build/SKILL.md).

---

## iOS empty project (ios-empty-project)

- **When to use**: Creating an iOS project from scratch, starting a new app, scaffolding, or when “iOS 空工程” is mentioned.
- **Notes**: Generates `.xcodeproj/project.pbxproj` directly (no XcodeGen). Supports SwiftUI and UIKit (Swift/OC). UIKit projects must include LaunchScreen.storyboard. Templates and directory layout in [skills/ios-empty-project/SKILL.md](skills/ios-empty-project/SKILL.md).

---

## Directory Structure

```
ios-sdk-skills/
├── README.md                 # Chinese README
├── README_EN.md              # This file (English)
├── CHANGELOG.md              # Changelog
└── skills/
    ├── baidu-map-ios-sdk/
    │   ├── SKILL.md          # Skill definition file
    │   └── references/       # API docs, guidelines, and assets
    ├── ios-build/
    │   ├── SKILL.md          # Skill definition file
    │   └── reference.md      # Reference document
    └── ios-empty-project/
        ├── SKILL.md          # Skill definition file
        └── reference.md      # Reference document
```

## Usage

### 1. Clone This Repository

```bash
git clone <repository-url>
cd ios-sdk-skills
```

### 2. Download from Release (Optional)

You can also download the `ios-sdk-skills.zip` attachment from the Release page, then extract and use it:

```bash
unzip ios-sdk-skills.zip
cd skills
```

### 3. Register Skills with Your AI Assistant

Link or copy the `baidu-map-ios-sdk`, `ios-build`, and `ios-empty-project` directories under `skills/` to your AI assistant's skills directory. The AI will then automatically read these documents during conversations.

**Claude Code (Local)**

- Skills directory is typically: `~/.claude/skills/`
- Register via symlink (recommended):
  ```bash
  ln -sfn "$(pwd)/skills/baidu-map-ios-sdk" ~/.claude/skills/baidu-map-ios-sdk
  ln -sfn "$(pwd)/skills/ios-build" ~/.claude/skills/ios-build
  ln -sfn "$(pwd)/skills/ios-empty-project" ~/.claude/skills/ios-empty-project
  ```
- Or directly copy the folders under `skills/` to `~/.claude/skills/`.

**Cursor**

- Skills directory is typically: `~/.cursor/skills-cursor/`
- Register via symlink (recommended):
  ```bash
  ln -sfn "$(pwd)/skills/baidu-map-ios-sdk" ~/.cursor/skills-cursor/baidu-map-ios-sdk
  ln -sfn "$(pwd)/skills/ios-build" ~/.cursor/skills-cursor/ios-build
  ln -sfn "$(pwd)/skills/ios-empty-project" ~/.cursor/skills-cursor/ios-empty-project
  ```
- Or directly copy the folders under `skills/` to `~/.cursor/skills-cursor/`.

### 4. Use in Conversations

In clients that support Skills, when your questions involve keywords like "Baidu Map", "ios Map SDK", "MapView", "BaiduMap", "ios build", "Gradle build", "ios empty project", etc., the assistant will prioritize the corresponding Skill documents from this repository, providing code and usage guidance tailored to the Baidu Map ios SDK.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for details.

## License

This is a Baidu internal project, authorized use only.
