---
title: https://developer.android.com/media/media3/ui/overview
url: https://developer.android.com/media/media3/ui/overview
source: md.txt
---

> Documentation index: https://developer.android.com/media/media3/llms.txt

An app playing media requires user interface components for displaying media and
controlling playback. The Media3 library includes three UI modules that contain
a number of UI components.

To use the [Views-based UI module](https://developer.android.com/media/media3/ui/playerview.md.txt), add the following dependency:

### Kotlin

```kotlin
implementation("androidx.media3:media3-ui:1.11.1")
```

### Groovy

```groovy
implementation "androidx.media3:media3-ui:1.11.1"
```

For Jetpack Compose, choose between the two Compose UI modules (you don't need
to add both, because `media3-ui-compose-material3` depends on
`media3-ui-compose`). See [Getting started with Compose-based UI](https://developer.android.com/media/media3/ui/compose.md.txt) to decide
which one fits your app.

To depend on the [core Jetpack Compose UI module](https://developer.android.com/media/media3/ui/compose-customization.md.txt), add the following
dependency:

### Kotlin

```kotlin
implementation("androidx.media3:media3-ui-compose:1.11.1")
```

### Groovy

```groovy
implementation "androidx.media3:media3-ui-compose:1.11.1"
```

To depend on the [Jetpack Compose UI module with Material3](https://developer.android.com/media/media3/ui/compose-material3.md.txt), add the
following dependency:

### Kotlin

```kotlin
implementation("androidx.media3:media3-ui-compose-material3:1.11.1")
```

### Groovy

```groovy
implementation "androidx.media3:media3-ui-compose-material3:1.11.1"
```

We highly encourage you to develop your app in a Compose-first fashion or
[migrate from using Views](https://developer.android.com/develop/ui/compose/migrate), and to avoid wrapping `PlayerView` in Compose's
`AndroidView`.

> [!NOTE]
> **Note:** The `media3-ui-compose` and `media3-ui-compose-material3` modules are not yet at full parity with `media3-ui`. Continue using `PlayerView` for existing View-based UIs or features without full Compose parity yet, such as built-in controller features (auto-hide controls, settings and track menus, or a fullscreen button), ad overlays (`AdViewProvider`), advanced `SubtitleView` styling, image playback, or spherical and extension GL surfaces.