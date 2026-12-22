---
title: https://developer.android.com/training/cars/apps/poi
url: https://developer.android.com/training/cars/apps/poi
source: md.txt
---

> Documentation index: https://developer.android.com/training/cars/apps/llms.txt

This guide details the different features of the Car App Library
that you can use to implement the functionality of your point of interest (POI)
app.

## Declare category support in your manifest

Your app needs to declare the `androidx.car.app.category.POI`
[car app category](https://developer.android.com/training/cars/apps/library/set-up-project.md.txt#supported-app-categories)
in the intent filter of its
[`CarAppService`](https://developer.android.com/reference/androidx/car/app/CarAppService.md.txt).

> [!IMPORTANT]
> **Important:** Beginning with Car App Library version 1.3, the `androidx.car.app.category.PARKING` and `androidx.car.app.category.CHARGING` [car app categories](https://developer.android.com/training/cars/apps/library/set-up-project.md.txt#supported-app-categories) are deprecated. Use the `androidx.car.app.category.POI` category instead.

The following example shows how to declare the app category:

```xml
<application>
    ...
   <service
       ...
        android:name=".MyCarAppService"
        android:exported="true">
      <intent-filter>
        <action android:name="androidx.car.app.CarAppService" />
        <category android:name="androidx.car.app.category.POI"/>
      </intent-filter>
    </service>
    ...
</application>
```

## Access the map templates

POI apps can use either the [`MapWithContentTemplate`](https://developer.android.com/reference/androidx/car/app/navigation/model/MapWithContentTemplate.md.txt) or the
[`PlaceListMapTemplate`](https://developer.android.com/reference/androidx/car/app/model/PlaceListMapTemplate.md.txt).

To access either template, your app needs to declare the
`androidx.car.app.MAP_TEMPLATES` permission in its `AndroidManifest.xml` file:

```xml
<manifest ...>
  ...
  <uses-permission android:name="androidx.car.app.MAP_TEMPLATES"/>
  ...
</manifest>
```

## Build with PlaceListMapTemplate

The `PlaceListMapTemplate` is specifically designed for showing a list of the
POIs alongside a map that is rendered by the host.

The `PlaceListMapTemplate` is available for use only by apps declaring the
`androidx.car.app.category.POI` category or the deprecated
`androidx.car.app.category.PARKING` or `androidx.car.app.category.CHARGING`
categories. For navigation apps, see
[Access the navigation templates](https://developer.android.com/training/cars/apps/navigation.md.txt#access-navigation-templates).

### Refresh content shown in the map

You can provide drivers a way to refresh content by tapping a button while
browsing lists of places built with
[`PlaceListMapTemplate`](https://developer.android.com/reference/androidx/car/app/model/PlaceListMapTemplate.md.txt).
Implement the
[`OnContentRefreshListener`](https://developer.android.com/reference/androidx/car/app/model/OnContentRefreshListener.md.txt)
interface's [`onContentRefreshRequested`](https://developer.android.com/reference/androidx/car/app/model/OnContentRefreshListener.md.txt#onContentRefreshRequested())
method, and use
[`PlaceListMapTemplate.Builder.setOnContentRefreshListener`](https://developer.android.com/reference/kotlin/androidx/car/app/model/PlaceListMapTemplate.Builder.md.txt#setoncontentrefreshlistener)
to set the listener on the template to enable list refresh.

The following snippet shows how to set the listener on the template:


```kotlin
return PlaceListMapTemplate.Builder()
    // ...
    .setOnContentRefreshListener {
        // Execute any desired logic
        // ...
        // Then call invalidate() so onGetTemplate() is called again
        invalidate()
    }
    .build()
```

<br />

The refresh button is only shown in the header of the
`PlaceListMapTemplate` if the listener has a value.

When the user clicks the refresh button, the `onContentRefreshRequested`
method of your `OnContentRefreshListener` implementation is called. Within
`onContentRefreshRequested`, call the
[`Screen.invalidate`](https://developer.android.com/reference/androidx/car/app/Screen.md.txt#invalidate())
method. The host then calls back into your app's
[`Screen.onGetTemplate`](https://developer.android.com/reference/androidx/car/app/Screen.md.txt#onGetTemplate())
method to retrieve the template with the refreshed content. See [Refresh the
contents of a template](https://developer.android.com/training/cars/apps/library/refresh-template) for more information about
refreshing templates. As long as the next template returned by `onGetTemplate`
is of the same type, it is counted as a refresh and does not count toward the
template quota.

## Build with MapWithContentTemplate

The `MapWithContentTemplate` is designed to give you more flexibility in the
content you display in the template. It can be used to display lists, grids,
messages, and other types of content alongside a map that is rendered by your
app. You can use the [Maps SDK for Android](https://developers.google.com/maps/documentation/android-sdk/overview) to render maps in
`MapWithContentTemplate` on Android Auto and on Android Automotive OS cars with
Google built-in. For more information about using this template, see
[Draw maps](https://developer.android.com/training/cars/apps/library/draw-maps.md.txt).

> [!NOTE]
> **Note:** Unlike `PlaceListMapTemplate`, `MapWithContentTemplate` doesn't draw map pins from `Place` metadata attached to each row. `MapWithContentTemplate` uses your own app-rendered map surface, and you must draw markers directly on your map renderer.

## Integrate with Gemini or Google Assistant using App Actions

> [!WARNING]
> **App Actions are deprecated.** No new integrations are accepted. To connect your app with AI agents and assistants, build cross-platform cloud integrations using the [Connected Apps Platform](https://developers.google.com/connected-apps), or build on-device Android integrations using [Jetpack AppFunctions](https://developer.android.com/ai/appfunctions.md.txt) (Android MCP).

Voice-enable your POI app using Gemini or Google Assistant to let users search
for points of interest by asking things like, *"Hey Google, find nearby charging
stations on ExampleApp"* . For detailed instructions, see
[App Actions for Cars](https://developer.android.com/develop/devices/assistant/cars.md.txt).

*** ** * ** ***