---
title: https://developer.android.com/training/data-storage/shared/photo-picker/customize
url: https://developer.android.com/training/data-storage/shared/photo-picker/customize
source: md.txt
---

> Documentation index: https://developer.android.com/training/data-storage/shared/photo-picker/llms.txt

Align the standard or embedded photo picker with your app's visual identity and
entry flow by configuring its accent color, thumbnail grid aspect ratio, default
launch tab, and embedded theme mode and dimensions.

## Results

![Photo picker using default dynamic system colors without a custom accent color.](https://developer.android.com/static/training/data-storage/shared/photo-picker/assets/without-accent.png) **Figure 1.** Without setting accent color. ![Photo picker in peek mode displaying a custom accent color on primary controls.](https://developer.android.com/static/training/data-storage/shared/photo-picker/assets/with-accent-peak.png) **Figure 2.** With accent color (peek). ![Photo picker in expanded mode displaying a custom accent color on primary controls.](https://developer.android.com/static/training/data-storage/shared/photo-picker/assets/with-accent-expanded2.png) **Figure 3.** With accent color (expanded). ![Embedded photo picker expanded to fill the full available height without a modifier height limit.](https://developer.android.com/static/training/data-storage/shared/photo-picker/assets/without-limit-expanded2.png) **Figure 4.** Without height limit (expanded). ![Embedded photo picker constrained to a maximum height of 500 dp in expanded mode.](https://developer.android.com/static/training/data-storage/shared/photo-picker/assets/with-500dp-limit-expanded.png) **Figure 5.** With 500 dp height limit (expanded).

## Version compatibility

Customization options vary by platform release, [SDK Extension](https://developer.android.com/guide/sdk-extensions.md.txt) backport,
and picker type. The following table summarizes availability for each feature
covered on this page:

| Capability | Standard photo picker | Embedded photo picker |
|---|---|---|
| Accent color | API level 35, or Android 11 (API level 30) with SDK Extensions version 12 (`setAccentColor`, `EXTRA_PICK_IMAGES_ACCENT_COLOR`) | API level 36, or Android 14 (API level 34) with SDK Extensions version 15 (`setAccentColor`) |
| Default launch tab | API level 35, or Android 11 (API level 30) with SDK Extensions version 12 (`setDefaultTab`, `EXTRA_PICK_IMAGES_LAUNCH_TAB`) | API level 37.1, or Android 14 (API level 34) with SDK Extensions version 23 (`setLaunchTab`) |
| Thumbnail grid aspect ratio | API level 37, or Android 14 (API level 34) with SDK Extensions version 22 (`UiCustomizationParams`, `PhotoPickerUiCustomizationParams`) | API level 37.1, or Android 14 (API level 34) with SDK Extensions version 23 (`EmbeddedPhotoPickerUiCustomizationParams`) |
| Theme night mode | N/A (embedded picker only) | API level 36, or Android 14 (API level 34) with SDK Extensions version 15 (`setThemeNightMode`) |
| Custom height dimensions | N/A (embedded picker only) | Android 14 (API level 34) with SDK Extensions version 15 and higher (Compose `Modifier.height`) |

### Dependencies

Include the Jetpack photo picker artifact for the integration your app uses:

### Kotlin

```kotlin
dependencies {
    // Standard photo picker
    implementation("androidx.photopicker:photopicker-activity:1.0.0-beta01")

    // Embedded photo picker (Compose or Views)
    implementation("androidx.photopicker:photopicker-embedded-compose:1.0.0-beta01")
    // implementation("androidx.photopicker:photopicker-embedded:1.0.0-beta01")
}
```

### Groovy

```groovy
dependencies {
    // Standard photo picker
    implementation 'androidx.photopicker:photopicker-activity:1.0.0-beta01'

    // Embedded photo picker (Compose or Views)
    implementation 'androidx.photopicker:photopicker-embedded-compose:1.0.0-beta01'
    // implementation 'androidx.photopicker:photopicker-embedded:1.0.0-beta01'
}
```

## Set an accent color

By default, the photo picker uses the [dynamic colors provided by the
system](https://m3.material.io/styles/color/dynamic/choosing-a-source) that the user selects in device theming settings. Setting
an accent color personalizes primary picker elements---such as the **Done**
button, selection checkmarks, and active tab indicator---while keeping all other
colors aligned with Android Material guidelines.

### Standard photo picker

Call `setAccentColor` on [`PickVisualMediaRequest.Builder`](https://developer.android.com/reference/kotlin/androidx/photopicker/activity/PickVisualMediaRequest.Builder.md.txt) in Kotlin
Activities or Jetpack Compose. This capability is available on API level 35 and
higher, and back to Android 11 (API level 30) with SDK Extensions version 12:

```kotlin
import androidx.photopicker.activity.PickVisualMedia
import androidx.photopicker.activity.PickVisualMediaRequest

pickMedia.launch(
    PickVisualMediaRequest.Builder()
        .setMediaType(PickVisualMedia.ImageAndVideo)
        .setAccentColor(0xFF0000L)
        .build()
)
```

### Embedded photo picker

Call `setAccentColor` on [`EmbeddedPhotoPickerFeatureInfo.Builder`](https://developer.android.com/reference/android/widget/photopicker/EmbeddedPhotoPickerFeatureInfo.Builder.md.txt) on API
level 36 and higher, and back to Android 14 (API level 34) with SDK Extensions
version 15:

```kotlin
import android.widget.photopicker.EmbeddedPhotoPickerFeatureInfo

val info = EmbeddedPhotoPickerFeatureInfo.Builder()
    .setAccentColor(0xFF0000L)
    .build()

// Jetpack Compose
EmbeddedPhotoPicker(
    state = pickerState,
    embeddedPhotoPickerFeatureInfo = info,
)

// Android Views
// picker.setEmbeddedPhotoPickerFeatureInfo(info)
```

### Key points about the code

- **Fully opaque color required** : Pass a `Long` hex color value. The accent color is treated as fully opaque, and any alpha (transparency) component is ignored.
- **Permitted luminance range** : Only colors with a luminance (brightness) value between `0.05` and `0.9` are permitted.
- **Platform intent extra** : In the standard photo picker, the underlying platform extra is [`MediaStore.EXTRA_PICK_IMAGES_ACCENT_COLOR`](https://developer.android.com/reference/android/provider/MediaStore.md.txt#EXTRA_PICK_IMAGES_ACCENT_COLOR).

## Customize thumbnail grid aspect ratio

By default, the photo picker renders media thumbnails in a 1:1 square grid. For
workflows such as vertical video or story creation, you can request a 9:16
portrait aspect ratio instead.

The following table lists the supported aspect ratio constants (available on
[`UiCustomizationParams`](https://developer.android.com/reference/kotlin/androidx/photopicker/activity/params/UiCustomizationParams.md.txt), [`PhotoPickerUiCustomizationParams`](https://developer.android.com/reference/android/widget/photopicker/PhotoPickerUiCustomizationParams.md.txt), and
[`EmbeddedPhotoPickerUiCustomizationParams`](https://developer.android.com/reference/android/widget/photopicker/EmbeddedPhotoPickerUiCustomizationParams.md.txt)):

| Constant | Behavior |
|---|---|
| `ASPECT_RATIO_SQUARE_1_1` | Requests square 1:1 thumbnail sizing in the media grid (default behavior). |
| `ASPECT_RATIO_PORTRAIT_9_16` | Requests portrait 9:16 thumbnail sizing in the media grid. |
| `ASPECT_RATIO_UNDEFINED` | Sent when the calling app doesn't specify an aspect ratio. |

### Standard photo picker

Build a Jetpack [`UiCustomizationParams`](https://developer.android.com/reference/kotlin/androidx/photopicker/activity/params/UiCustomizationParams.md.txt) instance and pass it to
`setUiCustomizationParams` on [`PickVisualMediaRequest.Builder`](https://developer.android.com/reference/kotlin/androidx/photopicker/activity/PickVisualMediaRequest.Builder.md.txt) on API
level 37 and higher, and back to Android 14 (API level 34) with SDK Extensions
version 22:

```kotlin
import androidx.photopicker.activity.PickVisualMedia
import androidx.photopicker.activity.PickVisualMediaRequest
import androidx.photopicker.activity.params.UiCustomizationParams

val uiParams = UiCustomizationParams.Builder()
    .setAspectRatio(UiCustomizationParams.ASPECT_RATIO_PORTRAIT_9_16)
    .build()

pickMedia.launch(
    PickVisualMediaRequest.Builder()
        .setMediaType(PickVisualMedia.ImageAndVideo)
        .setUiCustomizationParams(uiParams)
        .build()
)
```

### Embedded photo picker

Build an [`EmbeddedPhotoPickerUiCustomizationParams`](https://developer.android.com/reference/android/widget/photopicker/EmbeddedPhotoPickerUiCustomizationParams.md.txt) instance and pass it to
`setEmbeddedUiCustomizationParams` on
[`EmbeddedPhotoPickerFeatureInfo.Builder`](https://developer.android.com/reference/android/widget/photopicker/EmbeddedPhotoPickerFeatureInfo.Builder.md.txt) on API level 37.1 and higher, and
back to Android 14 (API level 34) with SDK Extensions version 23:

```kotlin
import android.widget.photopicker.EmbeddedPhotoPickerFeatureInfo
import android.widget.photopicker.EmbeddedPhotoPickerUiCustomizationParams

val uiParams = EmbeddedPhotoPickerUiCustomizationParams.Builder()
    .setAspectRatio(EmbeddedPhotoPickerUiCustomizationParams.ASPECT_RATIO_PORTRAIT_9_16)
    .build()

val featureInfo = EmbeddedPhotoPickerFeatureInfo.Builder()
    .setEmbeddedUiCustomizationParams(uiParams)
    .build()
```

### Key points about the code

- **Scale-and-crop rendering**: Thumbnails scale to fill the requested container aspect ratio. When square or landscape photos appear in 9:16 portrait cells, excess width is cropped from the sides.
- **Opt-in compatibility**: Setting a custom aspect ratio is opt-in and introduces no breaking behavioral changes for apps that don't configure UI customization parameters.
- **Use `setEmbeddedUiCustomizationParams` in the embedded picker** : Avoid `setUiCustomizationParams` and `getUiCustomizationParams` on `EmbeddedPhotoPickerFeatureInfo`, which were deprecated in API level 37.1.
- **Platform intent extra** : For direct `MediaStore.ACTION_PICK_IMAGES` intents in the standard picker, pass a `PhotoPickerUiCustomizationParams` object using [`MediaStore.EXTRA_PICK_IMAGES_UI_CUSTOMIZATION_PARAMS`](https://developer.android.com/reference/android/provider/MediaStore.md.txt#EXTRA_PICK_IMAGES_UI_CUSTOMIZATION_PARAMS).

## Select the default launch tab

You can choose whether the photo picker opens to the **Photos** tab or the
**Albums** (or **Collections**) tab when launched.

### Standard photo picker

Call `setDefaultTab` on `PickVisualMediaRequest.Builder` with
[`PickVisualMedia.DefaultTab.PhotosTab`](https://developer.android.com/reference/kotlin/androidx/photopicker/activity/PickVisualMedia.DefaultTab.PhotosTab.md.txt) (default) or
[`PickVisualMedia.DefaultTab.AlbumsTab`](https://developer.android.com/reference/kotlin/androidx/photopicker/activity/PickVisualMedia.DefaultTab.AlbumsTab.md.txt) in Kotlin Activities or Jetpack
Compose. This capability is available on API level 35 and higher, and back to
Android 11 (API level 30) with SDK Extensions version 12:

```kotlin
import androidx.photopicker.activity.PickVisualMedia
import androidx.photopicker.activity.PickVisualMediaRequest

pickMedia.launch(
    PickVisualMediaRequest.Builder()
        .setMediaType(PickVisualMedia.ImageAndVideo)
        .setDefaultTab(PickVisualMedia.DefaultTab.AlbumsTab)
        .build()
)
```

### Embedded photo picker

Call `setLaunchTab` on [`EmbeddedPhotoPickerFeatureInfo.Builder`](https://developer.android.com/reference/android/widget/photopicker/EmbeddedPhotoPickerFeatureInfo.Builder.md.txt) with
`EmbeddedPhotoPickerFeatureInfo.TAB_IMAGES` (default), `TAB_ALBUMS`, or
`TAB_UNSET` on API level 37.1 and higher, and back to Android 14 (API level 34)
with SDK Extensions version 23:

```kotlin
import android.widget.photopicker.EmbeddedPhotoPickerFeatureInfo

val featureInfo = EmbeddedPhotoPickerFeatureInfo.Builder()
    .setLaunchTab(EmbeddedPhotoPickerFeatureInfo.TAB_ALBUMS)
    .build()
```

### Key points about the code

- **Platform intent extra** : For direct `MediaStore.ACTION_PICK_IMAGES` intents in the standard picker, use [`MediaStore.EXTRA_PICK_IMAGES_LAUNCH_TAB`](https://developer.android.com/reference/android/provider/MediaStore.md.txt#EXTRA_PICK_IMAGES_LAUNCH_TAB) with `MediaStore.PICK_IMAGES_TAB_IMAGES` or `MediaStore.PICK_IMAGES_TAB_ALBUMS`.
- **Embedded-only launch and surface controls** : For embedded-specific launch behaviors---launching directly in expanded state (`setPickerLaunchedInExpandedState`), enabling scrolling in collapsed mode (`setCollapsedModeScrollingEnabled`), and controlling selection bar visibility in expanded mode (`setSelectionBarVisibleInExpandedMode`)---see [Configure launch state and surface controls](https://developer.android.com/training/data-storage/shared/photo-picker/embedded.md.txt#configure-launch-state-and-surface-controls).

## Configure embedded-only visual options

In addition to accent color, aspect ratio, and default launch tab, the embedded
photo picker lets you override the theme night mode and constrain picker
dimensions in Jetpack Compose.

### Set theme night mode

Call `setThemeNightMode` on [`EmbeddedPhotoPickerFeatureInfo.Builder`](https://developer.android.com/reference/android/widget/photopicker/EmbeddedPhotoPickerFeatureInfo.Builder.md.txt) on
API level 36 and higher, and back to Android 14 (API level 34) with SDK
Extensions version 15, to set the embedded photo picker to light
(`Configuration.UI_MODE_NIGHT_NO`), dark (`Configuration.UI_MODE_NIGHT_YES`),
or system theme (`Configuration.UI_MODE_NIGHT_UNDEFINED`, default) irrespective
of the device theme:

```kotlin
import android.content.res.Configuration
import android.widget.photopicker.EmbeddedPhotoPickerFeatureInfo

val featureInfo = EmbeddedPhotoPickerFeatureInfo.Builder()
    .setThemeNightMode(Configuration.UI_MODE_NIGHT_YES)
    .build()
```

- **Independent of device theme**: Setting a night mode option lets the embedded photo picker match your app's own light or dark color scheme even when the user's device uses a different system theme.

### Set picker dimensions

By default, the size of the embedded photo picker isn't limited. In Jetpack
Compose, pass a `Modifier` such as `Modifier.height` to constrain the picker's
height:

```kotlin
import androidx.compose.foundation.layout.height
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import androidx.photopicker.embedded.compose.EmbeddedPhotoPicker

EmbeddedPhotoPicker(
    modifier = Modifier.height(500.dp),
    state = pickerState,
)
```

- **Layout flexibility** : Constraining the height lets you keep host-app controls visible alongside the embedded photo picker in expanded mode (see the **Results** visual comparison).

## See also

- [About the photo picker](https://developer.android.com/training/data-storage/shared/photo-picker.md.txt)
- [Integrate the standard photo picker](https://developer.android.com/training/data-storage/shared/photo-picker/standard.md.txt)
- [Integrate the embedded photo picker](https://developer.android.com/training/data-storage/shared/photo-picker/embedded.md.txt)
- [Filter and constrain selectable media](https://developer.android.com/training/data-storage/shared/photo-picker/filter-media.md.txt)
- [Highlight albums and search results](https://developer.android.com/training/data-storage/shared/photo-picker/highlight-media.md.txt)