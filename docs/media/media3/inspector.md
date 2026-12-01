---
title: https://developer.android.com/media/media3/inspector
url: https://developer.android.com/media/media3/inspector
source: md.txt
---

> Documentation index: https://developer.android.com/media/media3/inspector/llms.txt

The `androidx.media3.inspector` module lets you *inspect* media files by
extracting information from them. You don't need to instantiate a full player,
which makes the module ideal for *non-playback* scenarios.

This module includes the following APIs:

- [`MetadataRetriever`](https://developer.android.com/reference/androidx/media3/inspector/MetadataRetriever.md.txt): Retrieves high-level [**metadata**](https://developer.android.com/media/media3/inspector/retrieve-metadata.md.txt).
- [`FrameExtractor`](https://developer.android.com/reference/androidx/media3/inspector/frame/FrameExtractor.md.txt): Extracts individual [**decoded video frames and
  thumbnails**](https://developer.android.com/media/media3/inspector/extract-frames).
- [`MediaExtractorCompat`](https://developer.android.com/reference/androidx/media3/inspector/MediaExtractorCompat.md.txt): Extracts raw, [**encoded media samples**](https://developer.android.com/media/media3/inspector/extract-samples.md.txt).

## Getting started

Add the dependencies for the required modules:

### Kotlin

```kotlin
implementation("androidx.media3:media3-inspector:1.11.1")
implementation("androidx.media3:media3-inspector-frame:1.11.1")
```

### Groovy

```groovy
implementation "androidx.media3:media3-inspector:1.11.1"
implementation "androidx.media3:media3-inspector-frame:1.11.1"
```

If you are migrating your app from platform APIs, these features provide
equivalent functionality:

| **Functionality** | **Platform API** | **Media3 API** |
|---|---|---|
| Metadata retrieval | [`MediaMetadataRetriever`](https://developer.android.com/reference/android/media/MediaMetadataRetriever.md.txt) | [`MetadataRetriever`](https://developer.android.com/reference/androidx/media3/inspector/MetadataRetriever.md.txt) |
| Frame extraction | [`MediaMetadataRetriever`](https://developer.android.com/reference/android/media/MediaMetadataRetriever.md.txt) | [`FrameExtractor`](https://developer.android.com/reference/androidx/media3/inspector/frame/FrameExtractor.md.txt) |
| Sample extraction | [`MediaExtractor`](https://developer.android.com/reference/android/media/MediaExtractor.md.txt) | [`MediaExtractorCompat`](https://developer.android.com/reference/androidx/media3/inspector/MediaExtractorCompat.md.txt) |