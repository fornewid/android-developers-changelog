---
title: https://developer.android.com/training/data-storage/shared/photo-picker/embedded
url: https://developer.android.com/training/data-storage/shared/photo-picker/embedded
source: md.txt
---

> Documentation index: https://developer.android.com/training/data-storage/shared/photo-picker/llms.txt

Embed the photo picker directly inside your app's UI using Jetpack Compose or
Android Views so users can continuously select and deselect photos and videos
while your activity stays resumed. Because the embedded photo picker renders on
a `SurfaceView` using `setChildSurfacePackage`, it maintains the same security
and privacy protections as the standard photo picker while keeping users in your
app's layout.

## Results

![Animation showing a user continuously selecting and deselecting photos in the embedded photo picker while the host app updates its UI in real time.](https://developer.android.com/static/training/data-storage/shared/photo-picker/assets/continuous2.gif) **Figure 1.** The embedded photo picker synchronizes continuous media selection directly with your app's UI.

## Version compatibility

The embedded photo picker requires Android 14 (API level 34) with [SDK
Extensions](https://developer.android.com/guide/sdk-extensions) version 15 and higher. Devices that don't meet this requirement
can fall back to the [standard photo picker or backported photo picker](https://developer.android.com/training/data-storage/shared/photo-picker/standard.md.txt#enable-backported-photo-picker-installation).

The following table lists the minimum platform version and SDK Extension
requirements for embedded photo picker capabilities covered on this page:

| Capability | Minimum platform version | SDK Extension backport |
|---|---|---|
| Core embedded photo picker and continuous selection | Android 14 (API level 34) | SDK Extensions version 15 |
| Preselected URIs (`setPreSelectedUris`) | API level 36 | Android 14 (API level 34) with SDK Extensions version 15 |
| Ordered selection (`setOrderedSelection`) | API level 36 | Android 14 (API level 34) with SDK Extensions version 15 |
| Launch in expanded state (`setPickerLaunchedInExpandedState`) | API level 37 | Android 14 (API level 34) with SDK Extensions version 21 |
| Default launch tab (`setLaunchTab`), collapsed-mode scrolling (`setCollapsedModeScrollingEnabled`), expanded selection bar visibility (`setSelectionBarVisibleInExpandedMode`), and location metadata (`setRequestLocationMetadata`) | API level 37.1 | Android 14 (API level 34) with SDK Extensions version 23 |

### Dependencies

Add the Jetpack photo picker library to your module's `build.gradle` file.
Choose the Compose artifact (recommended) or the Views artifact depending on
your UI toolkit.

### Kotlin

```kotlin
dependencies {
    // For apps using Jetpack Compose (recommended)
    implementation("androidx.photopicker:photopicker-embedded-compose:1.0.0-beta01")

    // For apps using Views
    implementation("androidx.photopicker:photopicker-embedded:1.0.0-beta01")
}
```

### Groovy

```groovy
dependencies {
    // For apps using Jetpack Compose (recommended)
    implementation 'androidx.photopicker:photopicker-embedded-compose:1.0.0-beta01'

    // For apps using Views
    implementation 'androidx.photopicker:photopicker-embedded:1.0.0-beta01'
}
```

## Integrate with Jetpack Compose

Use [`rememberEmbeddedPhotoPickerState`](https://developer.android.com/reference/kotlin/androidx/photopicker/embedded/compose/rememberEmbeddedPhotoPickerState.composable.md.txt) to register real-time selection
callbacks and pass the resulting state to the [`EmbeddedPhotoPicker`](https://developer.android.com/reference/kotlin/androidx/photopicker/embedded/compose/EmbeddedPhotoPicker.composable.md.txt)
composable:

```kotlin
import androidx.compose.runtime.rememberCoroutineScope
import androidx.photopicker.embedded.compose.EmbeddedPhotoPicker
import androidx.photopicker.embedded.compose.rememberEmbeddedPhotoPickerState

val coroutineScope = rememberCoroutineScope()
val pickerState = rememberEmbeddedPhotoPickerState(
    onUriPermissionGranted = { uris ->
        _attachments.value += uris
    },
    onUriPermissionRevoked = { uris ->
        _attachments.value -= uris
    },
    onSelectionComplete = {
        // Hide the embedded photo picker after the user finishes selecting media.
    },
    onError = { throwable ->
        // Handle session errors.
    },
)

EmbeddedPhotoPicker(
    state = pickerState,
)
```

### Key points about the code

- **Managed surface and service connection** : `EmbeddedPhotoPicker` creates a `SurfaceView` to host the picker UI and manages the connection to the embedded photo picker service.
- **Real-time URI callbacks** : Register `onUriPermissionGranted`, `onUriPermissionRevoked`, `onSelectionComplete`, and `onError` on `rememberEmbeddedPhotoPickerState`. To reset picker state when inputs change, wrap `rememberEmbeddedPhotoPickerState` in a `key` block.
- **Custom configuration** : Pass an [`EmbeddedPhotoPickerFeatureInfo`](https://developer.android.com/reference/android/widget/photopicker/EmbeddedPhotoPickerFeatureInfo.md.txt) instance through the `embeddedPhotoPickerFeatureInfo` parameter on `EmbeddedPhotoPicker` to enable optional behaviors such as ordered selection, preselected URIs, launch controls, filtering, highlighting, or visual styling.

## Support continuous selection

Users can select and deselect media items continuously without dismissing the
embedded photo picker. When a user removes a previously selected item from your
own app's UI, call `deselectUri` or `deselectUris` on `pickerState` to keep the
picker synchronized:

```kotlin
coroutineScope.launch {
    // Signal unselected media to the embedded photo picker.
    pickerState.deselectUris(uris)
    // Remove the URIs from your app's selected media state.
    _attachments.value -= uris
}
```

### Key points about the code

- **Manual UI state update required** : Calling `deselectUri` or `deselectUris` notifies the embedded picker to revoke selection, but doesn't trigger `onUriPermissionRevoked`. Always update your app's own selected-item state manually after calling these methods.

### Enable ordered selection

Ordered selection displays sequential numeric badges (such as `1`, `2`, and `3`)
on selected thumbnails and tracks items in the order that the user selects them.
This capability is available on API level 36 and higher, and back to Android 14
(API level 34) with SDK Extensions version 15.

Call `setOrderedSelection(true)` on
[`EmbeddedPhotoPickerFeatureInfo.Builder`](https://developer.android.com/reference/android/widget/photopicker/EmbeddedPhotoPickerFeatureInfo.Builder.md.txt):

```kotlin
import android.widget.photopicker.EmbeddedPhotoPickerFeatureInfo

val featureInfo = EmbeddedPhotoPickerFeatureInfo.Builder()
    .setOrderedSelection(true)
    .build()

EmbeddedPhotoPicker(
    state = pickerState,
    embeddedPhotoPickerFeatureInfo = featureInfo,
)
```

- **Numbered selection order**: Selected thumbnails display sequential numeric indicators reflecting selection order rather than standard checkmarks.

### Preselect media URIs

Pass previously granted media URIs to `setPreSelectedUris` on
[`EmbeddedPhotoPickerFeatureInfo.Builder`](https://developer.android.com/reference/android/widget/photopicker/EmbeddedPhotoPickerFeatureInfo.Builder.md.txt) so those items appear already
selected when the embedded photo picker opens, enabling smoother edit-selection
flows. This capability is available on API level 36 and higher, and back to
Android 14 (API level 34) with SDK Extensions version 15:

```kotlin
val featureInfo = EmbeddedPhotoPickerFeatureInfo.Builder()
    .setPreSelectedUris(previouslySelectedUris)
    .build()
```

- **Initial selection state** : Pass a `List<Uri>` containing media URIs already granted to your app. Pass `featureInfo` to `EmbeddedPhotoPicker` in Compose or `setEmbeddedPhotoPickerFeatureInfo` in Views.

## Configure launch state and surface controls

You can control which tab opens initially, whether the embedded photo picker
opens in expanded or collapsed (peek) mode, whether users can scroll while
collapsed, and whether the bottom selection bar is shown in expanded mode:

```kotlin
import android.widget.photopicker.EmbeddedPhotoPickerFeatureInfo
import android.widget.photopicker.EmbeddedPhotoPickerUiCustomizationParams

val uiParams = EmbeddedPhotoPickerUiCustomizationParams.Builder()
    .setSelectionBarVisibleInExpandedMode(true)
    .build()

val featureInfo = EmbeddedPhotoPickerFeatureInfo.Builder()
    .setLaunchTab(EmbeddedPhotoPickerFeatureInfo.TAB_IMAGES)
    .setPickerLaunchedInExpandedState(true)
    .setCollapsedModeScrollingEnabled(true)
    .setEmbeddedUiCustomizationParams(uiParams)
    .build()
```

### Key points about the code

- **Default launch tab (`setLaunchTab`)** : Pass `EmbeddedPhotoPickerFeatureInfo.TAB_IMAGES` for the **Photos** tab (default), `EmbeddedPhotoPickerFeatureInfo.TAB_ALBUMS` for the **Collections** tab, or `EmbeddedPhotoPickerFeatureInfo.TAB_UNSET`. Available on API level 37.1 and higher, and back to Android 14 (API level 34) with SDK Extensions version 23.
- **Launch in expanded state (`setPickerLaunchedInExpandedState`)**: Opens the embedded picker directly in full expanded mode instead of collapsed peek mode. Available on API level 37 and higher, and back to Android 14 (API level 34) with SDK Extensions version 21.
- **Collapsed-mode scrolling (`setCollapsedModeScrollingEnabled`)**: Controls whether users can scroll through the media grid while the embedded picker is collapsed. Available on API level 37.1 and higher, and back to Android 14 (API level 34) with SDK Extensions version 23.
- **Expanded selection bar visibility
  (`setSelectionBarVisibleInExpandedMode`)** : Controls whether the bottom selection bar (showing the selected item count and **Done** button) is visible when the embedded picker is expanded. Pass [`EmbeddedPhotoPickerUiCustomizationParams`](https://developer.android.com/reference/android/widget/photopicker/EmbeddedPhotoPickerUiCustomizationParams.md.txt) through `setEmbeddedUiCustomizationParams` rather than `setUiCustomizationParams`, which was deprecated in API level 37.1. Available on API level 37.1 and higher, and back to Android 14 (API level 34) with SDK Extensions version 23.

## Request location metadata for selected media

By default, the embedded photo picker protects user privacy by redacting EXIF
location metadata from returned media URIs. Starting in API level 37.1, and
back to Android 14 (API level 34) with SDK Extensions version 23, call
`setRequestLocationMetadata(true)` on
[`EmbeddedPhotoPickerFeatureInfo.Builder`](https://developer.android.com/reference/android/widget/photopicker/EmbeddedPhotoPickerFeatureInfo.Builder.md.txt) to request location metadata for
user-selected items:

```kotlin
val featureInfo = EmbeddedPhotoPickerFeatureInfo.Builder()
    .setRequestLocationMetadata(true)
    .build()
```

### Key points about the code

- **Opt-in metadata access** : EXIF location metadata stays redacted unless `setRequestLocationMetadata(true)` is explicitly set on `EmbeddedPhotoPickerFeatureInfo.Builder`.
- **Scoped to selected items**: Location metadata access applies only to the photos and videos that the user selects.

## Integrate with Views

If your app uses Android Views instead of Jetpack Compose, follow these steps to
host and configure [`EmbeddedPhotoPickerView`](https://developer.android.com/reference/kotlin/androidx/photopicker/embedded/EmbeddedPhotoPickerView.md.txt).

> [!NOTE]
> **Note:** `EmbeddedPhotoPickerView` is an experimental API annotated with [`ExperimentalPhotoPickerApi`](https://developer.android.com/reference/kotlin/androidx/photopicker/embedded/ExperimentalPhotoPickerApi.md.txt). In Kotlin, opt in with `@OptIn(ExperimentalPhotoPickerApi::class)`.

1. Add `EmbeddedPhotoPickerView` to your XML layout file:

   ```xml
   <view class="androidx.photopicker.embedded.EmbeddedPhotoPickerView"
       android:id="@+id/photopicker"
       android:layout_width="match_parent"
       android:layout_height="match_parent" />
   ```
2. In your activity, opt in to `ExperimentalPhotoPickerApi` and obtain a
   reference to the view in `onCreate`. Register an
   `EmbeddedPhotoPickerStateChangeListener` for session and selection
   callbacks, and pass your `EmbeddedPhotoPickerFeatureInfo` configuration:

   ```kotlin
   import android.net.Uri
   import android.os.Bundle
   import android.widget.photopicker.EmbeddedPhotoPickerFeatureInfo
   import android.widget.photopicker.EmbeddedPhotoPickerSession
   import androidx.appcompat.app.AppCompatActivity
   import androidx.photopicker.embedded.EmbeddedPhotoPickerView
   import androidx.photopicker.embedded.EmbeddedPhotoPickerView.EmbeddedPhotoPickerStateChangeListener
   import androidx.photopicker.embedded.ExperimentalPhotoPickerApi
   import kotlinx.coroutines.flow.MutableStateFlow
   import kotlinx.coroutines.flow.asStateFlow

   @OptIn(ExperimentalPhotoPickerApi::class)
   class MainActivity : AppCompatActivity() {

       // Keep track of the selected media.
       private val _attachments = MutableStateFlow(emptyList<Uri>())
       val attachments = _attachments.asStateFlow()

       private lateinit var picker: EmbeddedPhotoPickerView
       private var openSession: EmbeddedPhotoPickerSession? = null

       val pickerListener = object : EmbeddedPhotoPickerStateChangeListener {
           override fun onSessionOpened(newSession: EmbeddedPhotoPickerSession) {
               // Keep a reference to the session to notify the embedded picker of
               // user interactions in the host app.
               openSession = newSession
           }

           override fun onSessionError(throwable: Throwable) {}

           override fun onUriPermissionGranted(uris: List<Uri>) {
               // Add newly selected media to the tracked list.
               _attachments.value += uris
           }

           override fun onUriPermissionRevoked(uris: List<Uri>) {
               // Remove newly unselected media from the tracked list.
               _attachments.value -= uris
           }

           override fun onSelectionComplete() {
               // Hide the embedded photo picker after the user finishes selecting media.
           }
       }

       override fun onCreate(savedInstanceState: Bundle?) {
           super.onCreate(savedInstanceState)

           setContentView(R.layout.main_view)
           picker = findViewById(R.id.photopicker)

           // Attach the embedded picker event listener to update the app's UI.
           picker.addEmbeddedPhotoPickerStateChangeListener(pickerListener)

           // Configure embedded picker features such as accent color, max selection
           // limit, preselected URIs, or MIME type filters.
           picker.setEmbeddedPhotoPickerFeatureInfo(
               EmbeddedPhotoPickerFeatureInfo.Builder()
                   .setAccentColor(0xFF0000L)
                   .build()
           )
       }
   }
   ```
3. Use the active [`EmbeddedPhotoPickerSession`](https://developer.android.com/reference/android/widget/photopicker/EmbeddedPhotoPickerSession.md.txt) instance to notify the
   embedded photo picker of configuration changes, layout updates, visibility
   changes, or host-app deselections:

   ```kotlin
   // Notify the embedded picker of a configuration change.
   openSession?.notifyConfigurationChanged(newConfig)

   // Expand the embedded picker after a user interaction.
   openSession?.notifyPhotoPickerExpanded(/* expanded = */ true)

   // Resize the embedded picker.
   openSession?.notifyResized(/* width = */ 512, /* height = */ 256)

   // Show or hide the embedded picker (for example, after submitting a form).
   openSession?.notifyVisibilityChanged(/* visible = */ false)

   // Remove media from the embedded picker after it is deselected in the host
   // app's UI.
   openSession?.requestRevokeUriPermission(removedUris)
   ```

### Key points about the code

- **Session lifecycle** : Hold a reference to the `EmbeddedPhotoPickerSession` passed into `onSessionOpened` to send host-app events back to the picker.
- **Appearance and personalization** : For accent color, thumbnail aspect ratio, night mode, and dimensions, see [Customize appearance and
  launch behavior](https://developer.android.com/training/data-storage/shared/photo-picker/customize).

## See also

- [About the photo picker](https://developer.android.com/training/data-storage/shared/photo-picker.md.txt)
- [Integrate the standard photo picker](https://developer.android.com/training/data-storage/shared/photo-picker/standard.md.txt)
- [Filter and constrain selectable media](https://developer.android.com/training/data-storage/shared/photo-picker/filter-media.md.txt)
- [Highlight albums and search results](https://developer.android.com/training/data-storage/shared/photo-picker/highlight-media.md.txt)
- [Customize appearance and launch behavior](https://developer.android.com/training/data-storage/shared/photo-picker/customize.md.txt)