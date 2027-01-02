# play-unity-plugins — Documentation

Unity Package Manager (UPM) plugins providing C# APIs and Android Editor build tooling for Google Play services in Unity (**Android App Bundles**, **Play Asset Delivery**, **Google Play Instant**, **In-App Updates**, and **In-App Reviews**).

## Package Architecture

```mermaid
graph TD
    Common["com.google.play.common"] --> Core["com.google.play.core"]
    Core --> PAD["com.google.play.assetdelivery"]
    Core --> Update["com.google.play.appupdate"]
    Core --> Review["com.google.play.review"]
    AAB["com.google.android.appbundle"] --> PAD
    AAB --> Instant["com.google.play.instant"]
```

## Quick Start

Import the `.unitypackage` releases or reference individual UPM packages under [`GooglePlayPlugins/`](../../GooglePlayPlugins). External Android Gradle/AAR dependencies are resolved via **EDM4U** (External Dependency Manager for Unity). See [`README.md`](../../README.md) for installation steps.

## Pages

- [Build Pipeline & Asset Delivery](./build-and-asset-delivery.md) — Android App Bundle (`bundletool`), Asset Packs, and Play Asset Delivery runtime
- [Instant Apps & Play Core Features](./instant-and-play-core.md) — Google Play Instant, In-App Updates, In-App Reviews, and deprecated Play Billing
