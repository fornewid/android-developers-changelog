---
title: https://developer.android.com/training/cars/apps/library/carcontext-class
url: https://developer.android.com/training/cars/apps/library/carcontext-class
source: md.txt
---

> Documentation index: https://developer.android.com/training/cars/apps/library/llms.txt

The [`CarContext`](https://developer.android.com/reference/androidx/car/app/CarContext.md.txt) class extends [`ContextWrapper`](https://developer.android.com/reference/android/content/ContextWrapper.md.txt), making it accessible
to your `Session` and `Screen` instances. `CarContext` provides access to
essential car services, including the:

- [`ScreenManager`](https://developer.android.com/reference/androidx/car/app/ScreenManager.md.txt), to manage the [screen stack](https://developer.android.com/training/cars/apps/library/screen-navigation.md.txt).
- [`AppManager`](https://developer.android.com/reference/androidx/car/app/AppManager.md.txt), to get general app-related functionality, such as accessing the `Surface` object for [drawing maps](https://developer.android.com/training/cars/apps/library/draw-maps.md.txt).
- [`NavigationManager`](https://developer.android.com/reference/androidx/car/app/navigation/NavigationManager.md.txt), used by turn-by-turn navigation apps to communicate [navigation metadata](https://developer.android.com/training/cars/apps/navigation.md.txt#navigation-metadata) and other [navigation-related events](https://developer.android.com/training/cars/apps/navigation.md.txt#starting-ending-stopping-navigation) with the host.

To see a list of library functionality available to navigation apps,
see [Access the navigation templates](https://developer.android.com/training/cars/apps/navigation.md.txt#access-navigation-templates).

`CarContext` also offers other functionality, such as letting you load drawable
resources by using the configuration from the car screen and signaling that
your app should display its map in [dark theme](https://developer.android.com/training/cars/apps/library/draw-maps.md.txt#dark-theme).

## Start another car app

You can hand off supported tasks, such as starting turn-by-turn navigation or
placing a phone call, to another car app by calling
[`CarContext.startCarApp`](https://developer.android.com/reference/androidx/car/app/CarContext.md.txt#startCarApp(android.content.Intent)).

To start navigation to a location, create an `Intent` with
[`CarContext.ACTION_NAVIGATE`](https://developer.android.com/reference/androidx/car/app/CarContext.md.txt#ACTION_NAVIGATE()) and a `geo:` URI rather than
`Intent.ACTION_VIEW`. Supported `geo:` URI formats include the following:

- `geo:latitude,longitude` for exact coordinates.
- `geo:0,0?q=123+Main+St,+Seattle,+WA+98101` for a `+`-separated street address.
- `geo:0,0?q=a+place+name` for a place search query.

Wrap `startCarApp` in a `try`-`catch` block for [`HostException`](https://developer.android.com/reference/androidx/car/app/HostException.md.txt) in case no
compatible navigation app is available on the head unit.

> [!NOTE]
> **Note:** Don't call `startCarApp` before your `Session` reaches `Lifecycle.State.CREATED`. For details on how navigation apps receive these intents, see [Support navigation intents](https://developer.android.com/training/cars/apps/navigation.md.txt#support-navigation-intents).