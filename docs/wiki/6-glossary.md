# Glossary

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/AppBundlePublisher.cs](../../GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/AppBundlePublisher.cs)
- [GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/BuildTools/AppBundleBuilder.cs](../../GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/BuildTools/AppBundleBuilder.cs)
- [GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/BuildTools/BundletoolConfig.cs](../../GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/BuildTools/BundletoolConfig.cs)
- [GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/BuildTools/BundletoolHelper.cs](../../GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/BuildTools/BundletoolHelper.cs)
- [GooglePlayPlugins/com.google.play.appupdate/README.md](../../GooglePlayPlugins/com.google.play.appupdate/README.md)
- [GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/Internal/PlayAssetBundleRequestImpl.cs](../../GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/Internal/PlayAssetBundleRequestImpl.cs)
- [GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/Internal/PlayAssetDeliveryInternal.cs](../../GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/Internal/PlayAssetDeliveryInternal.cs)
- [GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/Internal/PlayRequestRepository.cs](../../GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/Internal/PlayRequestRepository.cs)
- [GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/PlayAssetDelivery.cs](../../GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/PlayAssetDelivery.cs)
- [GooglePlayPlugins/com.google.play.billing/README.md](../../GooglePlayPlugins/com.google.play.billing/README.md)
- [README.md](../../README.md)

</details>



