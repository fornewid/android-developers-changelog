---
title: https://developer.android.com/media/media3/ui/overview
url: https://developer.android.com/media/media3/ui/overview
source: md.txt
---

> Documentation index: https://developer.android.com/media/media3/llms.txt

An app playing media requires user interface components for displaying media and
controlling playback. The Media3 library includes two UI modules that contain a
number of UI components.

To use the [Views-based UI module](https://developer.android.com/media/media3/ui/playerview.md.txt), add the following dependency:

### Kotlin

```kotlin
implementation("androidx.media3:media3-ui:1.11.1")
```

### Groovy

```groovy
implementation "androidx.media3:media3-ui:1.11.1"
```

To depend on the [Jetpack Compose-based UI module](https://developer.android.com/media/media3/ui/compose-material3.md.txt), add the following
dependency:

### Kotlin

```kotlin
implementation("androidx.media3:media3-ui-compose:1.11.1")
```

### Groovy

```groovy
implementation "androidx.media3:media3-ui-compose:1.11.1"
```

To depend on the [Jetpack Compose-based UI module with Material3](https://developer.android.com/media/media3/ui/compose-customization.md.txt), add the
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
[migrate from using Views](https://developer.android.com/develop/ui/compose/migrate).

**Note:** The `media3-ui-compose` and `media3-ui-compose-material3` modules are
not yet at parity with the `media3-ui` module.