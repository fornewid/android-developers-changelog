---
title: https://developer.android.com/training/cars/apps/auto
url: https://developer.android.com/training/cars/apps/auto
source: md.txt
---

> Documentation index: https://developer.android.com/training/cars/apps/llms.txt

Configure your mobile app module and manifest so that Android Auto can discover
and interact with your app's `CarAppService`.

## Declare Android Auto support

The [Android Auto host](https://developer.android.com/training/cars/apps/library/glossary-concepts.md.txt) checks whether your mobile app has declared support
for [Android Auto](https://developer.android.com/training/cars.md.txt#auto) before displaying your app in the Android Auto launcher or
routing car notification actions to it. To enable this support, include the
following entry in your mobile app module's `AndroidManifest.xml`:

```xml
<application>
    ...
    <meta-data
        android:name="com.google.android.gms.car.application"
        android:resource="@xml/automotive_app_desc"/>
    ...
</application>
```

That manifest entry refers to an XML descriptor file,
`res/xml/automotive_app_desc.xml`, that declares what Android Auto capabilities
your app supports.

Apps using the [Android for Cars App Library](https://developer.android.com/reference/androidx/car/app/package-summary.md.txt) must declare the `template`
capability in `automotive_app_desc.xml`:

```xml
<automotiveApp>
    <uses name="template" />
</automotiveApp>
```

## Share Car App Library code across platforms

If your project supports both Android Auto and Android Automotive OS, keep your
`CarAppService`, `Session`, and `Screen` classes, and
`res/xml/automotive_app_desc.xml` in a shared library module (for example,
`:common:car-app-service`), and add it as a dependency in your mobile `:app`
module's `build.gradle.kts` file:

    dependencies {
        implementation(project(":common:car-app-service"))
    }

Gradle merges the shared `<service>` declaration, permissions, and XML resources
into your mobile APK automatically, so your mobile manifest only needs the
`com.google.android.gms.car.application` `<meta-data>` tag. If your mobile app
uses Android Auto-specific APIs, you can also add a dependency on
`androidx.car.app:app-projected`.

To detect when the phone is connected to Android Auto from your mobile UI, see
[Connection API](https://developer.android.com/training/cars/apps/library/connection-api.md.txt).