## Purpose and Scope
This page defines codebase-specific terms, jargon, abbreviations, and domain concepts used throughout the Google Play Plugins for Unity repository [`README.md:1`](../../README.md#L1). It provides technical definitions, contextual usage, and code pointers to key classes, tools, and build pipelines.

---

## Technical Definitions & Domain Concepts

### AAB (Android App Bundle)
The official publishing file format for Android [AppBundlePublisher:33], used to bundle compiled application code and resources for distribution via Google Play. Unlike traditional monolithic APKs, an AAB allows Google Play's dynamic delivery system (`bundletool`) to generate and serve optimized APKs tailored to specific device configurations.
* **Key Code Entities:** `AppBundleBuilder` [GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/BuildTools/AppBundleBuilder.cs:36] and `AppBundlePublisher` [GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/AppBundlePublisher.cs:35].
* **Sources:** `GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/BuildTools/AppBundleBuilder.cs:36-36`, `GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/AppBundlePublisher.cs:33-35`

### AAPT2 (Android Asset Packaging Tool 2)
A tool built into the Android SDK that parses, indexes, and compiles Android XML resources into binary form, linking them with compiled app code.
* **Key Code Entities:** `AndroidAssetPackagingTool`
* **Sources:** `GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/BuildTools/AppBundleBuilder.cs:74-74`

### Bundletool
An underlying command-line tool (`bundletool-all.jar`) used by developers and app stores to manipulate Android App Bundles, build optimized split APKs, and estimate download sizes [BundletoolHelper:27].
* **Key Code Entities:** `BundletoolHelper` [GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/BuildTools/BundletoolHelper.cs:29], `BundletoolConfig` [GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/BuildTools/BundletoolConfig.cs:26].
* **Sources:** `GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/BuildTools/BundletoolHelper.cs:27-29`, `GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/BuildTools/BundletoolConfig.cs:26-26`

### EDM4U (External Dependency Manager for Unity)
A dependency resolution engine (`unity-jar-resolver`) used by Unity projects to fetch and manage Android (Gradle/Maven) and iOS (CocoaPods) dependencies [README.md:41]. Essential for acquiring the Play Core libraries when cloning the repository directly [README.md:41].
* **Sources:** `README.md:41-43`

### `ia.jar`
A specialized command-line utility used by the Google Play Instant plugin to deploy and test instant applications on connected Android devices or emulators.
* **Sources:** `README.md:101-114`

### PAD (Play Asset Delivery)
A core Google Play feature that allows developers to split large game assets and `AssetBundle` files into asset packs delivered dynamically via the Play Store rather than bundled directly into the base installation binary [README.md:63, README.md:165].
* **Key Code Entities:** `PlayAssetDelivery` [GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/PlayAssetDelivery.cs:25], `PlayAssetDeliveryInternal` [GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/Internal/PlayAssetDeliveryInternal.cs:28], `AssetPackManager` [GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/Internal/PlayAssetDeliveryInternal.cs:36].
* **Sources:** `README.md:63-68`, `GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/PlayAssetDelivery.cs:25-26`, `GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/Internal/PlayAssetDeliveryInternal.cs:28-36`

### Play Core
A set of runtime libraries and common architectural patterns provided by Google Play services to support in-app updates, in-app reviews, and asset delivery [README.md:131].
* **Key Code Entities:** `PlayCoreEventHandler`, `PlayAsyncOperation`, `PlayCoreTranslator` [GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/Internal/PlayAssetDeliveryInternal.cs:155].
* **Sources:** `README.md:127-134`, `GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/Internal/PlayAssetDeliveryInternal.cs:155-155`

### TCF (Texture Compression Format)
A multi-targeting optimization dimension used by `bundletool` to package specific texture formats (such as ASTC, ETC2, or DXT) matching the target device GPU capabilities [BundletoolHelper:39, BundletoolHelper:128].
* **Key Code Entities:** `TextureTargetingTools`, `BundletoolHelper.BuildBundleConfigParams` [GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/BuildTools/BundletoolHelper.cs:34].
* **Sources:** `GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/BuildTools/BundletoolHelper.cs:34-63`, `GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/BuildTools/BundletoolHelper.cs:128-140`

### UPM (Unity Package Manager)
Unity's built-in package manager framework used to distribute plugins via `.tgz` archives or registry dependencies using standard `package.json` specifications [README.md:27].
* **Sources:** `README.md:27-30`

---

## Architecture to Code Entity Mapping

The following diagrams illustrate how high-level domain concepts bridge to underlying C# classes and build tools within the repository.

### Diagram 1: App Bundle Pipeline to Code Entities

```mermaid
graph TD
    A["AAB Build Pipeline"] --> B["AppBundlePublisher"]
    A --> C["AppBundleBuilder"]
    C --> D["AndroidAssetPackagingTool"]
    C --> E["AndroidBuilder"]
    C --> F["BundletoolHelper"]
    C --> G["JarSigner"]
    F --> H["BundletoolConfig"]

    subgraph "Code Entity Space"
        B
        C
        D
        E
        F
        G
        H
    end

    classDef default fill:#fff,stroke:#333,stroke-width:2px;
```
*Sources:* `GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/AppBundlePublisher.cs:35`, `GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/BuildTools/AppBundleBuilder.cs:36`, `GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/BuildTools/BundletoolHelper.cs:29`, `GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/BuildTools/BundletoolConfig.cs:26`

### Diagram 2: Play Asset Delivery to Code Entities

```mermaid
graph TD
    PAD["Play Asset Delivery (PAD)"] --> API["PlayAssetDelivery"]
    API --> Internal["PlayAssetDeliveryInternal"]
    Internal --> Manager["AssetPackManager"]
    Internal --> Repo["PlayRequestRepository"]
    Internal --> Handler["AssetDeliveryUpdateHandler"]
    Repo --> PackReq["PlayAssetPackRequestImpl"]
    Repo --> BundleReq["PlayAssetBundleRequestImpl"]

    subgraph "Code Entity Space"
        API
        Internal
        Manager
        Repo
        Handler
        PackReq
        BundleReq
    end

    classDef default fill:#fff,stroke:#333,stroke-width:2px;
```
*Sources:* `GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/PlayAssetDelivery.cs:25`, `GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/Internal/PlayAssetDeliveryInternal.cs:28`, `GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/Internal/PlayAssetBundleRequestImpl.cs:21`, `GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/Internal/PlayRequestRepository.cs:23`

---

## Terminology Reference Table

| Term / Jargon | Full Name / Description | Primary Namespace / Class Reference |
| :--- | :--- | :--- |
| **AAB** | Android App Bundle | `Google.Android.AppBundle.Editor.Internal.BuildTools.AppBundleBuilder` [GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/BuildTools/AppBundleBuilder.cs:36] |
| **PAD** | Play Asset Delivery | `Google.Play.AssetDelivery.PlayAssetDelivery` [GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/PlayAssetDelivery.cs:25] |
| **EDM4U** | External Dependency Manager for Unity | External Unity Tool (`unity-jar-resolver`) [README.md:41] |
| **TCF** | Texture Compression Format | `Google.Android.AppBundle.Editor.Internal.BuildTools.BundletoolHelper` [GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/BuildTools/BundletoolHelper.cs:39] |
| **UPM** | Unity Package Manager | Unity Editor Packaging System [README.md:27] |

*Sources:* `README.md:27-41`, `GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/BuildTools/AppBundleBuilder.cs:36-36`, `GooglePlayPlugins/com.google.android.appbundle/Editor/Scripts/Internal/BuildTools/BundletoolHelper.cs:29-39`, `GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/PlayAssetDelivery.cs:25-25`

---

[← 5.4 Play Billing (Deprecated)](./5.4-play-billing-deprecated.md) | [Wiki Home](./README.md)
