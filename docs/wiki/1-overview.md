# Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [GooglePlayPlugins/com.google.android.appbundle/package.json](../../GooglePlayPlugins/com.google.android.appbundle/package.json)
- [GooglePlayPlugins/com.google.play.appupdate/README.md](../../GooglePlayPlugins/com.google.play.appupdate/README.md)
- [GooglePlayPlugins/com.google.play.assetdelivery/package.json](../../GooglePlayPlugins/com.google.play.assetdelivery/package.json)
- [GooglePlayPlugins/com.google.play.billing/README.md](../../GooglePlayPlugins/com.google.play.billing/README.md)
- [GooglePlayPlugins/com.google.play.billing/package.json](../../GooglePlayPlugins/com.google.play.billing/package.json)
- [GooglePlayPlugins/com.google.play.common/package.json](../../GooglePlayPlugins/com.google.play.common/package.json)
- [GooglePlayPlugins/com.google.play.core/package.json](../../GooglePlayPlugins/com.google.play.core/package.json)
- [GooglePlayPlugins/com.google.play.instant/package.json](../../GooglePlayPlugins/com.google.play.instant/package.json)
- [README.md](../../README.md)

</details>



The Google Play Plugins for Unity repository provides C# APIs to access various Google Play services at runtime from within the Unity Engine, alongside Unity Editor features for building, configuring, and publishing applications on the [Google Play Console](//play.google.com/console) [`README.md:1-8`](../../README.md#L1-L8). These plugins support Unity 2018.4 or later (as well as Unity 2017.4.40), enforcing modern 64-bit native library compliance [`README.md:10-21`](../../README.md#L10-L21).

## Modular Plugin Architecture

The repository is structured around a modular architecture comprising feature plugins (which add distinct Google Play service capabilities) and support plugins (which supply shared runtime logic and core dependencies). 

The eight core packages included in the repository are:
- **Android App Bundle** (`com.google.android.appbundle`): Provides foundational build pipeline support for generating Android App Bundles (AABs) [`README.md:50-61`](../../README.md#L50-L61).
- **Play Asset Delivery** (`com.google.play.assetdelivery`): Enables AssetBundle and asset delivery via Play Asset Delivery [`README.md:63-74`](../../README.md#L63-L74).
- **Play In-App Review** (`com.google.play.review`): Lets users submit ratings and reviews without leaving the app [`README.md:76-86`](../../README.md#L76-L86).
- **Play In-App Update** (`com.google.play.appupdate`): Manages flexible and immediate app updates [`README.md:88-99`](../../README.md#L88-L99).
- **Play Instant** (`com.google.play.instant`): Simplifies conversion of Unity projects into Google Play Instant apps [`README.md:101-113`](../../README.md#L101-L113).
- **Play Common** (`com.google.play.common`): Provides shared utility classes and manifest handlers [`README.md:120-125`](../../README.md#L120-L125).
- **Play Core** (`com.google.play.core`): Bundles the Play Core library bindings required by dependent plugins [`README.md:127-133`](../../README.md#L127-L133).
- **Play Billing** (`com.google.play.billing`): Deprecated package integrating the Google Play Billing Library v3 [`README.md:135-156`](../../README.md#L135-L156).

### Diagram: Modular Plugin Architecture

```mermaid
graph TD
    AppBundle["com.google.android.appbundle"] --> PlayCommon["com.google.play.common"]
    AppBundle --> PlayCore["com.google.play.core"]
    PlayCommon --> PlayInstant["com.google.play.instant"]
    PlayCore --> AssetDelivery["com.google.play.assetdelivery"]
    PlayCommon --> AssetDelivery
    AppBundle --> Billing["com.google.play.billing"]
    Billing --> UnityPurchasing["com.unity.purchasing"]
    AppBundle --> Review["com.google.play.review"]
    AppBundle --> AppUpdate["com.google.play.appupdate"]

    subgraph "Feature Plugins"
        AssetDelivery
        PlayInstant
        Review
        AppUpdate
        Billing
    end

    subgraph "Support / Foundation Plugins"
        AppBundle
        PlayCommon
        PlayCore
    end
```
*Sources: [`README.md:50-156`](../../README.md#L50-L156), [`GooglePlayPlugins/com.google.play.assetdelivery/package.json:1-14`](../../GooglePlayPlugins/com.google.play.assetdelivery/package.json#L1-L14), [`GooglePlayPlugins/com.google.play.billing/package.json:1-14`](../../GooglePlayPlugins/com.google.play.billing/package.json#L1-L14)*

---

## Getting Started & Dependency Management

Obtaining and installing the plugins can be performed via Unity Package Manager (.tgz files), `.unitypackage` archives, or direct repository cloning [`README.md:23-35`](../../README.md#L23-L35). For projects utilizing `git clone` directly into the `Assets` folder, the External Dependency Manager for Unity (EDM4U) must be installed to resolve essential Java dependencies such as the Play Core library [`README.md:36-44`](../../README.md#L36-L44). 

For detailed installation instructions, EDM4U configuration, `mainTemplate.gradle` patching, and resolving Play Core library conflicts, see [Getting Started & Dependency Management](./1.1-getting-started-and-dependency-management.md).

*Sources: [`README.md:23-44`](../../README.md#L23-L44)*

---

## Package Architecture & Versioning

The packages maintain a synchronized versioning scheme (predominantly version `1.6.0` across standard feature and support packages) and declare strict dependency trees inside their respective `package.json` descriptors [`GooglePlayPlugins/com.google.android.appbundle/package.json:1-10`](../../GooglePlayPlugins/com.google.android.appbundle/package.json#L1-L10), [`GooglePlayPlugins/com.google.play.assetdelivery/package.json:1-14`](../../GooglePlayPlugins/com.google.play.assetdelivery/package.json#L1-L14). They share uniform Unity editor compatibility bounds and Proguard configuration rules to ensure proper code shrinking behavior on Android builds.

For details on package dependency hierarchies, version synchronization, and shared Proguard rules, see [Package Architecture & Versioning](./1.2-package-architecture-and-versioning.md).

### Diagram: Installation and Dependency Resolution Pipeline

```mermaid
graph LR
    UserChoice["Download Method"] --> |UPM/tgz| UPMResolver["Unity Package Manager"]
    UserChoice --> |Git Clone| EDMResolver["EDM4U Jar Resolver"]
    UPMResolver --> PackageJson["package.json Hierarchy"]
    EDMResolver --> GradlePatch["mainTemplate.gradle Patching"]
    PackageJson --> AndroidBuild["Android Build Pipeline"]
    GradlePatch --> AndroidBuild

    subgraph "Code Entities"
        PackageJson
        GradlePatch
    end
```
*Sources: [`README.md:23-44`](../../README.md#L23-L44), [`GooglePlayPlugins/com.google.play.core/package.json:1-14`](../../GooglePlayPlugins/com.google.play.core/package.json#L1-L14)*

*Sources: [`README.md:23-44`](../../README.md#L23-L44), [`GooglePlayPlugins/com.google.play.core/package.json:1-14`](../../GooglePlayPlugins/com.google.play.core/package.json#L1-L14)*

---

[Wiki Home](./README.md) | [1.1 Getting Started & Dependency Management →](./1.1-getting-started-and-dependency-management.md)
