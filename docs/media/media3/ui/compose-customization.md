---
title: https://developer.android.com/media/media3/ui/compose-customization
url: https://developer.android.com/media/media3/ui/compose-customization
source: md.txt
---

> Documentation index: https://developer.android.com/media/media3/llms.txt

The `media3-ui-compose` library provides the foundational components for
building a media UI in Jetpack Compose. It's designed for developers who need
more customization than what's offered by the `media3-ui-compose-material3`
library. This page explains how to use the core components and state holders to
create a custom media player UI.

## Mixing Material3 and custom Compose components

The `media3-ui-compose-material3` library is designed to be flexible. You can
use the prebuilt components for most of your UI, but swap out a single component
for a custom implementation when you need more control. This is when
`media3-ui-compose` library comes into play.

For example, imagine you want to use the standard
[`PreviousButton`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/buttons/PreviousButton.composable.md.txt) and [`NextButton`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/buttons/NextButton.composable.md.txt) from the
Material3 library, but you need a completely custom `PlayPauseButton`. You can
achieve this by using [`PlayPauseButton`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/buttons/PlayPauseButton.composable.md.txt) from the core `media3-ui-compose`
library and place it alongside the prebuilt components.


```kotlin
Row {
  // Use prebuilt component from the Media3 UI Compose Material3 library
  PreviousButton(player)
  // Use the scaffold component from Media3 UI Compose library
  PlayPauseButton(player) {
    // `this` is PlayPauseButtonState
    FilledTonalButton(
      onClick = {
        Log.d("PlayPauseButton", "Clicking on play-pause button")
        this.onClick()
      },
      enabled = this.isEnabled,
    ) {
      Icon(
        imageVector = if (showPlay) Icons.Default.PlayArrow else Icons.Default.Pause,
        contentDescription = if (showPlay) "Play" else "Pause",
      )
    }
  }
  // Use prebuilt component from the Media3 UI Compose Material3 library
  NextButton(player)
}
```

<br />

### Available components

The `media3-ui-compose` library provides a set of prebuilt composables for
common player controls. Here are some of the components you can use directly in
your app:

| Component | Description |
|---|---|
| [`PlayPauseButton`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/buttons/PlayPauseButton.composable.md.txt) | A state container for a button that toggles between play and pause. |
| [`SeekBackButton`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/buttons/SeekBackButton.composable.md.txt) | A state container for a button that seeks backward by a defined increment. |
| [`SeekForwardButton`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/buttons/SeekForwardButton.composable) | A state container for a button that seeks forward by a defined increment. |
| [`NextButton`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/buttons/NextButton.composable) | A state container for a button that seeks to the next media item. |
| [`PreviousButton`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/buttons/PreviousButton.composable.md.txt) | A state container for a button that seeks to the previous media item. |
| [`RepeatButton`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/buttons/RepeatButton.composable.md.txt) | A state container for a button that cycles through repeat modes. |
| [`ShuffleButton`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/buttons/ShuffleButton.composable) | A state container for a button that toggles shuffle mode. |
| [`MuteButton`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/buttons/MuteButton.composable) | A state container for a button that mutes and unmutes the player. |
| [`PlaybackSpeedControl`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/buttons/PlaybackSpeedControl.composable.md.txt) | A state container for a control that adjusts playback speed. |
| [`TimeText`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/indicators/TimeText.composable) | A state container for a composable that displays textual player progress. |
| [`ProgressIndicator`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/indicators/ProgressIndicator.composable.md.txt) | A state container for a non-textual progress indicator such as a slider or bar. |
| [`CurrentMediaItemBox`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/text/CurrentMediaItemBox.composable.md.txt) | A state container for displaying metadata about the currently playing media item. |
| [`ErrorText`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/text/ErrorText.composable.md.txt) | A state container for displaying playback error information. |
| [`ContentFrame`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/ContentFrame.composable.md.txt) | A surface for media content that handles aspect ratio management, resizing, alignment, clipping, a shutter, artwork, and a subtitles slot. |
| [`PlayerSurface`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/PlayerSurface.composable) | Raw surface which wraps `SurfaceView` and `TextureView` in `AndroidView`. |
| [`Artwork`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/Artwork.composable.md.txt) | A composable that displays the artwork of the current media item, such as an album cover. |

