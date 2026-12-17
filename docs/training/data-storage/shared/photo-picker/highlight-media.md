---
title: https://developer.android.com/training/data-storage/shared/photo-picker/highlight-media
url: https://developer.android.com/training/data-storage/shared/photo-picker/highlight-media
source: md.txt
---

> Documentation index: https://developer.android.com/training/data-storage/shared/photo-picker/llms.txt

Promote photos and videos relevant to your app's workflow---such as receipts,
screenshots, or favorites---in a highlighted horizontal strip at the top of the
media grid or in an expanded results grid in either the standard or embedded
photo picker. Highlighting helps users locate contextually relevant items
without searching manually.

## Version compatibility

Highlighted albums and search queries are available starting in API level 36.1,
and back to Android 13 (API level 33) for the standard picker and Android 14
(API level 34) for the embedded picker with [SDK Extensions](https://developer.android.com/guide/sdk-extensions.md.txt) version 19.
Embedded highlight presentation (`setHighlightType`) is available starting in
API level 37, and back to Android 14 (API level 34) with SDK Extensions version
21.

The following table lists the minimum platform version and SDK Extension
requirements for highlighted media features:

| Capability | Standard photo picker | Embedded photo picker |
|---|---|---|
| Highlight search query results | API level 36.1, or Android 13 (API level 33) with SDK Extensions version 19 (`setHighlightSearchResultsParams`, `EXTRA_PICK_IMAGES_HIGHLIGHT_SEARCH_RESULTS`) | API level 36.1, or Android 14 (API level 34) with SDK Extensions version 19 (`setHighlightSearchMediaTextQuery`) |
| Highlight a predefined album | API level 36.1, or Android 13 (API level 33) with SDK Extensions version 19 (`setHighlightAlbumParams`, `EXTRA_PICK_IMAGES_HIGHLIGHT_ALBUM`) | API level 36.1, or Android 14 (API level 34) with SDK Extensions version 19 (`setHighlightAlbumId`) |
| Configure highlight presentation (`HighlightType`) | API level 36.1, or Android 13 (API level 33) with SDK Extensions version 19 (`HighlightType.COLLAPSED`, `HighlightType.EXPANDED`) | API level 37, or Android 14 (API level 34) with SDK Extensions version 21 (`setHighlightType`) |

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

## Highlight search query results

Specify a text search query so the photo picker highlights matching media items.

### Standard photo picker

Build a [`HighlightSearchResultsParams`](https://developer.android.com/reference/kotlin/androidx/photopicker/activity/params/HighlightSearchResultsParams.md.txt) object with the query string and
[`HighlightType`](https://developer.android.com/reference/kotlin/androidx/photopicker/activity/params/HighlightType.md.txt) you want, and pass it to `setHighlightSearchResultsParams`
on [`PickVisualMediaRequest.Builder`](https://developer.android.com/reference/kotlin/androidx/photopicker/activity/PickVisualMediaRequest.Builder.md.txt) (works in Kotlin Activities and Jetpack
Compose):

```kotlin
import androidx.photopicker.activity.PickVisualMedia
import androidx.photopicker.activity.PickVisualMediaRequest
import androidx.photopicker.activity.params.HighlightSearchResultsParams
import androidx.photopicker.activity.params.HighlightType

val searchHighlight = HighlightSearchResultsParams.Builder()
    .setHighlightSearchTextQuery("receipts")
    .setHighlightType(HighlightType.COLLAPSED)
    .build()

pickMedia.launch(
    PickVisualMediaRequest.Builder()
        .setMediaType(PickVisualMedia.ImageAndVideo)
        .setHighlightSearchResultsParams(searchHighlight)
        .build()
)
```

### Embedded photo picker

Call `setHighlightSearchMediaTextQuery` on
[`EmbeddedPhotoPickerFeatureInfo.Builder`](https://developer.android.com/reference/android/widget/photopicker/EmbeddedPhotoPickerFeatureInfo.Builder.md.txt):

```kotlin
import android.widget.photopicker.EmbeddedPhotoPickerFeatureInfo

val featureInfo = EmbeddedPhotoPickerFeatureInfo.Builder()
    .setHighlightSearchMediaTextQuery("receipts")
    .build()

// Jetpack Compose
EmbeddedPhotoPicker(
    state = pickerState,
    embeddedPhotoPickerFeatureInfo = featureInfo,
)
```

### Key points about the code

- **Supported query types** :
  - **Keywords** : Use [ML Kit keywords](https://developers.google.com/ml-kit/vision/image-labeling/label-map) for local on-device search matching.
  - **Locations, dates, and person names**: Supported by eligible cloud media providers (for example, town or landmark names, specific dates, months, or years; Google Photos also supports text dates such as "last week" or "last weekend").
- **One highlight per session** : An app can specify at most one highlight per photo picker session---either a search query or a predefined album. Calling `PickVisualMediaRequest.Builder.build` with both set throws an exception.
- **Graceful fallback when search is unavailable**: If search isn't available for the session (meaning the search bar isn't shown), the photo picker skips highlighted search results and shows recent media only.
- **Platform intent extra** : For direct `MediaStore.ACTION_PICK_IMAGES` intents, the platform extra is [`MediaStore.EXTRA_PICK_IMAGES_HIGHLIGHT_SEARCH_RESULTS`](https://developer.android.com/reference/android/provider/MediaStore.md.txt#EXTRA_PICK_IMAGES_HIGHLIGHT_SEARCH_RESULTS).

## Highlight a predefined album

Highlight media items from one of the five supported predefined system albums:
**Favorites** , **Downloads** , **Camera** , **Screenshots** , or **Videos**.

### Standard photo picker

Build a [`HighlightAlbumParams`](https://developer.android.com/reference/kotlin/androidx/photopicker/activity/params/HighlightAlbumParams.md.txt) object using one of its `ALBUM_*` constants
(`ALBUM_FAVORITES`, `ALBUM_DOWNLOADS`, `ALBUM_CAMERA`, `ALBUM_SCREENSHOTS`, or
`ALBUM_VIDEOS`) and pass it to `setHighlightAlbumParams` on
`PickVisualMediaRequest.Builder`:

```kotlin
import androidx.photopicker.activity.PickVisualMedia
import androidx.photopicker.activity.PickVisualMediaRequest
import androidx.photopicker.activity.params.HighlightAlbumParams
import androidx.photopicker.activity.params.HighlightType

val albumHighlight = HighlightAlbumParams.Builder()
    .setHighlightAlbum(HighlightAlbumParams.ALBUM_SCREENSHOTS)
    .setHighlightType(HighlightType.COLLAPSED)
    .build()

pickMedia.launch(
    PickVisualMediaRequest.Builder()
        .setMediaType(PickVisualMedia.ImageAndVideo)
        .setHighlightAlbumParams(albumHighlight)
        .build()
)
```

### Embedded photo picker

Call `setHighlightAlbumId` on [`EmbeddedPhotoPickerFeatureInfo.Builder`](https://developer.android.com/reference/android/widget/photopicker/EmbeddedPhotoPickerFeatureInfo.Builder.md.txt)
using one of the `MediaStore.PICK_IMAGES_HIGHLIGHT_ALBUM_*` constants
(`PICK_IMAGES_HIGHLIGHT_ALBUM_FAVORITES`,
`PICK_IMAGES_HIGHLIGHT_ALBUM_DOWNLOADS`, `PICK_IMAGES_HIGHLIGHT_ALBUM_CAMERA`,
`PICK_IMAGES_HIGHLIGHT_ALBUM_SCREENSHOTS`, or
`PICK_IMAGES_HIGHLIGHT_ALBUM_VIDEOS`):

```kotlin
import android.provider.MediaStore
import android.widget.photopicker.EmbeddedPhotoPickerFeatureInfo

val featureInfo = EmbeddedPhotoPickerFeatureInfo.Builder()
    .setHighlightAlbumId(MediaStore.PICK_IMAGES_HIGHLIGHT_ALBUM_SCREENSHOTS)
    .build()
```

### Key points about the code

- **Supported predefined albums** : Highlighting supports **Favorites** , **Downloads** , **Camera** , **Screenshots** , and **Videos**.
- **Required builder fields** : In the standard picker, both `HighlightAlbumParams.Builder` and `HighlightSearchResultsParams.Builder` require setting `setHighlightType` before calling `build`.
- **Platform intent extra** : For direct `MediaStore.ACTION_PICK_IMAGES` intents, the platform extra is [`MediaStore.EXTRA_PICK_IMAGES_HIGHLIGHT_ALBUM`](https://developer.android.com/reference/android/provider/MediaStore.md.txt#EXTRA_PICK_IMAGES_HIGHLIGHT_ALBUM).

## Configure highlight presentation

You can choose between showing highlighted items in a compact section above
recent media or opening directly to a full highlighted media results grid:

- **Collapsed (`HighlightType.COLLAPSED` /
  `MediaStore.PICK_IMAGES_HIGHLIGHT_TYPE_COLLAPSED`)**: Shows a highlighted media section at the top of the media grid, before recent media (default).
- **Expanded (`HighlightType.EXPANDED` /
  `MediaStore.PICK_IMAGES_HIGHLIGHT_TYPE_EXPANDED`)**: Opens the photo picker to show a full highlighted media results grid for the requested query or predefined album.

### Embedded photo picker

Call `setHighlightType` on [`EmbeddedPhotoPickerFeatureInfo.Builder`](https://developer.android.com/reference/android/widget/photopicker/EmbeddedPhotoPickerFeatureInfo.Builder.md.txt) on API
level 37 and higher, and back to Android 14 (API level 34) with SDK Extensions
version 21. When requesting `PICK_IMAGES_HIGHLIGHT_TYPE_EXPANDED`, you must
also launch the embedded picker in expanded state using
`setPickerLaunchedInExpandedState(true)`:

```kotlin
import android.provider.MediaStore
import android.widget.photopicker.EmbeddedPhotoPickerFeatureInfo

val featureInfo = EmbeddedPhotoPickerFeatureInfo.Builder()
    .setHighlightSearchMediaTextQuery("receipts")
    .setHighlightType(MediaStore.PICK_IMAGES_HIGHLIGHT_TYPE_EXPANDED)
    .setPickerLaunchedInExpandedState(true)
    .build()
```

### Standard photo picker

Pass `HighlightType.COLLAPSED` or `HighlightType.EXPANDED` to `setHighlightType`
on `HighlightSearchResultsParams.Builder` or `HighlightAlbumParams.Builder`, as
shown in the preceding sections.

### Key points about the code

- **Expanded requirement in the embedded picker** : If you pass `MediaStore.PICK_IMAGES_HIGHLIGHT_TYPE_EXPANDED` without setting `setPickerLaunchedInExpandedState(true)`, the embedded picker ignores the expanded highlight request and falls back to the default behavior.
- **Invalid values** : Passing an unrecognized highlight type integer throws an `IllegalArgumentException`.

## Runtime behavior and limitations

Keep the following runtime behaviors in mind when highlighting albums or search
queries:

- **Unavailable in the picker-choice flow**: Highlighting is available in both the standard and embedded photo picker experiences, but isn't available in the picker-choice flow.
- **Horizontal scrolling strip and See all** : In collapsed highlight mode, when at least one matching item is found, the photo picker displays up to 10 matching items in a horizontal scrolling strip at the top of the media grid, before recent media. Users can select items directly from the strip alongside recent photos, or tap **See all** to browse all matching items in a view identical to manual search results.
- **Loading timeout and fallback chip**: The photo picker attempts to load highlighted search results for up to 3 seconds while showing a loading animation. If loading takes longer than 3 seconds or encounters an issue, the picker displays a fallback search query chip that opens the search results page when tapped.
- **Zero results**: If no media items match the query, the highlighted section animates away so that only recent media appears.

## See also

- [About the photo picker](https://developer.android.com/training/data-storage/shared/photo-picker.md.txt)
- [Integrate the standard photo picker](https://developer.android.com/training/data-storage/shared/photo-picker/standard.md.txt)
- [Integrate the embedded photo picker](https://developer.android.com/training/data-storage/shared/photo-picker/embedded.md.txt)
- [Filter and constrain selectable media](https://developer.android.com/training/data-storage/shared/photo-picker/filter-media.md.txt)
- [Customize appearance and launch behavior](https://developer.android.com/training/data-storage/shared/photo-picker/customize.md.txt)