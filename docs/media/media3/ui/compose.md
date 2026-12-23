---
title: https://developer.android.com/media/media3/ui/compose
url: https://developer.android.com/media/media3/ui/compose
source: md.txt
---

> Documentation index: https://developer.android.com/media/media3/llms.txt

## Add the dependency

The Media3 library includes two Jetpack Compose-based UI modules. You don't have
to add both of them because the Material3 one depends on the core one.

### Kotlin

```kotlin
// Include only one of the following dependencies
implementation("androidx.media3:media3-ui-compose:1.11.2")
implementation("androidx.media3:media3-ui-compose-material3:1.11.2")
```

### Groovy

```groovy
// Include only one of the following dependencies
implementation "androidx.media3:media3-ui-compose:1.11.2"
implementation "androidx.media3:media3-ui-compose-material3:1.11.2"
```

We highly encourage you to develop your app in a Compose-first fashion or
[migrate from using Views](https://developer.android.com/develop/ui/compose/migrate).

> [!NOTE]
> **Note:** Media3 Compose UI APIs are annotated with [`@UnstableApi`](https://developer.android.com/reference/kotlin/androidx/media3/common/util/UnstableApi.md.txt) (opt in with `@OptIn(UnstableApi::class)`). Customizable overloads of [`Player`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/Player.composable.md.txt) and [`ProgressSlider`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/indicator/ProgressSlider.composable.md.txt) are also annotated with [`@ExperimentalApi`](https://developer.android.com/reference/kotlin/androidx/media3/common/util/ExperimentalApi.md.txt), which itself requires `@UnstableApi`, so opt in to both with `@OptIn(UnstableApi::class, ExperimentalApi::class)`. See [opting in to unstable APIs](https://developer.android.com/media/media3/exoplayer/troubleshooting.md.txt#unstable-api-lint-errors) for details on Media3 opt-in annotations.

## Fully Compose demo app

You can find a [demo app written fully in Compose](https://github.com/androidx/media/tree/release/demos/compose) that avoids
interoperability solutions like wrapping [`PlayerView`](https://developer.android.com/reference/androidx/media3/ui/PlayerView.md.txt) in [`AndroidView`](https://developer.android.com/reference/kotlin/androidx/compose/ui/viewinterop/AndroidView.composable.md.txt). The
demo app combines ready-to-use components from `media3-ui-compose-material3`
(such as [`Player`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/Player.composable.md.txt), [`PlayerDefaults`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/PlayerDefaults.md.txt), buttons, and indicators) with state
holders and foundational components from `media3-ui-compose` and the
[Compose Material3](https://developer.android.com/develop/ui/compose/designsystems/material3.md.txt) library.

## Which library do I need?

Depending on the level of customization you require, you can choose between two
Media3 Compose libraries. To understand the difference, it helps to think about
the [UI state production pipeline](https://developer.android.com/topic/architecture/ui-layer/stateholders.md.txt#ui-state-production-pipeline): `Business logic → UI logic → UI`.

**Use `media3-ui-compose` for full control over your UI components.**

This library provides the `Business logic → UI logic` connection. It contains
foundational components like [`PlayerSurface`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/PlayerSurface.composable), [`ContentFrame`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/ContentFrame.composable.md.txt), and
[`Artwork`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/Artwork.composable.md.txt), unstyled state-container composables, and state holder classes
(for example, [`PlayPauseButtonState`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/state/PlayPauseButtonState.md.txt), [`CurrentMediaItemState`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/state/CurrentMediaItemState.md.txt),
[`PlaylistState`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/state/PlaylistState.md.txt), [`ErrorState`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/state/ErrorState.md.txt)) that convert `Player` state into UI state.

This library does **not** provide ready-to-use Material Design components. You
are responsible for building your own UI components and styling them. It gives
you maximum control over the look and feel, making it ideal if you have a highly
custom design system.

**Use `media3-ui-compose-material3` for faster integration with Material
Design.**

This library provides the final `UI` part of the pipeline. It depends on
`media3-ui-compose` and includes prebuilt composable functions that are styled
with [Material3 components](https://m3.material.io/components), including the [`Player`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/Player.composable.md.txt) and [`MiniController`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/MiniController.composable.md.txt)
composables. The [`Player`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/Player.composable.md.txt) composable offers a complete media playback
experience with video, artwork, subtitles, error overlays, controls, and a
progress bar, which you can further customize using [`PlayerDefaults`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/PlayerDefaults.md.txt). The
[`MiniController`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/MiniController.composable.md.txt) composable provides a compact affordance to control the
player while displaying information about the current media item. It eliminates
the need for you to build your own buttons and other UI elements from scratch.
You can still customize the theme, colors, and icons of these components, but
the core implementation is provided for you.

## At a glance

| Feature | `media3-ui-compose` | `media3-ui-compose-material3` |
|---|---|---|
| **UI Components** | Foundational elements like `PlayerSurface`, `ContentFrame`, and `Artwork`, plus unstyled state containers, but **no** pre-styled buttons or controls. | Provides the [`Player`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/Player.composable.md.txt) and [`MiniController`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/MiniController.composable.md.txt) composables and a full set of prebuilt, Material3-styled composables like `PlayPauseButton`, `SeekBackButton`, `PositionAndDurationText`, [`ErrorText`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/text/ErrorText.composable.md.txt), etc. |
| **State Management** | Provides `remember...State` holders to manage the logic. | Manages state internally, but you can still access the state holders if you need to. |
| **Dependencies** | `androidx.compose.foundation` | `media3-ui-compose`, `androidx.compose.material3` |
| **Primary Use Case** | Building a player UI with a custom design system. Full control over the look and feel. | Quickly building a player UI that follows Material Design 3 guidelines. |

## Related guides

- [Material3 Compose](https://developer.android.com/media/media3/ui/compose-material3.md.txt): Use prebuilt Material3 composables such as `Player`, `MiniController`, buttons, and progress indicators.
- [Core Compose](https://developer.android.com/media/media3/ui/compose-customization.md.txt): Customize `Player` slots or build a custom player UI with `media3-ui-compose` state holders and foundational components.
- [Scale media content across form factors](https://developer.android.com/media/media3/ui/compose-scaling.md.txt): Learn how to handle edge-to-edge insets, dynamic window sizes, and content scaling across phones, foldables, and tablets.