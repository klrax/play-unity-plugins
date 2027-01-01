# Play Asset Delivery

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [GooglePlayPlugins/com.google.android.appbundle/README.md](../../GooglePlayPlugins/com.google.android.appbundle/README.md)
- [GooglePlayPlugins/com.google.play.assetdelivery/CHANGELOG.md](../../GooglePlayPlugins/com.google.play.assetdelivery/CHANGELOG.md)
- [GooglePlayPlugins/com.google.play.assetdelivery/README.md](../../GooglePlayPlugins/com.google.play.assetdelivery/README.md)
- [GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/Internal/PlayAssetBundleRequestImpl.cs](../../GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/Internal/PlayAssetBundleRequestImpl.cs)
- [GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/Internal/PlayAssetDeliveryInternal.cs](../../GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/Internal/PlayAssetDeliveryInternal.cs)
- [GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/Internal/PlayRequestRepository.cs](../../GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/Internal/PlayRequestRepository.cs)
- [GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/PlayAssetDelivery.cs](../../GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/PlayAssetDelivery.cs)
- [GooglePlayPlugins/com.google.play.common/CHANGELOG.md](../../GooglePlayPlugins/com.google.play.common/CHANGELOG.md)
- [GooglePlayPlugins/com.google.play.core/README.md](../../GooglePlayPlugins/com.google.play.core/README.md)
- [GooglePlayPlugins/com.google.play.instant/CHANGELOG.md](../../GooglePlayPlugins/com.google.play.instant/CHANGELOG.md)
- [GooglePlayPlugins/com.google.play.instant/README.md](../../GooglePlayPlugins/com.google.play.instant/README.md)

</details>



## Purpose and Scope

