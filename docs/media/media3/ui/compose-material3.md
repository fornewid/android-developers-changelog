---
title: https://developer.android.com/media/media3/ui/compose-material3
url: https://developer.android.com/media/media3/ui/compose-material3
source: md.txt
---

> Documentation index: https://developer.android.com/media/media3/llms.txt

The `media3-ui-compose-material3` library provides a [`Player`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/Player.composable.md.txt) Composable that
shows player controls, a progress bar, subtitles, error overlays, and the
current media content (video or artwork). It handles both state management and
Material3 styling internally. For more information on which library to use, see
the [Media3 Compose overview](https://developer.android.com/media/media3/ui/compose.md.txt). To learn how to configure content scaling, adapt
to changing window sizes, and avoid system bar collisions in edge-to-edge
layouts, see [Scale media content across form factors](https://developer.android.com/media/media3/ui/compose-scaling.md.txt).

Use the `@ExperimentalApi` overload with `showControls` to show and hide
controls (for example, on tap) or customize the player's slots:


```kotlin
@Composable
fun Material3Player(player: Player, modifier: Modifier = Modifier) {
  var showControls by remember { mutableStateOf(true) }
  Player(
    player = player,
    modifier = modifier.clickable { showControls = !showControls },
    showControls = showControls,
  )
}
```

<br />

If you don't need playback controls, you can use the two-argument
`Player(player, modifier)` overload, which keeps controls hidden so they don't
occlude the video. To see the `Player` slot diagrams and customize individual
slots with [`PlayerDefaults`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/PlayerDefaults.md.txt), see
[Customize the `Player` composable](https://developer.android.com/media/media3/ui/compose-customization.md.txt#customize-player).

You can also compose individual Material3 buttons and progress components into
your own layouts:


```kotlin
// The library provides styled UI components
Row {
  SeekBackButton(player)
  PlayPauseButton(player)
  SeekForwardButton(player)
}
```

<br />


```kotlin
// You can rearrange the composables into a layout that suits your needs
@Composable
fun PlayerProgressControlsLeftAligned(player: Player) {
  Row(verticalAlignment = Alignment.CenterVertically) {
    PositionAndDurationText(player)
    ProgressSlider(player, Modifier.weight(1f))
  }
}

@Composable
fun PlayerProgressControlsCenterAligned(player: Player) {
  Row(verticalAlignment = Alignment.CenterVertically) {
    PositionText(player)
    ProgressSlider(player, Modifier.weight(1f))
    DurationText(player)
  }
}
```

<br />

### Customize the Material3 Components

While `media3-ui-compose-material3` provides components that follow Material3
Design, you still have full control over theming. You can customize colors,
typography, and shapes by wrapping your player UI in a `MaterialTheme`, or pass
explicit color and tint parameters directly to individual components.

For example, to change the active track and thumb color of the
[`ProgressSlider`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/indicator/ProgressSlider.composable.md.txt), you can provide a custom `colorScheme`:


```kotlin
MaterialTheme(
  colorScheme =
    lightColorScheme(
      primary = Color.Red // Change the active track and thumb color for the slider
    )
) {
  // The ProgressSlider will now use the custom primary color
  ProgressSlider(player)
}
```

<br />

### Available Material3 Components

The `media3-ui-compose-material3` library provides a set of prebuilt composables
for common player controls. Here are some of the components you can use directly
in your app:

| Component | Description |
|---|---|
| [`Player`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/Player.composable.md.txt) | A player with controls, a progress bar, subtitles, an error overlay, and a content frame for video or artwork. |
| [`PlayerDefaults`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/PlayerDefaults.md.txt) | Default layouts (`TopControls`, `CenterControls`, `BottomControls`, and `ErrorOverlay`) for customizing [`Player`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/Player.composable.md.txt). |
| [`MiniController`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/MiniController.composable.md.txt) | A compact playback controller bar that displays artwork, media metadata, playback controls, and a progress indicator. |
| [`PlayPauseButton`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/buttons/PlayPauseButton.composable.md.txt) | A button that toggles between play and pause, and shows buffering, replay, and retry states. |
| [`SeekBackButton`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/buttons/SeekBackButton.composable.md.txt) | A button to seek backward by a defined increment. |
| [`SeekForwardButton`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/buttons/SeekForwardButton.composable.md.txt) | A button to seek forward by a defined increment. |
| [`NextButton`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/buttons/NextButton.composable.md.txt) | A button to seek to the next media item. |
| [`PreviousButton`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/buttons/PreviousButton.composable.md.txt) | A button to seek to the previous media item. |
| [`RepeatButton`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/buttons/RepeatButton.composable.md.txt) | A button to cycle through repeat modes. |
| [`ShuffleButton`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/buttons/ShuffleButton.composable.md.txt) | A button to toggle shuffle mode. |
| [`MuteButton`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/buttons/MuteButton.composable.md.txt) | A button to mute and unmute the player. |
| [`PlaybackSpeedToggleButton`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/buttons/PlaybackSpeedToggleButton.composable.md.txt) | A button that cycles through a list of playback speeds. |
| [`LiveButton`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/buttons/LiveButton.composable.md.txt) | A button that indicates whether playback of a livestream is at the live edge, and seeks to the live edge when tapped. Style its enabled and disabled colors with [`LiveButtonDefaults`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/buttons/LiveButtonDefaults.md.txt). |
| [`TimeText`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/indicator/TimeText.composable.md.txt) | A configurable text composable that displays playback timestamps using a [`TimeFormat`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/indicator/TimeFormat.md.txt). |
| [`PositionAndDurationText`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/indicator/PositionAndDurationText.composable) | A text composable that displays the current position and total duration. |
| [`PositionText`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/indicator/PositionText.composable.md.txt) | A text composable that displays the current position. |
| [`DurationText`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/indicator/DurationText.composable.md.txt) | A text composable that displays the total duration. |
| [`RemainingDurationText`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/indicator/RemainingDurationText.composable.md.txt) | A text composable that displays the remaining duration. |
| [`ProgressSlider`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/indicator/ProgressSlider.composable.md.txt) | A slider that shows playback progress and allows the user to seek, with built-in scrubbing mode (`ExoPlayer` and `CompositionPlayer`) and smoothed livestream support. |
| [`LinearProgressIndicator`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/indicator/LinearProgressIndicator.composable.md.txt) | A non-interactive linear progress bar that shows playback progress. |
| [`BufferingIndicator`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/indicator/BufferingIndicator.composable.md.txt) | A progress indicator that's shown while the player is buffering. |
| [`ErrorText`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/text/ErrorText.composable.md.txt) | A text composable that displays playback errors, using [`DefaultErrorMessageProvider`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/text/DefaultErrorMessageProvider.md.txt) (via [`rememberDefaultErrorMessageProvider`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/text/rememberDefaultErrorMessageProvider.composable.md.txt)) by default. |

*This is not an exhaustive list. Refer to the library's API reference for all
available components.*

Three other prebuilt Composables you are likely to need handle media surfaces
and artwork, and live in the `media3-ui-compose` module because they don't
possess Material theming.

| Component | Description |
|---|---|
| [`ContentFrame`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/ContentFrame.composable.md.txt) | A surface for media content that handles aspect ratio management, resizing, alignment, clipping, a shutter, artwork, and a subtitles slot. |
| [`PlayerSurface`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/PlayerSurface.composable) | Raw surface which wraps `SurfaceView` and `TextureView` in `AndroidView`. |
| [`Artwork`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/Artwork.composable.md.txt) | A composable that displays the artwork of the current media item, such as an album cover. |