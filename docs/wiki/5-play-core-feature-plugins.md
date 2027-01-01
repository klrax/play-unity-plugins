# Play Core Feature Plugins

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [GooglePlayPlugins/com.google.play.appupdate/CHANGELOG.md](../../GooglePlayPlugins/com.google.play.appupdate/CHANGELOG.md)
- [GooglePlayPlugins/com.google.play.billing/CHANGELOG.md](../../GooglePlayPlugins/com.google.play.billing/CHANGELOG.md)
- [GooglePlayPlugins/com.google.play.core/CHANGELOG.md](../../GooglePlayPlugins/com.google.play.core/CHANGELOG.md)
- [GooglePlayPlugins/com.google.play.review/CHANGELOG.md](../../GooglePlayPlugins/com.google.play.review/CHANGELOG.md)

</details>



## Purpose and Scope

This section provides a high-level architectural overview of the runtime Google Play feature plugins and their shared foundations within the `klrax/play-unity-plugins` repository. The Google Play feature plugins empower Unity applications to interact with Google Play services directly at runtime, supporting asynchronous operations, update management, in-app reviews, and legacy billing integrations. 

Because this is a parent overview page, deep technical implementations, class internals, and step-by-step API guides are deferred to the respective child pages. Refer to the specific child sections below for detailed documentation.

Sources:
- `GooglePlayPlugins/com.google.play.core/CHANGELOG.md:1-42`
- `GooglePlayPlugins/com.google.play.appupdate/CHANGELOG.md:1-16`

```mermaid
graph TD
    sub-title "Plugin Architecture Hierarchy"
    CorePackage["com.google.play.core"]
    CommonPackage["com.google.play.common"]
    AppUpdatePackage["com.google.play.appupdate"]
    ReviewPackage["com.google.play.review"]
    BillingPackage["com.google.play.billing"]

    CorePackage --> CommonPackage
    CorePackage --> AppUpdatePackage
    CorePackage --> ReviewPackage
    CorePackage --> BillingPackage
```

Sources:
- `GooglePlayPlugins/com.google.play.core/CHANGELOG.md:1-8`
- `GooglePlayPlugins/com.google.play.billing/CHANGELOG.md:1-8`

---

## 5.1. Play Core & Common Foundations

The foundational packages `com.google.play.core` and `com.google.play.common` establish the shared runtime infrastructure utilized across all feature plugins. These modules manage asynchronous task handling, event bridging between Android Java callbacks and Unity C# threads, and common UI overlays such as loading screens. Historically bundling native `.aar` libraries, recent versions leverage the External Dependency Manager for Unity (EDM4U) to resolve Java dependencies cleanly [GooglePlayPlugins/com.google.play.core/CHANGELOG.md:3-8] and supply standard Proguard configurations.

For detailed documentation on `PlayCoreEventHandler`, `PlayCoreOnSuccessListener`, `PlayCoreOnFailureListener`, `PlayAsyncOperation`, `LoadingScreen`, and Proguard rules, see [Play Core & Common Foundations](./5.1-play-core-and-common-foundations.md).

Sources:
- `GooglePlayPlugins/com.google.play.core/CHANGELOG.md:1-42`

---

## 5.2. In-App Updates

The `com.google.play.appupdate` plugin exposes runtime APIs that allow Unity applications to prompt users for updates without leaving the game or navigating out to the Play Store app. It supports both flexible updates (downloading in the background while the user plays) and immediate updates (full-screen blocking updates required before app continuation). 

For detailed implementation guides regarding `AppUpdateInfo`, `AppUpdateRequest`, and `AppUpdateStateListener`, see [In-App Updates](./5.2-in-app-updates.md).

Sources:
- `GooglePlayPlugins/com.google.play.appupdate/CHANGELOG.md:1-16`

---

## 5.3. In-App Reviews

The `com.google.play.review` plugin provides a streamlined wrapper enabling developers to prompt users to submit Play Store ratings and reviews directly inside the Unity application context. This reduces friction by eliminating context switching out of the game loop.

For detailed APIs covering `ReviewManager`, `PlayReviewInfo`, and `ReviewErrorCode`, see [In-App Reviews](./5.3-in-app-reviews.md).

Sources:
- `GooglePlayPlugins/com.google.play.review/CHANGELOG.md:1-22`

---

## 5.4. Play Billing (Deprecated)

The `com.google.play.billing` plugin implements Google Play Billing Library v3 integration for Unity applications [GooglePlayPlugins/com.google.play.billing/CHANGELOG.md:15-17]. Note that this plugin has been officially deprecated in favor of native solutions or newer billing integrations [GooglePlayPlugins/com.google.play.billing/CHANGELOG.md:3-8], but remains part of the package repository for legacy support and Unity IAP interoperability [GooglePlayPlugins/com.google.play.billing/CHANGELOG.md:19-27].

For detailed documentation on `GooglePlayStoreImpl`, `GooglePlayStoreModule`, `GooglePlayBilling.aar`, Unity IAP interoperability, and proration modes, see [Play Billing (Deprecated)](./5.4-play-billing-deprecated.md).

Sources:
- `GooglePlayPlugins/com.google.play.billing/CHANGELOG.md:1-44`

```mermaid
graph TD
    sub-title "Feature Plugin Event Flow"
    UnityClient["Unity C# Client Script"] --> FeatureManager["Play Feature Manager (AppUpdate/Review/Billing)"]
    FeatureManager --> CommonBridge["PlayCoreEventHandler & PlayAsyncOperation"]
    CommonBridge --> JavaSDK["Android Java Play Core SDK"]
    JavaSDK --> PlayStore["Google Play Store Services"]
```

Sources:
- `GooglePlayPlugins/com.google.play.core/CHANGELOG.md:1-42`
- `GooglePlayPlugins/com.google.play.billing/CHANGELOG.md:1-44`
- `GooglePlayPlugins/com.google.play.review/CHANGELOG.md:1-22`
- `GooglePlayPlugins/com.google.play.appupdate/CHANGELOG.md:1-16`

---

[← 4.2 Manifest Transformation & Deployment](./4.2-manifest-transformation-and-deployment.md) | [Wiki Home](./README.md) | [5.1 Play Core & Common Foundations →](./5.1-play-core-and-common-foundations.md)