This wiki page provides a high-level overview of `com.google.play.assetdelivery`, the Unity plugin package that enables runtime retrieval of Android asset packs and AssetBundles via Google Play Asset Delivery [`GooglePlayPlugins/com.google.play.assetdelivery/README.md:1-8`](../../GooglePlayPlugins/com.google.play.assetdelivery/README.md#L1-L8). 

As a parent page, this document outlines the core architecture, request handling flows, native integration layers, and sample applications. For deep technical details, refer to the following child pages:
- **Runtime API & Request Lifecycle** (#3.1)
- **Native Bridge & Update Handling** (#3.2)
- **Asset Delivery Sample Projects** (#3.3)

Sources:
- `GooglePlayPlugins/com.google.play.assetdelivery/README.md:1-8`

---

## Architecture and Core Components

The Play Asset Delivery plugin bridges C# client calls in Unity with the underlying Android Play Core Java libraries. The primary entry point is the static `PlayAssetDelivery` class [`GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/PlayAssetDelivery.cs:22-42`](../../GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/PlayAssetDelivery.cs#L22-L42), which delegates execution to `PlayAssetDeliveryInternal` [`GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/Internal/PlayAssetDeliveryInternal.cs:25-47`](../../GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/Internal/PlayAssetDeliveryInternal.cs#L25-L47). Active requests are tracked via `PlayRequestRepository` [`GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/Internal/PlayRequestRepository.cs:20-24`](../../GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/Internal/PlayRequestRepository.cs#L20-L24), while `AssetDeliveryUpdateHandler` monitors runtime state changes [`GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/Internal/PlayAssetDeliveryInternal.cs:36-47`](../../GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/Internal/PlayAssetDeliveryInternal.cs#L36-L47).

```mermaid
graph TD
    subgraph "Natural Language Space: Client & System Layers"
        A["Client Unity Script"] --> B["PlayAssetDelivery API"]
        B --> C["Internal Dispatcher"]
        C --> D["Native Play Core Java Bridge"]
    end

    subgraph "Code Entity Space: C# Classes"
        A_Code["MonoBehaviour / App Code"] --> B_Code["Google.Play.AssetDelivery.PlayAssetDelivery"]
        B_Code --> C_Code["Google.Play.AssetDelivery.Internal.PlayAssetDeliveryInternal"]
        C_Code --> D_Code["Google.Play.Core.Internal.AssetPackManager"]
    end

    A -.-> A_Code
    B -.-> B_Code
    C -.-> C_Code
    D -.-> D_Code
```
*Figure 1: Architectural mapping from natural language runtime concepts to C# code entities.*

Sources:
- `GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/PlayAssetDelivery.cs:22-42`
- `GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/Internal/PlayAssetDeliveryInternal.cs:25-47`
- `GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/Internal/PlayRequestRepository.cs:20-24`

---

## Runtime API & Request Lifecycle

The C# runtime API exposes asynchronous operations for checking download status, retrieving individual asset packs, bundling asset pack requests into batches, querying download sizes, and cleaning up storage [`GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/PlayAssetDelivery.cs:34-122`](../../GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/PlayAssetDelivery.cs#L34-L122). 

When an asset pack or AssetBundle is requested, `PlayAssetDeliveryInternal` initializes corresponding request instances—such as `PlayAssetBundleRequestImpl` and `PlayAssetPackRequestImpl`—and registers them in `PlayRequestRepository` [`GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/Internal/PlayAssetDeliveryInternal.cs:54-96`](../../GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/Internal/PlayAssetDeliveryInternal.cs#L54-L96).

```mermaid
graph TD
    subgraph "Natural Language Space: Request Processing"
        Req["Retrieve Asset Request"] --> Init["Initialize Request Repository"]
        Init --> Track["Monitor Download Progress"]
        Track --> Complete["Load AssetBundle / Notify Ready"]
    end

    subgraph "Code Entity Space: Request Classes"
        Req_Code["PlayAssetDelivery.RetrieveAssetBundleAsync()"] --> Init_Code["PlayRequestRepository.AddAssetBundleRequest()"]
        Init_Code --> Track_Code["PlayAssetBundleRequestImpl"]
        Track_Code --> Complete_Code["PlayAssetBundleRequestImpl.OnLoadingFinished()"]
    end

    Req -.-> Req_Code
    Init -.-> Init_Code
    Track -.-> Track_Code
    Complete -.-> Complete_Code
```
*Figure 2: Request lifecycle mapping from asynchronous initiation to completion.*

For full details on request states, error handling codes, and `AssetLocation` lookups, see [Runtime API & Request Lifecycle](./3.1-runtime-api-and-request-lifecycle.md).

Sources:
- `GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/PlayAssetDelivery.cs:34-122`
- `GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/Internal/PlayAssetDeliveryInternal.cs:54-96`
- `GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/Internal/PlayAssetBundleRequestImpl.cs:21-37`
- `GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/Internal/PlayRequestRepository.cs:20-44`

---

## Native Bridge & Update Handling

Beneath the C# interface lies a robust JNI bridge connecting Unity to the native Android `AssetPackManager` [`GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/Internal/PlayAssetDeliveryInternal.cs:36-44`](../../GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/Internal/PlayAssetDeliveryInternal.cs#L36-L44). Status updates received from the Play Core library are processed asynchronously and translated into Unity-compatible events using `PlayCoreTranslator` and `AssetDeliveryUpdateHandler`.

For details on the underlying Java bridge architecture, state listeners, and update dispatching, see [Native Bridge & Update Handling](./3.2-native-bridge-and-update-handling.md).

Sources:
- `GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/Internal/PlayAssetDeliveryInternal.cs:36-47`

---

## Asset Delivery Sample Projects

The repository includes complete sample implementations under `GooglePlayPluginSamples/com.google.play.assetdelivery` [`GooglePlayPlugins/com.google.play.assetdelivery/CHANGELOG.md:26-31`](../../GooglePlayPlugins/com.google.play.assetdelivery/CHANGELOG.md#L26-L31). These reference applications demonstrate how to build and configure asset packs, execute batch requests via `AssetDeliveryDemo` [`GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/PlayAssetDelivery.cs:91-94`](../../GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/PlayAssetDelivery.cs#L91-L94), and implement Texture Compression Format (TCF) multi-targeting.

For information on setting up and running the sample scenes, see [Asset Delivery Sample Projects](./3.3-asset-delivery-sample-projects.md).

Sources:
- `GooglePlayPlugins/com.google.play.assetdelivery/CHANGELOG.md:26-31`
- `GooglePlayPlugins/com.google.play.assetdelivery/Runtime/Scripts/PlayAssetDelivery.cs:91-94`

---

[← 2.3 Asset Pack Configuration & Serialization](./2.3-asset-pack-configuration-and-serialization.md) | [Wiki Home](./README.md) | [3.1 Runtime API & Request Lifecycle →](./3.1-runtime-api-and-request-lifecycle.md)
