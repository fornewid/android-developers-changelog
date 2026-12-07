---
title: https://developer.android.com/media/camera/camerax/preview
url: https://developer.android.com/media/camera/camerax/preview
source: md.txt
---

> Documentation index: https://developer.android.com/media/camera/camerax/llms.txt

The [`Preview`](https://developer.android.com/reference/androidx/camera/core/Preview.md.txt) use case displays a live camera feed on screen.
You can render `Preview` frames with Jetpack Compose or Android Views.

> [!TIP]
> **Tip:** If your app uses Jetpack Compose, [`CameraXViewfinder`](https://developer.android.com/reference/kotlin/androidx/camera/compose/CameraXViewfinder.composable.md.txt) from `camera-compose` replaces [`PreviewView`](https://developer.android.com/reference/androidx/camera/view/PreviewView.md.txt). For more information about Compose integration, built-in gestures, and screen flash support, see [CameraX with Jetpack Compose](https://developer.android.com/media/camera/camerax/compose.md.txt). The options in [Configure the Preview use case](https://developer.android.com/media/camera/camerax/preview.md.txt#configure-preview) apply to both UI toolkits.

Before you bind `Preview`,
[declare the CameraX dependencies](https://developer.android.com/media/camera/camerax/architecture.md.txt#dependencies) and request the
`CAMERA` permission. For more information about camera permissions, see
[Permissions](https://developer.android.com/media/camera/camerax/architecture.md.txt#permissions). The samples on this page use
[`SessionConfig`](https://developer.android.com/reference/kotlin/androidx/camera/core/SessionConfig.md.txt), which is stable in CameraX 1.6.0 and later.

## Configure the Preview use case

Before connecting `Preview` to a Compose or View surface, configure stream
properties on [`Preview.Builder`](https://developer.android.com/reference/androidx/camera/core/Preview.Builder.md.txt):

- **Resolution and aspect ratio** : Call [`setResolutionSelector`](https://developer.android.com/reference/androidx/camera/core/Preview.Builder.md.txt#setResolutionSelector(androidx.camera.core.resolutionselector.ResolutionSelector)) to prioritize resolution or aspect ratio while letting CameraX choose the best hardware-supported size. For more information about choosing sizes, see [Camera resolution](https://developer.android.com/media/camera/camerax/configuration.md.txt#resolution).
- **Preview stabilization** : Check [`Preview.getPreviewCapabilities`](https://developer.android.com/reference/androidx/camera/core/Preview.md.txt#getPreviewCapabilities(androidx.camera.core.CameraInfo)) and [`isStabilizationSupported`](https://developer.android.com/reference/androidx/camera/core/PreviewCapabilities.md.txt#isStabilizationSupported()) on the target camera, then call [`setPreviewStabilizationEnabled(true)`](https://developer.android.com/reference/androidx/camera/core/Preview.Builder.md.txt#setPreviewStabilizationEnabled(boolean)) for steadier viewfinder frames. If you also bind [`VideoCapture`](https://developer.android.com/reference/androidx/camera/video/VideoCapture.md.txt), don't explicitly disable video stabilization on it, because doing so also turns preview stabilization off. Enabling preview stabilization also stabilizes `VideoCapture` output.
- **HDR preview** : Check which [`DynamicRange`](https://developer.android.com/reference/androidx/camera/core/DynamicRange.md.txt) values the camera supports with [`CameraInfo.querySupportedDynamicRanges`](https://developer.android.com/reference/androidx/camera/core/CameraInfo.md.txt#querySupportedDynamicRanges(java.util.Set%3Candroidx.camera.core.DynamicRange%3E)), then call [`setDynamicRange`](https://developer.android.com/reference/androidx/camera/core/Preview.Builder.md.txt#setDynamicRange(androidx.camera.core.DynamicRange)) to configure 10-bit HDR preview such as [`DynamicRange.HDR_UNSPECIFIED_10_BIT`](https://developer.android.com/reference/androidx/camera/core/DynamicRange.md.txt#HDR_UNSPECIFIED_10_BIT()). When binding `Preview` with another use case such as `VideoCapture`, keep [`DynamicRange.UNSPECIFIED`](https://developer.android.com/reference/androidx/camera/core/DynamicRange.md.txt#UNSPECIFIED()) (the default) so CameraX selects a dynamic range supported by all bound use cases.
- **Mirror mode** : On Android 13 (API level 33) and higher, control horizontal mirroring with [`setMirrorMode`](https://developer.android.com/reference/androidx/camera/core/Preview.Builder.md.txt#setMirrorMode(int)) on `Preview.Builder`, or dynamically in CameraX 1.7.0 and later with [`Preview.setMirrorMode`](https://developer.android.com/reference/androidx/camera/core/Preview.md.txt#setMirrorMode(int)) on a bound `Preview`. Choose [`MirrorMode.MIRROR_MODE_ON_FRONT_ONLY`](https://developer.android.com/reference/androidx/camera/core/MirrorMode.md.txt#MIRROR_MODE_ON_FRONT_ONLY()) (default), [`MirrorMode.MIRROR_MODE_ON`](https://developer.android.com/reference/androidx/camera/core/MirrorMode.md.txt#MIRROR_MODE_ON()), or [`MirrorMode.MIRROR_MODE_OFF`](https://developer.android.com/reference/androidx/camera/core/MirrorMode.md.txt#MIRROR_MODE_OFF()). On Android 12L (API level 32) and lower, these calls have no effect.
- **Target frame rate** : Call [`setTargetFrameRate`](https://developer.android.com/reference/androidx/camera/core/Preview.Builder.md.txt#setTargetFrameRate(android.util.Range%3Cjava.lang.Integer%3E)) to request a frame rate range. This hint is best-effort and can lower selected resolutions. To configure a single frame rate range for the whole session, use the `SessionConfig` frame rate range instead.

A device can support preview stabilization and HDR separately but not
together. To configure only one feature, check its capability and set it on
`Preview.Builder`. To enable both on a best-effort basis, set
[`preferredFeatureGroup`](https://developer.android.com/reference/kotlin/androidx/camera/core/SessionConfig.md.txt#preferredFeatureGroup()) on `SessionConfig`
instead of calling `setDynamicRange` and `setPreviewStabilizationEnabled`.
Don't combine the two approaches, because `SessionConfig` then throws
`IllegalArgumentException`.

The following sample builds a `SessionConfig` that requests
[`GroupableFeature.HDR_HLG10`](https://developer.android.com/reference/kotlin/androidx/camera/core/featuregroup/GroupableFeature.md.txt#HDR_HLG10()) and
[`GroupableFeature.PREVIEW_STABILIZATION`](https://developer.android.com/reference/kotlin/androidx/camera/core/featuregroup/GroupableFeature.md.txt#PREVIEW_STABILIZATION()) in priority
order:

### Kotlin

```kotlin
val preview = Preview.Builder().build()

// Order features by priority so CameraX drops preview stabilization
// if the device can't combine HDR and preview stabilization.
val sessionConfig = SessionConfig(
    useCases = listOf(preview),
    preferredFeatureGroup = listOf(
        GroupableFeature.HDR_HLG10,
        GroupableFeature.PREVIEW_STABILIZATION,
    ),
)
```

### Java

```java
Preview preview = new Preview.Builder().build();

// Order features by priority so CameraX drops preview stabilization
// if the device can't combine HDR and preview stabilization.
SessionConfig sessionConfig = new SessionConfig.Builder(preview)
        .setPreferredFeatureGroup(
                GroupableFeature.HDR_HLG10,
                GroupableFeature.PREVIEW_STABILIZATION)
        .build();
```

## Display a preview with PreviewView

For View-based UIs, use `PreviewView`, a `View` that handles surface lifecycle,
cropping, scaling, and rotation automatically.

Implementing a preview with `PreviewView` involves these steps:

1. Add a `PreviewView` to your XML layout.
2. Retrieve a [`ProcessCameraProvider`](https://developer.android.com/reference/androidx/camera/lifecycle/ProcessCameraProvider.md.txt).
3. Build `Preview`, connect `Preview` to [`PreviewView.getSurfaceProvider`](https://developer.android.com/reference/androidx/camera/view/PreviewView.md.txt#getSurfaceProvider()), and bind the use case with a `SessionConfig`.

Use `PreviewView` unless your app needs direct [`Surface`](https://developer.android.com/reference/android/view/Surface.md.txt) or
[`SurfaceTexture`](https://developer.android.com/reference/android/graphics/SurfaceTexture.md.txt) access (for example, to render into a
custom OpenGL surface). For direct surface access, implement
[`Preview.SurfaceProvider`](https://developer.android.com/reference/androidx/camera/core/Preview.SurfaceProvider.md.txt)
([`onSurfaceRequested`](https://developer.android.com/reference/androidx/camera/core/Preview.SurfaceProvider.md.txt#onSurfaceRequested(androidx.camera.core.SurfaceRequest))) instead of using `PreviewView`.
To process or annotate frames, use a [`CameraEffect`](https://developer.android.com/reference/androidx/camera/core/CameraEffect.md.txt) instead.

### Add a PreviewView to your layout

The following sample adds a `PreviewView` to a layout:

```xml
<FrameLayout
    android:id="@+id/container"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <androidx.camera.view.PreviewView
        android:id="@+id/previewView"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />
</FrameLayout>
```

### Bind Preview and connect PreviewView

Obtain `ProcessCameraProvider`, connect `PreviewView.getSurfaceProvider` to
the `Preview` use case, and bind a `SessionConfig` to your
[`LifecycleOwner`](https://developer.android.com/reference/androidx/lifecycle/LifecycleOwner.md.txt).
[`bindToLifecycle`](https://developer.android.com/reference/androidx/camera/lifecycle/ProcessCameraProvider.md.txt#bindToLifecycle(androidx.lifecycle.LifecycleOwner,androidx.camera.core.CameraSelector,androidx.camera.core.SessionConfig)) returns a [`Camera`](https://developer.android.com/reference/androidx/camera/core/Camera.md.txt)
instance. For more information about zoom, torch, and tap-to-focus controls, see
[Control camera output](https://developer.android.com/media/camera/camerax/configuration.md.txt#camera-output).

### Kotlin

```kotlin
suspend fun startPreview(
    context: Context,
    lifecycleOwner: LifecycleOwner,
    previewView: PreviewView,
) {
    val cameraProvider = ProcessCameraProvider.awaitInstance(context)

    val preview = Preview.Builder().build()
    // PreviewView manages Surface creation, rotation, and scaling
    // internally, so connect its built-in SurfaceProvider directly.
    preview.setSurfaceProvider(previewView.surfaceProvider)

    // Binding a new SessionConfig on the same LifecycleOwner replaces
    // any previous config, so an explicit unbind call isn't needed.
    val sessionConfig = SessionConfig(preview)
    cameraProvider.bindToLifecycle(
        lifecycleOwner,
        CameraSelector.DEFAULT_BACK_CAMERA,
        sessionConfig,
    )
}
```

### Java

```java
void startPreview(Context context, LifecycleOwner lifecycleOwner,
        PreviewView previewView) {
    ListenableFuture<ProcessCameraProvider> cameraProviderFuture =
            ProcessCameraProvider.getInstance(context);

    // Wait on the main executor because LifecycleOwner binding and
    // PreviewView updates must run on the main thread.
    cameraProviderFuture.addListener(() -> {
        try {
            ProcessCameraProvider cameraProvider =
                    cameraProviderFuture.get();
            bindPreview(cameraProvider, lifecycleOwner, previewView);
        } catch (InterruptedException e) {
            // Restore the interrupt flag so cancellation isn't lost.
            Thread.currentThread().interrupt();
            Log.e(TAG, "Camera provider retrieval interrupted", e);
        } catch (ExecutionException e) {
            Log.e(TAG, "Failed to get the camera provider", e);
        }
    }, ContextCompat.getMainExecutor(context));
}

void bindPreview(ProcessCameraProvider cameraProvider,
        LifecycleOwner lifecycleOwner, PreviewView previewView) {
    Preview preview = new Preview.Builder().build();
    // PreviewView manages Surface creation, rotation, and scaling
    // internally, so connect its built-in SurfaceProvider directly.
    preview.setSurfaceProvider(previewView.getSurfaceProvider());

    // Binding a new SessionConfig on the same LifecycleOwner replaces
    // any previous config, so an explicit unbind call isn't needed.
    SessionConfig sessionConfig = new SessionConfig(preview);
    cameraProvider.bindToLifecycle(
            lifecycleOwner,
            CameraSelector.DEFAULT_BACK_CAMERA,
            sessionConfig);
}
```

## Configure PreviewView

`PreviewView` exposes controls for rendering implementation mode, scale type,
and preview stream state.

### Implementation mode

`PreviewView` renders frames using one of two
[`ImplementationMode`](https://developer.android.com/reference/androidx/camera/view/PreviewView.ImplementationMode.md.txt) values:

- [`PERFORMANCE`](https://developer.android.com/reference/androidx/camera/view/PreviewView.ImplementationMode.md.txt#PERFORMANCE) (default): Uses a [`SurfaceView`](https://developer.android.com/reference/android/view/SurfaceView.md.txt) to display the video stream and falls back to a [`TextureView`](https://developer.android.com/reference/android/view/TextureView.md.txt) on devices with known compatibility constraints. `SurfaceView` uses a dedicated drawing surface for lower power consumption and latency.
- [`COMPATIBLE`](https://developer.android.com/reference/androidx/camera/view/PreviewView.ImplementationMode.md.txt#COMPATIBLE): Uses a `TextureView`, which blends into the view hierarchy and supports unrestricted `View` rotations, scaling, and animations.

Use [`setImplementationMode`](https://developer.android.com/reference/androidx/camera/view/PreviewView.md.txt#setImplementationMode(androidx.camera.view.PreviewView.ImplementationMode)) only when the default
`PERFORMANCE` behavior doesn't meet your layout requirements:

### Kotlin

```kotlin
// View animations and transforms need the preview blended into the View
// hierarchy, so switch to TextureView-based COMPATIBLE mode.
previewView.implementationMode =
    PreviewView.ImplementationMode.COMPATIBLE
```

### Java

```java
// View animations and transforms need the preview blended into the View
// hierarchy, so switch to TextureView-based COMPATIBLE mode.
previewView.setImplementationMode(
        PreviewView.ImplementationMode.COMPATIBLE);
```

### Scale type

When the preview resolution differs from your `PreviewView` bounds,
[`PreviewView.ScaleType`](https://developer.android.com/reference/androidx/camera/view/PreviewView.ScaleType.md.txt) fits frames to the view using
letterboxing or cropping:

- [`FIT_CENTER`](https://developer.android.com/reference/androidx/camera/view/PreviewView.ScaleType.md.txt#FIT_CENTER), [`FIT_START`](https://developer.android.com/reference/androidx/camera/view/PreviewView.ScaleType.md.txt#FIT_START), and [`FIT_END`](https://developer.android.com/reference/androidx/camera/view/PreviewView.ScaleType.md.txt#FIT_END) letterbox the stream. The full video content scales to fit inside `PreviewView`. Blank margins appear when aspect ratios differ.
- [`FILL_CENTER`](https://developer.android.com/reference/androidx/camera/view/PreviewView.ScaleType.md.txt#FILL_CENTER) (default), [`FILL_START`](https://developer.android.com/reference/androidx/camera/view/PreviewView.ScaleType.md.txt#FILL_START), and [`FILL_END`](https://developer.android.com/reference/androidx/camera/view/PreviewView.ScaleType.md.txt#FILL_END) crop the stream so the video fills the entire `PreviewView` bounds.

Use [`setScaleType`](https://developer.android.com/reference/androidx/camera/view/PreviewView.md.txt#setScaleType(androidx.camera.view.PreviewView.ScaleType)) to change the scale type:

### Kotlin

```kotlin
// The default FILL_CENTER crops the stream. FIT_CENTER letterboxes
// instead, so the entire frame stays visible.
previewView.scaleType = PreviewView.ScaleType.FIT_CENTER
```

### Java

```java
// The default FILL_CENTER crops the stream. FIT_CENTER letterboxes
// instead, so the entire frame stays visible.
previewView.setScaleType(PreviewView.ScaleType.FIT_CENTER);
```

`PreviewView` scales and aligns the video in two steps:

1. **Scale** : For `FIT_*` types, `PreviewView` scales the frame to fit completely inside `PreviewView`. For `FILL_*` types, `PreviewView` scales the frame to cover the entire `PreviewView` bounds.
2. **Align** : `FIT_CENTER` and `FILL_CENTER` center the scaled frame. `FIT_START` and `FILL_START` align to the start corner (top-left in left-to-right layouts, top-right in right-to-left layouts). `FIT_END` and `FILL_END` align to the end corner (bottom-right in left-to-right layouts, bottom-left in right-to-left layouts).

For example, consider a 640x480 source stream and a 1920x1080 `PreviewView`:
![Comparison between a 640x480 camera video source frame and a wider
1920x1080 PreviewView display area.](https://developer.android.com/static/images/training/camera/camerax/camera-preview/camera_preview_view_scale_type_default.png) **Figure 1.** Source frame compared to `PreviewView` bounds

The following figure shows the `FIT_START`, `FIT_CENTER`, and `FIT_END` scaling
process:
![Letterboxed 1440x1080 video frame positioned using FIT_CENTER,
FIT_START, and FIT_END inside a 1920x1080 PreviewView.](https://developer.android.com/static/images/training/camera/camerax/camera-preview/camera_preview_view_scale_type_fit.png) **Figure 2.** Behavior of `FIT_CENTER`, `FIT_START`, and `FIT_END` scaling

1. `PreviewView` scales the frame to 1440x1080 so it fits inside the 1920x1080 bounds.
2. `PreviewView` aligns the 1440x1080 frame inside the 1920x1080 window:
   - `FIT_CENTER` centers the frame and leaves 240 blank pixel columns on both sides.
   - `FIT_START` aligns to the start edge (left edge in left-to-right layouts, right edge in right-to-left layouts) and leaves 480 blank pixel columns at the end.
   - `FIT_END` aligns to the end edge (right edge in left-to-right layouts, left edge in right-to-left layouts) and leaves 480 blank pixel columns at the start.

The following figure shows the `FILL_START`, `FILL_CENTER`, and `FILL_END`
scaling process:
![Scaled 1920x1440 video frame cropped using FILL_CENTER, FILL_START,
and FILL_END to cover a 1920x1080 PreviewView.](https://developer.android.com/static/images/training/camera/camerax/camera-preview/camera_preview_view_scale_type_fill.png) **Figure 3.** Behavior of `FILL_CENTER`, `FILL_START`, and `FILL_END` scaling

1. `PreviewView` scales the frame to 1920x1440 so it covers the entire 1920x1080 bounds.
2. `PreviewView` crops the 1920x1440 frame to fit the 1920x1080 window:
   - `FILL_CENTER` crops 180 lines from both the top and bottom edges.
   - `FILL_START` keeps the top portion and crops 360 lines from the bottom.
   - `FILL_END` keeps the bottom portion and crops 360 lines from the top.

### Monitor preview stream state

Observe [`getPreviewStreamState`](https://developer.android.com/reference/androidx/camera/view/PreviewView.md.txt#getPreviewStreamState()) to track whether
`PreviewView` is rendering frames
([`StreamState.STREAMING`](https://developer.android.com/reference/androidx/camera/view/PreviewView.StreamState.md.txt#STREAMING) or
[`StreamState.IDLE`](https://developer.android.com/reference/androidx/camera/view/PreviewView.StreamState.md.txt#IDLE)). Use this state to hide a placeholder
thumbnail when live frames appear or to trigger
[`previewView.getBitmap`](https://developer.android.com/reference/androidx/camera/view/PreviewView.md.txt#getBitmap()) only while streaming. In
`PERFORMANCE` mode, the preview can become visible slightly after
`STREAMING`. If you need a precise signal, use `COMPATIBLE` mode.

## Additional resources

For more information about CameraX, see the following resources.

### Codelab


- [Getting Started with CameraX](https://codelabs.developers.google.com/codelabs/camerax-getting-started)

### Code sample

- 
- [CameraX sample apps](https://github.com/android/camera-samples/)

### Related guides

  - [CameraX with Jetpack Compose](https://developer.android.com/media/camera/camerax/compose.md.txt)
  - [Control camera output](https://developer.android.com/media/camera/camerax/configuration.md.txt#camera-output)
  - [Transform output](https://developer.android.com/media/camera/camerax/transform-output.md.txt)