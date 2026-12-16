---
title: https://developer.android.com/training/cars/apps/weather
url: https://developer.android.com/training/cars/apps/weather
source: md.txt
---

> Documentation index: https://developer.android.com/training/cars/apps/llms.txt

Weather apps let users see relevant weather information related to their current
location or along their route. Weather apps can also provide navigation
capabilities -- see [Build navigation apps for cars](https://developer.android.com/training/cars/apps/navigation.md.txt) for more details on
building navigation apps.

> [!NOTE]
> **Design guidelines:** Refer to [Weather apps](https://developers.google.com/cars/design/create-apps/app-types/weather) for UX guidance specific to weather apps.

## Declare the weather category in your manifest

Your app must declare the `androidx.car.app.category.WEATHER`
[car app category](https://developer.android.com/training/cars/apps/library/set-up-project.md.txt#supported-app-categories) in the intent filter of its [`CarAppService`](https://developer.android.com/reference/androidx/car/app/CarAppService.md.txt).

```xml
<application>
    ...
   <service
       ...
        android:name=".MyCarAppService"
        android:exported="true">
      <intent-filter>
        <action android:name="androidx.car.app.CarAppService" />
        <category android:name="androidx.car.app.category.WEATHER"/>
      </intent-filter>
    </service>
    ...
</application>
```

### Declare navigation support

If your app can also be used for navigation, it must also follow the
guidance found at [Declare navigation support in your manifest](https://developer.android.com/training/cars/apps/navigation.md.txt#declare-navigation-support) when
declaring its category. The intent filter used to declare your app's category
should include both categories:

```xml
<application>
    ...
   <service
       ...
        android:name=".MyCarAppService"
        android:exported="true">
      <intent-filter>
        <action android:name="androidx.car.app.CarAppService" />
        <category android:name="androidx.car.app.category.WEATHER"/>
        <category android:name="androidx.car.app.category.NAVIGATION"/>
      </intent-filter>
    </service>
    ...
</application>
```

## Implement your app's functionality

To implement your app, refer to [Using the Android for Cars App Library](https://developer.android.com/training/cars/apps/library.md.txt) on
how Car App Library apps are built. Also, be sure to familiarize yourself with
the [Car app quality guidelines for weather apps](https://developer.android.com/docs/quality-guidelines/car-app-quality.md.txt?category=weather#app-categories), as your app will be
reviewed against these guidelines.

### Draw maps

Weather apps can access the [`MapWithContentTemplate`](https://developer.android.com/reference/androidx/car/app/navigation/model/MapWithContentTemplate.md.txt), which can be used to
display lists and other types of content alongside a map that is rendered by
your app. You can use the [Maps SDK for Android](https://developers.google.com/maps/documentation/android-sdk/overview) to render
maps in `MapWithContentTemplate` on Android Auto and on Android Automotive OS
cars with Google built-in. For more information about using this template and
rendering maps with the Maps SDK for Android, see [Draw maps](https://developer.android.com/training/cars/apps/library/draw-maps.md.txt).

> [!IMPORTANT]
> **Important:** Keep the [Weather Functionality](https://developer.android.com/docs/quality-guidelines/car-app-quality.md.txt?category=weather#weather-functionality) quality guidelines in mind when determining what to render on a map.

To access the template, your app needs to declare either the
`androidx.car.app.MAP_TEMPLATES` or `androidx.car.app.NAVIGATION_TEMPLATES`
permission in its `AndroidManifest.xml` file:

```xml
<manifest ...>
  ...
  <!-- Use the MAP_TEMPLATES permission if your app doesn't provide navigation functionality -->
  <uses-permission android:name="androidx.car.app.MAP_TEMPLATES"/>

  <!-- Use the NAVIGATION_TEMPLATES permission if your app provides navigation functionality -->
  <uses-permission android:name="androidx.car.app.NAVIGATION_TEMPLATES"/>
  ...
</manifest>
```

> [!CAUTION]
> **Caution:** Don't include both the `androidx.car.app.MAP_TEMPLATES` and the `androidx.car.app.NAVIGATION_TEMPLATES` permissions in your manifest, or your app will be rejected during review.