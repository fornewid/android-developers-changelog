---
title: https://developer.android.com/media/camera/camerax/compose
url: https://developer.android.com/media/camera/camerax/compose
source: md.txt
---

> Documentation index: https://developer.android.com/media/camera/camerax/llms.txt

[`CameraXViewfinder`](https://developer.android.com/reference/kotlin/androidx/camera/compose/CameraXViewfinder.composable.md.txt) is the recommended way to display a
CameraX preview in Jetpack Compose. It adapts CameraX
[`SurfaceRequest`](https://developer.android.com/reference/kotlin/androidx/camera/core/SurfaceRequest.md.txt) streams for Compose layouts and provides
built-in support for scaling, focus and zoom gestures, stream state updates,
and screen flash. Other CameraX use cases---[`ImageCapture`](https://developer.android.com/reference/kotlin/androidx/camera/core/ImageCapture.md.txt),
[`ImageAnalysis`](https://developer.android.com/reference/kotlin/androidx/camera/core/ImageAnalysis.md.txt), and [`VideoCapture`](https://developer.android.com/reference/kotlin/androidx/camera/video/VideoCapture.md.txt)---bind
through [`SessionConfig`](https://developer.android.com/reference/kotlin/androidx/camera/core/SessionConfig.md.txt) the same way as in Android Views.

If your app uses Android Views instead of Compose, see
[Implement a preview](https://developer.android.com/media/camera/camerax/preview.md.txt).

## Add dependencies

Include `camera-compose` alongside the CameraX core libraries.

### Kotlin

```kotlin
dependencies {
  val cameraxVersion = "1.7.0"
  val lifecycleVersion = "2.11.1"
  implementation("androidx.camera:camera-core:${cameraxVersion}")
  implementation("androidx.camera:camera-camera2:${cameraxVersion}")
  implementation("androidx.camera:camera-lifecycle:${cameraxVersion}")
  implementation("androidx.camera:camera-compose:${cameraxVersion}")
  implementation(
    "androidx.lifecycle:lifecycle-runtime-compose:${lifecycleVersion}"
  )
}
```

### Groovy

```groovy
dependencies {
  def cameraxVersion = "1.7.0"
  def lifecycleVersion = "2.11.1"
  implementation "androidx.camera:camera-core:${cameraxVersion}"
  implementation "androidx.camera:camera-camera2:${cameraxVersion}"
  implementation "androidx.camera:camera-lifecycle:${cameraxVersion}"
  implementation "androidx.camera:camera-compose:${cameraxVersion}"
  implementation(
    "androidx.lifecycle:lifecycle-runtime-compose:${lifecycleVersion}"
  )
}
```

## Display a camera preview

Before binding a camera, request the `CAMERA` permission. For more information
about camera permissions, see [Permissions](https://developer.android.com/media/camera/camerax/architecture.md.txt#permissions).

In Compose, use [`Preview.setSurfaceProvider`](https://developer.android.com/reference/kotlin/androidx/camera/core/Preview.md.txt#setSurfaceProvider(androidx.camera.core.Preview.SurfaceProvider)) to
publish each `SurfaceRequest` to a `StateFlow<SurfaceRequest?>` in a
[`ViewModel`](https://developer.android.com/reference/kotlin/androidx/lifecycle/ViewModel.md.txt) or state holder. Call
[`ProcessCameraProvider.awaitInstance`](https://developer.android.com/reference/kotlin/androidx/camera/lifecycle/package-summary.md.txt#(androidx.camera.lifecycle.ProcessCameraProvider.Companion).awaitInstance(android.content.Context)) to get the camera
provider, bind your `SessionConfig` to the lifecycle, and pass the non-null
`SurfaceRequest` to `CameraXViewfinder`.

```kotlin
import androidx.camera.lifecycle.awaitInstance

class CameraPreviewViewModel : ViewModel() {
    private val _surfaceRequests = MutableStateFlow<SurfaceRequest?>(null)
    val surfaceRequests: StateFlow<SurfaceRequest?> =
        _surfaceRequests.asStateFlow()

    private val preview = Preview.Builder().build().apply {
        // Expose incoming SurfaceRequests as state so Compose can create or
        // update the viewfinder surface without holding View references.
        setSurfaceProvider { request -> _surfaceRequests.value = request }
    }

    suspend fun bindToCamera(
        appContext: Context,
        lifecycleOwner: LifecycleOwner,
    ) {
        val cameraProvider = ProcessCameraProvider.awaitInstance(appContext)
        val sessionConfig = SessionConfig(preview)

        // Suspend until canceled so the camera stays bound while the screen
        // stays active; LaunchedEffect cancels on disposal and unbinds.
        try {
            cameraProvider.bindToLifecycle(
                lifecycleOwner,
                CameraSelector.DEFAULT_BACK_CAMERA,
                sessionConfig,
            )
            awaitCancellation()
        } finally {
            cameraProvider.unbind(sessionConfig)
        }
    }
}

@Composable
fun CameraPreviewScreen(
    viewModel: CameraPreviewViewModel,
    modifier: Modifier = Modifier,
) {
    val surfaceRequest by viewModel.surfaceRequests
        .collectAsStateWithLifecycle()
    val lifecycleOwner = LocalLifecycleOwner.current
    val context = LocalContext.current

    // Re-bind if the LifecycleOwner changes while keeping camera setup tied
    // to the composition lifecycle.
    LaunchedEffect(lifecycleOwner) {
        viewModel.bindToCamera(context.applicationContext, lifecycleOwner)
    }

    surfaceRequest?.let { request ->
        CameraXViewfinder(
            surfaceRequest = request,
            modifier = modifier.fillMaxSize(),
        )
    }
}
```

For options on configuring the [`Preview`](https://developer.android.com/reference/kotlin/androidx/camera/core/Preview.md.txt) use case---such as
[`ResolutionSelector`](https://developer.android.com/reference/kotlin/androidx/camera/core/resolutionselector/ResolutionSelector.md.txt), preview stabilization, HDR
[`DynamicRange`](https://developer.android.com/reference/kotlin/androidx/camera/core/DynamicRange.md.txt), [`MirrorMode`](https://developer.android.com/reference/kotlin/androidx/camera/core/MirrorMode.md.txt), and target frame
rate---see [Implement a preview](https://developer.android.com/media/camera/camerax/preview.md.txt).

## Configure scaling and implementation mode

Control how the camera feed fits inside the composable bounds using
`contentScale` (defaults to [`ContentScale.Crop`](https://developer.android.com/reference/kotlin/androidx/compose/ui/layout/ContentScale.md.txt#Crop())) and
`alignment` (defaults to [`Alignment.Center`](https://developer.android.com/reference/kotlin/androidx/compose/ui/Alignment.md.txt#Center())).

By default, `CameraXViewfinder` selects the best
[`ImplementationMode`](https://developer.android.com/reference/kotlin/androidx/camera/viewfinder/core/ImplementationMode.md.txt) for the device, preferring
`EXTERNAL` and falling back to `EMBEDDED` on devices with compatibility
constraints. Override `implementationMode` only when you need `EMBEDDED` for
Compose transforms or animations---forcing `EXTERNAL` disables automatic
compatibility fallbacks. If you change `implementationMode` while a
`SurfaceRequest` is already fulfilled, `CameraXViewfinder` invalidates that
request (as if calling
[`SurfaceRequest.invalidate`](https://developer.android.com/reference/kotlin/androidx/camera/core/SurfaceRequest.md.txt#invalidate())) so CameraX provides
a new surface.

The following table compares the available implementation modes and their
underlying surfaces:

| Mode | Underlying surface | When to use |
|---|---|---|
| [`ImplementationMode.EXTERNAL`](https://developer.android.com/reference/kotlin/androidx/camera/viewfinder/core/ImplementationMode.md.txt#EXTERNAL) | Dedicated external surface ([`SurfaceView`](https://developer.android.com/reference/kotlin/android/view/SurfaceView.md.txt)-backed) | Default on most devices for lower latency and power consumption. If you animate or transform the viewfinder, use `EMBEDDED` instead. |
| [`ImplementationMode.EMBEDDED`](https://developer.android.com/reference/kotlin/androidx/camera/viewfinder/core/ImplementationMode.md.txt#EMBEDDED) | Embedded graphics surface ([`TextureView`](https://developer.android.com/reference/kotlin/android/view/TextureView.md.txt)-backed) | CameraX selects this mode automatically on devices with compatibility constraints. Set this mode explicitly only when applying Compose transforms (such as [`Modifier.graphicsLayer`](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/package-summary.md.txt#(androidx.compose.ui.Modifier).graphicsLayer(kotlin.Function1)) rotation or alpha animations) to the viewfinder. |

## Handle gestures, stream state, and screen flash

In CameraX 1.7.0 and later, `CameraXViewfinder` provides built-in parameters
for common camera UI controls, so you don't need to create a
[`MeteringPointFactory`](https://developer.android.com/reference/kotlin/androidx/camera/core/MeteringPointFactory.md.txt) or custom gesture detectors
(basic `CameraXViewfinder` previews and `SessionConfig` require CameraX 1.5.0
and later):

- **Tap-to-focus** : Set `isTapToFocusEnabled = true` and observe `onTapToFocus` for the tap [`Offset`](https://developer.android.com/reference/kotlin/androidx/compose/ui/geometry/Offset.md.txt) and a [`FocusState`](https://developer.android.com/reference/kotlin/androidx/camera/viewfinder/core/FocusState.md.txt) `Int` constant (`STARTED`, `FOCUSED`, `NOT_FOCUSED`, or `FAILED`). Use `autoCancelDurationMillis` (default `5000L`) to set how long focus and metering stay locked before returning to continuous autofocus.
- **Pinch-to-zoom** : Set `isPinchToZoomEnabled = true` and read the updated zoom factor in `onZoomRatioChanged`, which CameraX calls only while the pinch gesture is active. If your app needs the current zoom ratio outside an active pinch gesture (such as for zoom controls), observe [`CameraInfo.getZoomState`](https://developer.android.com/reference/kotlin/androidx/camera/core/CameraInfo.md.txt#getZoomState()).
- **Stream state** : Observe `onStreamStateChanged` ([`Preview.STREAM_STATE_IDLE`](https://developer.android.com/reference/kotlin/androidx/camera/core/Preview.md.txt#STREAM_STATE_IDLE()) or [`Preview.STREAM_STATE_STREAMING`](https://developer.android.com/reference/kotlin/androidx/camera/core/Preview.md.txt#STREAM_STATE_STREAMING())) to hide placeholders after frames render.
- **Screen flash** : Connect `onScreenFlashReady` to [`ImageCapture.setScreenFlash`](https://developer.android.com/reference/kotlin/androidx/camera/core/ImageCapture.md.txt#setScreenFlash(androidx.camera.core.ImageCapture.ScreenFlash)) first, and then set [`ImageCapture.FLASH_MODE_SCREEN`](https://developer.android.com/reference/kotlin/androidx/camera/core/ImageCapture.md.txt#FLASH_MODE_SCREEN()) on your `ImageCapture` instance with a front-facing camera. Clear the screen flash reference inside `onRelease` so `ImageCapture` doesn't hold a stale reference after the composable leaves composition.

```kotlin
@Composable
fun InteractiveCameraViewfinder(
    surfaceRequest: SurfaceRequest,
    imageCapture: ImageCapture,
    onFocusStateChanged: (Offset, Int) -> Unit,
    onZoomChanged: (Float) -> Unit,
    onStreamingChanged: (Boolean) -> Unit,
    modifier: Modifier = Modifier,
) {
    CameraXViewfinder(
        surfaceRequest = surfaceRequest,
        modifier = modifier.fillMaxSize(),
        alignment = Alignment.Center,
        contentScale = ContentScale.Crop,
        isTapToFocusEnabled = true,
        onTapToFocus = { tapOffset, focusState ->
            // CameraXViewfinder handles metering without drawing focus UI,
            // so callers use the tap offset and FocusState for focus UI.
            onFocusStateChanged(tapOffset, focusState)
        },
        isPinchToZoomEnabled = true,
        onZoomRatioChanged = onZoomChanged,
        onStreamStateChanged = { streamState ->
            val isStreaming =
                streamState == Preview.STREAM_STATE_STREAMING
            onStreamingChanged(isStreaming)
        },
        onScreenFlashReady = { screenFlash ->
            // ImageCapture needs a ScreenFlash overlay before enabling
            // FLASH_MODE_SCREEN on a front camera; otherwise it throws
            // IllegalArgumentException.
            imageCapture.screenFlash = screenFlash
        },
        onRelease = {
            // ImageCapture can outlive this composable; keeping the handle
            // after disposal would leak disposed Compose state.
            imageCapture.screenFlash = null
        },
    )
}
```

## Transform coordinates

If your app draws custom overlays or handles custom pointer gestures that need
camera surface coordinates, pass a
[`MutableCoordinateTransformer`](https://developer.android.com/reference/kotlin/androidx/camera/viewfinder/compose/MutableCoordinateTransformer.md.txt) to
`CameraXViewfinder`. `MutableCoordinateTransformer` updates during layout, so
read the transformer inside pointer input, layout
([`Modifier.offset`](https://developer.android.com/reference/kotlin/androidx/compose/foundation/layout/package-summary.md.txt#(androidx.compose.ui.Modifier).offset(kotlin.Function1))), or draw phases rather than during
composition.

You can use the transformed coordinates and `surfaceRequest.resolution` to
normalize points against the preview surface dimensions or create metering
points with [`SurfaceOrientedMeteringPointFactory`](https://developer.android.com/reference/kotlin/androidx/camera/core/SurfaceOrientedMeteringPointFactory.md.txt).
`MutableCoordinateTransformer` maps to the `Preview` surface coordinate space,
not `ImageAnalysis` or `ImageCapture` output coordinates. For more information
about cross-use-case coordinate transforms, see
[Transform output](https://developer.android.com/media/camera/camerax/transform-output.md.txt).

```kotlin
@Composable
fun CoordinateMappedViewfinder(
    surfaceRequest: SurfaceRequest,
    onSurfaceTap: (
        surfaceCoords: Offset,
        resolution: android.util.Size,
    ) -> Unit,
    modifier: Modifier = Modifier,
) {
    val coordinateTransformer = remember { MutableCoordinateTransformer() }

    CameraXViewfinder(
        surfaceRequest = surfaceRequest,
        coordinateTransformer = coordinateTransformer,
        modifier = modifier
            .fillMaxSize()
            .pointerInput(surfaceRequest) {
                detectTapGestures { viewOffset ->
                    // Transform layout-space tap coordinates into camera
                    // surface coordinates in pointer input, not during
                    // composition, because layout updates the transform.
                    val surfaceCoords = with(coordinateTransformer) {
                        viewOffset.transform()
                    }
                    onSurfaceTap(surfaceCoords, surfaceRequest.resolution)
                }
            },
    )
}
```

## Additional resources

For more information about CameraX, see the following resources.

### Code sample

[Camera Samples catalog](https://github.com/android/camera-samples) (Compose-first CameraX
samples)

### Related guides

- [Implement a preview](https://developer.android.com/media/camera/camerax/preview.md.txt)
- [Control camera output](https://developer.android.com/media/camera/camerax/configuration.md.txt#camera-output)
- [Transform output](https://developer.android.com/media/camera/camerax/transform-output.md.txt)