---
title: https://developer.android.com/media/camera/camerax/take-photo/zsl
url: https://developer.android.com/media/camera/camerax/take-photo/zsl
source: md.txt
---

> Documentation index: https://developer.android.com/media/camera/camerax/take-photo/llms.txt

> [!NOTE]
> **Note:** Zero-Shutter Lag is an experimental feature. To leave feedback on Zero-Shutter Lag, join the [Android CameraX Discussion Group](https://groups.google.com/a/android.com/g/camerax-developers).

If your app captures images with the CameraX [`ImageCapture`](https://developer.android.com/reference/androidx/camera/core/ImageCapture.md.txt) use case, you
can enable the Zero-Shutter Lag capture mode to reduce capture latency. Compared
with the [default capture mode](https://developer.android.com/reference/androidx/camera/core/ImageCapture.md.txt#CAPTURE_MODE_MINIMIZE_LATENCY()), Zero-Shutter Lag reduces the time between
when the user taps the shutter button and when the picture is taken. This page
shows how to check device support and enable Zero-Shutter Lag, and lists the
conditions that turn it off.

## Prerequisites

Before you enable Zero-Shutter Lag, check that your app meets the following
requirements:

- Uses [CameraX 1.2](https://developer.android.com/jetpack/androidx/releases/camera.md.txt) or later.
- Captures images with the `ImageCapture` use case. For setup instructions, see [Capture an image](https://developer.android.com/media/camera/camerax/take-photo.md.txt).
- Opts in to the experimental API. Annotate code that calls the Zero-Shutter Lag APIs with [`@OptIn`](https://developer.android.com/reference/androidx/annotation/OptIn.md.txt), and pass [`ExperimentalZeroShutterLag`](https://developer.android.com/reference/androidx/camera/core/ExperimentalZeroShutterLag.md.txt) as the marker class.

To check whether a device supports Zero-Shutter Lag, call
[`CameraInfo.isZslSupported`](https://developer.android.com/reference/androidx/camera/core/CameraInfo.md.txt#isZslSupported()). The method returns `true` if the device
meets both of the following requirements:

- Runs Android 6.0 (API level 23) or higher.
- Supports [`PRIVATE` reprocessing](https://developer.android.com/reference/android/hardware/camera2/CameraMetadata.md.txt#REQUEST_AVAILABLE_CAPABILITIES_PRIVATE_REPROCESSING).

On devices that don't meet these requirements, CameraX falls back to
`CAPTURE_MODE_MINIMIZE_LATENCY`.

## Enable Zero-Shutter Lag

To enable Zero-Shutter Lag, pass [`CAPTURE_MODE_ZERO_SHUTTER_LAG`](https://developer.android.com/reference/androidx/camera/core/ImageCapture.md.txt#CAPTURE_MODE_ZERO_SHUTTER_LAG()) to
[`ImageCapture.Builder.setCaptureMode`](https://developer.android.com/reference/androidx/camera/core/ImageCapture.Builder.md.txt#setCaptureMode(int)). For more information about
capture modes, see [Set capture mode](https://developer.android.com/media/camera/camerax/take-photo/options.md.txt#set-capture-mode).

CameraX automatically turns off Zero-Shutter Lag in any of the following cases:

- Your app binds a `VideoCapture` use case for [video capture](https://developer.android.com/media/camera/camerax/video-capture.md.txt).
- Your app sets the [flash mode](https://developer.android.com/media/camera/camerax/take-photo/options.md.txt#set-flash-mode) to a value other than `FLASH_MODE_OFF`.
- Your app uses a [camera extension](https://developer.android.com/media/camera/camera-extensions.md.txt).

## How it works

Zero-Shutter Lag uses a ring buffer that stores recent capture frames. When
your app calls [`takePicture`](https://developer.android.com/reference/androidx/camera/core/ImageCapture.md.txt#takePicture(androidx.camera.core.ImageCapture.OutputFileOptions,%20java.util.concurrent.Executor,%20androidx.camera.core.ImageCapture.OnImageSavedCallback)), CameraX retrieves the buffered frame with
the timestamp that is closest to the time of the call. CameraX then reprocesses
that frame to generate the image.