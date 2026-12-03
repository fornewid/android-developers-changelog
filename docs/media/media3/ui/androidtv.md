---
title: https://developer.android.com/media/media3/ui/androidtv
url: https://developer.android.com/media/media3/ui/androidtv
source: md.txt
---

> Documentation index: https://developer.android.com/media/media3/llms.txt

## D-pad navigation on Android TV

The remote control of Android TV has a D-pad control that sends commands that
arrive as key events at `dispatchKeyEvent(KeyEvent)` of your `Activity`. These
need to be delegated to the [`PlayerView`](https://developer.android.com/reference/androidx/media3/ui/PlayerView.md.txt):


### Kotlin

```kotlin
override fun dispatchKeyEvent(event: KeyEvent?): Boolean {
  return playerView.dispatchKeyEvent(event!!) || super.dispatchKeyEvent(event)
}
```

### Java

```java
@Override
public boolean dispatchKeyEvent(KeyEvent event) {
  return playerView.dispatchKeyEvent(event) || super.dispatchKeyEvent(event);
}
```

<br />

Requesting focus for the `PlayerView` is important for navigating playback
controls and skipping ads. Consider requesting the focus in `onCreate` of the
`Activity`:


### Kotlin

```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
  super.onCreate(savedInstanceState)
  // ...
  playerView.requestFocus()
  // ...
}
```

### Java

```java
@Override
public void onCreate(@Nullable Bundle savedInstanceState) {
  super.onCreate(savedInstanceState);
  // ...
  playerView.requestFocus();
  // ...
}
```

<br />

If you are wrapping `PlayerView` in an [`AndroidView`](https://developer.android.com/reference/kotlin/androidx/compose/ui/viewinterop/AndroidView.composable.md.txt#AndroidView(kotlin.Function1,androidx.compose.ui.Modifier,kotlin.Function1)) in Compose on Android
TV, make the `AndroidView` focusable and delegate key events by passing a
modifier to it (or use the native [`Player` composable](https://developer.android.com/media/media3/ui/androidtv.md.txt#compose) instead):


```kotlin
AndroidView(
  modifier = modifier.focusable().onKeyEvent { playerView.dispatchKeyEvent(it.nativeKeyEvent) },
  factory = { playerView },
)
```

<br />

### Use the `Player` composable

The [`Player`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/Player.composable.md.txt) composable from the `media3-ui-compose-material3` library wraps
its `topControls`, `centerControls`, and `bottomControls` slots in focus groups
connected with [`FocusRequester`](https://developer.android.com/reference/kotlin/androidx/compose/ui/focus/FocusRequester.md.txt)s. Once controls are visible, sequential focus
traversal moves across the top, center, and bottom slots without needing extra
[`Modifier.focusRequester`](https://developer.android.com/reference/kotlin/androidx/compose/ui/focus/package-summary.md.txt#(androidx.compose.ui.Modifier).focusRequester(androidx.compose.ui.focus.FocusRequester)) wiring between those regions.

Because `showControls` defaults to `false` and `Player` does not intercept key
events to toggle control visibility or request initial focus, use the
`@ExperimentalApi` overload of `Player` that accepts `showControls` and handle
D-pad key events (for example, with `Modifier.onKeyEvent`) to show and hide
controls and move initial focus into them.

By default, `Player` populates its three control slots with
[`PlayerDefaults`](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/PlayerDefaults.md.txt) layouts (`TopControls`, `CenterControls`, and
`BottomControls`). When overriding those slots with custom composables, make
sure your components support focus traversal. Most Compose components, such as
`Slider` or a `Row` of buttons, handle focus out of the box.