# Google Play Instant

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [GooglePlayPlugins/com.google.play.assetdelivery/CHANGELOG.md](../../GooglePlayPlugins/com.google.play.assetdelivery/CHANGELOG.md)
- [GooglePlayPlugins/com.google.play.common/CHANGELOG.md](../../GooglePlayPlugins/com.google.play.common/CHANGELOG.md)
- [GooglePlayPlugins/com.google.play.instant/CHANGELOG.md](../../GooglePlayPlugins/com.google.play.instant/CHANGELOG.md)
- [GooglePlayPlugins/com.google.play.instant/Editor/Scripts/Internal/AndroidManifest/PlayInstantAssetPackManifestTransformer.cs](../../GooglePlayPlugins/com.google.play.instant/Editor/Scripts/Internal/AndroidManifest/PlayInstantAssetPackManifestTransformer.cs)
- [GooglePlayPlugins/com.google.play.instant/Editor/Scripts/Internal/PlayInstantBuildSettingsWindow.cs](../../GooglePlayPlugins/com.google.play.instant/Editor/Scripts/Internal/PlayInstantBuildSettingsWindow.cs)

</details>



## Purpose and Scope
The `com.google.play.instant` package enables Unity Android applications to be converted into Google Play Instant apps or instant-enabled Android App Bundles. This parent page provides a high-level architectural overview of the instant plugins package, detailing how build configurations, manifest transformations, and runner tools fit together. For deep technical details, refer to the child pages covering build settings and manifest transformations.

Sources:
- `GooglePlayPlugins/com.google.play.instant/CHANGELOG.md:1-43`

---

## Architectural Overview

The Google Play Instant plugin integrates directly into the Unity Editor build pipeline. It introduces dedicated build settings management, custom AndroidManifest updaters, asset pack manifest transformers, and deployment wrappers around the Google Play Instant Development SDK (`ia.jar`).

```mermaid
---
title: "GooglePlayInstantArchitecture"
---
graph TD
  UI["PlayInstantBuildSettingsWindow"] -->|Configures| Config["PlayInstantBuildConfig"]
  Config -->|Applies| Settings["PlayInstantBuildSettings"]
  Settings -->|Triggers| Updater["PostGenerateGradleProjectAndroidManifestUpdater"]
  Updater -->|Updates| Manifest["AndroidManifest.xml"]
  Transformer["PlayInstantAssetPackManifestTransformer"] -->|Transforms| AssetManifest["AssetPack Manifest"]
  Runner["PlayInstantRunner"] -->|Executes| Tool["ia.jar"]
```

Sources:
- `GooglePlayPlugins/com.google.play.instant/Editor/Scripts/Internal/PlayInstantBuildSettingsWindow.cs:25-51`
- `GooglePlayPlugins/com.google.play.instant/Editor/Scripts/Internal/AndroidManifest/PlayInstantAssetPackManifestTransformer.cs:28-43`

---

## 4.1. Instant Build Configuration & Policies

The configuration layer manages instant app build flags, UI presentation via `PlayInstantBuildSettingsWindow`, and state storage through `PlayInstantBuildConfig`. It enforces strict Unity Player Settings validation rules—such as requiring a compatible `minSdkVersion` and preventing conflicts with "Split Application Binary" settings.

For detailed information on configuration windows, build policies, and player settings validation, see [Instant Build Configuration & Policies](./4.1-instant-build-configuration-and-policies.md).

```mermaid
---
title: "BuildConfigurationFlow"
---
graph TD
  Window["PlayInstantBuildSettingsWindow"] -->|ReadsAndWrites| BuildConfig["PlayInstantBuildConfig"]
  BuildConfig -->|Validates| PlayerSettings["Unity Player Settings"]
  PlayerSettings -->|Checks| MinSDK["minSdkVersion Bounds"]
  PlayerSettings -->|Checks| SplitBinary["Split Application Binary Restrictions"]
```

Sources:
- `GooglePlayPlugins/com.google.play.instant/Editor/Scripts/Internal/PlayInstantBuildSettingsWindow.cs:66-82`
- `GooglePlayPlugins/com.google.play.instant/CHANGELOG.md:18-21`

---

## 4.2. Manifest Transformation & Deployment

To convert an installed-app project into an instant app, Android manifests must be dynamically transformed during the build process. The package uses classes such as `PostGenerateGradleProjectAndroidManifestUpdater` and `PlayInstantAssetPackManifestTransformer` to inject instant-specific intent filters and attributes. Once compiled, instant packages can be deployed and tested locally using `PlayInstantRunner` and the Google Play Instant Development SDK (`ia.jar`).

For detailed documentation on manifest manipulation rules and local deployment execution, see [Manifest Transformation & Deployment](./4.2-manifest-transformation-and-deployment.md).

```mermaid
---
title: "ManifestTransformationPipeline"
---
graph TD
  Transformer["PlayInstantAssetPackManifestTransformer"] -->|Initializes| Helper["PlayInstantBuildHelper"]
  Helper -->|ChecksState| IsInstant["IsInstantBuildType"]
  Transformer -->|Calls| ManifestHelper["AndroidManifestHelper.ConvertAssetPackManifestToInstant"]
  Runner["PlayInstantRunner"] -->|DeploysWith| IAJar["ia.jar"]
```

Sources:
- `GooglePlayPlugins/com.google.play.instant/Editor/Scripts/Internal/AndroidManifest/PlayInstantAssetPackManifestTransformer.cs:40-81`
- `GooglePlayPlugins/com.google.play.instant/CHANGELOG.md:20-23`

---

[← 3.3 Asset Delivery Sample Projects](./3.3-asset-delivery-sample-projects.md) | [Wiki Home](./README.md) | [4.1 Instant Build Configuration & Policies →](./4.1-instant-build-configuration-and-policies.md)
