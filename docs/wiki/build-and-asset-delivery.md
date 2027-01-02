# Build Pipeline & Asset Delivery

## Android App Bundle (`com.google.android.appbundle`)

Located under [`GooglePlayPlugins/com.google.android.appbundle`](../../GooglePlayPlugins/com.google.android.appbundle):

- **Compilation & Publishing**: Automates Android App Bundle (`.aab`) builds from Unity Editor, invoking Java `bundletool` and Android SDK tools.
- **Asset Pack Configuration**: Serializes install-time, fast-follow, and on-demand Asset Pack configs, including Texture Compression Format (TCF) multi-targeting and `DoNotPackage` safeguards.

## Play Asset Delivery (`com.google.play.assetdelivery`)

Located under [`GooglePlayPlugins/com.google.play.assetdelivery`](../../GooglePlayPlugins/com.google.play.assetdelivery):

- **Runtime API**: Replaces legacy OBB expansion files with asynchronous `PlayAssetDelivery` requests for AssetBundles and raw asset packs.
- **Native Bridge**: Marshals callbacks and download progress/state updates between C# and the native Android Play Core library.
- **Samples**: Reference scenes and scripts live under [`GooglePlayPluginSamples/`](../../GooglePlayPluginSamples).

---

[Wiki Home](./README.md) | [Instant Apps & Play Core Features →](./instant-and-play-core.md)
