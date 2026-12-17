---
title: https://developer.android.com/training/data-storage/shared/photo-picker/filter-media
url: https://developer.android.com/training/data-storage/shared/photo-picker/filter-media
source: md.txt
---

> Documentation index: https://developer.android.com/training/data-storage/shared/photo-picker/llms.txt

Restrict which photos and videos users can select in either the standard or
embedded photo picker by item count, MIME type list, pixel resolution,
individual file size in bytes, cumulative batch size, and video duration.
Defining these constraints upfront helps users choose media that fits your app's
upload, messaging, or playback requirements.

## Version compatibility

Fine-grained selection constraints use the immutable
[`PhotoPickerSelectionParams`](https://developer.android.com/reference/android/widget/photopicker/PhotoPickerSelectionParams.md.txt) platform class (and Jetpack
[`SelectionParams`](https://developer.android.com/reference/kotlin/androidx/photopicker/activity/params/SelectionParams.md.txt) wrapper for the standard photo picker) introduced in API
level 37, and back to Android 14 (API level 34) with [SDK Extensions](https://developer.android.com/guide/sdk-extensions.md.txt)
version 22. Earlier releases also support maximum selection limits and MIME
type filtering directly through picker-specific APIs.

The following table lists the minimum platform version and SDK Extension
requirements for each filtering and constraint capability:

| Capability | Standard photo picker | Embedded photo picker |
|---|---|---|
| Maximum selection limit | Android 11 (API level 30) using `PickMultipleVisualMedia(maxItems)`; ignored on `ACTION_OPEN_DOCUMENT` fallback | API level 36, or Android 14 (API level 34) with SDK Extensions version 15, using `EmbeddedPhotoPickerFeatureInfo.Builder.setMaxSelectionLimit` |
| Single MIME type filter | Android 11 (API level 30) using `PickVisualMedia.SingleMimeType` | Supported using `setMimeTypes` (see next row) |
| Multi-MIME type list | API level 37, or Android 14 (API level 34) with SDK Extensions version 22, using `SelectionParams.Builder.setMimeTypes` | API level 36, or Android 14 (API level 34) with SDK Extensions version 15, using `EmbeddedPhotoPickerFeatureInfo.Builder.setMimeTypes`; API level 37, or Android 14 (API level 34) with SDK Extensions version 22, using `PhotoPickerSelectionParams.Builder.setMimeTypes` |
| Min and max resolution in pixels, max item file size in bytes, max cumulative batch size in bytes, and min and max video duration | API level 37, or Android 14 (API level 34) with SDK Extensions version 22, using `SelectionParams` (or `MediaStore.EXTRA_PICK_IMAGES_SELECTION_PARAMS`) | API level 37, or Android 14 (API level 34) with SDK Extensions version 22, using `PhotoPickerSelectionParams` and `EmbeddedPhotoPickerFeatureInfo.Builder.setSelectionParams` |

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

## Set maximum selection limits

In the embedded photo picker, call `setMaxSelectionLimit` on
[`EmbeddedPhotoPickerFeatureInfo.Builder`](https://developer.android.com/reference/android/widget/photopicker/EmbeddedPhotoPickerFeatureInfo.Builder.md.txt) to cap how many items a user can
pick:

```kotlin
import android.widget.photopicker.EmbeddedPhotoPickerFeatureInfo

val featureInfo = EmbeddedPhotoPickerFeatureInfo.Builder()
    .setMaxSelectionLimit(5)
    .build()
```

### Key points about the code

- **Valid range** : Pass a positive integer greater than or equal to `1` and less than or equal to [`MediaStore.getPickImagesMaxLimit`](https://developer.android.com/reference/android/provider/MediaStore.md.txt#getPickImagesMaxLimit()).
- **Standard photo picker equivalent** : In the standard photo picker, pass your maximum item count directly to `PickMultipleVisualMedia(maxItems)` (or `PickVisualMediaRequest.Builder.setMaxItems`). For the complete code example, see [Select multiple media items](https://developer.android.com/training/data-storage/shared/photo-picker/standard.md.txt#select-multiple-items).

## Filter by MIME types

To allow selection from a list of specific MIME types on API level 37 and
higher, and back to Android 14 (API level 34) with SDK Extensions version 22,
call `setMimeTypes` on [`SelectionParams.Builder`](https://developer.android.com/reference/kotlin/androidx/photopicker/activity/params/SelectionParams.Builder.md.txt) (standard picker) or
[`PhotoPickerSelectionParams.Builder`](https://developer.android.com/reference/android/widget/photopicker/PhotoPickerSelectionParams.Builder.md.txt) (embedded picker):

```kotlin
import androidx.photopicker.activity.params.SelectionParams

// Standard photo picker (Jetpack photopicker-activity)
val standardParams = SelectionParams.Builder()
    .setMimeTypes(listOf("image/jpeg", "image/png", "video/mp4"))
    .build()
```

```kotlin
import android.widget.photopicker.PhotoPickerSelectionParams

// Embedded photo picker (platform PhotoPickerSelectionParams)
val embeddedParams = PhotoPickerSelectionParams.Builder()
    .setMimeTypes(listOf("image/jpeg", "image/png", "video/mp4"))
    .build()
```

On devices running API level 36 and higher, and back to Android 14 (API level
34) with SDK Extensions version 15, you can also configure MIME type filtering
directly on `EmbeddedPhotoPickerFeatureInfo.Builder` in the embedded photo
picker:

```kotlin
val featureInfo = EmbeddedPhotoPickerFeatureInfo.Builder()
    .setMimeTypes(listOf("image/jpeg", "image/png"))
    .build()
```

### Key points about the code

- **Single-MIME versus multi-MIME filtering** : `PickVisualMedia.SingleMimeType` in the standard photo picker restricts selection to one MIME type. `setMimeTypes` accepts a `List<String>` of allowed MIME types.

## Constrain resolution, file size, batch size, and video duration

Use [`SelectionParams.Builder`](https://developer.android.com/reference/kotlin/androidx/photopicker/activity/params/SelectionParams.Builder.md.txt) (for the standard picker) or
[`PhotoPickerSelectionParams.Builder`](https://developer.android.com/reference/android/widget/photopicker/PhotoPickerSelectionParams.Builder.md.txt) (for the embedded picker) on API
level 37 and higher, and back to Android 14 (API level 34) with SDK Extensions
version 22, to combine pixel resolution limits, individual file size caps,
cumulative batch size limits, and video duration bounds in one immutable
configuration object:

```kotlin
import android.widget.photopicker.PhotoPickerSelectionParams
import java.time.Duration

val selectionParams = PhotoPickerSelectionParams.Builder()
    .setMimeTypes(listOf("image/jpeg", "image/png", "video/mp4"))
    .setMinMediaItemResolutionInPixels(640L * 480L)
    .setMaxMediaItemResolutionInPixels(3840L * 2160L)
    .setMaxMediaItemSizeInBytes(10L * 1024L * 1024L)
    .setMaxSelectionBatchSizeInBytes(25L * 1024L * 1024L)
    .setMinVideoDuration(Duration.ofSeconds(3))
    .setMaxVideoDuration(Duration.ofSeconds(60))
    .build()
```

If you reuse a builder instance and need to remove a previously configured
constraint before calling `build`, call the matching `clear` method:

```kotlin
val updatedParams = PhotoPickerSelectionParams.Builder()
    .setMaxMediaItemSizeInBytes(10L * 1024L * 1024L)
    // Remove individual constraints as needed.
    .clearMimeTypes()
    .clearMinMediaItemResolution()
    .clearMaxMediaItemResolution()
    .clearMaxMediaItemSize()
    .clearMaxSelectionBatchSize()
    .clearMinVideoDuration()
    .clearMaxVideoDuration()
    .build()
```

### Key points about the code

- **Pixel resolution (`setMinMediaItemResolutionInPixels`,
  `setMaxMediaItemResolutionInPixels`)** : Sets the minimum required or maximum allowed resolution in total pixels. `setMinMediaItemResolutionInPixels` accepts non-negative `Long` values (`>= 0L`), while `setMaxMediaItemResolutionInPixels` requires a strictly positive `Long` value (`> 0L`). If the minimum exceeds the maximum, `build` throws an exception.
- **Individual file size (`setMaxMediaItemSizeInBytes`)** : Caps the file size, in bytes, of any single selectable media item. Requires a strictly positive `Long` value (`> 0L`).
- **Cumulative batch size (`setMaxSelectionBatchSizeInBytes`)** : Caps the total combined size, in bytes, across the entire batch of selected items---useful for messaging or email attachment limits. Requires a strictly positive `Long` value (`> 0L`).
- **Video duration (`setMinVideoDuration`, `setMaxVideoDuration`)** : Sets the minimum required or maximum allowed duration for a video to be selectable, using `java.time.Duration`. `setMaxVideoDuration` requires a strictly positive duration (`> 0`). If the minimum exceeds the maximum, `build` throws an exception.
- **UI behavior for ineligible items**: Media items that don't satisfy your configured constraints are disabled for selection in the photo picker UI.
- **Clearing constraints** : Both `SelectionParams.Builder` and `PhotoPickerSelectionParams.Builder` provide `clearMimeTypes`, `clearMinMediaItemResolution`, `clearMaxMediaItemResolution`, `clearMaxMediaItemSize`, `clearMaxSelectionBatchSize`, `clearMinVideoDuration`, and `clearMaxVideoDuration` to remove constraints before calling `build`.

## Apply selection parameters

Pass your selection parameters object when launching either the standard or
embedded photo picker.

### Standard photo picker

Build a Jetpack [`SelectionParams`](https://developer.android.com/reference/kotlin/androidx/photopicker/activity/params/SelectionParams.md.txt) object (using the same setter and `clear`
methods shown in the preceding section) and pass it to `setSelectionParams` on
[`PickVisualMediaRequest.Builder`](https://developer.android.com/reference/kotlin/androidx/photopicker/activity/PickVisualMediaRequest.Builder.md.txt) (works in Kotlin Activities and Jetpack
Compose):

```kotlin
import android.os.Build
import androidx.annotation.RequiresExtension
import androidx.photopicker.activity.PickVisualMedia
import androidx.photopicker.activity.PickVisualMediaRequest
import androidx.photopicker.activity.params.SelectionParams
import java.time.Duration

@RequiresExtension(extension = Build.VERSION_CODES.UPSIDE_DOWN_CAKE, version = 22)
fun launchWithConstraints() {
    val selectionParams = SelectionParams.Builder()
        .setMimeTypes(listOf("image/jpeg", "image/png", "video/mp4"))
        .setMaxMediaItemSizeInBytes(10L * 1024L * 1024L)
        .setMaxSelectionBatchSizeInBytes(25L * 1024L * 1024L)
        .setMaxVideoDuration(Duration.ofSeconds(60))
        .build()

    pickMultipleMedia.launch(
        PickVisualMediaRequest.Builder()
            .setMediaType(PickVisualMedia.ImageAndVideo)
            .setSelectionParams(selectionParams)
            .build()
    )
}
```

### Embedded photo picker

Pass your [`PhotoPickerSelectionParams`](https://developer.android.com/reference/android/widget/photopicker/PhotoPickerSelectionParams.md.txt) object to `setSelectionParams` on
[`EmbeddedPhotoPickerFeatureInfo.Builder`](https://developer.android.com/reference/android/widget/photopicker/EmbeddedPhotoPickerFeatureInfo.Builder.md.txt):

```kotlin
val featureInfo = EmbeddedPhotoPickerFeatureInfo.Builder()
    .setMaxSelectionLimit(5)
    .setSelectionParams(selectionParams)
    .build()

// Jetpack Compose
EmbeddedPhotoPicker(
    state = pickerState,
    embeddedPhotoPickerFeatureInfo = featureInfo,
)

// Android Views
// picker.setEmbeddedPhotoPickerFeatureInfo(featureInfo)
```

### Key points about the code

- **Platform intent extra** : For direct `MediaStore.ACTION_PICK_IMAGES` intents in the standard photo picker, pass `PhotoPickerSelectionParams` using [`MediaStore.EXTRA_PICK_IMAGES_SELECTION_PARAMS`](https://developer.android.com/reference/android/provider/MediaStore.md.txt#EXTRA_PICK_IMAGES_SELECTION_PARAMS).
- **Immutable configuration** : Both `SelectionParams` and `PhotoPickerSelectionParams` are immutable once built and apply consistent validation rules across standard and embedded photo picker integrations.

## See also

- [About the photo picker](https://developer.android.com/training/data-storage/shared/photo-picker.md.txt)
- [Integrate the standard photo picker](https://developer.android.com/training/data-storage/shared/photo-picker/standard.md.txt)
- [Integrate the embedded photo picker](https://developer.android.com/training/data-storage/shared/photo-picker/embedded.md.txt)
- [Highlight albums and search results](https://developer.android.com/training/data-storage/shared/photo-picker/highlight-media.md.txt)
- [Customize appearance and launch behavior](https://developer.android.com/training/data-storage/shared/photo-picker/customize.md.txt)