---
title: https://developer.android.com/training/cars/apps/library/set-up-project
url: https://developer.android.com/training/cars/apps/library/set-up-project
source: md.txt
---

> Documentation index: https://developer.android.com/training/cars/apps/library/llms.txt

This page describes the Car App Library artifacts, how to organize a shared
multi-module project, and how to configure the manifest file for your app.

## Install the Car App Library

To add the library to your app, see the Jetpack library [release page](https://developer.android.com/jetpack/androidx/releases/car-app.md.txt#declaring_dependencies).
The library is split into four artifacts so you include only what each module
needs:

- `androidx.car.app:app`: Core library classes, templates, and APIs shared across both Android Auto and Android Automotive OS.
- `androidx.car.app:app-projected`: Optional Android Auto-specific APIs for mobile apps.
- `androidx.car.app:app-automotive`: Android Automotive OS-specific components such as `CarAppActivity`, required in your automotive module.
- `androidx.car.app:app-testing`: Auxiliary classes that you can use to validate your app's performance in a test environment. See [Review the testing library](https://developer.android.com/training/cars/apps/library/test-library.md.txt).

> [!IMPORTANT]
> **Important:** When depending on alpha and beta releases of the library, take extra caution when using newly introduced or experimental APIs. Specifically, new APIs in alpha releases and APIs that are annotated as experimental can change---and potentially break---your app when the hosts are updated. **We strongly
> recommend that you don't refer to these categories of APIs in your production
> APKs.**

## Structure a multi-module project

If your app targets both Android Auto and Android Automotive OS, we recommend
that you keep your Car App Library code in a shared Android library module
(for example, `:common:car-app-service` with `minSdk = 23`) that both your
`:app` (mobile) and `:automotive` (`minSdk = 29`) modules depend on. Keep domain
models and repositories in a separate shared module, such as `:common:data`.
![Module dependency graph showing app depending on common:car-app-service and common:data, automotive depending on common:car-app-service, and common:car-app-service depending on common:data.](https://developer.android.com/static/training/cars/images/cal-multi-module-dependencies.png) **Figure 1.** Multi-module layout for sharing Car App Library code and resources between Android Auto and Android Automotive OS.

Using Gradle manifest merging, the build system automatically combines
declarations from `:common:car-app-service` (such as your `<service>`,
permissions, and `minCarApiLevel`) into both platform APKs, while
platform-specific modules only declare their own platform metadata (such as
`com.google.android.gms.car.application` in `:app` and `CarAppActivity` in
`:automotive`).

## Configure your app's manifest files

Before you can create your car app, you must configure your app's
[manifest files](https://developer.android.com/guide/topics/manifest/manifest-intro.md.txt).

### Declare your CarAppService

The host connects to your app through your [`CarAppService`](https://developer.android.com/reference/androidx/car/app/CarAppService.md.txt) implementation.
You declare this service in your manifest to let the host discover and connect
to your app.

You must also declare your app's category in the [`<category>`](https://developer.android.com/guide/topics/manifest/category-element.md.txt) element of
your app's intent filter. See the list of [supported app categories](https://developer.android.com/training/cars/apps/library/set-up-project.md.txt#supported-app-categories) for the
values allowed for this element.

The following code snippet shows how to declare a car app service for a point of
interest app in your manifest:

```xml
<application>
    ...
   <service
       ...
        android:name=".MyCarAppService"
        android:exported="true">
      <intent-filter>
        <action android:name="androidx.car.app.CarAppService"/>
        <category android:name="androidx.car.app.category.POI"/>
      </intent-filter>
    </service>

    ...
</application>
```

> [!CAUTION]
> **Caution:** You might see a lint warning because the service is exported, but doesn't require a [permission](https://developer.android.com/guide/topics/manifest/service-element.md.txt#prmsn). It's generally safe to ignore this warning because you must override the [`createHostValidator`](https://developer.android.com/reference/androidx/car/app/CarAppService.md.txt#createHostValidator()) method, which gives you more granular control over which host apps can connect to your app.

### Supported app categories

When you declare your `CarAppService` as described in
[Declare your CarAppService](https://developer.android.com/training/cars/apps/library/set-up-project.md.txt#declare-carappservice), you must also declare your app's category by
adding one or more of these values in the intent filter.

- `androidx.car.app.category.NAVIGATION`: Provides turn-by-turn navigation
  instructions. See [Build navigation apps for cars](https://developer.android.com/training/cars/apps/navigation.md.txt).

- `androidx.car.app.category.POI`: Provides functionality relevant
  to finding points of interest such as parking spots, charging stations, and
  gas stations. See [Build point of interest apps for cars](https://developer.android.com/training/cars/apps/poi.md.txt).

- `androidx.car.app.category.IOT`: Enables users to take relevant actions on
  connected devices from within the car. See
  [Build internet of things apps for cars](https://developer.android.com/training/cars/apps/iot.md.txt).

- `androidx.car.app.category.WEATHER`: Lets users see relevant weather
  information related to their current location or along their route.
  See [Build weather apps for cars](https://developer.android.com/training/cars/apps/weather.md.txt).

- `androidx.car.app.category.MEDIA`: Lets users browse and play music, radio,
  audiobooks, and other audio content in the car. See
  [Build templated media apps for cars](https://developer.android.com/training/cars/apps/media.md.txt).

- `androidx.car.app.category.MESSAGING`: Lets users communicate
  with short-form text messages. See
  [Build templated messaging experiences for Android Auto](https://developer.android.com/training/cars/communication/templated-messaging.md.txt).

- `androidx.car.app.category.CALLING`: Lets users communicate
  with voice calling. See
  [Build calling experiences for Android Auto](https://developer.android.com/training/cars/communication/calling.md.txt).

> [!IMPORTANT]
> **Important:** The categories listed here are those that are built using the Car App Library. For a complete list of app categories supported in cars, see the [Android for Cars Overview](https://developer.android.com/training/cars.md.txt#supported-app-categories).

For detailed descriptions of each category and the criteria required to qualify
for a category, see [Android app quality for cars](https://developer.android.com/docs/quality-guidelines/car-app-quality.md.txt).

> [!NOTE]
> **Note:** The car app category isn't tied to the [category you choose for listing your app in Google Play](https://support.google.com/googleplay/android-developer/answer/9859673), which is used to help users discover the most relevant apps in the Google Play Store.

### Specify the app name and icon

To represent your app in the system UI, you must specify an app name and an
icon for the host. Use the [`label`](https://developer.android.com/guide/topics/manifest/service-element.md.txt#label) and [`icon`](https://developer.android.com/guide/topics/manifest/service-element.md.txt#icon) attributes of your
[`CarAppService`](https://developer.android.com/reference/androidx/car/app/CarAppService.md.txt) to specify the app name and icon used by the host to
represent your app:

```xml
...
<service
   android:name=".MyCarAppService"
   android:exported="true"
   android:label="@string/my_app_name"
   android:icon="@drawable/my_app_icon">
   ...
</service>
...
```

If you don't declare a label or icon in the [`<service>`](https://developer.android.com/guide/topics/manifest/service-element.md.txt) element, the host
falls back to values specified by the [`<application>`](https://developer.android.com/guide/topics/manifest/application-element.md.txt) element.

### Set a custom theme

To set a custom theme for your car app:

1. Add a [`<meta-data>`](https://developer.android.com/guide/topics/manifest/meta-data-element.md.txt) element in your manifest file:

   ```xml
   <meta-data
       android:name="androidx.car.app.theme"
       android:resource="@style/MyCarAppTheme" />
   ```
2. Declare your [style resource](https://developer.android.com/guide/topics/resources/style-resource.md.txt) to set the attributes for your custom car
   app theme:

   ```xml
   <resources>
     <style name="MyCarAppTheme">
       <item name="carColorPrimary">@color/my_primary_car_color</item>
       <item name="carColorPrimaryDark">@color/my_primary_dark_car_color</item>
       <item name="carColorSecondary">@color/my_secondary_car_color</item>
       <item name="carColorSecondaryDark">@color/my_secondary_dark_car_color</item>
       <item name="carPermissionActivityLayout">@layout/my_custom_background</item>
     </style>
   </resources>
   ```

Starting in Car App API version 1.9 and higher, Android Auto and Android
Automotive OS hosts can apply dynamic, OEM-provided styling to your app's
templates by default. To preserve your custom theme attributes, override
[`getCarAppThemeSource()`](https://developer.android.com/reference/androidx/car/app/CarAppService.md.txt#getCarAppThemeSource()) in your `CarAppService` to return
`THEME_SOURCE_APP`. For more information on theming options, accent colors,
and component styling, see [Customize your app](https://developer.android.com/training/cars/apps/library/customization.md.txt),
[Opt in to app theming](https://developer.android.com/training/cars/apps/library/customization.md.txt#opt-in), and [Color customization](https://developer.android.com/training/cars/apps/library/customization.md.txt#color-customization).

### Car App API level

The Car App Library defines its own API levels, independent of the Android OS
API level, to represent the contract between your app and the template host on a
vehicle. Because hosts update independently of your app, your manifest must
declare the minimum Car App API level your app requires to run:

```xml
<manifest ...>
    <application ...>
        <meta-data
            android:name="androidx.car.app.minCarApiLevel"
            android:value="7"/>
    </application>
</manifest>
```

> [!IMPORTANT]
> **Important:** If you omit `androidx.car.app.minCarApiLevel` from your manifest, the Car App Library throws an `IllegalArgumentException` when the host binds to your `CarAppService`. Set the value to the highest `@RequiresCarApi` level your app depends on unconditionally. For example, set the value to `7` when using `MapWithContentTemplate` or `Header` setters on `ListTemplate.Builder` and `PaneTemplate.Builder`.

To take advantage of newer features only when the connected host supports them
while still supporting older hosts, keep `minCarApiLevel` at your minimum
baseline and check [`carContext.carAppApiLevel`](https://developer.android.com/reference/androidx/car/app/CarContext.md.txt#getCarAppApiLevel()) at runtime before calling
higher-level APIs.

For details about maintaining backward compatibility and declaring
the minimum API level required to use a feature, see the documentation for the
[`RequiresCarApi`](https://developer.android.com/reference/androidx/car/app/annotations/RequiresCarApi.md.txt) annotation. For a definition of which API
level is required to use a certain feature of the Car App Library, check the
reference documentation for
[`CarAppApiLevels`](https://developer.android.com/reference/androidx/car/app/versioning/CarAppApiLevels.md.txt).