---
title: https://developer.android.com/training/data-storage/shared/photo-picker/standard
url: https://developer.android.com/training/data-storage/shared/photo-picker/standard
source: md.txt
---

> Documentation index: https://developer.android.com/training/data-storage/shared/photo-picker/llms.txt

Use Jetpack Activity result contracts (`PickVisualMedia` and
`PickMultipleVisualMedia`) to launch the standard photo picker as a system modal
sheet for selecting one or more images and videos. If the photo picker isn't
available on a device, the library automatically invokes the
`ACTION_OPEN_DOCUMENT` intent action on Android 4.4 (API level 19) and higher.

## Results

![Photo picker dialog showing media files on the device so a user can select an item to share with an app.](https://developer.android.com/static/images/training/data-storage/kotlin-picker.gif) **Figure 1.** The standard photo picker presents a modal UI for selecting images and videos.

## Version compatibility

The standard photo picker is available on devices running Android 11 (API level
30) and higher that receive [Modular System Components](https://source.android.com/devices/architecture/modular-system) through [Google
System Updates](https://support.google.com/product-documentation/answer/11412553). Devices running Android 4.4 (API level 19) through Android
10 (API level 29), as well as Android Go devices running Android 11 or 12 with
Google Play services, can install a backported version.

The following table lists the minimum platform version and [SDK Extension](https://developer.android.com/guide/sdk-extensions.md.txt)
requirements for standard photo picker capabilities covered on this page:

| Capability | Minimum platform version | SDK Extension backport |
|---|---|---|
| Single and multiple media selection | Android 11 (API level 30); backport to API level 19 using Google Play services | N/A |
| HDR video transcoding | Android 13 (API level 33) | N/A |
| Ordered selection | API level 35 | Android 11 (API level 30) with SDK Extensions version 12 |
| Preselected URIs | API level 36 | Android 11 (API level 30) with SDK Extensions version 15 |
| Opt-in EXIF location metadata | API level 37.1 | Android 13 (API level 33) with SDK Extensions version 23 |

### Dependencies

To access the full set of standard photo picker features---including selection
constraints, highlighting, aspect ratio customization, and opt-in location
metadata---add the [`androidx.photopicker:photopicker-activity`](https://developer.android.com/jetpack/androidx/releases/photopicker.md.txt) artifact to
your module's `build.gradle` file. For core single and multiple selection,
ordered selection, accent color, default tab, and HDR transcoding only, you can
use [`androidx.activity`](https://developer.android.com/jetpack/androidx/releases/activity.md.txt) version `1.13.0` or higher
instead.

### Kotlin

```kotlin
dependencies {
    implementation("androidx.photopicker:photopicker-activity:1.0.0-beta01")

    // Required for rememberLauncherForActivityResult in Jetpack Compose.
    implementation("androidx.activity:activity-compose:1.13.0")
}
```

### Groovy

```groovy
dependencies {
    implementation 'androidx.photopicker:photopicker-activity:1.0.0-beta01'

    // Required for rememberLauncherForActivityResult in Jetpack Compose.
    implementation 'androidx.activity:activity-compose:1.13.0'
}
```

## Select a single media item

To let the user select a single image or video, register and launch the
[`PickVisualMedia`](https://developer.android.com/reference/kotlin/androidx/photopicker/activity/PickVisualMedia.md.txt) activity result contract:

### Compose

```kotlin
// Registers a photo picker activity launcher in single-select mode.
val pickMedia = rememberLauncherForActivityResult(PickVisualMedia()) { uri ->
    // Callback is invoked after the user selects a media item or closes the
    // photo picker.
    if (uri != null) {
        Log.d("PhotoPicker", "Selected URI: $uri")
    } else {
        Log.d("PhotoPicker", "No media selected")
    }
}

// Include only one of the following calls to launch(), depending on the types
// of media that you want to let the user choose from.

// Launch the photo picker and let the user choose images and videos.
pickMedia.launch(PickVisualMediaRequest(PickVisualMedia.ImageAndVideo))

// Launch the photo picker and let the user choose only images.
pickMedia.launch(PickVisualMediaRequest(PickVisualMedia.ImageOnly))

// Launch the photo picker and let the user choose only videos.
pickMedia.launch(PickVisualMediaRequest(PickVisualMedia.VideoOnly))

// Launch the photo picker and let the user choose only images or videos of a
// specific MIME type, such as GIFs.
val mimeType = "image/gif"
pickMedia.launch(PickVisualMediaRequest(PickVisualMedia.SingleMimeType(mimeType)))
```

### Views

```kotlin
// Registers a photo picker activity launcher in single-select mode.
val pickMedia = registerForActivityResult(PickVisualMedia()) { uri ->
    // Callback is invoked after the user selects a media item or closes the
    // photo picker.
    if (uri != null) {
        Log.d("PhotoPicker", "Selected URI: $uri")
    } else {
        Log.d("PhotoPicker", "No media selected")
    }
}

// Include only one of the following calls to launch(), depending on the types
// of media that you want to let the user choose from.

// Launch the photo picker and let the user choose images and videos.
pickMedia.launch(PickVisualMediaRequest(PickVisualMedia.ImageAndVideo))

// Launch the photo picker and let the user choose only images.
pickMedia.launch(PickVisualMediaRequest(PickVisualMedia.ImageOnly))

// Launch the photo picker and let the user choose only videos.
pickMedia.launch(PickVisualMediaRequest(PickVisualMedia.VideoOnly))

// Launch the photo picker and let the user choose only images or videos of a
// specific MIME type, such as GIFs.
val mimeType = "image/gif"
pickMedia.launch(PickVisualMediaRequest(PickVisualMedia.SingleMimeType(mimeType)))
```

### Views

```java
// Registers a photo picker activity launcher in single-select mode.
ActivityResultLauncher<PickVisualMediaRequest> pickMedia =
        registerForActivityResult(new PickVisualMedia(), uri -> {
    // Callback is invoked after the user selects a media item or closes the
    // photo picker.
    if (uri != null) {
        Log.d("PhotoPicker", "Selected URI: " + uri);
    } else {
        Log.d("PhotoPicker", "No media selected");
    }
});

// Include only one of the following calls to launch(), depending on the types
// of media that you want to let the user choose from.

// Launch the photo picker and let the user choose images and videos.
pickMedia.launch(new PickVisualMediaRequest.Builder()
        .setMediaType(PickVisualMedia.ImageAndVideo.INSTANCE)
        .build());

// Launch the photo picker and let the user choose only images.
pickMedia.launch(new PickVisualMediaRequest.Builder()
        .setMediaType(PickVisualMedia.ImageOnly.INSTANCE)
        .build());

// Launch the photo picker and let the user choose only videos.
pickMedia.launch(new PickVisualMediaRequest.Builder()
        .setMediaType(PickVisualMedia.VideoOnly.INSTANCE)
        .build());

// Launch the photo picker and let the user choose only images or videos of a
// specific MIME type, such as GIFs.
String mimeType = "image/gif";
pickMedia.launch(new PickVisualMediaRequest.Builder()
        .setMediaType(new PickVisualMedia.SingleMimeType(mimeType))
        .build());
```

### Key points about the code

- **Half-screen presentation** : When you use `PickVisualMedia`, the photo picker opens in half-screen mode.
- **Automatic fallback** : If the photo picker isn't available on the device, the library invokes [`ACTION_OPEN_DOCUMENT`](https://developer.android.com/reference/android/content/Intent.md.txt#ACTION_OPEN_DOCUMENT) instead on Android 4.4 (API level 19) and higher. To check availability explicitly, call [`isPhotoPickerAvailable`](https://developer.android.com/reference/kotlin/androidx/photopicker/activity/PickVisualMedia.md.txt#isPhotoPickerAvailable(android.content.Context)).
- **Advanced filtering** : To filter by multiple MIME types, pixel resolution, file size, or video duration, see [Filter and constrain selectable
  media](https://developer.android.com/training/data-storage/shared/photo-picker/filter-media).

## Select multiple media items

To let the user select multiple images or videos, register the
[`PickMultipleVisualMedia`](https://developer.android.com/reference/kotlin/androidx/photopicker/activity/PickMultipleVisualMedia.md.txt) contract and pass a maximum item limit:

### Compose

```kotlin
// Registers a photo picker activity launcher in multi-select mode.
// In this example, the app lets the user select up to 5 media files.
val pickMultipleMedia =
        rememberLauncherForActivityResult(PickMultipleVisualMedia(5)) { uris ->
    // Callback is invoked after the user selects media items or closes the
    // photo picker.
    if (uris.isNotEmpty()) {
        Log.d("PhotoPicker", "Number of items selected: ${uris.size}")
    } else {
        Log.d("PhotoPicker", "No media selected")
    }
}

// Launch the photo picker and let the user choose images and videos.
pickMultipleMedia.launch(PickVisualMediaRequest(PickVisualMedia.ImageAndVideo))
```

### Views

```kotlin
// Registers a photo picker activity launcher in multi-select mode.
// In this example, the app lets the user select up to 5 media files.
val pickMultipleMedia =
        registerForActivityResult(PickMultipleVisualMedia(5)) { uris ->
    // Callback is invoked after the user selects media items or closes the
    // photo picker.
    if (uris.isNotEmpty()) {
        Log.d("PhotoPicker", "Number of items selected: ${uris.size}")
    } else {
        Log.d("PhotoPicker", "No media selected")
    }
}

// Launch the photo picker and let the user choose images and videos.
pickMultipleMedia.launch(PickVisualMediaRequest(PickVisualMedia.ImageAndVideo))
```

### Views

```java
// Registers a photo picker activity launcher in multi-select mode.
// In this example, the app lets the user select up to 5 media files.
ActivityResultLauncher<PickVisualMediaRequest> pickMultipleMedia =
        registerForActivityResult(new PickMultipleVisualMedia(5), uris -> {
    // Callback is invoked after the user selects media items or closes the
    // photo picker.
    if (!uris.isEmpty()) {
        Log.d("PhotoPicker", "Number of items selected: " + uris.size());
    } else {
        Log.d("PhotoPicker", "No media selected");
    }
});

// Launch the photo picker and let the user choose images and videos.
pickMultipleMedia.launch(new PickVisualMediaRequest.Builder()
        .setMediaType(PickVisualMedia.ImageAndVideo.INSTANCE)
        .build());
```

### Key points about the code

- **Platform maximum limit** : Call [`MediaStore.getPickImagesMaxLimit`](https://developer.android.com/reference/android/provider/MediaStore.md.txt#getPickImagesMaxLimit()) to check the maximum number of items you can request.
- **Fallback behavior** : If the photo picker isn't available and the library falls back to `ACTION_OPEN_DOCUMENT`, the system ignores the specified maximum item limit.

### Enable ordered selection

Ordered selection displays sequential numeric badges (such as `1`, `2`, and `3`)
on selected thumbnails and returns URIs in the exact order that the user selects
them. This feature is available on API level 35 and higher, and back to Android
11 (API level 30) with SDK Extensions version 12.

To enable ordered selection with `PickMultipleVisualMedia` in Kotlin Activities
or Jetpack Compose, call `setOrderedSelection(true)` on
[`PickVisualMediaRequest.Builder`](https://developer.android.com/reference/kotlin/androidx/photopicker/activity/PickVisualMediaRequest.Builder.md.txt):

```kotlin
pickMultipleMedia.launch(
    PickVisualMediaRequest.Builder()
        .setMediaType(PickVisualMedia.ImageAndVideo)
        .setOrderedSelection(true)
        .build()
)
```

- **Platform intent extra** : The underlying platform intent extra is `MediaStore.EXTRA_PICK_IMAGES_IN_ORDER`. Use `PickVisualMediaRequest.Builder.setOrderedSelection` when integrating through Jetpack.
- **Result ordering** : The `uris` list delivered to your activity result callback matches the numbered sequence shown in the picker UI.

### Preselect media URIs

Preselected URIs let your app pass a list of previously granted media URIs so
that those items appear already selected when the photo picker opens. This
supports edit-selection workflows where users adjust an existing selection
without starting over. This feature is available on API level 36 and higher,
and back to Android 11 (API level 30) with SDK Extensions version 15.

Because `PickVisualMediaRequest.Builder` doesn't expose a direct preselection
setter, extend `PickMultipleVisualMedia` and override `createIntent` to attach
[`MediaStore.EXTRA_PICKER_PRE_SELECTION_URIS`](https://developer.android.com/reference/android/provider/MediaStore.md.txt#EXTRA_PICKER_PRE_SELECTION_URIS):

```kotlin
import android.content.Context
import android.content.Intent
import android.net.Uri
import android.provider.MediaStore
import androidx.photopicker.activity.PickMultipleVisualMedia
import androidx.photopicker.activity.PickVisualMediaRequest

class PreselectedPickMultipleVisualMedia(
    maxItems: Int,
    private val preSelectedUris: ArrayList<Uri>,
) : PickMultipleVisualMedia(maxItems) {
    override fun createIntent(
        context: Context,
        input: PickVisualMediaRequest,
    ): Intent {
        return super.createIntent(context, input).apply {
            putParcelableArrayListExtra(
                MediaStore.EXTRA_PICKER_PRE_SELECTION_URIS,
                preSelectedUris,
            )
        }
    }
}
```

- **Previously granted access** : Pass only `MediaStore` content URIs previously returned from `MediaStore.ACTION_PICK_IMAGES` in multi-select mode.
- **Selection limit**: The maximum number of preselected URIs can't exceed the limit configured for the multi-select picker.

## Enable backported photo picker installation

Devices that run Android 4.4 (API level 19) through Android 10 (API level 29),
as well as Android Go devices running Android 11 or 12 with Google Play
services, can install a backported version of the photo picker. To trigger
automatic installation of the backported module through Google Play services,
add the following `<service>` element inside the `<application>` tag of your
app's manifest file:

```xml
<!-- Trigger Google Play services to install the backported photo picker module. -->
<service android:name="com.google.android.gms.metadata.ModuleDependencies"
         android:enabled="false"
         android:exported="false"
         tools:ignore="MissingClass">
    <intent-filter>
        <action android:name="com.google.android.gms.metadata.MODULE_DEPENDENCIES" />
    </intent-filter>
    <meta-data android:name="photopicker_activity:0:required" android:value="" />
</service>
```

### Key points about the code

- **Automatic module delivery** : Declaring `photopicker_activity:0:required` prompts Google Play services to deliver the backported photo picker module on supported Android 4.4 through Android 10 devices and Android Go 11 or 12 devices.
- **Service state** : Keep `android:enabled="false"` and `android:exported="false"` on the placeholder `ModuleDependencies` declaration.

## Persist media file access

By default, the system grants your app access to selected media files until the
device restarts or your app stops. If your app performs long-running work---such
as uploading a large file in the background---call
[`takePersistableUriPermission`](https://developer.android.com/reference/android/content/ContentResolver.md.txt#takePersistableUriPermission(android.net.Uri,%20int)) to keep access across restarts.

> [!NOTE]
> **Note:** An app can only hold up to 5,000 persisted media grants at any one time. For every additional grant requested beyond 5,000, the system removes the oldest grant on the list.

### Kotlin

```kotlin
val flag = Intent.FLAG_GRANT_READ_URI_PERMISSION
context.contentResolver.takePersistableUriPermission(uri, flag)
```

### Java

```java
int flag = Intent.FLAG_GRANT_READ_URI_PERMISSION;
context.contentResolver.takePersistableUriPermission(uri, flag);
```

## Request location metadata for selected media

By default, the photo picker protects user privacy by redacting EXIF location
metadata from returned media URIs. Starting in API level 37.1, and back to
Android 13 (API level 33) with SDK Extensions version 23, call
`setLocationMetadataAccessRequested(true)` on
[`PickVisualMediaRequest.Builder`](https://developer.android.com/reference/kotlin/androidx/photopicker/activity/PickVisualMediaRequest.Builder.md.txt) to request access to location metadata
for user-selected items:

```kotlin
import androidx.photopicker.activity.PickVisualMedia
import androidx.photopicker.activity.PickVisualMediaRequest

pickMedia.launch(
    PickVisualMediaRequest.Builder()
        .setMediaType(PickVisualMedia.ImageAndVideo)
        .setLocationMetadataAccessRequested(true)
        .build()
)
```

### Key points about the code

- **Privacy by default** : `setLocationMetadataAccessRequested` defaults to `false`, keeping EXIF location metadata redacted unless your app explicitly opts in.
- **User consent is final**: Requesting location metadata doesn't guarantee access. The photo picker might prompt the user in the picker UI, and the user's choice to allow or deny location sharing is final.
- **Graceful fallback**: On devices that don't support this feature, the request is safely ignored.

## Handle HDR video with transcoding

Android 13 (API level 33) introduced support for capturing High Dynamic Range
(HDR) videos. Apps that don't support HDR formats can display unnatural colors
during playback, such as green-tinted faces. To prevent playback issues, the
photo picker can automatically transcode unsupported HDR videos to Standard
Dynamic Range (SDR) before returning them to your app.

HDR transcoding isn't enabled by default. Declare the HDR formats your app
supports by passing a [`PickVisualMedia.MediaCapabilities`](https://developer.android.com/reference/kotlin/androidx/photopicker/activity/PickVisualMedia.MediaCapabilities.md.txt) object to
`setMediaCapabilitiesForTranscoding` on `PickVisualMediaRequest.Builder`:

```kotlin
import android.os.Build
import android.util.Log
import androidx.annotation.RequiresApi
import androidx.photopicker.activity.PickVisualMedia
import androidx.photopicker.activity.PickVisualMediaRequest

// Registers a photo picker activity launcher.
val pickMedia = registerForActivityResult(PickVisualMedia()) { uri ->
    // Callback invoked after media selected or picker activity closed.
    if (uri != null) {
        Log.d("PhotoPicker", "Selected URI: $uri")
    } else {
        Log.d("PhotoPicker", "No media selected")
    }
}

@RequiresApi(Build.VERSION_CODES.TIRAMISU)
fun launchPhotoPickerWithTranscodingSupport() {
    val mediaCapabilities = PickVisualMedia.MediaCapabilities.Builder()
        .addSupportedHdrType(PickVisualMedia.MediaCapabilities.TYPE_HLG10)
        .build()

    // Launch the photo picker and let the user choose only videos with
    // transcoding enabled.
    pickMedia.launch(
        PickVisualMediaRequest.Builder()
            .setMediaType(PickVisualMedia.VideoOnly)
            .setMediaCapabilitiesForTranscoding(mediaCapabilities)
            .build()
    )
}
```

### Key points about the code

- **Supported HDR types** : Specify each HDR format your app handles, such as `TYPE_HLG10`, `TYPE_HDR10`, `TYPE_HDR10_PLUS`, and `TYPE_DOLBY_VISION`. Any HDR type omitted from `MediaCapabilities` is treated as unsupported and is eligible for transcoding to SDR.
- **Disable transcoding** : Pass `null` to `setMediaCapabilitiesForTranscoding` to turn off transcoding completely.
- **Returned URI**: If the photo picker transcodes a video, your callback receives a URI pointing to the transcoded SDR video.
- **Video length limit**: Transcoding supports videos up to 1 minute in length to balance user experience and storage usage.
- **Performance, storage, and cache cleanup**: Transcoding uses processing time and creates a temporary file that consumes storage. Cached transcoded files are periodically cleared during idle maintenance.
- **Version requirement** : Requires Android 13 (API level 33) and higher (`@RequiresApi(Build.VERSION_CODES.TIRAMISU)`).

## See also

- [About the photo picker](https://developer.android.com/training/data-storage/shared/photo-picker.md.txt)
- [Integrate the embedded photo picker](https://developer.android.com/training/data-storage/shared/photo-picker/embedded.md.txt)
- [Filter and constrain selectable media](https://developer.android.com/training/data-storage/shared/photo-picker/filter-media.md.txt)
- [Highlight albums and search results](https://developer.android.com/training/data-storage/shared/photo-picker/highlight-media.md.txt)
- [Customize appearance and launch behavior](https://developer.android.com/training/data-storage/shared/photo-picker/customize.md.txt)
- [Cloud media providers](https://developer.android.com/guide/topics/providers/cloud-media-provider.md.txt)