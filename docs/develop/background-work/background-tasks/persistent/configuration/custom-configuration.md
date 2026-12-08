---
title: https://developer.android.com/develop/background-work/background-tasks/persistent/configuration/custom-configuration
url: https://developer.android.com/develop/background-work/background-tasks/persistent/configuration/custom-configuration
source: md.txt
---

> Documentation index: https://developer.android.com/develop/background-work/background-tasks/persistent/llms.txt

By default, WorkManager configures itself automatically when your app starts,
using reasonable options that are suitable for most apps. If you require more
control of how WorkManager manages and schedules work, you can customize the
WorkManager configuration by initializing WorkManager yourself.

## On-Demand Initialization

On-demand initialization lets you create WorkManager only when that component is
needed, instead of every time the app starts up. Doing so moves WorkManager off
your critical startup path, improving app startup performance. To use on-demand
initialization:

### Remove the default initializer

To provide your own configuration, you must first remove the default
initializer. To do so, update [`AndroidManifest.xml`](https://developer.android.com/guide/topics/manifest/manifest-intro.md.txt) using the merge rule
`tools:node="remove"`.

Since WorkManager 2.6, [App Startup](https://developer.android.com/topic/libraries/app-startup.md.txt) is used internally within WorkManager.
To provide a custom initializer you need to remove the `androidx.startup` node.

If you don't use App Startup in your app, you can remove it completely.

```xml
 <!-- If you want to disable android.startup completely. -->
 <provider
    android:name="androidx.startup.InitializationProvider"
    android:authorities="${applicationId}.androidx-startup"
    tools:node="remove">
 </provider>
```

Otherwise, remove only the `WorkManagerInitializer` node.

```xml
 <provider
    android:name="androidx.startup.InitializationProvider"
    android:authorities="${applicationId}.androidx-startup"
    android:exported="false"
    tools:node="merge">
    <!-- If you are using androidx.startup to initialize other components -->
    <meta-data
        android:name="androidx.work.WorkManagerInitializer"
        android:value="androidx.startup"
        tools:node="remove" />
 </provider>
```

While using a version of WorkManager older than 2.6, remove
`workmanager-init` instead:

```xml
<provider
    android:name="androidx.work.impl.WorkManagerInitializer"
    android:authorities="${applicationId}.workmanager-init"
    tools:node="remove" />
```

To learn more about using merge rules in your manifest, see the documentation on
[merging multiple manifest files](https://developer.android.com/build/manage-manifests.md.txt#merge-manifests).

### Implement Configuration.Provider

Have your `Application` class implement the [`Configuration.Provider`](https://developer.android.com/reference/androidx/work/Configuration.Provider.md.txt)
interface, and provide your own implementation of
[`Configuration.Provider.getWorkManagerConfiguration`](https://developer.android.com/reference/androidx/work/Configuration.Provider.md.txt#getWorkManagerConfiguration()). When you need to use
WorkManager, make sure to call the method
[`WorkManager.getInstance(Context)`](https://developer.android.com/reference/androidx/work/WorkManager.md.txt#getInstance(android.content.Context)). WorkManager calls your app's custom
`getWorkManagerConfiguration` method to discover its `Configuration`. You don't
need to call `WorkManager.initialize` yourself.

> [!WARNING]
> **The no-parameter [`WorkManager.getInstance()`](https://developer.android.com/reference/androidx/work/WorkManager.md.txt#getInstance()) method is deprecated in WorkManager 2.1.0.** Use [`WorkManager.getInstance(Context)`](https://developer.android.com/reference/androidx/work/WorkManager.md.txt#getInstance(android.content.Context)) instead. Do this even if you're not customizing WorkManager. If you call `WorkManager.getInstance()` before WorkManager has been initialized, the method throws an exception.

Here's an example of a custom `getWorkManagerConfiguration()` implementation:

```kotlin
class MyApplication() : Application(), Configuration.Provider {
     override fun getWorkManagerConfiguration() =
           Configuration.Builder()
                .setMinimumLoggingLevel(android.util.Log.INFO)
                .build()
}
```

> [!NOTE]
> **Note:** You must [remove the default initializer](https://developer.android.com/develop/background-work/background-tasks/persistent/configuration/custom-configuration.md.txt#remove-default) for a custom `getWorkManagerConfiguration()` implementation to take effect.

## Custom initialization before WorkManager 2.1.0

For versions of WorkManager before version 2.1.0, there are two initialization
options. In most cases, the [default initialization](https://developer.android.com/develop/background-work/background-tasks/persistent/configuration/custom-configuration.md.txt#default) is all you need. For
more precise control of WorkManager, you can
[specify your own configuration](https://developer.android.com/develop/background-work/background-tasks/persistent/configuration/custom-configuration.md.txt#custom).

### Default initialization

WorkManager uses a custom `ContentProvider` to initialize itself when your app
starts. This code lives in the internal class
`androidx.work.impl.WorkManagerInitializer` and uses the default
[`Configuration`](https://developer.android.com/reference/androidx/work/Configuration.md.txt). The default initializer is automatically used unless you
[explicitly disable it](https://developer.android.com/develop/background-work/background-tasks/persistent/configuration/custom-configuration.md.txt#remove-default). The default initializer is suitable for most apps.

### Custom initialization

If you want to control the initialization process, you must [disable the default
initializer](https://developer.android.com/develop/background-work/background-tasks/persistent/configuration/custom-configuration#remove-default), and then define your own custom configuration.

Once the default initializer is removed, you can manually initialize
WorkManager:


```kotlin
// provide custom configuration.
val myConfig = Configuration.Builder()
    .setMinimumLoggingLevel(android.util.Log.INFO)
    .build()

// initialize WorkManager.
WorkManager.initialize(this, myConfig)
```

<br />

Make sure the initialization of the [`WorkManager`](https://developer.android.com/reference/androidx/work/WorkManager.md.txt) singleton runs either in
[`Application.onCreate()`](https://developer.android.com/reference/android/app/Application.md.txt#onCreate()) or in a [`ContentProvider.onCreate()`](https://developer.android.com/reference/android/content/ContentProvider.md.txt#onCreate()).

For the complete list of customizations available, see the
[`Configuration.Builder()`](https://developer.android.com/reference/androidx/work/Configuration.Builder.md.txt) reference documentation.