---
title: https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/camera
url: https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/camera
source: md.txt
---

> Documentation index: https://developer.android.com/develop/xr/jetpack-xr-sdk/llms.txt

<br />


Applicable XR devices This guidance helps you build experiences for these types of XR devices. [Learn about XR device types →](https://developer.android.com/develop/xr/devices.md.txt) ![](https://developer.android.com/static/images/develop/xr/ai-glasses-icon.svg) Intelligent  
Eyewear [](https://developer.android.com/develop/xr/devices.md.txt#audio-display) [Learn about XR device types →](https://developer.android.com/develop/xr/devices.md.txt)

<br />

After you [request camera permissions](https://developer.android.com/develop/xr/jetpack-xr-sdk/request-hardware-permissions.md.txt) and obtain a [projected context](https://developer.android.com/develop/xr/jetpack-xr-sdk/access-hardware-projected-context.md.txt),
your app can capture photos, analyze frames, or stream video from the camera on
intelligent eyewear using CameraX.

## Capture an image with the glasses' camera

To capture an image with the glasses' camera, monitor connectivity with
[`monitorProjectedDeviceConnectivity`](https://developer.android.com/develop/xr/jetpack-xr-sdk/access-hardware-projected-context.md.txt#phone-activity-service) to obtain a projected device context,
create an isolated [`LifecycleCameraProvider`](https://developer.android.com/reference/kotlin/androidx/camera/lifecycle/LifecycleCameraProvider.md.txt) bound to that context, listen
for camera presence, and bind CameraX's [`ImageCapture`](https://developer.android.com/reference/kotlin/androidx/camera/core/ImageCapture.md.txt) [use case](https://developer.android.com/media/camera/camerax.md.txt#ease-of-use).

First, monitor device connectivity and initialize
[`LifecycleCameraProvider.createInstance`](https://developer.android.com/reference/kotlin/androidx/camera/lifecycle/LifecycleCameraProvider.md.txt#createInstance(android.content.Context,androidx.camera.core.CameraXConfig)) with a single-stream
[`CameraXConfig.Builder`](https://developer.android.com/reference/kotlin/androidx/camera/core/CameraXConfig.Builder.md.txt):


```kotlin
@OptIn(ExperimentalCameraProviderConfiguration::class)
@RequiresApi(Build.VERSION_CODES.BAKLAVA)
@SuppressLint("RestrictedApi")
fun setUpGlassesCamera(activity: ComponentActivity) {
    monitorProjectedDeviceConnectivity(activity) { projectedContext ->
        val cameraConfig = CameraXConfig.Builder
            .fromConfig(Camera2Config.defaultConfig())
            .setRepeatingStreamForced(false)
            .build()

        val cameraProvider = try {
            // Acquire CameraX provider specifically bound to the projected context.
            // If the device disconnects while suspending, collectLatest cancels this coroutine.
            LifecycleCameraProvider.createInstance(projectedContext, cameraConfig)
        } catch (e: IllegalStateException) {
            Log.e(TAG, "Failed to initialize projected camera services", e)
            return@monitorProjectedDeviceConnectivity null
        }

        // Listen for camera additions/removals.
        val presenceListener = registerPresenceListener(
            cameraProvider = cameraProvider,
            executor = ContextCompat.getMainExecutor(activity),
            onCameraAdded = { cameraIdentifier ->
                bindGlassesImageCapture(cameraProvider, cameraIdentifier, activity)
            }
        )

        // Return a clean-up closure invoked automatically by monitorProjectedDeviceConnectivity
        // on disconnect, coroutine cancellation, or Activity destruction.
        return@monitorProjectedDeviceConnectivity {
            Log.i(TAG, "Projected camera setup scope ended. Tearing down resources...")
            try {
                cameraProvider.removeCameraPresenceListener(presenceListener)
            } finally {
                cameraProvider.unbindAll()
            }
        }
    }
}
```

<br />

On CameraX 1.6.0 and higher, register a [`CameraPresenceListener`](https://developer.android.com/reference/kotlin/androidx/camera/core/CameraPresenceListener.md.txt) using
[`addCameraPresenceListener`](https://developer.android.com/reference/kotlin/androidx/camera/core/CameraProvider.md.txt#addCameraPresenceListener(java.util.concurrent.Executor,androidx.camera.core.CameraPresenceListener)) to react when the glasses' camera is added or
removed:


```kotlin
@OptIn(ExperimentalCameraProviderConfiguration::class)
fun registerPresenceListener(
    cameraProvider: LifecycleCameraProvider,
    executor: Executor,
    onCameraAdded: (cameraIdentifier: CameraIdentifier) -> Unit
): CameraPresenceListener {
    val listener = object : CameraPresenceListener {
        override fun onCamerasAdded(cameraIdentifiers: Set<CameraIdentifier>) {
            // CameraProvider.availableCameraInfos is already updated when this fires,
            // so the onCameraAdded callback can look up and bind the camera immediately.
            val cameraIdentifier = cameraIdentifiers.firstOrNull() ?: return
            Log.i(TAG, "Glasses camera added ($cameraIdentifier). Binding use case...")
            onCameraAdded(cameraIdentifier)
        }

        override fun onCamerasRemoved(cameraIdentifiers: Set<CameraIdentifier>) {
            Log.i(TAG, "Glasses camera removed ($cameraIdentifiers). Releasing resources...")
            // Tracks camera presence rather than in-use state, so this only fires on removal.
            cameraProvider.unbindAll()
        }
    }

    cameraProvider.addCameraPresenceListener(executor, listener)
    return listener
}
```

<br />

Next, select the glasses' camera from [`availableCameraInfos`](https://developer.android.com/reference/kotlin/androidx/camera/core/CameraProvider.md.txt#availableCameraInfos()) using the
[`CameraIdentifier`](https://developer.android.com/reference/kotlin/androidx/camera/core/CameraIdentifier.md.txt) provided by the listener and bind `ImageCapture`:


```kotlin
/**
 * Selects the projected camera matching [cameraIdentifier] from
 * [LifecycleCameraProvider.availableCameraInfos], verifies availability, and binds an
 * [ImageCapture] use case targeting an example 16:9 resolution to [lifecycleOwner].
 *
 * Note: Depending on your application's needs, [ImageCapture] can be swapped out for other
 * standard CameraX use cases:
 * - Use [ImageAnalysis](https://developer.android.com/reference/androidx/camera/core/ImageAnalysis) for real-time streaming workloads (e.g., OCR, AI vision, or VPS).
 * - Use [`VideoCapture`](https://developer.android.com/reference/androidx/camera/video/VideoCapture) for video recording pipelines.
 */
@OptIn(ExperimentalCameraProviderConfiguration::class)
fun bindGlassesImageCapture(
    cameraProvider: LifecycleCameraProvider,
    cameraIdentifier: CameraIdentifier,
    lifecycleOwner: LifecycleOwner,
    preferredResolution: Size = Size(1920, 1080)
): ImageCapture? {
    return try {
        // Discover available cameras dynamically via `availableCameraInfos` and match by
        // CameraIdentifier because the projected camera's ID may change when recreated.
        val cameraInfo = cameraProvider.availableCameraInfos.firstOrNull { info ->
            cameraIdentifier.isOf(info)
        }

        // Pre-binding check: Verify the selected camera is registered and available on the device.
        // The projected camera may be unavailable (for example, if the user took off the glasses).
        if (cameraInfo == null) {
            Log.w(TAG, "Glasses camera ($cameraIdentifier) is not currently available.")
            return null
        }
        val cameraSelector = cameraInfo.cameraSelector

        val resolutionSelector = ResolutionSelector.Builder()
            .setAspectRatioStrategy(AspectRatioStrategy.RATIO_16_9_FALLBACK_AUTO_STRATEGY)
            .setResolutionStrategy(
                ResolutionStrategy(
                    preferredResolution,
                    ResolutionStrategy.FALLBACK_RULE_CLOSEST_LOWER
                )
            )
            .build()

        // Initialize the ImageCapture use case.
        val imageCapture = ImageCapture.Builder()
            .setResolutionSelector(resolutionSelector)
            .build()

        // Unbind any previously bound use cases before rebinding to the lifecycle owner.
        cameraProvider.unbindAll()
        cameraProvider.bindToLifecycle(lifecycleOwner, cameraSelector, imageCapture)
        imageCapture
    } catch (e: CameraInfoUnavailableException) {
        Log.e(TAG, "Unable to query camera availability", e)
        null
    } catch (e: IllegalArgumentException) {
        Log.e(TAG, "Failed to bind ImageCapture use case to lifecycle", e)
        null
    }
}
```

<br />

> [!NOTE]
> **Note:** For brevity, this snippet omits [`setTargetRotation(Surface.ROTATION_0)`](https://developer.android.com/reference/kotlin/androidx/camera/core/ImageCapture.Builder.md.txt#setTargetRotation(int)) on `ImageCapture.Builder`. In production apps, call `.setTargetRotation(Surface.ROTATION_0)` on `ImageCapture.Builder`, `ImageAnalysis.Builder`, and `VideoCapture.Builder` to keep camera rotation independent of the host phone's display rotation. For more information, see the section about [handling camera sensor orientation](https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/camera.md.txt#sensor-orientation).

### Key points about the code

- **Per-device `LifecycleCameraProvider`** : Use `LifecycleCameraProvider.createInstance` to create an isolated camera provider scoped to the active projected context. Don't use [`ProcessCameraProvider.getInstance`](https://developer.android.com/reference/kotlin/androidx/camera/lifecycle/ProcessCameraProvider.md.txt#getInstance(android.content.Context)), because its process-wide singleton stays pinned to its initial context and breaks across glasses reconnects. Because the projected context's `deviceId` can change when the glasses disconnect and reconnect while your app process stays alive, creating a per-device provider ensures CameraX binds to the active, connected device.
- **Listen for camera presence** : On CameraX 1.6.0 and higher, register a [`CameraPresenceListener`](https://developer.android.com/reference/kotlin/androidx/camera/core/CameraPresenceListener.md.txt) using [`cameraProvider.addCameraPresenceListener`](https://developer.android.com/reference/kotlin/androidx/camera/core/CameraProvider.md.txt#addCameraPresenceListener(java.util.concurrent.Executor,androidx.camera.core.CameraPresenceListener)) instead of opening the camera immediately when the glasses connect. Asynchronous setup between the glasses and host must finish before the OS finishes recreating the glasses' camera, and the glasses' camera can also disappear dynamically while connected, such as during thermal mitigation.
  - **Camera addition (`onCamerasAdded`)** : Fires after [`availableCameraInfos`](https://developer.android.com/reference/kotlin/androidx/camera/core/CameraProvider.md.txt#availableCameraInfos()) is updated with the added camera, avoiding timing races during setup.
  - **Camera removal (`onCamerasRemoved`)**: Tracks camera presence rather than in-use state, so unbinding there releases resources only when the glasses' camera is removed instead of reacting when your own app opens the camera.
- **Clean up on disconnect** : The cleanup closure returned to [`monitorProjectedDeviceConnectivity`](https://developer.android.com/develop/xr/jetpack-xr-sdk/access-hardware-projected-context.md.txt#phone-activity-service) calls [`removeCameraPresenceListener`](https://developer.android.com/reference/kotlin/androidx/camera/core/CameraProvider.md.txt#removeCameraPresenceListener(androidx.camera.core.CameraPresenceListener)) and `unbindAll` when the glasses disconnect or the activity is destroyed.
- **Dynamic camera selection** : Matches the [`CameraIdentifier`](https://developer.android.com/reference/kotlin/androidx/camera/core/CameraIdentifier.md.txt) passed to `onCamerasAdded` against `availableCameraInfos` using `isOf` to select the glasses' camera dynamically.
- **Custom resolution** : Builds a [`ResolutionSelector`](https://developer.android.com/reference/kotlin/androidx/camera/core/resolutionselector/ResolutionSelector.md.txt) targeting an example 16:9 aspect ratio and your preferred resolution, falling back to the closest lower supported size, for `ImageCapture`. Supported aspect ratios and resolutions vary across glasses devices and modes, such as 4:3 and 16:9, so query [`StreamConfigurationMap`](https://developer.android.com/reference/kotlin/android/hardware/camera2/params/StreamConfigurationMap.md.txt) if you need to check exact supported sizes.
- **Lifecycle binding** : Binds `ImageCapture` to the `LifecycleOwner`, automatically managing camera open and close transitions with the activity's lifecycle.
- **Configuring for single-stream hardware** : The glasses' camera pipeline is constrained to a single active stream at a time. When `ImageCapture` is bound alone, CameraX attaches an internal repeating stream (`MeteringRepeating`) for focus and metering by default, which causes the single-stream pipeline to stall. Pass [`setRepeatingStreamForced(false)`](https://developer.android.com/reference/kotlin/androidx/camera/core/CameraXConfig.Builder.md.txt) in the `CameraXConfig` passed to `LifecycleCameraProvider.createInstance` so `ImageCapture` can bind without a preview stream.

After the glasses' camera is set up, you can capture an image with CameraX's
`ImageCapture` class. See the CameraX documentation to learn about using
[`takePicture`](https://developer.android.com/media/camera/camerax/take-photo.md.txt#take-a-picture) to [capture an image](https://developer.android.com/media/camera/camerax/take-photo.md.txt#take-a-picture).

## Capture a stream with the glasses' camera

To capture streams instead of an image, replace the `ImageCapture` component
from the [capture image example](https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/camera.md.txt#capture-image) with [`VideoCapture`](https://developer.android.com/reference/kotlin/androidx/camera/video/VideoCapture.md.txt) or
[`ImageAnalysis`](https://developer.android.com/reference/kotlin/androidx/camera/core/ImageAnalysis.md.txt) and update the capture logic. Glasses cameras currently
support only one bound CameraX use case at a time, so don't bind [`Preview`](https://developer.android.com/reference/kotlin/androidx/camera/core/Preview.md.txt)
alongside `ImageAnalysis`, `VideoCapture`, or `ImageCapture`.

For more information about these APIs and how to use them, see the [CameraX
video capture](https://developer.android.com/media/camera/camerax/video-capture#using-videocapture-api) and [CameraX image analysis](https://developer.android.com/media/camera/camerax/analyze.md.txt) documentation.

### Choose a resolution and frame rate

You should query the device to find its supported resolutions and their
corresponding maximum frame rates. The following table lists examples of values
you might see, depending on your app's use case. To conserve battery power and
reduce heat on the glasses, choose the lowest resolution and frame rate that
work for your use case.

| Use case | Resolution | Frame rate |
|---|---|---|
| Text recognition (OCR) or world sensing | 1920 x 1080 | 1 FPS |
| AI video streaming (multimodal assistants) | 1024 x 768 | 1 FPS |
| Localization and visual positioning (VPS) | 640 x 360 or 640 x 480 | 10 FPS |
| Video calling | 640 x 360 or 640 x 480 | 24 FPS |

> [!IMPORTANT]
> **Important:** Supported resolutions and their maximum frame rates vary by device and can change. You should query them at runtime instead of hardcoding them.

If your app inspects fine print, QR codes, or distant details within the
supported streaming resolutions, see [Crop the camera sensor on intelligent
eyewear](https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/camera-crop) to crop the active sensor array before downscaling.

### Query the maximum frame rate for each resolution

[`CONTROL_AE_AVAILABLE_TARGET_FPS_RANGES`](https://developer.android.com/reference/kotlin/android/hardware/camera2/CameraCharacteristics.md.txt#CONTROL_AE_AVAILABLE_TARGET_FPS_RANGES:android.hardware.camera2.CameraCharacteristics.Key) reports the device's overall
frame rate bounds, which can be higher than the streaming rate that a given
resolution supports. To get the actual maximum for each resolution on the
glasses, read its minimum frame duration and convert it to FPS with
[`StreamConfigurationMap.getOutputMinFrameDuration(format, size)`](https://developer.android.com/reference/kotlin/android/hardware/camera2/params/StreamConfigurationMap.md.txt#getOutputMinFrameDuration(kotlin.Int,%20android.util.Size)):


```kotlin
@androidx.annotation.OptIn(ExperimentalCamera2Interop::class)
fun getMaxFpsBySize(cameraInfo: CameraInfo, format: Int): Map<Size, Int> {
    val map = Camera2CameraInfo.from(cameraInfo).getCameraCharacteristic(
        CameraCharacteristics.SCALER_STREAM_CONFIGURATION_MAP
    ) ?: return emptyMap()

    return map.getOutputSizes(format).associateWith { size ->
        val minFrameDurationNs = map.getOutputMinFrameDuration(format, size)
        if (minFrameDurationNs > 0) (1_000_000_000L / minFrameDurationNs).toInt() else 0
    }
}
```

<br />

Next, use that value to calculate the `minFps` and `maxFps` bounds for your
target frame rate range. Cap the lower bound (`minFps`) at the resolution's
maximum streaming frame rate calculated from `getOutputMinFrameDuration`, and
set a higher upper bound (`maxFps`) as a catch-up window:


```kotlin
val maxFpsBySize = getMaxFpsBySize(cameraInfo, ImageFormat.YUV_420_888)
val maxSupportedFps = maxFpsBySize[size] ?: return ImageAnalysis.Builder().build()

// minFps is the target streaming frame rate and should be at most maxSupportedFps.
val minFps = minOf(desiredFps, maxSupportedFps)
// Set the upper bound to 2x minFps so the stream can catch up if frames are delayed.
val maxFps = minFps * 2
```

<br />

#### Key points about the code

- Use the format that matches your use case. For [`ImageAnalysis`](https://developer.android.com/reference/kotlin/androidx/camera/core/ImageAnalysis.md.txt), that's [`YUV_420_888`](https://developer.android.com/reference/kotlin/android/graphics/ImageFormat.md.txt#YUV_420_888:kotlin.Int).
- For [`VideoCapture`](https://developer.android.com/reference/kotlin/androidx/camera/video/VideoCapture.md.txt), use the `Class` overloads instead: [`getOutputSizes(MediaRecorder::class.java)`](https://developer.android.com/reference/kotlin/android/hardware/camera2/params/StreamConfigurationMap.md.txt#getOutputSizes(java.lang.Class)) and [`getOutputMinFrameDuration(MediaRecorder::class.java, size)`](https://developer.android.com/reference/kotlin/android/hardware/camera2/params/StreamConfigurationMap.md.txt#getOutputMinFrameDuration(java.lang.Class,%20android.util.Size)).
- Specify a range where `maxFps` is greater than `minFps`, such as `minFps*2`, rather than setting both bounds to the same value like `Range(minFps,
  minFps)`. The lower bound (`minFps`) sets the target streaming frame rate and should be at most the value calculated from `getOutputMinFrameDuration`, while the upper bound (`maxFps`) acts as a catch-up window for delayed frames to prevent persistent latency. For example, use \[1,2\] or \[1,3\] for a 1 FPS stream, and \[24,30\] or \[24,48\] for a 24 FPS stream.

> [!NOTE]
> **Note:** Using the lower bound as the streaming frame rate reflects device behavior that might change on future devices.

### Configure the frame rate

To configure the frame rate range based on your CameraX use case:


```kotlin
// Create and return the ImageAnalysis builder with proper frame rate ranges
// ImageAnalysis: OCR, AI streaming, and VPS
val analysisBuilder = ImageAnalysis.Builder()
    .setResolutionSelector(resolutionSelector)

Camera2Interop.Extender(analysisBuilder)
    .setCaptureRequestOption(
        CaptureRequest.CONTROL_AE_TARGET_FPS_RANGE,
        Range(minFps, maxFps)
    )
return analysisBuilder.build()
```

<br />

This example shows configuration for both `VideoCapture` and `ImageAnalysis`,
but you can implement whichever use cases your app supports.

> [!NOTE]
> **Note:** For brevity, this snippet omits [`ImageAnalysis.Builder.setTargetRotation(Surface.ROTATION_0)`](https://developer.android.com/reference/kotlin/androidx/camera/core/ImageAnalysis.Builder.md.txt#setTargetRotation(int)) and [`VideoCapture.Builder.setTargetRotation(Surface.ROTATION_0)`](https://developer.android.com/reference/kotlin/androidx/camera/video/VideoCapture.Builder.md.txt#setTargetRotation(int)). In production apps, call `.setTargetRotation(Surface.ROTATION_0)` on `ImageAnalysis.Builder`, `ImageCapture.Builder`, and `VideoCapture.Builder` to keep camera rotation and recorded video orientation independent of the host phone's display rotation. For more information, see the section about [handling camera sensor orientation](https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/camera.md.txt#sensor-orientation).

### Understand how the stream behaves

Keep the following system behaviors in mind while working with capture streams:

- **Unsupported resolutions are rejected**: If you request a size that isn't in the list, Camera2 rejects the configuration before the stream opens.
- **Requesting frame rates above the maximum**: If you request a minimum frame rate above the maximum supported for your resolution, the session still opens, but the target frame rate from the glasses is clamped to that supported maximum while the upper bound continues to act as the catch-up rate limit. For example, requesting \[30,60\] at 640 x 480 clamps the target frame rate to 24 FPS, behaving like \[24,60\].
- **Thermal throttling**: When the glasses get warm, the frame rate drops, but the resolution stays the same. Build your app to handle lower or uneven frame rates, for example by checking frame timestamps rather than assuming a fixed rate.
- **Stream preemption**: System actions on the glasses, such as pressing the physical camera button, can preempt an active camera stream. Handle camera disconnect and error callbacks, device disconnects, and lifecycle transitions gracefully so your app cleans up and recovers cleanly.

> [!IMPORTANT]
> **Important:** Because of a known issue where the camera stream is interrupted without phone camera permissions, request phone camera permissions in addition to the glasses' permissions.

## Handle camera sensor orientation

Camera sensor orientation varies across intelligent eyewear models. Glasses
report [`CameraCharacteristics.SENSOR_ORIENTATION`](https://developer.android.com/reference/kotlin/android/hardware/camera2/CameraCharacteristics.md.txt#SENSOR_ORIENTATION:android.hardware.camera2.CameraCharacteristics.Key) (`0`, `90`, `180`, or
`270` degrees) relative to the wearer's upright point of view, and CameraX
exposes the clockwise rotation needed to make each frame upright through
[`imageProxy.imageInfo.rotationDegrees`](https://developer.android.com/reference/kotlin/androidx/camera/core/ImageInfo.md.txt#getRotationDegrees()) (or EXIF metadata for saved
images).

Keep the following guidelines in mind when processing frames or photos from
glasses:

- **Pin target rotation to `Surface.ROTATION_0`** : Call [`ImageAnalysis.Builder.setTargetRotation(Surface.ROTATION_0)`](https://developer.android.com/reference/kotlin/androidx/camera/core/ImageAnalysis.Builder.md.txt#setTargetRotation(int)), [`ImageCapture.Builder.setTargetRotation(Surface.ROTATION_0)`](https://developer.android.com/reference/kotlin/androidx/camera/core/ImageCapture.Builder.md.txt#setTargetRotation(int)), and [`VideoCapture.Builder.setTargetRotation(Surface.ROTATION_0)`](https://developer.android.com/reference/kotlin/androidx/camera/video/VideoCapture.Builder.md.txt#setTargetRotation(int)). By default, CameraX derives a use case's target rotation from the host phone's largest display---even when initialized with a [projected context](https://developer.android.com/develop/xr/jetpack-xr-sdk/access-hardware-projected-context.md.txt)---causing `imageProxy.imageInfo.rotationDegrees`, saved EXIF rotation metadata, and recorded video rotation metadata to vary with the phone's orientation. Pinning target rotation to [`Surface.ROTATION_0`](https://developer.android.com/reference/kotlin/android/view/Surface.md.txt#ROTATION_0:kotlin.Int) keeps glasses camera output decoupled from phone rotation.
- **Read rotation dynamically** : Never hardcode rotation angles for a device model, and don't infer the glasses' camera rotation from the host phone's [`Display.getRotation`](https://developer.android.com/reference/kotlin/android/view/Display.md.txt#getRotation())---the camera is fixed to the eyewear, not the phone.
- **Keep `ImageAnalysis` buffers unrotated when possible** : By default, CameraX delivers buffers in raw sensor orientation. Pass `imageProxy.imageInfo.rotationDegrees` directly to vision frameworks such as ML Kit, or rotate only when building an upright `Bitmap` (swapping width and height for `90` or `270` degrees). If your analyzer requires already rotated pixel buffers, call [`setOutputImageRotationEnabled`](https://developer.android.com/reference/kotlin/androidx/camera/core/ImageAnalysis.Builder.md.txt#setOutputImageRotationEnabled(boolean)) with `true` (note that `imageProxy.imageInfo.rotationDegrees` then always returns `0`).
- **Map upright coordinates back to raw sensor space for cropping** : `SENSOR_INFO_ACTIVE_ARRAY_SIZE` and `SCALER_CROP_REGION` remain in raw sensor coordinates, so inverse-rotate upright detection boxes before computing a crop region. Because `imageProxy.imageInfo.rotationDegrees` always returns `0` when `setOutputImageRotationEnabled(true)` is enabled, read [`camera.cameraInfo.sensorRotationDegrees`](https://developer.android.com/reference/kotlin/androidx/camera/core/CameraInfo.md.txt#getSensorRotationDegrees()) or invert [`imageProxy.imageInfo.sensorToBufferTransformMatrix`](https://developer.android.com/reference/kotlin/androidx/camera/core/ImageInfo.md.txt#getSensorToBufferTransformMatrix()) instead of reading `imageInfo.rotationDegrees`. For more information, see [Crop the camera sensor on intelligent eyewear](https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/camera-crop.md.txt).

For more information about how CameraX and Android handle sensor orientation
across form factors, see [CameraX use case rotations](https://developer.android.com/media/camera/camerax/orientation-rotation.md.txt), [Image analysis
rotation](https://developer.android.com/media/camera/camerax/analyze#image-rotation), and [Camera preview orientation](https://developer.android.com/media/camera/camera2/camera-preview.md.txt#camera_orientation).

## Additional resources

- [Crop the camera sensor on intelligent eyewear](https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/camera-crop.md.txt)
- [Use a projected context to access hardware on intelligent eyewear](https://developer.android.com/develop/xr/jetpack-xr-sdk/access-hardware-projected-context.md.txt)
- [Request hardware permissions for intelligent eyewear](https://developer.android.com/develop/xr/jetpack-xr-sdk/request-hardware-permissions.md.txt)
- [CameraX use case rotations](https://developer.android.com/media/camera/camerax/orientation-rotation.md.txt)