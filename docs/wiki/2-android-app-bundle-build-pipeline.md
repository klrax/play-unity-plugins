# Android App Bundle Build Pipeline

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [GooglePlayPlugins/com.google.android.appbundle/CHANGELOG.md](../../GooglePlayPlugins/com.google.android.appbundle/CHANGELOG.md)
- [GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/AppBundleEditorMenu.cs](../../GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/AppBundleEditorMenu.cs)
- [GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/AppBundlePublisher.cs](../../GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/AppBundlePublisher.cs)
- [GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/BuildTools/AppBundleBuilder.cs](../../GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/BuildTools/AppBundleBuilder.cs)
- [GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/GoogleMenuItems.cs](../../GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/GoogleMenuItems.cs)
- [GooglePlayPlugins/com.google.android.appbundle/Editor/Tools/bundletool-all.jar](../../GooglePlayPlugins/com.google.android.appbundle/Editor/Tools/bundletool-all.jar)
- [GooglePlayPlugins/com.google.play.billing/Editor/Scripts/GooglePlayBillingMenu.cs](../../GooglePlayPlugins/com.google.play.billing/Editor/Scripts/GooglePlayBillingMenu.cs)
- [GooglePlayPlugins/com.google.play.instant/Editor/Scripts/Internal/PlayInstantEditorMenu.cs](../../GooglePlayPlugins/com.google.play.instant/Editor/Scripts/Internal/PlayInstantEditorMenu.cs)

</details>



The `com.google.android.appbundle` package provides the foundational Unity Editor build pipeline for compiling, configuring, and signing Android App Bundles (AABs). It orchestrates Unity's native Android build output with external tools like `bundletool` and `jarsigner` to produce production-ready AAB files supporting Play Asset Delivery, instant apps, and advanced device targeting.

Sources: [`GooglePlayPlugins/com.google.android.appbundle/CHANGELOG.md:1-66`](../../GooglePlayPlugins/com.google.android.appbundle/CHANGELOG.md#L1-L66), [`GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/AppBundlePublisher.cs:30-44`](../../GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/AppBundlePublisher.cs#L30-L44)

---

## 2.1. Compilation & Publishing Flow

The compilation and publishing pipeline manages the complex multi-step build sequence required to transform Unity project assets and scenes into an Android App Bundle. Entry points such as menu commands invoke publisher logic that coordinates configuration settings, triggers Unity's build backend, and handles post-processing tasks. 

Background thread management and main thread synchronization are critical during this flow to keep the Unity Editor responsive while packaging large projects. Core classes like `AppBundlePublisher` and `AppBundleBuilder` coordinate these operations alongside `AndroidBuilder` and `BuildAndRunner`.

For details, see [Compilation & Publishing Flow](./2.1-compilation-and-publishing-flow.md).

### Build Pipeline Architecture

```mermaid
graph TD
    User["Editor User"] -->|"Menu Command"| Menu["AppBundleEditorMenu"]
    Menu -->|"Triggers Build"| Publisher["AppBundlePublisher"]
    Publisher -->|"Initializes"| Builder["AppBundleBuilder"]
    Builder -->|"Builds Player"| AndroidBld["AndroidBuilder"]
    Builder -->|"Invokes Packaging"| BundleTool["BundletoolHelper"]
    Builder -->|"Signs Output"| Signer["JarSigner"]
    
    sub5["Code Entity Space"]
    class Publisher,Builder,AndroidBld,BundleTool,Signer codeClass;
```
*Figure 2.1: High-level relationship between editor UI triggers and core build pipeline components.*

Sources: [`GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/AppBundlePublisher.cs:30-173`](../../GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/AppBundlePublisher.cs#L30-L173), [`GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/BuildTools/AppBundleBuilder.cs:33-161`](../../GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/BuildTools/AppBundleBuilder.cs#L33-L161), [`GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/AppBundleEditorMenu.cs:19-74`](../../GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/AppBundleEditorMenu.cs#L19-L74)

---

## 2.2. Bundletool & Android SDK Integration

To generate and validate Android App Bundles, the plugin interfaces directly with Google's official `bundletool` utility (`bundletool-all.jar`) as well as essential Android SDK components. C# wrapper classes abstract away command-line execution, argument marshaling, and output parsing for tools such as AAPT2, Java utilities, `JarSigner`, and `ApkSigner`.

This integration ensures that regardless of host OS platform differences, the Unity Editor can reliably invoke SDK binaries with correct environment paths and parameters.

For details, see [Bundletool & Android SDK Integration](./2.2-bundletool-and-android-sdk-integration.md).

### SDK and Bundletool Toolchain Integration

```mermaid
graph TD
    AppBuilder["AppBundleBuilder"] -->|"Uses Helper"| Helper["BundletoolHelper"]
    Helper -->|"Invokes"| Jar["bundletool-all.jar"]
    AppBuilder -->|"Validates SDK"| Sdk["AndroidSdk"]
    AppBuilder -->|"Packages Resources"| Aapt["AndroidAssetPackagingTool"]
    AppBuilder -->|"Signs Bundle"| Signer["JarSigner"]

    sub6["Toolchain Code Entities"]
    class Helper,Jar,Sdk,Aapt,Signer codeClass;
```
*Figure 2.2: Mapping of core build tool wrappers to underlying binaries and SDK components.*

Sources: [`GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/BuildTools/AppBundleBuilder.cs:74-137`](../../GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/BuildTools/AppBundleBuilder.cs#L74-L137), [`GooglePlayPlugins/com.google.android.appbundle/Editor/Tools/bundletool-all.jar:1-5`](../../GooglePlayPlugins/com.google.android.appbundle/Editor/Tools/bundletool-all.jar#L1-L5)

---

## 2.3. Asset Pack Configuration & Serialization

Google Play Asset Delivery allows developers to split game assets into separate delivery packs (install-time, fast-follow, and on-demand). The plugin provides comprehensive UI windows (`AssetDeliveryWindow`) and configuration models (`AssetPackConfig`, `AssetPack`) to define pack structures, directory mappings, and Texture Compression Format (TCF) multi-targeting rules.

Configuration state is serialized via `SerializationHelper` and consumed during the asset bundling and manifest transformation phases by `AssetBundleBuilder`.

For details, see [Asset Pack Configuration & Serialization](./2.3-asset-pack-configuration-and-serialization.md).

Sources: [`GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/AppBundleEditorMenu.cs:32-37`](../../GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/AppBundleEditorMenu.cs#L32-L37), [`GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/BuildTools/AppBundleBuilder.cs:68-73`](../../GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/BuildTools/AppBundleBuilder.cs#L68-L73)

---

[← 1.2 Package Architecture & Versioning](./1.2-package-architecture-and-versioning.md) | [Wiki Home](./README.md) | [2.1 Compilation & Publishing Flow →](./2.1-compilation-and-publishing-flow.md)
