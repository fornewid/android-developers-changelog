---
title: https://developer.android.com/media/camera/camerax/take-photo/options
url: https://developer.android.com/media/camera/camerax/take-photo/options
source: md.txt
---

> Documentation index: https://developer.android.com/media/camera/camerax/take-photo/llms.txt

This page shows how to configure the capture mode, flash mode, and file format
for photos that you take with the CameraX [`ImageCapture`](https://developer.android.com/reference/androidx/camera/core/ImageCapture.md.txt) use case. It
assumes that your app already captures images with `ImageCapture`. If it
doesn't, start with [Capture an image](https://developer.android.com/media/camera/camerax/take-photo.md.txt).

You set each option with an [`ImageCapture.Builder`](https://developer.android.com/reference/androidx/camera/core/ImageCapture.Builder.md.txt) method when you create
the use case.

## Set capture mode

Use [`ImageCapture.Builder.setCaptureMode`](https://developer.android.com/reference/androidx/camera/core/ImageCapture.Builder.md.txt#setCaptureMode(int)) to choose whether CameraX
optimizes image capture for latency or for image quality:

- [`CAPTURE_MODE_MINIMIZE_LATENCY`](https://developer.android.com/reference/androidx/camera/core/ImageCapture.md.txt#CAPTURE_MODE_MINIMIZE_LATENCY()): prioritizes latency over image quality. This is the default.
- [`CAPTURE_MODE_MAXIMIZE_QUALITY`](https://developer.android.com/reference/androidx/camera/core/ImageCapture.md.txt#CAPTURE_MODE_MAXIMIZE_QUALITY()): prioritizes image quality over latency, so images might take longer to capture.

Keep the default unless image quality matters more to your app than capture
speed.

> [!NOTE]
> **Note:** There is also an experimental [Zero-Shutter Lag mode](https://developer.android.com/media/camera/camerax/take-photo/zsl.md.txt) available through [`CAPTURE_MODE_ZERO_SHUTTER_LAG`](https://developer.android.com/reference/androidx/camera/core/ImageCapture.md.txt#CAPTURE_MODE_ZERO_SHUTTER_LAG()).

## Set flash mode

Use [`ImageCapture.Builder.setFlashMode`](https://developer.android.com/reference/androidx/camera/core/ImageCapture.Builder.md.txt#setFlashMode(int)) to set when the flash fires during
image capture:

- [`FLASH_MODE_OFF`](https://developer.android.com/reference/androidx/camera/core/ImageCapture.md.txt#FLASH_MODE_OFF()): the flash never fires. This is the default.
- [`FLASH_MODE_ON`](https://developer.android.com/reference/androidx/camera/core/ImageCapture.md.txt#FLASH_MODE_ON()): the flash always fires.
- [`FLASH_MODE_AUTO`](https://developer.android.com/reference/androidx/camera/core/ImageCapture.md.txt#FLASH_MODE_AUTO()): the camera system determines whether to use the flash for each picture.
- [`FLASH_MODE_SCREEN`](https://developer.android.com/reference/androidx/camera/core/ImageCapture.md.txt#FLASH_MODE_SCREEN()): the screen brightness is used instead of a flash unit for pictures taken with a front camera.

`FLASH_MODE_SCREEN` requires a front camera and an
[`ImageCapture.ScreenFlash`](https://developer.android.com/reference/androidx/camera/core/ImageCapture.ScreenFlash.md.txt) instance. Set the instance with
[`ImageCapture.Builder.setScreenFlash`](https://developer.android.com/reference/androidx/camera/core/ImageCapture.Builder.md.txt#setScreenFlash(androidx.camera.core.ImageCapture.ScreenFlash)) before you call `build`. Otherwise,
`build` throws an `IllegalArgumentException`.

If the camera doesn't have a flash unit, every flash mode other than
`FLASH_MODE_SCREEN` behaves like `FLASH_MODE_OFF`. To check whether a flash unit
is available, such as before you show a flash control, call
[`CameraInfo.hasFlashUnit`](https://developer.android.com/reference/androidx/camera/core/CameraInfo.md.txt#hasFlashUnit()).

To change the flash mode after you create the use case, call
[`ImageCapture.setFlashMode`](https://developer.android.com/reference/androidx/camera/core/ImageCapture.md.txt#setFlashMode(int)). If you pass `FLASH_MODE_SCREEN` on a
non-front camera or without a `ScreenFlash` instance set, `setFlashMode` throws
an `IllegalArgumentException`. To set or clear the `ScreenFlash` instance on
the use case, call [`ImageCapture.setScreenFlash`](https://developer.android.com/reference/androidx/camera/core/ImageCapture.md.txt#setScreenFlash(androidx.camera.core.ImageCapture.ScreenFlash)). Update the flash mode
before you switch to a rear camera so `FLASH_MODE_SCREEN` doesn't remain active.

## Set file format

Use [`ImageCapture.Builder.setOutputFormat`](https://developer.android.com/reference/androidx/camera/core/ImageCapture.Builder.md.txt#setOutputFormat(int)) to set the format of the images
that `ImageCapture` produces:

- [`OUTPUT_FORMAT_JPEG`](https://developer.android.com/reference/androidx/camera/core/ImageCapture.md.txt#OUTPUT_FORMAT_JPEG()): standard dynamic range (SDR) images in [`JPEG`](https://developer.android.com/reference/android/graphics/ImageFormat.md.txt#JPEG) format. This is the default.
- [`OUTPUT_FORMAT_JPEG_ULTRA_HDR`](https://developer.android.com/reference/androidx/camera/core/ImageCapture.md.txt#OUTPUT_FORMAT_JPEG_ULTRA_HDR()): [Ultra HDR](https://developer.android.com/media/grow/ultra-hdr.md.txt) images, which are backward compatible with SDR JPEG images.
- [`OUTPUT_FORMAT_RAW`](https://developer.android.com/reference/androidx/camera/core/ImageCapture.md.txt#OUTPUT_FORMAT_RAW()): raw images. Requires CameraX 1.5.0 and later.
- [`OUTPUT_FORMAT_RAW_JPEG`](https://developer.android.com/reference/androidx/camera/core/ImageCapture.md.txt#OUTPUT_FORMAT_RAW_JPEG()): simultaneous raw and JPEG images. Requires CameraX 1.5.0 and later. Saving to files with this format requires the [`takePicture`](https://developer.android.com/reference/androidx/camera/core/ImageCapture.md.txt#takePicture(androidx.camera.core.ImageCapture.OutputFileOptions,androidx.camera.core.ImageCapture.OutputFileOptions,java.util.concurrent.Executor,androidx.camera.core.ImageCapture.OnImageSavedCallback)) overload that takes two [`ImageCapture.OutputFileOptions`](https://developer.android.com/reference/androidx/camera/core/ImageCapture.OutputFileOptions.md.txt) objects. Pass the raw file options first and the JPEG file options second.

`OUTPUT_FORMAT_JPEG` is always supported. Support for the other formats varies
by camera, and binding a use case that has an unsupported output format throws
an `IllegalArgumentException`. Before you set another format, call
[`ImageCapture.getImageCaptureCapabilities`](https://developer.android.com/reference/androidx/camera/core/ImageCapture.md.txt#getImageCaptureCapabilities(androidx.camera.core.CameraInfo)) and check that the set
returned by [`getSupportedOutputFormats`](https://developer.android.com/reference/androidx/camera/core/ImageCaptureCapabilities.md.txt#getSupportedOutputFormats()) includes the format. For an
example that checks for Ultra HDR support when a camera extension is enabled,
see [Capture Ultra HDR images](https://developer.android.com/media/camera/camerax/extensions-api.md.txt#ultra-hdr).

To convert a JPEG image that you [capture in memory](https://developer.android.com/media/camera/camerax/take-photo.md.txt#capture) to a [`Bitmap`](https://developer.android.com/reference/android/graphics/Bitmap.md.txt)
object, call [`ImageProxy.toBitmap`](https://developer.android.com/reference/androidx/camera/core/ImageProxy.md.txt#toBitmap()).