---
title: https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/camera-crop
url: https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/camera-crop
source: md.txt
---

> Documentation index: https://developer.android.com/develop/xr/jetpack-xr-sdk/llms.txt

<br />


Applicable XR devices This guidance helps you build experiences for these types of XR devices. [Learn about XR device types →](https://developer.android.com/develop/xr/devices.md.txt) ![](https://developer.android.com/static/images/develop/xr/ai-glasses-icon.svg) Intelligent  
Eyewear [](https://developer.android.com/develop/xr/devices.md.txt#audio-display) [Learn about XR device types →](https://developer.android.com/develop/xr/devices.md.txt)

<br />

Computer vision tasks such as optical character recognition (OCR), QR and
barcode scanning, and fine-print inspection require high pixel density on a
target. On intelligent eyewear, wireless bandwidth, battery, and
thermal constraints limit camera streaming resolutions below the physical
camera sensor's full active pixel array
([`SENSOR_INFO_ACTIVE_ARRAY_SIZE`](https://developer.android.com/reference/kotlin/android/hardware/camera2/CameraCharacteristics.md.txt#SENSOR_INFO_ACTIVE_ARRAY_SIZE:android.hardware.camera2.CameraCharacteristics.Key)).

To conserve battery power and reduce heat, always choose the lowest-supported
streaming resolution that meets your app's needs, such as `1024 x 768` or
`1920 x 1080`, queried at runtime. Cropping an already downscaled frame in
software discards native sensor detail. Instead, after you [set up the glasses'
camera](https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/camera), you can apply a hardware [`SCALER_CROP_REGION`](https://developer.android.com/reference/kotlin/android/hardware/camera2/CaptureRequest.md.txt#SCALER_CROP_REGION:android.hardware.camera2.CaptureRequest.Key) so the glasses
crop a smaller center region of the active sensor array before downscaling to
your output stream resolution.

## Understand sensor cropping constraints

Keep the following platform behaviors in mind when cropping the camera sensor
on intelligent eyewear:

- **Use `SCALER_CROP_REGION` instead of `setZoomRatio`** : [`CameraControl.setZoomRatio`](https://developer.android.com/reference/kotlin/androidx/camera/core/CameraControl.md.txt#setZoomRatio(float)) isn't currently supported on glasses cameras. Instead, configure [`CaptureRequest.SCALER_CROP_REGION`](https://developer.android.com/reference/kotlin/android/hardware/camera2/CaptureRequest.md.txt#SCALER_CROP_REGION:android.hardware.camera2.CaptureRequest.Key) in [`SENSOR_INFO_ACTIVE_ARRAY_SIZE`](https://developer.android.com/reference/kotlin/android/hardware/camera2/CameraCharacteristics.md.txt#SENSOR_INFO_ACTIVE_ARRAY_SIZE:android.hardware.camera2.CameraCharacteristics.Key) coordinates alongside [`CaptureRequest.CONTROL_ZOOM_RATIO`](https://developer.android.com/reference/kotlin/android/hardware/camera2/CaptureRequest.md.txt#CONTROL_ZOOM_RATIO:android.hardware.camera2.CaptureRequest.Key) set to `1.0f` using [`Camera2Interop.Extender`](https://developer.android.com/reference/kotlin/androidx/camera/camera2/interop/Camera2Interop.Extender.md.txt) (on CameraX 1.6.x) or [`SessionConfig.Builder`](https://developer.android.com/reference/kotlin/androidx/camera/core/SessionConfig.Builder.md.txt) with [`camera2Interop`](https://developer.android.com/reference/kotlin/androidx/camera/core/SessionConfig.Builder.md.txt#(androidx.camera.core.SessionConfig.Builder).camera2Interop(kotlin.Function1)) (on CameraX 1.7.0 and higher).
- **Align crop coordinates to even YUV bounds** : Every coordinate (`left`, `top`, `right`, and `bottom`) and dimension (`width` and `height`) of the crop [`Rect`](https://developer.android.com/reference/kotlin/android/graphics/Rect.md.txt) must be an even integer so [`YUV_420_888`](https://developer.android.com/reference/kotlin/android/graphics/ImageFormat.md.txt#YUV_420_888:kotlin.Int) chroma subsampling planes align on 2x2 pixel boundaries.
- **Keep the crop centered on the sensor array** : Glasses cameras support center-only cropping (`SCALER_CROPPING_TYPE_CENTER_ONLY`), meaning the crop rectangle must remain symmetric around the center of `SENSOR_INFO_ACTIVE_ARRAY_SIZE` (`left + right == activeArray.width()` and `top + bottom == activeArray.height()`).
- **Configure a fixed crop on `ImageAnalysis`** : Set `SCALER_CROP_REGION` on your [`ImageAnalysis`](https://developer.android.com/reference/kotlin/androidx/camera/core/ImageAnalysis.md.txt) configuration before calling `bindToLifecycle`, rather than unbinding and immediately rebinding in a loop to adjust zoom. If your app needs per-request `SCALER_CROP_REGION` updates mid-stream---such as for still or burst captures---configure `SCALER_CROP_REGION` on Camera2 capture requests directly.
- **Keep dimensions and coordinates in raw sensor space** : `SENSOR_INFO_ACTIVE_ARRAY_SIZE`, `SCALER_CROP_REGION`, and `StreamConfigurationMap` output sizes are always in raw sensor orientation, regardless of [`SENSOR_ORIENTATION`](https://developer.android.com/reference/kotlin/android/hardware/camera2/CameraCharacteristics.md.txt#SENSOR_ORIENTATION:android.hardware.camera2.CameraCharacteristics.Key). Set [`setTargetRotation(Surface.ROTATION_0)`](https://developer.android.com/reference/kotlin/androidx/camera/core/ImageAnalysis.Builder.md.txt#setTargetRotation(int)) on `ImageAnalysis.Builder` so `imageInfo.rotationDegrees` stays independent of the host phone's display rotation, and don't pass swapped dimensions from an upright-rotated frame into `ResolutionSelector` or crop calculations. For more information, see the section about [handling camera sensor orientation](https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/camera.md.txt#sensor-orientation).

> [!NOTE]
> **Note:** Lack of `CameraControl.setZoomRatio` support reflects current device behavior that might change on future devices or platform releases.

## Calculate an even-aligned center crop rectangle

Query `SENSOR_INFO_ACTIVE_ARRAY_SIZE` at runtime instead of hardcoding sensor
dimensions. To calculate a valid `SCALER_CROP_REGION`, divide the active pixel
array dimensions by your target zoom factor and inset all four edges evenly
around the center.

To avoid digital upscaling, cap the zoom factor so the cropped sensor region
never shrinks smaller than your output stream [`Size`](https://developer.android.com/reference/kotlin/android/util/Size.md.txt) (`minOf(activeWidth
/ outputWidth, activeHeight / outputHeight)`). Cropping smaller than the output
stream dimensions stretches fewer sensor pixels across the output frame rather
than recovering native sensor detail.

The following helper function calculates an even-aligned, center-symmetric crop
`Rect` in `SENSOR_INFO_ACTIVE_ARRAY_SIZE` coordinates for a chosen output
`Size`:


```kotlin
fun computeCenterCropRect(
    activeArray: Rect,
    outputSize: Size,
    zoomFactor: Float
): Rect {
    // Align the active array bounds to even integers for YUV_420_888 2x2 chroma planes.
    val baseLeft = activeArray.left and 1.inv()
    val baseTop = activeArray.top and 1.inv()
    val activeWidth = activeArray.width() and 1.inv()
    val activeHeight = activeArray.height() and 1.inv()
    if (activeWidth <= 0 || activeHeight <= 0) return Rect(activeArray)

    // Cap zoom so the cropped sensor region never shrinks below outputSize (avoiding upscaling).
    val minCropWidth = ((outputSize.width + 1) and 1.inv()).coerceIn(2, activeWidth)
    val minCropHeight = ((outputSize.height + 1) and 1.inv()).coerceIn(2, activeHeight)
    val maxDetailZoom = minOf(
        activeWidth.toFloat() / minCropWidth,
        activeHeight.toFloat() / minCropHeight
    ).coerceAtLeast(1.0f)
    val effectiveZoom = zoomFactor.coerceIn(1.0f, maxDetailZoom)

    val targetWidth = (activeWidth / effectiveZoom).roundToInt()
        .coerceIn(minCropWidth, activeWidth)
    val targetHeight = (activeHeight / effectiveZoom).roundToInt()
        .coerceIn(minCropHeight, activeHeight)

    // Apply even-aligned insets on opposite edges so the crop stays centered and even-sized.
    val horizontalInset = ((activeWidth - targetWidth) / 2) and 1.inv()
    val verticalInset = ((activeHeight - targetHeight) / 2) and 1.inv()

    return Rect(
        baseLeft + horizontalInset,
        baseTop + verticalInset,
        baseLeft + activeWidth - horizontalInset,
        baseTop + activeHeight - verticalInset
    )
}
```

<br />

## Bind a cropped analysis stream

Query supported resolutions and maximum frame rates at runtime with
`getMaxFpsBySize` from [Query the maximum frame rate for each resolution](https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/camera.md.txt#query-maximum-frame-rate),
and choose the lowest resolution that meets your app's needs, such as
`1024 x 768` when sufficient or `1920 x 1080` when finer detail is required.

Because CameraX's [`ResolutionSelector`](https://developer.android.com/reference/kotlin/androidx/camera/core/resolutionselector/ResolutionSelector.md.txt) prioritizes 4:3 resolutions ahead
of your [`ResolutionStrategy`](https://developer.android.com/reference/kotlin/androidx/camera/core/resolutionselector/ResolutionStrategy.md.txt) by default, match your `AspectRatioStrategy`
to your chosen `targetSize`---use [`RATIO_4_3_FALLBACK_AUTO_STRATEGY`](https://developer.android.com/reference/kotlin/androidx/camera/core/resolutionselector/AspectRatioStrategy.md.txt#RATIO_4_3_FALLBACK_AUTO_STRATEGY()) for
4:3 sizes such as `1024 x 768`, or [`RATIO_16_9_FALLBACK_AUTO_STRATEGY`](https://developer.android.com/reference/kotlin/androidx/camera/core/resolutionselector/AspectRatioStrategy.md.txt#RATIO_16_9_FALLBACK_AUTO_STRATEGY())
for 16:9 sizes such as `1920 x 1080`. Then attach the crop rectangle from
`computeCenterCropRect` and [`CONTROL_AE_TARGET_FPS_RANGE`](https://developer.android.com/reference/kotlin/android/hardware/camera2/CaptureRequest.md.txt#CONTROL_AE_TARGET_FPS_RANGE:android.hardware.camera2.CaptureRequest.Key) to an
`ImageAnalysis` use case. The following example targets CameraX 1.6.x:


```kotlin
@OptIn(ExperimentalCamera2Interop::class, ExperimentalCameraProviderConfiguration::class)
fun bindCroppedAnalysis(
    cameraProvider: LifecycleCameraProvider,
    cameraIdentifier: CameraIdentifier,
    lifecycleOwner: LifecycleOwner,
    targetSize: Size,
    analyzerExecutor: Executor,
    analyzer: ImageAnalysis.Analyzer,
    zoomFactor: Float = 1.4f,
    targetFps: Int = 1
): ImageAnalysis? {
    val cameraInfo = cameraProvider.availableCameraInfos.firstOrNull { info ->
        cameraIdentifier.isOf(info)
    } ?: return null

    // Verify targetSize is supported for YUV_420_888 and look up its maximum FPS.
    val maxFpsBySize = getMaxFpsBySize(cameraInfo, ImageFormat.YUV_420_888)
    val maxSupportedFps = maxFpsBySize[targetSize] ?: return null
    val minFps = minOf(targetFps, maxSupportedFps).coerceAtLeast(1)
    val maxFps = minFps * 2

    val activeArray = Camera2CameraInfo.from(cameraInfo).getCameraCharacteristic(
        CameraCharacteristics.SENSOR_INFO_ACTIVE_ARRAY_SIZE
    )

    val isSixteenByNine = targetSize.height > 0 &&
        abs(targetSize.width.toFloat() / targetSize.height - 16f / 9f) < 0.05f
    val aspectRatioStrategy = if (isSixteenByNine) {
        AspectRatioStrategy.RATIO_16_9_FALLBACK_AUTO_STRATEGY
    } else {
        AspectRatioStrategy.RATIO_4_3_FALLBACK_AUTO_STRATEGY
    }

    val resolutionSelector = ResolutionSelector.Builder()
        .setAspectRatioStrategy(aspectRatioStrategy)
        .setResolutionStrategy(
            ResolutionStrategy(
                targetSize,
                ResolutionStrategy.FALLBACK_RULE_CLOSEST_LOWER
            )
        )
        .build()

    val analysisBuilder = ImageAnalysis.Builder()
        .setResolutionSelector(resolutionSelector)
        .setBackpressureStrategy(ImageAnalysis.STRATEGY_KEEP_ONLY_LATEST)
        .setOutputImageFormat(ImageAnalysis.OUTPUT_IMAGE_FORMAT_YUV_420_888)

    Camera2Interop.Extender(analysisBuilder).apply {
        if (activeArray != null && activeArray.width() > 0 && activeArray.height() > 0) {
            val cropRect = computeCenterCropRect(activeArray, targetSize, zoomFactor)
            setCaptureRequestOption(CaptureRequest.SCALER_CROP_REGION, cropRect)
            setCaptureRequestOption(CaptureRequest.CONTROL_ZOOM_RATIO, 1.0f)
        }
        setCaptureRequestOption(
            CaptureRequest.CONTROL_AE_TARGET_FPS_RANGE,
            Range(minFps, maxFps)
        )
    }

    val imageAnalysis = analysisBuilder.build().apply {
        setAnalyzer(analyzerExecutor, analyzer)
    }

    cameraProvider.bindToLifecycle(
        lifecycleOwner,
        cameraInfo.cameraSelector,
        imageAnalysis
    )
    return imageAnalysis
}
```

<br />

For brevity, this code snippet omits
[`setTargetRotation(Surface.ROTATION_0)`](https://developer.android.com/reference/kotlin/androidx/camera/core/ImageAnalysis.Builder.md.txt#setTargetRotation(int)) on `ImageAnalysis.Builder`. In
production apps, call `.setTargetRotation(Surface.ROTATION_0)` on
`ImageAnalysis.Builder` and `ImageCapture.Builder` to keep camera rotation
independent of the host phone's display rotation. For more information, see
the section about [handling camera sensor orientation](https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/camera.md.txt#sensor-orientation).

> [!NOTE]
> **Note:** `Camera2CameraInfo` and `Camera2Interop.Extender` are deprecated in CameraX 1.7.0. On CameraX 1.7.0 and higher, read characteristics from [`cameraInfo.cameraCharacteristics`](https://developer.android.com/reference/kotlin/androidx/camera/camera2/interop/package-summary.md.txt#(androidx.camera.core.CameraInfo).cameraCharacteristics()), configure capture request options on [`SessionConfig.Builder(listOf(imageAnalysis))`](https://developer.android.com/reference/kotlin/androidx/camera/core/SessionConfig.Builder.md.txt) using the [`camera2Interop`](https://developer.android.com/reference/kotlin/androidx/camera/core/SessionConfig.Builder.md.txt#(androidx.camera.core.SessionConfig.Builder).camera2Interop(kotlin.Function1)) extension, and pass the resulting `SessionConfig` to `cameraProvider.bindToLifecycle`.

### Key points about the code

- **Choose the lowest needed resolution and matching aspect ratio** : Pick the lowest supported resolution that satisfies your workload, and match `AspectRatioStrategy` (`RATIO_4_3_FALLBACK_AUTO_STRATEGY` or `RATIO_16_9_FALLBACK_AUTO_STRATEGY`) to `targetSize` so CameraX doesn't override a 16:9 request with its default 4:3 preference.
- **Bind a single `ImageAnalysis` repeating stream** : Binding `ImageAnalysis` alone satisfies CameraX's repeating-stream requirement on single-stream glasses hardware while delivering `YUV_420_888` frames directly to your analyzer.
- **Cap the frame rate with a catch-up window** : Using `getMaxFpsBySize` from [Query the maximum frame rate for each resolution](https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/camera.md.txt#query-maximum-frame-rate) caps `minFps` at the resolution's supported rate and sets `maxFps` to `minFps * 2` (such as `Range(1, 2)`) so delayed frames can catch up.
- **Unbind as soon as capture completes** : Camera streaming consumes battery power and generates heat on the glasses. Bind the stream on demand when the user triggers a scan, and call `cameraProvider.unbindAll` as soon as your analyzer processes a valid frame.

## Additional resources

- [Access the camera on intelligent eyewear](https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/camera.md.txt)
- [Use a projected context to access hardware on intelligent eyewear](https://developer.android.com/develop/xr/jetpack-xr-sdk/access-hardware-projected-context.md.txt)
- [Request hardware permissions for intelligent eyewear](https://developer.android.com/develop/xr/jetpack-xr-sdk/request-hardware-permissions.md.txt)