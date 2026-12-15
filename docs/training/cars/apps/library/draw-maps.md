---
title: https://developer.android.com/training/cars/apps/library/draw-maps
url: https://developer.android.com/training/cars/apps/library/draw-maps
source: md.txt
---

> Documentation index: https://developer.android.com/training/cars/apps/library/llms.txt

Navigation, point of interest (POI), and weather apps using the following
templates can draw maps by accessing a [`Surface`](https://developer.android.com/reference/android/view/Surface.md.txt).

To use the following templates, your app must declare one of these
corresponding permissions in a `<uses-permission>` element in the
`AndroidManifest.xml` file.

| Template | Permission | Guidance |
|---|---|---|
| [`NavigationTemplate`](https://developer.android.com/reference/androidx/car/app/navigation/model/NavigationTemplate.md.txt) | `androidx.car.app.NAVIGATION_TEMPLATES` | [Navigation](https://developer.android.com/training/cars/apps/navigation.md.txt#access-navigation-templates) |
| [`MapWithContentTemplate`](https://developer.android.com/reference/androidx/car/app/navigation/model/MapWithContentTemplate.md.txt) | `androidx.car.app.NAVIGATION_TEMPLATES` *or,* `androidx.car.app.MAP_TEMPLATES` | [Navigation](https://developer.android.com/training/cars/apps/navigation.md.txt#access-navigation-templates), [POI](https://developer.android.com/training/cars/apps/poi.md.txt#access-map-templates), [Weather](https://developer.android.com/training/cars/apps/weather.md.txt#draw-maps) |
| [`MapTemplate`](https://developer.android.com/reference/androidx/car/app/navigation/model/MapTemplate.md.txt) (*deprecated*) | `androidx.car.app.NAVIGATION_TEMPLATES` | [Navigation](https://developer.android.com/training/cars/apps/navigation.md.txt#access-navigation-templates) |
| [`PlaceListNavigationTemplate`](https://developer.android.com/reference/androidx/car/app/navigation/model/PlaceListNavigationTemplate.md.txt) (*deprecated*) | `androidx.car.app.NAVIGATION_TEMPLATES` | [Navigation](https://developer.android.com/training/cars/apps/navigation.md.txt#access-navigation-templates) |
| [`RoutePreviewNavigationTemplate`](https://developer.android.com/reference/androidx/car/app/navigation/model/RoutePreviewNavigationTemplate.md.txt) (*deprecated*) | `androidx.car.app.NAVIGATION_TEMPLATES` | [Navigation](https://developer.android.com/training/cars/apps/navigation.md.txt#access-navigation-templates) |

## See the reference implementation

To view a complete reference implementation, see
[Navigation Sample](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:car/app/app-samples/navigation/).

## Declare the surface permission

In addition to the permission required for the template that your app is using,
your app must declare the `androidx.car.app.ACCESS_SURFACE` permission in its
`AndroidManifest.xml` file to get access to the surface:

```xml
<manifest ...>
  ...
  <uses-permission android:name="androidx.car.app.ACCESS_SURFACE" />
  ...
</manifest>
```

## Access the surface

To access the `Surface` that the host provides, you must implement a
[`SurfaceCallback`](https://developer.android.com/reference/androidx/car/app/SurfaceCallback.md.txt) and provide that implementation to the [`AppManager`](https://developer.android.com/reference/androidx/car/app/AppManager.md.txt)
car service. The current `Surface` is passed to your `SurfaceCallback` in the
`SurfaceContainer` parameter of the `onSurfaceAvailable` and
`onSurfaceDestroyed` callbacks.


```kotlin
carContext.getCarService(AppManager::class.java).setSurfaceCallback(surfaceCallback)
```

<br />

## Use a virtual display to render content

In addition to rendering directly into the `Surface` using the `Canvas` API,
you can also render Views into the `Surface` using the `VirtualDisplay` and
`Presentation` APIs, as this example shows:


```kotlin
class HelloWorldSurfaceCallback(private val context: Context) : SurfaceCallback {
    lateinit var virtualDisplay: VirtualDisplay
    lateinit var presentation: Presentation

    override fun onSurfaceAvailable(surfaceContainer: SurfaceContainer) {
        virtualDisplay = context
            .getSystemService(DisplayManager::class.java)
            .createVirtualDisplay(
                VIRTUAL_DISPLAY_NAME,
                surfaceContainer.width,
                surfaceContainer.height,
                surfaceContainer.dpi,
                surfaceContainer.surface,
                0
            )

        presentation = Presentation(context, virtualDisplay.display)

        // Instantiate the view to be used as the content view
        val view = View(context)

        presentation.setContentView(view)
        presentation.show()
    }

    override fun onSurfaceDestroyed(surfaceContainer: SurfaceContainer) {
        presentation.dismiss()
        // This handles releasing the Surface provided when creating the VirtualDisplay
        virtualDisplay.release()
    }
}
```

<br />

### Use Compose to render to the virtual display

You can use a `ComposeView` as the content view of the `Presentation`. Because
`ComposeView` is used outside an activity, confirm that it or a parent view
propagates a `LifecycleOwner` and `SavedStateRegistryOwner`. To do this, use
`setViewTreeLifecycleOwner` and `setViewTreeSavedStateRegistryOwner`.

`Session` already implements `LifecycleOwner`. To serve both roles, your
implementation can additionally implement `SavedStateRegistryOwner`.


```kotlin
class HelloWorldSession() : Session(), SavedStateRegistryOwner {
    // ...
}

class HelloWorldSurfaceCallback(private val session: HelloWorldSession) : SurfaceCallback {
    // ...

    override fun onSurfaceAvailable(surfaceContainer: SurfaceContainer) {
        // ...
        val view = ComposeView(session.carContext)
        view.setViewTreeLifecycleOwner(session)
        view.setViewTreeSavedStateRegistryOwner(session)
        view.setContent {
            // Composable content
        }

        presentation.setContentView(view)
        presentation.show()
    }

    // ...
}
```

<br />

## Render maps with the Maps SDK for Android

You can use the [Maps SDK for Android](https://developers.google.com/maps/documentation/android-sdk/overview) to render maps in
`MapWithContentTemplate` and `NavigationTemplate` on Android Auto and on
Android Automotive OS cars with Google built-in. For availability and billing
details on Android Automotive OS, see
[Google Play services for cars with Google built-in](https://developer.android.com/training/cars/platforms/automotive-os/google-play/google-services.md.txt#maps).

Before rendering a map with the Maps SDK for Android, complete the following
prerequisites:

- [Enable the Maps SDK for Android](https://developers.google.com/maps/documentation/android-sdk/get-api-key#enable-the-sdk) and [configure an API key](https://developers.google.com/maps/documentation/android-sdk/get-api-key#restrict_key). If your mobile and Android Automotive OS APKs use [different package names](https://developer.android.com/training/cars/apps/automotive-os.md.txt#package-names), add both package names and signing certificates to any restricted API key's allowlist.
- Follow the steps in [Set up an Android Studio project](https://developers.google.com/maps/documentation/android-sdk/config) to set up dependencies, add your API key to the project (for example, using the Secrets Gradle Plugin in a shared car app module), and declare the `android.permission.INTERNET` permission in `AndroidManifest.xml`.
- Initialize the SDK with `MapsInitializer.Renderer.LATEST`. Android Automotive OS cars with Google built-in support only the [latest map renderer](https://developers.google.com/maps/documentation/android-sdk/renderer).
- Own your `SurfaceCallback` in your `Session` (implementing `DefaultLifecycleObserver`) so the map stays alive across screen transitions, and defer `Session.carContext` access until `onCreate`.
- Disable mobile map UI overlays such as zoom buttons, the compass, and the map toolbar in `UiSettings`, and provide car controls through the [map action strip](https://developer.android.com/training/cars/apps/library/interact-map.md.txt#map-action-strip).
- Apply visible-area padding from `onVisibleAreaChanged`, update the map color scheme when `Session.onCarConfigurationChanged` runs, and tear down any existing `VirtualDisplay` before creating another one in `onSurfaceAvailable`.
- When testing on the Android Automotive OS emulator, use an **Automotive with Google Play** [system image](https://developer.android.com/training/cars/testing/emulator.md.txt#generic-images) with up-to-date Google Play services so the Maps SDK renderer is available.

### Render with `MapView`

The following example hosts a `MapView` inside a `Presentation`, backed by a
`VirtualDisplay`. Forward your `Session` lifecycle callbacks (`onStart`,
`onResume`, `onPause`, and `onStop`) to `MapView`, apply visible-area padding,
update dark or light themes, and forward pan and zoom gestures from
`SurfaceCallback`:


```kotlin
class MapsSdkSurfaceCallback(
    private val session: Session
) : SurfaceCallback, DefaultLifecycleObserver {
    // ...

    init {
        session.lifecycle.addObserver(this)
    }

    override fun onCreate(owner: LifecycleOwner) {
        // Android Automotive OS with Google built-in only supports the LATEST renderer.
        MapsInitializer.initialize(carContext, MapsInitializer.Renderer.LATEST, null)
        carContext.getCarService(AppManager::class.java).setSurfaceCallback(this)
    }

    // Forward onStart, onResume, onPause, and onStop to mapView
    // ...

    override fun onDestroy(owner: LifecycleOwner) {
        tearDownSurface()
        session.lifecycle.removeObserver(this)
    }

    override fun onSurfaceAvailable(surfaceContainer: SurfaceContainer) {
        val display = createVirtualDisplay(surfaceContainer) ?: return

        presentation = Presentation(carContext, display.display).apply {
            setContentView(
                MapView(context, GoogleMapOptions()).apply {
                    onCreate(null)
                    if (session.lifecycle.currentState.isAtLeast(Lifecycle.State.STARTED)) {
                        onStart()
                    }
                    if (session.lifecycle.currentState.isAtLeast(Lifecycle.State.RESUMED)) {
                        onResume()
                    }
                }.also { mapView = it }
            )
            show()
            mapView?.getMapAsync { map ->
                if (!isShowing) return@getMapAsync
                googleMap = map
                map.uiSettings.apply {
                    isMapToolbarEnabled = false
                    isZoomControlsEnabled = false
                    isCompassEnabled = false
                    isMyLocationButtonEnabled = false
                }
                updateDarkMode()
                applyVisibleAreaPadding()
            }
        }
    }

    override fun onVisibleAreaChanged(visibleArea: Rect) {
        if (visibleArea.isEmpty) return
        this.visibleArea = visibleArea
        applyVisibleAreaPadding()
    }

    override fun onSurfaceDestroyed(surfaceContainer: SurfaceContainer) = tearDownSurface()

    override fun onScroll(distanceX: Float, distanceY: Float) {
        googleMap?.moveCamera(CameraUpdateFactory.scrollBy(distanceX, distanceY))
    }

    override fun onScale(focusX: Float, focusY: Float, scaleFactor: Float) {
        val map = googleMap ?: return
        if (!scaleFactor.isFinite() || scaleFactor <= 0f) return
        val zoomDelta = log2(scaleFactor.toDouble()).toFloat()
        val update = if (focusX >= 0f && focusY >= 0f) {
            CameraUpdateFactory.zoomBy(zoomDelta, Point(focusX.toInt(), focusY.toInt()))
        } else {
            CameraUpdateFactory.zoomBy(zoomDelta)
        }
        map.moveCamera(update)
    }

    fun updateDarkMode() {
        googleMap?.mapColorScheme =
            if (carContext.isDarkMode) MapColorScheme.DARK else MapColorScheme.LIGHT
    }

    // ...
}
```

<br />

### Render with Jetpack Compose

If your app uses Jetpack Compose and the
[Maps Compose library](https://developers.google.com/maps/documentation/android-sdk/maps-compose), host a `GoogleMap` composable inside
a `ComposeView` on the `Presentation`. Have your `Session` subclass (such as
`CarMapSession` below) implement `SavedStateRegistryOwner`, and propagate it
as both the `LifecycleOwner` and `SavedStateRegistryOwner` on the
`ComposeView` and on the `Presentation` window's `decorView`:


```kotlin
class MapsSdkComposeSurfaceCallback(
    private val session: CarMapSession
) : SurfaceCallback, DefaultLifecycleObserver {
    // ...

    init {
        session.lifecycle.addObserver(this)
    }

    override fun onCreate(owner: LifecycleOwner) {
        // Android Automotive OS with Google built-in only supports the LATEST renderer.
        MapsInitializer.initialize(carContext, MapsInitializer.Renderer.LATEST, null)
        isDarkMode = carContext.isDarkMode
        carContext.getCarService(AppManager::class.java).setSurfaceCallback(this)
    }

    override fun onSurfaceAvailable(surfaceContainer: SurfaceContainer) {
        val display = createVirtualDisplay(surfaceContainer) ?: return
        isDarkMode = carContext.isDarkMode
        val cameraState = CameraPositionState().also { cameraPositionState = it }

        presentation = Presentation(carContext, display.display).apply {
            window?.decorView?.apply {
                setViewTreeLifecycleOwner(session)
                setViewTreeSavedStateRegistryOwner(session)
            }
            setContentView(
                ComposeView(context).apply {
                    setViewTreeLifecycleOwner(session)
                    setViewTreeSavedStateRegistryOwner(session)
                    setContent { CarMapContent(cameraState) }
                }.also { composeView = it }
            )
            show()
        }
    }

    @Composable
    private fun CarMapContent(cameraPositionState: CameraPositionState) {
        val uiSettings = remember {
            MapUiSettings(
                mapToolbarEnabled = false,
                zoomControlsEnabled = false,
                compassEnabled = false,
                myLocationButtonEnabled = false
            )
        }

        GoogleMap(
            modifier = Modifier.fillMaxSize(),
            cameraPositionState = cameraPositionState,
            uiSettings = uiSettings,
            contentPadding = rememberVisibleAreaPadding(),
            mapColorScheme = if (isDarkMode) {
                ComposeMapColorScheme.DARK
            } else {
                ComposeMapColorScheme.LIGHT
            }
        )
    }

    override fun onScroll(distanceX: Float, distanceY: Float) {
        cameraPositionState
            ?.takeIf { it.projection != null }
            ?.move(CameraUpdateFactory.scrollBy(distanceX, distanceY))
    }

    fun updateDarkMode() {
        isDarkMode = carContext.isDarkMode
    }

    // Handle onDestroy, onVisibleAreaChanged, onSurfaceDestroyed, onScale, and teardown
    // ...
}
```

<br />

## Understand the surface visible area

The host can draw user interface elements for the templates on top of the map.
The host calls the [`SurfaceCallback.onVisibleAreaChanged`](https://developer.android.com/reference/androidx/car/app/SurfaceCallback.md.txt#onVisibleAreaChanged(android.graphics.Rect)) method
to communicate the area of the surface most likely to be unobstructed and
visible to the user.

To minimize the number of changes, the host calls the
[`SurfaceCallback.onStableAreaChanged`](https://developer.android.com/reference/androidx/car/app/SurfaceCallback.md.txt#onStableAreaChanged(android.graphics.Rect)) method with the smallest rectangle,
which is always visible according to the current template.

For example, when a navigation app uses the [`NavigationTemplate`](https://developer.android.com/reference/androidx/car/app/navigation/model/NavigationTemplate.md.txt) with an
[action strip](https://developer.android.com/training/cars/apps/library/interact-map.md.txt#map-action-strip) on top, to make more space on the screen the action strip can
be concealed when the user hasn't interacted with the screen. This case results
in a callback to `onStableAreaChanged` and `onVisibleAreaChanged` with the same
rectangle.

When the action strip is concealed, only `onVisibleAreaChanged` is called with
the larger area. If the user interacts with the screen, only
`onVisibleAreaChanged` is called with the first rectangle.

## Support dark theme

Apps must redraw their map onto the `Surface` instance with the proper dark
colors when the host determines conditions warrant it, as described in
[Android app quality for cars](https://developer.android.com/docs/quality-guidelines/car-app-quality.md.txt?category=navigation,poi,weather#MR-1).

To draw a dark map, use the [`CarContext.isDarkMode`](https://developer.android.com/reference/androidx/car/app/CarContext.md.txt#isDarkMode()) method. When dark
theme status changes, you receive a call to
[`Session.onCarConfigurationChanged`](https://developer.android.com/reference/androidx/car/app/Session.md.txt#onCarConfigurationChanged(android.content.res.Configuration)).

> [!IMPORTANT]
> **Important:** By default, apps must draw with light colors and support the dark theme, as described. However, apps can allow users to persistently display the app in either the light or dark theme.

## Draw maps on the cluster display

In addition to drawing maps on the main display, navigation apps can also
support drawing maps on the cluster display behind the steering wheel.
To learn more, see [Drawing to the cluster display](https://developer.android.com/training/cars/apps/navigation.md.txt#drawing-cluster-display).