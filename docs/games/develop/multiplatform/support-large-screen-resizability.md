---
title: https://developer.android.com/games/develop/multiplatform/support-large-screen-resizability
url: https://developer.android.com/games/develop/multiplatform/support-large-screen-resizability
source: md.txt
---

> Documentation index: https://developer.android.com/games/llms.txt

Expanding from phones to different large screen form factors introduces considerations for how your game handles window management. On [Googlebook](https://developer.android.com/develop/adaptive-apps/guides/googlebook/overview.md.txt), [ChromeOS](https://chromeos.dev/en/games/optimizing-games-windowing), and [Google Play Games on PC](https://developer.android.com/games/playgames/graphics.md.txt), your game can run in a windowed mode over a main desktop interface. On [new Android tablets and foldables](https://developer.android.com/develop/ui/compose/layouts/adaptive/support-different-display-sizes.md.txt) running Android 12L (API level 32) or higher with screen width \> 600dp, your game can run side by side in [split-screen mode](https://developer.android.com/develop/ui/compose/layouts/adaptive/support-multi-window-mode.md.txt) with other applications, be resized, and even be moved between the inner and outer display on [foldable devices](https://developer.android.com/develop/ui/compose/layouts/adaptive/foldables/make-your-app-fold-aware.md.txt) resulting in a configuration change for window size and, on some devices, orientation.

[Resizability with Unity games](https://developer.android.com/games/engines/unity/unity-large-screen.md.txt)

## Basic large screen configuration

Declare your main `<activity>` as resizable:

```xml
<activity
    android:name=".MyActivity"
    android:resizeableActivity="true" />
```

### Google Play Games on PC

For Google Play Games on PC, the platform handles window resizability while respecting your game's supported aspect ratios. Window size is locked to the optimal dimensions automatically. You need to support at least 16:9 aspect ratio if your primary orientation is landscape and 9:16 aspect ratio if your game is portrait mode. For the best experience, explicitly support 21:9, 16:10, and 3:2 aspect ratios for a landscape game. Window resizability is not required here but is still good to have for other form factor compatibility.

For more information and best practices, see [Configure graphics for Google Play Games on PC.](https://developer.android.com/games/playgames/graphics.md.txt#aspect-ratios)

### Large screens

To maximize the viewable area for your game in full screen on large screen
tablets, foldables, Googlebook, ChromeOS, and connected displays, support
[immersive mode](https://developer.android.com/develop/ui/views/layout/immersive.md.txt) and hide the system bars using [`WindowInsetsController`](https://developer.android.com/reference/kotlin/android/view/WindowInsetsController.md.txt)
and [`WindowInsets`](https://developer.android.com/reference/kotlin/android/view/WindowInsets.md.txt) on Android 11 (API level 30) and higher. Gracefully
[handle configuration changes](https://developer.android.com/guide/topics/resources/runtime-changes.md.txt#handle-size-based) such as rotation, folding, unfolding, and
resizing without restarting your activity.

Even after requesting immersive full-screen mode, extend your background canvas
edge to edge while querying actual visible window insets (display cutouts,
status bars, and persistent bottom taskbars or gesture bars) so interactive HUD
buttons and text aren't obscured:

| Not recommended | Recommended |
|---|---|
| ![Not recommended: Camera punch-hole cutout, top status bar, and bottom taskbar directly overlap and obscure interactive HUD buttons.](https://developer.android.com/static/images/games/multiplatform/insets-antipattern.jpg) | ![Recommended: Background renders edge to edge past the camera cutout and taskbar while interactive HUD controls stay padded inside window insets.](https://developer.android.com/static/images/games/multiplatform/insets-best-practice.jpg) |

Note that on large screen Android devices, your game can run in configurations that you might not already handle. If your game doesn't support all window size and orientation configurations, the platform letterboxes your game in [compatibility mode](https://developer.android.com/guide/practices/device-compatibility-mode.md.txt) and, if necessary, prompts the player before changing to an unsupported configuration.
![](https://developer.android.com/static/images/games/multiplatform/configuration_compatibility_dialog.png) **Figure 1.** Configuration compatibility dialog.

Test your game in various multi-window mode configurations (2/3, 1/2, 1/3 window
size) and verify no gameplay or UI elements become cut off or inaccessible.
Additionally, test how your game responds to foldable continuity when moving
between the inner and outer screen on foldable devices. If you see issues,
explicitly handle these configuration events and add
[advanced large screen resizability](https://developer.android.com/games/develop/multiplatform/support-large-screen-resizability.md.txt#advanced_large_screen_resizability) support. The **Restart for a better
view?** prompt indicates that your game isn't properly configured to be
resizable.

## Advanced large screen resizability

Your browser doesn't support the video tag. **Figure 2.** Different UIs on desktop and foldable in tabletop posture.

To get out of compatibility mode and avoid activity recreation, do the following:

1. Declare your main activity as resizable:

   ```xml
   <activity
       android:name=".MyActivity"
       android:resizeableActivity="true" />
   ```
2. Declare explicit support for "orientation", "screenSize", "smallestScreenSize", "screenLayout", and "density" in the [`android:configChanges`](https://developer.android.com/guide/topics/manifest/activity-element.md.txt#config) attribute of the `<activity>` element of your game manifest to receive [all large screen configuration events](https://developer.android.com/guide/topics/resources/runtime-changes.md.txt#handle-size-based):

   ```xml
   <activity
       android:name=".MyActivity"
       android:resizeableActivity="true"
       android:configChanges="screenSize|smallestScreenSize|screenLayout|orientation|keyboard|keyboardHidden|density" />
   ```
3. Override [`onConfigurationChanged()`](https://developer.android.com/reference/kotlin/android/app/Activity.md.txt#onConfigurationChanged(android.content.res.Configuration)) and handle the configuration event, including the current orientation, window size, width, and height:

   ### Kotlin

   ```kotlin
   override fun onConfigurationChanged(newConfig: Configuration) {
      super.onConfigurationChanged(newConfig)
      val density: Float = resources.displayMetrics.density
      val newScreenWidthPixels =
   (newConfig.screenWidthDp * density).toInt()
      val newScreenHeightPixels =
   (newConfig.screenHeightDp * density).toInt()

      // Configuration.ORIENTATION_PORTRAIT or ORIENTATION_LANDSCAPE
      val newScreenOrientation: Int = newConfig.orientation

      // ROTATION_0, ROTATION_90, ROTATION_180, or ROTATION_270
      val newScreenRotation: Int =
   windowManager.defaultDisplay.rotation
   }
   ```

   ### Java

   ```java
   @Override
   public void onConfigurationChanged(Configuration newConfig) {
      super.onConfigurationChanged(newConfig);
      float density = getResources().getDisplayMetrics().density;
      int newScreenWidthPixels = (int) (newConfig.screenWidthDp * density);
      int newScreenHeightPixels = (int) (newConfig.screenHeightDp * density);

      // Configuration.ORIENTATION_PORTRAIT or ORIENTATION_LANDSCAPE
      int newScreenOrientation = newConfig.orientation;

      // ROTATION_0, ROTATION_90, ROTATION_180, or ROTATION_270
      int newScreenRotation = getWindowManager().getDefaultDisplay()
              .getRotation();
   }
   ```

You can also query the [`WindowManager`](https://developer.android.com/reference/kotlin/android/view/WindowManager.md.txt) to check the current device
rotation. Using this metadata, check the new window dimensions and render to the
full window size. This might not work in all cases due to aspect ratio
differences, so alternatively, anchor your game UI to the new window size and
letterbox your core gameplay content. If there are technical or design
limitations preventing either approach, [implement in-engine letterboxing](https://developer.android.com/games/develop/multiplatform/letterboxing.md.txt#letterbox-sample-implementation)
or pillarboxing while keeping `android:resizeableActivity="true"` so your game
scales to the window without entering platform compatibility mode. Remove any
`android:minAspectRatio` or `android:maxAspectRatio` attributes, because they
can trigger system letterboxing.

Regardless of the approach you take, [test your game in various configurations](https://developer.android.com/games/large-screen/build-large-screen-games.md.txt) (fold and unfold, different rotation changes, split‑screen mode) and ensure there are no cut‑off or overlapping in‑game UI elements, issues with touch‑target accessibility, or aspect ratio issues causing the game to become stretched, squashed, or otherwise distorted.

Handling configuration changes without recreating the activity preserves active
gameplay progress across folding, unfolding, and window resizing instead of
resetting players back to an initial loading screen:

| Not recommended | Recommended |
|---|---|
| ![Not recommended: Missing configuration change handling recreates the activity on unfold and resets the player back to the initial loading screen, losing battle progress.](https://developer.android.com/static/images/games/multiplatform/continuity-antipattern.jpg) | ![Recommended: Game handles the unfold configuration change seamlessly, preserving active Turn 4 boss battle progress across the full unfolded display.](https://developer.android.com/static/images/games/multiplatform/continuity-best-practice.jpg) |

Additionally, larger screens usually mean bigger pixels, because you have the same number of pixels for a much larger area. This can cause pixelation for downsized render buffers or lower resolution assets. Use your highest quality assets on large screen devices and [performance profile your game](https://developer.android.com/agi) to ensure there are no issues. If your game supports multiple quality levels, ensure that it accounts for large screen devices.

### Multi-window mode

[Multi-window mode](https://developer.android.com/develop/ui/compose/layouts/adaptive/support-multi-window-mode.md.txt) enables multiple apps to share the same screen simultaneously. Multi‑window mode does not change the [activity lifecycle](https://developer.android.com/guide/components/activities/activity-lifecycle.md.txt); however, the resumed state of apps in multiple windows differs on different versions of Android (see [Activity lifecycle in multi-window mode](https://developer.android.com/develop/ui/compose/layouts/adaptive/support-multi-window-mode.md.txt#lifecycle) in [Support multi-window mode](https://developer.android.com/develop/ui/compose/layouts/adaptive/support-multi-window-mode.md.txt)).

When the player puts an app or game into multi-window mode, the system notifies the activity of a configuration change as specified in the [Advanced large screen resizability](https://developer.android.com/games/develop/multiplatform/support-large-screen-resizability.md.txt#advanced_large_screen_resizability) section. A configuration change also happens when the player resizes the game or puts the game back into full‑screen mode.

There is no guarantee that the application will regain focus when it is put into
multi‑window mode. Therefore, if you use any of the app state events to
pause your game, don't rely on the acquire focus event
([`onWindowFocusChanged()`](https://developer.android.com/reference/android/app/Activity.md.txt#onWindowFocusChanged(boolean)) with focus value as true) to resume the game.
Instead, use other event handlers or state change handlers such as
`onConfigurationChanged()` or `onResume()`. Note that you can always use the
[`isInMultiWindowMode()`](https://developer.android.com/reference/kotlin/android/app/Activity.md.txt#isInMultiWindowMode()) method to detect whether the current activity is
running in multi-window mode.

Scale HUD layouts cleanly inside 50/50 split-screen panes and handle unfocused
multi-resume states without freezing, losing the rendering surface, or dropping
online multiplayer sessions:

| Not recommended | Recommended |
|---|---|
| ![Not recommended: Focusing the companion chat pane in 50/50 split-screen causes the game pane to lose its surface and drop its session.](https://developer.android.com/static/images/games/multiplatform/multiwindow-antipattern.jpg) | ![Recommended: Co-op game scales cleanly in 50/50 split-screen and maintains live rendering and network continuity while unfocused.](https://developer.android.com/static/images/games/multiplatform/multiwindow-best-practice.jpg) |

With desktop windowing on Googlebook, ChromeOS, and large screen tablets and foldables, the initial window dimensions become an important consideration. A game need not be full screen, and you'll want to declare what the size of the window should be for that case. There are two recommended ways to approach this.

The first option works by using specific attributes on the [`<layout>`](https://developer.android.com/guide/topics/manifest/layout-element.md.txt) tag in your Android manifest. The `defaultHeight` and `defaultWidth` attributes control the initial dimensions. Be mindful as well of the `minHeight` and `minWidth` attributes to prevent your players from resizing the game window into dimensions that you don't support. Lastly, there is the `gravity` attribute, which determines where on the screen the window appears when launched. Here's an example layout tag using these attributes:

```xml
<layout android:defaultHeight="500dp"
        android:defaultWidth="600dp"
        android:gravity="top|end"
        android:minHeight="450dp"
        android:minWidth="300dp" />
```

The second option for setting window size works through using dynamic launch bounds. By using [`setLaunchBounds(Rect)⁠⁠`](https://developer.android.com/reference/android/app/ActivityOptions.md.txt#setLaunchBounds(android.graphics.Rect)), you can define the starting window dimensions. If an empty rectangle is specified, the activity is started in a maximized state.

Additionally, if you are using the Unity or Unreal game engines, ensure you are using a recent version (Unity 2019.4.40 and Unreal 5.3 or newer) that provides good support for multi-window mode.

### Foldable posture support

Use the Jetpack [WindowManager layout library](https://developer.android.com/reference/kotlin/androidx/window/layout/package-summary.md.txt) to support foldable postures, such as tabletop, to increase player immersion and engagement:
![](https://developer.android.com/static/images/games/multiplatform/foldable_posture_support.png) **Figure 3.** Game in tabletop posture with main view on vertical portion of display, controls on horizontal portion.

### Kotlin

```kotlin
fun isTableTopPosture(foldFeature : FoldingFeature?) : Boolean {
    contract { returns(true) implies (foldFeature != null) }
    return foldFeature?.state == FoldingFeature.State.HALF_OPENED &&
            foldFeature.orientation == FoldingFeature.Orientation.HORIZONTAL
}
```

### Java

```java
boolean isTableTopPosture(FoldingFeature foldFeature) {
    return (foldFeature != null) &&
           (foldFeature.getState() == FoldingFeature.State.HALF_OPENED) &&
           (foldFeature.getOrientation() == FoldingFeature.Orientation.HORIZONTAL);
}
```