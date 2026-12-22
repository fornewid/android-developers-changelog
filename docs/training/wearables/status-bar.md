---
title: https://developer.android.com/training/wearables/status-bar
url: https://developer.android.com/training/wearables/status-bar
source: md.txt
---

> Documentation index: https://developer.android.com/training/wearables/llms.txt

> [!NOTE]
> **Note:** The system status bar is available for experimental testing on the Wear OS 7.1 Beta Preview Emulator (API 37.2-beta1). It will be available on physical devices during a future release of Wear OS that runs Wear OS 8.

Up to Wear OS 7 (API 37), the platform did not render a system status bar over
application windows---apps owned the entire screen and could draw any content at
the top (12 o'clock) position (such as an in-app `TimeText` clock, custom
curved headers, or top controls).

Starting with Wear OS 8---and available now for early
preview testing in the Wear OS 7.1 Beta Preview Emulator (API 37.2-beta1)---the
system
renders a status bar over application windows at the 12 o'clock position to
display the time and status indicators. To prevent overlapping with the system
status bar, apps should stop rendering their own clock (`TimeText`) and respect
top status bar window insets (handled automatically by `AppScaffold` and
`ScreenScaffold` from Wear Compose 1.8 onwards), or hide the system status bar
when a full-screen immersive experience is needed.
![System status bar in Wear OS 8](https://developer.android.com/static/images/wear/system-status-bar.png) **Figure 1.** System status bar in Wear OS 8.

Key benefits include the following:

- **Visual consistency:** a uniform clock typography, placement, and backplate across the system and all apps.
- **System status indicators:** allows the platform to display status icons (such as active microphone and location indicators, connectivity status, or battery information) and time across surfaces. Only one icon is shown at a time, based on priority.
- **Automatic scroll \& transition coordination:** when paired with Jetpack Compose for Wear OS 1.8, the system status bar automatically hides when users scroll through content and reappears after a short (2s) idle delay.

## Set up your app

To get started, complete the following prerequisite steps:

1. Install Android Studio Preview (Canary).
2. In the SDK Manager, download the Wear OS 7.1 Preview Emulator System Image (API 37.2-beta1). This version provides early access to the Wear OS 8 system status bar ahead of the Wear OS 8 SDK.
3. In the Device Manager, create and launch a Wear OS virtual device using the API 37.2-beta1 image.

To support the system status bar in your app, update your app's `targetSdk`
version to 35 or higher. The platform only activates the system status bar
for apps targeting API level 35 or higher to preserve backward compatibility for
legacy apps. In addition, update your [Wear Compose dependencies](https://developer.android.com/jetpack/androidx/releases/wear-compose.md.txt#version_18_2) to the
latest beta version---currently 1.8.0-beta01---as shown in the
following code snippet. If your app is using an earlier version of Wear
Compose, you can use the [Wear Compose Material 3 migration
skill](https://github.com/android/skills/tree/main/wear/wear-compose-m3) to facilitate the migration.

    android {
        defaultConfig {
            targetSdk = 35
        }
    }

    dependencies {
        implementation("androidx.wear.compose:compose-foundation:1.8.0-beta01")
        implementation("androidx.wear.compose:compose-material3:1.8.0-beta01")
    }

## Use the system status bar

> [!NOTE]
> **Note:** The version of Compose for Wear OS used in the following snippets is a beta release.

In the latest beta version of [Wear Compose Material 3 1.8.0](https://developer.android.com/jetpack/androidx/releases/wear-compose.md.txt#version_18_2)---currently
1.8.0-beta01---the library automatically opts your app in by
merging the `com.google.wear.ENABLE_GLOBAL_STATUS_BAR` `<meta-data>` property
into your `AndroidManifest.xml`. At runtime, `AppScaffold` and `ScreenScaffold`
check whether the system status bar is enabled on the device and whether this
manifest opt-in property is set to `true`:

- **On the preview emulator / Wear OS 8+ (when opted in):** `AppScaffold` suppresses its internal `TimeText` so the system status bar renders cleanly at the 12 o'clock position without duplication. `ScreenScaffold` re-calculates `contentPadding` to take Status Bar inset boundaries into account and coordinates hiding and showing the status bar as the list scrolls.
- **On Wear OS 7 and older devices (or when not opted in):** `AppScaffold` automatically falls back to rendering the standard in-app `TimeText`, maintaining full backward compatibility from a single codebase.

<br />

```kotlin
@Composable
fun GsbSampleApp() {
    // AppScaffold coordinates the system status bar across the app
    // and falls back to rendering TimeText on Wear OS 7 and earlier.
    AppScaffold {
        val columnState = rememberTransformingLazyColumnState()

        // ScreenScaffold includes status bar top inset clearance in
        // contentPadding and hides/shows the status bar during list scrolling.
        ScreenScaffold(scrollState = columnState) { contentPadding ->
            TransformingLazyColumn(
                state = columnState,
                contentPadding = contentPadding,
            ) {
                item {
                    ListHeader { Text("Hello Status Bar") }
                }
                items(count = 15) { index ->
                    Button(onClick = { /* Handle click */ }) {
                        Text("Item #${index + 1}")
                    }
                }
            }
        }
    }
}
```

<br />

Here's what to expect when running the sample:

- **At rest (top of list):** the system status bar is displayed at the 12 o'clock position. The "Hello Status Bar" header sits below the status bar inset area without clipping or overlapping.
- **Scrolling down:** as you scroll through the list items, the status bar hides, and list items scroll edge-to-edge behind the top bezel.
- **Idle:** when you stop scrolling and release the screen, the status bar automatically reappears after \~2 seconds.

## Handle common scenarios and customizations

The following sections describe how to handle common scenarios that you might
encounter when working with the system status bar.

### Handle non-scrolling (static) screens

On screens that use a static layout (such as `Column` or `Box`) rather than a
scrolling list, apply the `contentPadding` provided by `ScreenScaffold` to your
root layout so top UI elements don't overlap the system status bar:

<br />

```kotlin
AppScaffold {
    ScreenScaffold { contentPadding ->
        Column(modifier = Modifier.padding(contentPadding)) {
            Text("Static Screen Content")
        }
    }
}
```

<br />

### Work with full-screen interactive components

Full-screen interactive components in Wear Compose Material 3---including
`AlertDialog`, `Dialog`, `Stepper`, `TimePicker`, and
`DatePicker`---automatically hide the system status bar while on screen so their
controls have full access to the top of the circular display. When dismissed,
the system status bar is automatically restored using the window insets
controller API.

### Switch to immersive mode

To switch to immersive mode---where both the system status bar and local
`TimeText` are hidden---apply the `Modifier.suppressStatusBar` modifier to your
app, screen, or component. Reserve immersive mode for screens the user sees
briefly (confirmation overlays, dialogs) or that use the whole display
(full-screen progress indicators).

#### Consider when to use screen-level immersive mode

If only a specific screen in your app should be full-screen or immersive, apply
`Modifier.suppressStatusBar` to `ScreenScaffold`. While that screen is active,
`ScreenScaffold` automatically suppresses the system status bar and collapses
top status bar inset padding to `0.dp`. When you navigate back to other screens,
`ScreenScaffold` restores the system status bar:

<br />

```kotlin
AppScaffold {
    ScreenScaffold(modifier = Modifier.suppressStatusBar()) { contentPadding ->
        Box(modifier = Modifier.fillMaxSize().padding(contentPadding)) {
            // Full-screen immersive content
        }
    }
}
```

<br />

To suppress the system status bar while an individual component is on screen,
apply `Modifier.suppressStatusBar` directly to that component. This modifier is
helpful to apply to full-screen components, such as full-screen progress
indicators and custom dialog windows.

#### Consider when to use app-level immersive mode

> [!CAUTION]
> **Caution:** App-level immersive mode is not recommended for most apps because users will lose access to the time and important status indicators on every screen.

If your entire app is an immersive full-screen experience, apply
`Modifier.suppressStatusBar` to `AppScaffold` to suppress the system status bar
across all screens:

<br />

```kotlin
// Apply Modifier.suppressStatusBar() to AppScaffold to suppress the status bar
// and collapse insets across all child screens.
AppScaffold(modifier = Modifier.suppressStatusBar()) {
    SwipeDismissableNavHost(
        navController = navController,
        startDestination = "home",
    ) {
        // Nested screens inherit suppression and 0.dp padding
    }
}
```

<br />

### Display custom time text overrides

If you need to display a custom curved header or temporarily opt out of the
system status bar on a specific screen or across your app during migration for
Wear OS 8, passing a custom `timeText` composable suppresses the system status
bar:

<br />

```kotlin
// Screen-level custom TimeText override:
ScreenScaffold(
    timeText = { TimeText { timeTextCurvedText("Custom Status") } },
) {
    // Content
}

// App-level opt-out using in-app TimeText:
AppScaffold(
    timeText = { TimeText() },
) {
    // Screens
}
```

<br />

## Implement using Views (not recommended)

> [!CAUTION]
> **Caution:** Android is officially Compose-first. Follow these steps only if you absolutely must continue using views in your app. We strongly encourage you to migrate to Compose to take advantage of the latest Wear OS UI features and capabilities.

If your app uses Android Views rather than Jetpack Compose for Wear OS, opt in
using `AndroidManifest.xml`. Unlike the
[latest beta release of Wear Compose Material 3](https://developer.android.com/jetpack/androidx/releases/wear-compose.md.txt#version_18_2), which enables the system
status bar automatically, View-based apps must explicitly opt in by adding the
`ENABLE_GLOBAL_STATUS_BAR` `<meta-data>` tag inside `<application>`:

<br />

```xml
<meta-data
    android:name="com.google.wear.ENABLE_GLOBAL_STATUS_BAR"
    android:value="true" />
```

<br />

### Monitor top window insets

Use `ViewCompat.setOnApplyWindowInsetsListener` and read
`windowInsets.getInsetsIgnoringVisibility(WindowInsetsCompat.Type.statusBars())`.
When `statusBarInsets.top > 0`, remove your legacy 12 o'clock UI and adjust top
padding; otherwise, fall back to your legacy UI. Using
`getInsetsIgnoringVisibility` keeps padding stable and prevents falling back to
your legacy UI when the status bar hides:

```kotlin
ViewCompat.setOnApplyWindowInsetsListener(rootView) { view, windowInsets ->
    val statusBarInsets = windowInsets.getInsetsIgnoringVisibility(
        WindowInsetsCompat.Type.statusBars()
    )

    if (statusBarInsets.top > 0) {
        // System status bar is available: remove legacy 12 o'clock UI and apply top inset padding
        view.updatePadding(top = statusBarInsets.top)
    } else {
        // System status bar is unavailable (pre-Wear OS 8): fall back to legacy UI and padding
    }

    WindowInsetsCompat.CONSUMED
}
```

### Programmatically hide and show the status bar

Unlike `ScreenScaffold` in Compose, View-based apps must explicitly
hide or show the system status bar (for example, when entering a full-screen
immersive view or hiding the status bar dynamically) using
`WindowInsetsControllerCompat`:

<br />

```kotlin
val insetsController = WindowCompat.getInsetsController(window, window.decorView)

// Hide the status bar
insetsController.hide(WindowInsetsCompat.Type.statusBars())

// Show the status bar
insetsController.show(WindowInsetsCompat.Type.statusBars())
```

<br />

## Test your app

When testing your app on the Wear OS 7.1 Beta Preview Emulator (API 37.2-beta1),
check the following:

- **Clock appears only once:** Verify that only the system status bar time appears at the 12 o'clock position and no legacy in-app `TimeText` and app content overlaps it.
- **Top padding:** Verify that screen titles, headers, and top buttons appear beneath the status bar.
- **Full-screen overlays \& dialogs:** Verify that dialogs, pickers, steppers, and custom full-screen activities hide the status bar when opened, and that they restore it when closed.