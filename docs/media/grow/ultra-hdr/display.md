---
title: https://developer.android.com/media/grow/ultra-hdr/display
url: https://developer.android.com/media/grow/ultra-hdr/display
source: md.txt
---

> Documentation index: https://developer.android.com/media/grow/ultra-hdr/llms.txt

[Video](https://www.youtube.com/watch?v=gGFHVi3NPWM)

The [Ultra HDR image format](https://developer.android.com/guide/topics/media/platform/hdr-image-format) lets images store more information
about the intensity of light, resulting in more detailed highlights and shadows,
and more intense colors. Android provides support for Ultra HDR images beginning
with Android 14 (API level 34). If your app is running on those versions, it's
important to configure your app to display these images properly. On the other
hand, if your app isn't displaying Ultra HDR images, you can save device
resources by not enabling Ultra HDR display. This page explains how to check
whether graphics support Ultra HDR, and how to display them properly.

## Check for the presence of a gain map

Ultra HDR images contain a [*gain map*](https://developer.android.com/guide/topics/media/platform/hdr-image-format#gain_map-generation). The gain map is
used to determine the increased brightness of each pixel in the image. To verify
if an image is in the Ultra HDR format, convert the image or drawable into a
[`Bitmap`](https://developer.android.com/reference/android/graphics/Bitmap.md.txt) and call [`Bitmap.hasGainmap()`](https://developer.android.com/reference/android/graphics/Bitmap.md.txt#hasGainmap())
(available since Android 14) to check if it has a gain map.

## Configure your window to display Ultra HDR

To display Ultra HDR images with the full dynamic range, set the window's color
mode to [`ActivityInfo.COLOR_MODE_HDR`](https://developer.android.com/reference/android/content/pm/ActivityInfo.md.txt#COLOR_MODE_HDR). Do this by calling the
window's [`setColorMode()`](https://developer.android.com/reference/android/view/Window.md.txt#setColorMode(int)) method. (These APIs are
available from Android 8; however, images are not displayed in Ultra HDR unless
the device is running Android 14 or higher.)

> [!NOTE]
> **Note:** You can set a window's color mode in the Android manifest, but we don't recommend doing this. For optimum device performance, you should dynamically change a window's color mode to HDR when you're displaying an Ultra HDR image.

> [!NOTE]
> **Note:** Android takes screenshots in SDR. HDR content is tonemapped to SDR in screenshots.

## Putting it all together

The following Jetpack Compose composable displays a [`Bitmap`](https://developer.android.com/reference/android/graphics/Bitmap.md.txt). On
Android 14 and higher, it switches the host activity window's
color mode to [`COLOR_MODE_HDR`](https://developer.android.com/reference/android/content/pm/ActivityInfo.md.txt#COLOR_MODE_HDR) if the image has a gain map,
or to the default color mode if it doesn't, and restores the previous color mode
when the composable leaves composition.


```kotlin
@Composable
fun UltraHdrImage(
    bitmap: Bitmap,
    contentDescription: String?,
    modifier: Modifier = Modifier,
) {
    val activity = LocalActivity.current
    val imageBitmap = remember(bitmap) { bitmap.asImageBitmap() }
    val hasGainmap =
        Build.VERSION.SDK_INT >= Build.VERSION_CODES.UPSIDE_DOWN_CAKE &&
            bitmap.hasGainmap()

    DisposableEffect(activity, hasGainmap) {
        val window = activity?.window
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.UPSIDE_DOWN_CAKE && window != null) {
            val previousColorMode = window.colorMode
            // Set color mode of the activity to the correct color mode.
            window.colorMode =
                if (hasGainmap) {
                    ActivityInfo.COLOR_MODE_HDR
                } else {
                    ActivityInfo.COLOR_MODE_DEFAULT
                }
            onDispose {
                window.colorMode = previousColorMode
            }
        } else {
            onDispose {}
        }
    }

    Image(
        bitmap = imageBitmap,
        contentDescription = contentDescription,
        modifier = modifier,
    )
}
```

<br />

## Additional resources

To learn more about Ultra HDR images, see the following additional resources:

- Video: [Creating high-quality Android media
  experiences](https://www.youtube.com/watch?v=sv9ICtooWBc&t=284s)
- Sample app: [Displaying Ultra HDR](https://github.com/android/platform-samples/blob/main/samples/graphics/ultrahdr/src/main/java/com/example/platform/graphics/ultrahdr/display/DisplayingUltraHDR.kt)
- [Ultra HDR image format specification](https://developer.android.com/guide/topics/media/platform/hdr-image-format)
- Video: [Android Developer Story: Instagram's early adoption of Ultra HDR transforms UX in only 3 months](https://www.youtube.com/watch?v=gGFHVi3NPWM)