---
title: https://developer.android.com/training/cars/apps/library/carappservice-session
url: https://developer.android.com/training/cars/apps/library/carappservice-session
source: md.txt
---

> Documentation index: https://developer.android.com/training/cars/apps/library/llms.txt

Your app must extend the [`CarAppService`](https://developer.android.com/reference/androidx/car/app/CarAppService.md.txt) class and implement its
[`onCreateSession`](https://developer.android.com/reference/androidx/car/app/CarAppService.md.txt#onCreateSession(androidx.car.app.SessionInfo)) method, which returns a [`Session`](https://developer.android.com/reference/androidx/car/app/Session.md.txt) instance that
corresponds to the current connection to the host:


```kotlin
class HelloWorldService : CarAppService() {
    override fun onCreateSession(sessionInfo: SessionInfo): Session {
        return HelloWorldSession()
    }
    // ...
}
```

<br />

The `Session` instance returns which [`Screen`](https://developer.android.com/reference/androidx/car/app/Screen.md.txt) instance to use when the app
is started for the first time:


```kotlin
class HelloWorldSession : Session() {
    override fun onCreateScreen(intent: Intent): Screen {
        return HelloWorldScreen(carContext)
    }
}
```

<br />

When your car app must start from a screen that isn't the **Home** or
**Landing** screen, such as when handling deep links, you can use
[`ScreenManager.push`](https://developer.android.com/reference/androidx/car/app/ScreenManager.md.txt#push(androidx.car.app.Screen)) before returning from [`onCreateScreen`](https://developer.android.com/reference/androidx/car/app/Session.md.txt#onCreateScreen(android.content.Intent)) to
pre-seed a back stack of screens. Pre-seeding allows users to navigate back to
previous screens from the first screen displayed by your app.

## Validate incoming host connections

Because your `CarAppService` must be exported in the manifest, override
[`createHostValidator`](https://developer.android.com/reference/androidx/car/app/CarAppService.md.txt#createHostValidator()) to verify which hosts are allowed to bind to your
service. During local development and testing, you can use
`HostValidator.ALLOW_ALL_HOSTS_VALIDATOR`, but in production builds, always use
[`HostValidator.Builder`](https://developer.android.com/reference/androidx/car/app/validation/HostValidator.Builder.md.txt) with an allowlist of trusted host package names and
signing certificates (for example, based on the entries in the library's
`hosts_allowlist_sample` resource).

## Handle car configuration changes and Session-scoped resources

A `Session` lives across all screens pushed onto its screen stack, making it the
right place to own session-scoped resources such as a [`SurfaceCallback`](https://developer.android.com/reference/androidx/car/app/SurfaceCallback.md.txt) map
renderer. Override [`onCarConfigurationChanged`](https://developer.android.com/reference/androidx/car/app/Session.md.txt#onCarConfigurationChanged(android.content.res.Configuration)) on your `Session` to react
to vehicle configuration updates such as day and night mode transitions (checked
using `carContext.isDarkMode`).

> [!CAUTION]
> **Caution:** Don't access `Session.carContext` inside a `Session` constructor or property initializer before the session reaches `Lifecycle.State.CREATED`. Register a `DefaultLifecycleObserver` on `session.lifecycle` and defer `carContext` usage to `onCreate` or `onCreateScreen`.