### Customize the `Player` composable

When using the `media3-ui-compose-material3` library, the
[`Player`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/Player.composable.md.txt) composable provides a complete media playback
experience. You can customize its layout by providing your own composables to
its content slots, or you can leverage the [`PlayerDefaults`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/PlayerDefaults.md.txt) object to
customize specific parts of the UI, such as [`TopControls`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/PlayerDefaults.md.txt#TopControls(androidx.media3.common.Player,androidx.compose.ui.Modifier,kotlin.Function1)), [`CenterControls`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/PlayerDefaults.md.txt#CenterControls(androidx.media3.common.Player,androidx.compose.ui.Modifier,androidx.compose.foundation.layout.Arrangement.Horizontal,androidx.compose.ui.Alignment.Vertical,kotlin.Function0,kotlin.Function0,kotlin.Function0,kotlin.Function0,kotlin.Function0)),
[`BottomControls`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/PlayerDefaults.md.txt#BottomControls(androidx.media3.common.Player,androidx.compose.ui.Modifier,kotlin.Function1,kotlin.Function0,kotlin.Function0,kotlin.Function1,kotlin.Function0)), and [`ErrorOverlay`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/PlayerDefaults.md.txt#ErrorOverlay(androidx.media3.common.Player,androidx.compose.ui.Modifier,androidx.compose.ui.graphics.Color,kotlin.CharSequence,androidx.media3.common.ErrorMessageProvider)).

Figure 1 shows where the `Player` composable places its slots. Figure 2 shows
the order in which it draws its layers.
![A video player with dashed outlines that mark its slots. From top to
bottom: topControls along the top edge, errorOverlay above the center,
centerControls in the middle with the backSecondary, back, central,
forward, and forwardSecondary buttons, subtitles near the bottom, and
bottomControls along the bottom edge with the above, left,
progressSlider, right, and below slots. ContentFrame fills the area
behind them.](https://developer.android.com/static/images/reference/androidx/media3/ui/compose/material3/player-layout-front.svg) **Figure 1.** The slots of the `Player` composable. The center and bottom controls show the slots of `PlayerDefaults.CenterControls` and `PlayerDefaults.BottomControls`. The `topControls`, `above`, and `below` slots are empty by default. ![An exploded view of six stacked layers. From bottom to top: 1,
PlayerSurface; 2, shutter; 3, artwork; 4, subtitles; 5, errorOverlay; and
6, topControls, centerControls, and bottomControls. Layers 1 to 4 make up
ContentFrame, and all six make up Player.](https://developer.android.com/static/images/reference/androidx/media3/ui/compose/material3/player-layout-layers.svg) **Figure 2.** The layers of the `Player` composable, numbered in the order they're drawn.

For example, you can use `PlayerDefaults.CenterControls` to override just the
central play/pause button while leaving the rest of the center controls intact.
You can also pass a fully custom composable for a parameter like `topControls`,
and completely omit others like `bottomControls` to leave them at their default.
The `showControls` parameter controls and animates the visibility of all three
control slots (`topControls`, `centerControls`, and `bottomControls`), including
custom ones, and passing `null` hides a slot completely.


```kotlin
@Composable
fun CustomPlayerSlots(player: Player, showControls: Boolean, modifier: Modifier = Modifier) {
  Player(
    player = player,
    modifier = modifier,
    showControls = showControls,
    topControls = {
      // Fully custom top controls
      Text("My custom title")
    },
    centerControls = {
      // Use default CenterControls but override the central button
      PlayerDefaults.CenterControls(
        player = player,
        central = {
          // A custom play/pause button
          androidx.media3.ui.compose.material3.buttons.PlayPauseButton(
            player,
            modifier = Modifier.size(64.dp),
          )
        },
      )
    },
    // bottomControls are left as default
  )
}
```

<br />

The `Player` composable also displays subtitles and, when there's no video to
show, the artwork of the current media item. To customize their appearance, pass
your own composables to the `subtitles` and `artwork` slots. To hide them, pass
an empty composable to `subtitles` and `null` to `artwork`. For compact player
bars, [`MiniController`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/MiniController.composable.md.txt) offers similar slot customization for `artwork` and
`playerControls`; unlike `Player`, both slots are non-nullable, so pass an empty
composable (`{}`) rather than `null` to hide either slot.

## UI state holders

If none of the scaffolding components meet your needs, you can also use the
state objects directly. It's generally advisable to use the corresponding
`remember` methods to preserve your UI look between recompositions.

To better understand how you can use the flexibility of UI state holders versus
composables, read about how Compose [manages State](https://developer.android.com/develop/ui/compose/state.md.txt).

### Button state holders

For some UI states, the library makes the assumption that they will most likely
be consumed by button-like composables.

| State | remember\*State | Type |
|---|---|---|
| [`PlayPauseButtonState`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/state/PlayPauseButtonState.md.txt) | [`rememberPlayPauseButtonState`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/state/rememberPlayPauseButtonState.composable.md.txt) | 2-Toggle or N-Toggle |
| [`SeekBackButtonState`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/state/SeekBackButtonState.md.txt) | [`rememberSeekBackButtonState`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/state/rememberSeekBackButtonState.composable.md.txt) | Constant |
| [`SeekForwardButtonState`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/state/SeekForwardButtonState.md.txt) | [`rememberSeekForwardButtonState`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/state/rememberSeekForwardButtonState.composable) | Constant |
| [`PreviousButtonState`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/state/PreviousButtonState.md.txt) | [`rememberPreviousButtonState`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/state/rememberPreviousButtonState.composable) | Constant |
| [`NextButtonState`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/state/NextButtonState.md.txt) | [`rememberNextButtonState`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/state/rememberNextButtonState.composable) | Constant |
| [`RepeatButtonState`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/state/RepeatButtonState.md.txt) | [`rememberRepeatButtonState`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/state/rememberRepeatButtonState.composable.md.txt) | 3-Toggle |
| [`ShuffleButtonState`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/state/ShuffleButtonState.md.txt) | [`rememberShuffleButtonState`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/state/rememberShuffleButtonState.composable.md.txt) | 2-Toggle |
| [`MuteButtonState`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/state/MuteButtonState.md.txt) | [`rememberMuteButtonState`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/state/rememberMuteButtonState.composable.md.txt) | 2-Toggle |
| [`PlaybackSpeedState`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/state/PlaybackSpeedState.md.txt) | [`rememberPlaybackSpeedState`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/state/rememberPlaybackSpeedState.composable.md.txt) | Menu or N-Toggle |

`PlaybackSpeedState` also provides `temporarilyOverrideSpeedWith` and
`restoreOverriddenSpeed` for temporary speed boosts such as press-and-hold 2x
playback.

In addition to the play and pause states, `PlayPauseButtonState` exposes
`showBuffering`, `showReplay`, and `showRetry`. Use them to show a buffering
indicator while the player is buffering, a replay icon after playback ends, and
a retry icon after a playback error. `showReplay` and `showRetry` refine
`showPlay`: whenever one of them is `true`, `showPlay` is also `true`, so check
them before `showPlay`. The `onClick` method handles these states as well, for
example by preparing the player again after an error.

To choose which of these states to show, pass a combination of
`SHOW_BUFFERING_WHEN_PLAYING`, `SHOW_BUFFERING_ALWAYS`, `SHOW_REPLAY_ON_ENDED`,
and `SHOW_RETRY_ON_ERROR` to the `displayMode` parameter of
`rememberPlayPauseButtonState`. By default, `displayMode` combines
`SHOW_BUFFERING_ALWAYS`, `SHOW_REPLAY_ON_ENDED`, and `SHOW_RETRY_ON_ERROR`,
which shows all three states, and the buffering state even appears while
playback is paused.

Example usage of `PlayPauseButtonState`:


```kotlin
val state = rememberPlayPauseButtonState(player)

Box(contentAlignment = Alignment.Center) {
  if (state.showBuffering) {
    CircularProgressIndicator()
  }
  IconButton(onClick = state::onClick, modifier = modifier, enabled = state.isEnabled) {
    when {
      state.showRetry -> Icon(Icons.Default.Refresh, contentDescription = "Retry")
      state.showReplay -> Icon(Icons.Default.Replay, contentDescription = "Replay")
      state.showPlay -> Icon(Icons.Default.PlayArrow, contentDescription = "Play")
      else -> Icon(Icons.Default.Pause, contentDescription = "Pause")
    }
  }
}
```

<br />

### Progress state holders

To build custom sliders, progress bars, or timestamp labels without polling the
player manually, use one of the two progress state holders:

| State | remember\*State | Intended use |
|---|---|---|
| [`ProgressStateWithTickCount`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/state/ProgressStateWithTickCount.md.txt) | [`rememberProgressStateWithTickCount`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/state/rememberProgressStateWithTickCount.composable.md.txt) | Graphical indicators such as sliders or bars |
| [`ProgressStateWithTickInterval`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/state/ProgressStateWithTickInterval.md.txt) | [`rememberProgressStateWithTickInterval`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/state/rememberProgressStateWithTickInterval.composable) | Textual time displays such as position/duration |

Although both state holders speak in terms of "ticks", they divide playback
progress along different dimensions---space versus media time---to keep
recomposition counts low (Figure 3):

- **[`ProgressStateWithTickCount`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/state/ProgressStateWithTickCount.md.txt)** divides the full media duration into a fixed number of discrete visual steps (`totalTickCount`, typically matching a bar's width in pixels) and emits normalized `0.0f` to `1.0f` values (`currentPositionProgress` and `bufferedPositionProgress`). As media duration grows, the delay between updates stretches proportionally so a slider only recomposes when its indicator can visibly move. Pass the updated `totalTickCount` into [`rememberProgressStateWithTickCount`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/state/rememberProgressStateWithTickCount.composable.md.txt) when the composable's width changes (which calls `updateTotalTickCount()` internally).
- **[`ProgressStateWithTickInterval`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/state/ProgressStateWithTickInterval.md.txt)** advances on a fixed media-clock cadence (`tickIntervalMs`, such as `1000L` for `mm:ss` timestamps) and emits millisecond positions (`currentPositionMs` and `bufferedPositionMs`) rounded down like a stopwatch. Regardless of media duration, textual clocks keep ticking cleanly on every interval without skipping seconds. Because `tickIntervalMs` defaults to `0` (continuous frame-rate updates while playing), explicitly pass an interval such as `1000L` for `mm:ss` timestamps to avoid per-frame recompositions.

![A dark player control bar highlighting two parts: the 0:42 position
timestamp on the left connects to a ProgressStateWithTickInterval card
showing 1-second media-clock ticks (0:40 to 0:44) with tickIntervalMs =
1000, emitting currentPositionMs: Long every 1 second regardless of video
length. The progress slider in the center connects to a
ProgressStateWithTickCount card showing discrete visual steps from 0.0f to
1.0f with totalTickCount matching the slider width in pixels, emitting
currentPositionProgress: Float only when the bar moves at least one visual
step. A bottom summary notes that for a 1-hour video in a 300 px bar,
tickIntervalMs = 1000 triggers 3,600 updates (every 1 s) while
totalTickCount = 300 triggers 300 updates (every 12 s).](https://developer.android.com/static/media/media3/ui/images/progress-state-comparison.svg) **Figure 3.** How `ProgressStateWithTickInterval` and `ProgressStateWithTickCount` drive different elements of the same player bar, scheduling recompositions by media clock versus visual steps.

Both state holders adjust wait times for playback speed (for example, halving
wall-clock delays at 2x speed), schedule updates only when the rendered tick or
interval changes, and expose livestream state (`isLive`, `liveOffsetMs`,
`targetLiveOffsetMs`, and `seekToDefaultPosition`) with smoothed positions for
sliding live windows.

### Visual output state holders

[`CurrentMediaItemState`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/state/CurrentMediaItemState.md.txt) provides information about the currently playing
`MediaItem`, while [`PlaylistState`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/state/PlaylistState.md.txt) exposes information about the `MediaItems`
set on the player. These are useful for displaying metadata information in your
custom UI.

[`ErrorState`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/state/ErrorState.md.txt) provides information about the current error state of the player,
which can be used to display an error overlay.

[`PlaybackState`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/state/PlaybackState.md.txt) exposes the core playback state of the player, such as
`playbackState`, `isPlaying`, and `playerError`, independently of any specific
UI component. Use it to drive overlays or custom layouts, for example to show a
loading indicator while the player is buffering. For a prebuilt Material3
indicator, use [`BufferingIndicator`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/indicator/BufferingIndicator.composable.md.txt).

[`PresentationState`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/state/PresentationState.md.txt) holds information for when the video output in a
[`PlayerSurface`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/PlayerSurface.composable) can be shown or should be covered by a placeholder UI element.
[`ContentFrame`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/ContentFrame.composable.md.txt) combines aspect ratio handling, alignment, bounds clipping, and
showing the shutter over a surface that is not ready yet.


```kotlin
@Composable
fun ContentFrame(
  player: Player?,
  modifier: Modifier = Modifier,
  surfaceType: @SurfaceType Int = SURFACE_TYPE_SURFACE_VIEW,
  contentScale: ContentScale = ContentScale.Fit,
  alignment: Alignment = Alignment.Center,
  keepContentOnReset: Boolean = false,
  artwork: (@Composable () -> Unit)? = {
    Artwork(
      player,
      modifier = Modifier.fillMaxSize(),
      alignment = alignment,
      contentScale = contentScale,
    )
  },
  subtitles: @Composable () -> Unit = {},
  shutter: @Composable () -> Unit = { Box(Modifier.fillMaxSize().background(Color.Black)) },
) {
  val presentationState = rememberPresentationState(player, keepContentOnReset)
  val scaledModifier =
    Modifier.resizeWithContentScale(contentScale, presentationState.videoAspectRatio, alignment)

  Box(modifier.clipToBounds()) {
    Box(scaledModifier) {
      // Always leave PlayerSurface to be part of the Compose tree because it will be initialized
      // in the process. If this composable is guarded by some condition, it might never become
      // visible because the Player won't emit the relevant event, e.g. the first frame being
      // ready.
      PlayerSurface(player, Modifier.fillMaxSize(), surfaceType)
    }

    if (presentationState.coverSurface) {
      // Cover the surface that is being prepared with a shutter
      shutter()
    }

    if (presentationState.showArtwork) {
      artwork?.invoke()
    }

    // Draw subtitles last, so that they aren't hidden by the shutter or artwork
    Box(scaledModifier.fillMaxSize()) { subtitles() }
  }
}
```

<br />

Here, we use `presentationState.videoAspectRatio` with
[`Modifier.resizeWithContentScale`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/modifiers/resizeWithContentScale.modifier.md.txt) to scale and align the surface to the chosen
aspect ratio (see [Content scale](https://developer.android.com/develop/ui/compose/graphics/images/customize.md.txt#content-scale) for more types), clip overflowing video (such
as with `ContentScale.Crop`) to the container bounds, and check
`presentationState.coverSurface` to know when to position an opaque shutter on
top of the surface until the first frame is ready. [`ContentFrame`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/ContentFrame.composable.md.txt) lets you
customize the shutter as a trailing lambda, defaulting to a black `@Composable
Box` filling the parent container.

`PresentationState` also exposes `showArtwork`, which is `true` when the current
media item plays without a video track, such as audio-only content. In
that case, `ContentFrame` displays the [`Artwork`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/Artwork.composable.md.txt) composable, which shows the
artwork from the item's `MediaMetadata`. To customize or hide the artwork, pass
your own composable or `null` to the `artwork` slot of `ContentFrame`.

By default, `Artwork` loads artwork data embedded in the metadata, or from a
`content`, `file`, `android.resource`, or `asset` URI (as well as local file
paths without a scheme). To load artwork from remote URIs or other sources, use
one of the following options:

- Pass a `BitmapLoader`, such as `DataSourceBitmapLoader`, to `Artwork`.
- Use the `Artwork` overload that takes a `painter` to load images with the library of your choice.

Unlike the `Player` composable, which renders subtitles by default,
`ContentFrame` leaves its `subtitles` slot empty. To render subtitles in a
`ContentFrame`, or to customize subtitle rendering in `Player`, observe the
player's current cues with [`CuesState`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/state/CuesState.md.txt) and render them in the `subtitles`
slot. `ContentFrame` lays out this slot within the bounds of the scaled video
and draws it above the shutter and the artwork, so that subtitles stay visible
when there's no video.

> [!NOTE]
> **Note:** These composables form a hierarchy of convenience: the [`Player`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/Player.composable.md.txt) composable consists of a [`ContentFrame`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/ContentFrame.composable.md.txt) plus UI control slots, and [`ContentFrame`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/ContentFrame.composable.md.txt) consists of a [`PlayerSurface`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/PlayerSurface.composable) plus resizing, alignment, shutter, artwork, and subtitles slot logic. You don't need to use the lower-level composables when a higher-level one fits your needs. For best practices on managing aspect ratios, content scaling, and window insets across form factors, see [Scale media content across form
> factors](https://developer.android.com/media/media3/ui/compose-scaling).

### Track selection state holders

[`TrackSelectionState`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/state/TrackSelectionState.md.txt) helps you build a menu for a single track type, such as
an audio language or subtitle menu. Create it with
[`rememberTrackSelectionState`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/state/rememberTrackSelectionState.composable.md.txt), passing the track type and a combination of
filters, such as `TRACK_FILTER_LANGUAGE` or `TRACK_FILTER_RESOLUTION`, that
determine which track properties distinguish the options. Set `hasOffOption` or
`hasAutoOption` to `true` to add an option that disables the track type or one
that lets the player choose tracks automatically.

The state exposes the available `selectionOptions` and the `selectedOption`.
Each `TrackSelectionOption` indicates whether the device supports it and whether
it's selected. Passing an option to `selectOption` updates the player's track
selection parameters accordingly. Before showing the menu, check
`canSetTrackSelectionParameters` and whether there are enough options to choose
from. For example, the following subtitle menu offers one option for each
subtitle language and an option to turn subtitles off:


```kotlin
@Composable
fun SubtitleMenu(player: Player, modifier: Modifier = Modifier) {
  val state =
    rememberTrackSelectionState(
      player,
      trackType = C.TRACK_TYPE_TEXT,
      trackFilters = TRACK_FILTER_LANGUAGE,
      hasOffOption = true,
    )
  // Hide the menu if the player can't change tracks or has no subtitles to choose from
  if (!state.canSetTrackSelectionParameters || state.selectionOptions.size < 2) return

  Column(modifier.selectableGroup()) {
    for (option in state.selectionOptions) {
      Row(
        Modifier.fillMaxWidth()
          .heightIn(min = 48.dp)
          .selectable(
            selected = option.isSelected,
            enabled = option.isSupported,
            role = Role.RadioButton,
            onClick = { state.selectOption(option) },
          )
          .padding(horizontal = 16.dp),
        horizontalArrangement = Arrangement.spacedBy(16.dp),
        verticalAlignment = Alignment.CenterVertically,
      ) {
        RadioButton(selected = option.isSelected, onClick = null, enabled = option.isSupported)
        Text(
          text =
            if (option.onOffState == TRACK_SELECTION_OFF) "Off"
            else option.language?.let { Locale.forLanguageTag(it).displayName } ?: "Unknown",
          color =
            if (option.isSupported) Color.Unspecified
            else LocalContentColor.current.copy(alpha = 0.38f),
        )
      }
    }
  }
}
```

<br />

If you need direct access to the player's `Tracks` and
`TrackSelectionParameters`, use [`TrackSelectionParametersState`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/state/TrackSelectionParametersState.md.txt) instead. For
more information about how the player selects tracks, see [Track selection](https://developer.android.com/media/media3/exoplayer/track-selection.md.txt).

## Lifecycle and player pooling

For scrollable feeds or pagers (such as short-form video feeds) that reuse a
fixed pool of players across visible and nearby items, `media3-ui-compose`
provides lifecycle utilities:

- [`rememberPooledPlayer`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/lifecycle/rememberPooledPlayer.composable.md.txt) acquires and releases a player from a [`PlayerPool`](https://developer.android.com/reference/kotlin/androidx/media3/common/PlayerPool.md.txt) tied to composition lifecycle.
- [`SlidingWindowEffect`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/lifecycle/SlidingWindowEffect.composable.md.txt) runs effects for a sliding window of indices around the currently active item, such as preloading adjacent items in a pager.

## Where are Flows?

Many Android developers are familiar with using Kotlin `Flow` objects to collect
ever-changing UI data. For example, you might be on the lookout for
`Player.isPlaying` flow that you can `collect` in a lifecycle-aware manner. Or
something like `Player.eventsFlow` to provide you with a `Flow<Player.Events>`
that you can `filter` the way you want.

However, using flows for `Player` UI state has some drawbacks. One of the main
concerns is the asynchronous nature of data transfer. We want to achieve as
little latency as possible between a `Player.Event` and its consumption on the
UI side, avoiding showing UI elements that are out-of-sync with the `Player`.

Other points include:

- A flow with all the `Player.Events` wouldn't adhere to a single responsibility principle, each consumer would have to filter out the relevant events.
- Creating a flow for each `Player.Event` will require you to combine them (with [`combine`](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/combine.html)) for each UI element. There is a many-to-many mapping between a Player.Event and a UI element change. Having to use `combine` could lead the UI to potentially illegal states.

## Create custom UI states

You can add custom UI states if the existing ones don't fulfill your needs.
Check out the source code of the existing state to copy the pattern. A typical
UI state holder class does the following:

1. Takes in a [`Player`](https://developer.android.com/reference/androidx/media3/common/Player.md.txt) object.
2. Subscribes to the `Player` using coroutines. See [`Player.listen`](https://developer.android.com/reference/kotlin/androidx/media3/common/Player.md.txt#(androidx.media3.common.Player).listen(kotlin.Function2)) for more details.
3. Responds to particular [`Player.Events`](https://developer.android.com/reference/androidx/media3/common/Player.Events.md.txt) by updating its internal state.
4. Accepts business-logic commands that will be transformed into an appropriate `Player` update.
5. Can be created in multiple places across the UI tree and will always maintain a consistent view of Player's state.
6. Exposes Compose `State` fields that can be consumed by a composable to dynamically respond to changes.
7. Comes with a `remember*State` function for remembering the instance between compositions.

What happens behind the scenes:


```kotlin
class SomeButtonState(private val player: Player) {
  var isEnabled by mutableStateOf(player.isCommandAvailable(COMMAND_ACTION_A))
    private set

  var someFieldValue by mutableStateOf(someFieldDefault)
    private set

  fun onClick() {
    player.actionA()
  }

  suspend fun observe(): Nothing = player.listen { events ->
    if (events.containsAny(EVENT_B_CHANGED, EVENT_C_CHANGED, EVENT_AVAILABLE_COMMANDS_CHANGED)) {
      someFieldValue = this.someField
      isEnabled = this.isCommandAvailable(COMMAND_ACTION_A)
    }
  }
}
```

<br />

To react to your own `Player.Events`, you can catch them using [`Player.listen`](https://developer.android.com/reference/kotlin/androidx/media3/common/Player.md.txt#(androidx.media3.common.Player).listen(kotlin.Function2))
which is a `suspend fun` that lets you enter the coroutine world and
indefinitely listen to `Player.Events`. To simplify synchronizing initial state
and reacting to a fixed set of events (as Media3's built-in state holders do),
you can also use [`PlayerStateObserver`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/state/PlayerStateObserver.md.txt) with `Player.observeState`. Media3's
built-in UI states help you avoid dealing with `Player.Events` directly for
common playback controls.

> [!NOTE]
> **Note:** `Player` acts as a single source of truth. We shouldn't change `someField` externally because it will cause a divergence between the UI view of the world and that of the `Player`. Acting upon the button (for example, with a click) is an event that comes in. We react to it by sending the appropriate action to the `Player` without updating any fields locally. We receive the update from the `Player` in the form of a `Player.Event` and that updates the UI state. The UI element, like a button, that created the UI state locally, is able to extract the relevant information to display the correct UI element (icon, shape, content description, animation, etc.). Read more about [Compose State and unidirectional
> data flow](https://developer.android.com/develop/ui/compose/state).