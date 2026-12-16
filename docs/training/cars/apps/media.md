---
title: https://developer.android.com/training/cars/apps/media
url: https://developer.android.com/training/cars/apps/media
source: md.txt
---

> Documentation index: https://developer.android.com/training/cars/apps/llms.txt

Templated media apps are in beta At this time, anyone can publish templated media apps to internal testing and closed testing tracks on the Google Play Store. Publishing to open tracks and production tracks will be permitted at a later date. [Nominate yourself to be an early access partner →](https://goo.gle/Media-Comms-EAP) ![](https://developer.android.com/static/images/picto-icons/test-tube-2.svg)

Media apps using the Car App Library templates can customize their media
browsing and playback experience while ensuring the experience is
optimized for car screens and minimizes distractions while driving.

> [!NOTE]
> **Design guidelines:** Refer to [Media Apps](https://developer.android.com/design/ui/cars/guides/app-types/media-apps.md.txt) for UX guidance specific to media apps.

This guide assumes that you already have a media app that plays audio on a phone
and that your media app conforms to the [Android media app architecture](https://developer.android.com/media/legacy.md.txt). The
Car App Library gives you the ability to replace the in-app experience with
templates instead of those built using the [Build media apps for cars](https://developer.android.com/training/cars/media.md.txt)
`MediaBrowser` data structure. You still must provide a `MediaSession`
for playback controls, and a `MediaBrowserService` or `MediaLibraryService`,
which is used for recommendations and other smart experiences.
Park-to-drive experiences are now available in beta Templated media apps are now eligible to add a park-to-drive experience on Android Automotive OS. This allows your app to add adaptive native activities while parked and seamlessly transition to the templated media playback experience when the car is driving. [Express interest in publishing with a park-to-drive experience →](https://goo.gle/4dY9l7w) ![](https://developer.android.com/static/images/picto-icons/test-tube-2.svg)

## Configure your app's manifest

In addition to the steps described in
[Using the Android for Cars App Library](https://developer.android.com/training/cars/apps/library/set-up-project.md.txt#configure-manifest), the following are
required of templated media apps:

### Declare category support in your manifest

Your app needs to declare the `androidx.car.app.category.MEDIA`
[car app category](https://developer.android.com/training/cars/apps/library/set-up-project.md.txt#supported-app-categories) in the intent
filter of its [`CarAppService`](https://developer.android.com/reference/androidx/car/app/CarAppService.md.txt).

```xml
<application>
    ...
   <service
       ...
        android:name=".MyCarAppService"
        android:exported="true">
      <intent-filter>
        <action android:name="androidx.car.app.CarAppService" />
        <category android:name="androidx.car.app.category.MEDIA"/>
      </intent-filter>
    </service>
    ...
<application>
```

To get access to the [`MediaPlaybackTemplate`](https://developer.android.com/reference/kotlin/androidx/car/app/media/model/MediaPlaybackTemplate.md.txt), your app also
needs to declare the `androidx.car.app.MEDIA_TEMPLATES` permission in its
manifest file:

```xml
<manifest ...>
  ...
  <uses-permission android:name="androidx.car.app.MEDIA_TEMPLATES"/>
  ...
</manifest>
```

### Set the minimum car app API level

Media apps using the `MediaPlaybackTemplate` are only supported in CAL API 8 and
higher, be sure your minimum [`Car App API level`](https://developer.android.com/training/cars/apps/library/set-up-project.md.txt#api-level) is set to 8.

```xml
<application ...>
  ...
  <meta-data
    android:name="androidx.car.app.minCarApiLevel"
    android:value="8"/>
  ...
</application>
```

### Provide an attribution icon

Be sure to add an [attribution icon](https://developer.android.com/training/cars/media/configure-manifest.md.txt#attribution-icon) for media apps built using the Car
App Library.

## Declare Android Auto support

Ensure the following is included in your app's manifest:

```xml
<application>
  ...
  <meta-data android:name="com.google.android.gms.car.application"
      android:resource="@xml/automotive_app_desc"/>
  ...
</application>
```

Then, add the *template* declaration to `automotive_app_desc.xml` in your xml
resources. It should look as follows:

```xml
<automotiveApp xmlns:android="http://schemas.android.com/apk/res/android">
 <uses name="media"/>
 <uses name="template"/>
</automotiveApp>
```

## Declare Android Automotive OS support

There are two different ways you can distribute a Car App Library enabled media
app on Android Automotive OS: as a single APK or as two separate APKs. If you
distribute a single APK, it will support vehicles that are enabled for Android
Automotive OS with the Car App Library host and fall back to a
`MediaBrowserService` or `MediaLibraryService` application if not, even for
older Android versions (Android 10 - Android 13). If you choose to distribute
two separate APKs, you can update the new additions to the Car App Library
version without fear of impacting the `MediaBrowserService` or
`MediaLibraryService` version of your app.

> [!NOTE]
> **Note:** All Android Automotive OS vehicles using Android 17 or higher will fully support the Car App Library.

### Distributing a single APK

When distributing a single APK for the Car App Library and `MediaBrowserService`
or `MediaLibraryService` versions of your app, it's crucial to set the
`android.software.car.templates_host.media` to `android:required="false"`.

```xml
<uses-feature android:name="android.software.car.templates_host.media" android:required="false"/>
```

Next, follow the [Car App Library guidelines for AAOS](https://developer.android.com/training/cars/apps/automotive-os.md.txt#car-app-activity) and
introduce a launchable `CarAppActivity` (or trampoline activity). You must set
the activity to android:enabled="false" in the manifest. Next, add a metadata
tag to the `MediaBrowserService` declaration indicating the `CarAppActivity`
component as the replacement. See the following example manifest:

> [!NOTE]
> **Note:** The trampoline activity (LaunchableTrampoline) launches the `androidx.car.app.activity.CarAppActivity` and finishes. This allows the `MediaLibraryService` implementation to still use the Car App Library for Settings or Sign-in screens while not using Car App Library for the full media experience.

```xml
<service android:name=".media.MyMediaService"
    android:exported="true"
    android:label="@string/app_name">
    <intent-filter>
        <action android:name="androidx.media3.session.MediaLibraryService"/>
    </intent-filter>

    <!-- Link to Car App Library Activity -->
    <meta-data
        android:name="androidx.car.app.media.CalMediaActivityComponent"
        android:value="com.example.mediaapp.LaunchableTrampoline"/>
</service>

<activity
    android:name=".LaunchableTrampoline"
    android:exported="true"
    android:theme="@android:style/Theme.DeviceDefault.NoActionBar"
    android:launchMode="singleTask"
    android:label="@string/app_name_cal"
    android:enabled="false"> <!-- Set to false -->

    <meta-data android:name="distractionOptimized" android:value="true" />

    <intent-filter>
        <action android:name="android.intent.action.MAIN"/>
        <action android:name="androidx.car.app.media.action.SHOW_MEDIA_PLAYBACK"/>
        <category android:name="android.intent.category.LAUNCHER"/>
    </intent-filter>
</activity>
```

#### Play distribution

Your APK with the Car App Library and `MediaBrowserService`
or `MediaLibraryService` should be enabled with a higher version code and
minSdk targeting Android 14 (34).

### Distributing with two APKs

To distribute two separate APKs, one using the Car App Library and another using
`MediaBrowserService` or `MediaLibraryService`, follow these steps to ensure the
correct vehicle capabilities are targeted correctly.

When creating a separate APK for the Car App Library version of your app,
you must set the `android.software.car.templates_host.media` to
`android:required=true`. This ensures the app is distributed only on Android
Automotive OS builds certified with support for the Car App Library host.

```xml
<uses-feature android:name="android.software.car.templates_host.media" android:required="true"/>
```

Aside from using `android.software.car.templates_host.media` and setting it to
`android:required=true`, follow these steps to
[enable Android Automotive OS](https://developer.android.com/training/cars/apps/automotive-os.md.txt) for your launchable Car App Library
activity.

#### Play Distribution

The APK that uses the Car App Library, should be distributed in
the Automotive OS dedicated track.

> [!IMPORTANT]
> **Important:** Ensure the Car App Library APK always has a higher version code than the `MediaBrowserService` or `MediaLibraryService` APK.

## Support voice actions

Voice-enable your app to allow users to complete common actions hands-free.
See [support voice actions for media](https://developer.android.com/training/cars/media/voice-actions.md.txt) for more detailed implementation
instructions. With a templated media app if you receive a voice command, you
don't need to update your `MediaBrowserService` or `MediaLibraryService` with
search results. Instead, consider adding an action in your media playback
template to allow the user to find more content based on that play or search
query. Supporting voice commands is required to meet the [`VC-1`](https://developer.android.com/docs/quality-guidelines/car-app-quality.md.txt#car-optimized-tier) quality
guideline.

## Create your Playback Template

The [`MediaPlaybackTemplate`](https://developer.android.com/reference/kotlin/androidx/car/app/media/model/MediaPlaybackTemplate.md.txt) displays media playback
information in your Car App Library media app. This template allows setting a
header with a title and customizable actions while the media information and
playback controls are populated by the host based off of the state of your app's
`MediaSession`.

![A music player shows Sounds of Spring by Summer Fielding with an
square portrait of a woman playing guitar.](https://developer.android.com/static/training/cars/images/now-playing.png)

**Figure 1:**
`MediaPlaybackTemplate` with a header action to open the queue
along the top.

<br />

This code example shows how to build an example playback template that sets a
header action which allows the user to navigate to a screen with the queue
of songs.


```kotlin
val playbackTemplate = MediaPlaybackTemplate.Builder()
    .setHeader(
        Header.Builder()
            .setStartHeaderAction(Action.BACK)
            .addEndHeaderAction(
                Action.Builder()
                    .setTitle(model.context.getString(R.string.queue_button_title))
                    .setIcon(
                        CarIcon.Builder(
                            IconCompat.createWithResource(
                                model.context,
                                R.drawable.gs_queue_music_vd_theme_24,
                            )
                        )
                            .build()
                    )
                    .setOnClickListener(showQueueScreen())
                    .build()
            )
            .setTitle(model.context.getString(R.string.media_playback_view_title))
            .build()
    )
    .build()
```

<br />

In Car App Library 1.9 and higher, you can also customize the accent color of
playback controls and the progress bar's stroke cap on `MediaPlaybackTemplate`
using [`MediaPlaybackStyle`](https://developer.android.com/training/cars/apps/library/customization.md.txt#progress-and-media-styling).

When you use [`MediaPlaybackTemplate`](https://developer.android.com/reference/kotlin/androidx/car/app/media/model/MediaPlaybackTemplate.md.txt), register a
`MediaSession` token using the [`MediaPlaybackManager`](https://developer.android.com/reference/androidx/car/app/media/MediaPlaybackManager.md.txt) in your
`CarAppService`. Failing to do so causes an error to be displayed when a
`MediaPlaybackTemplate` is sent to the host.


```kotlin
override fun onCreateSession(sessionInfo: SessionInfo): Session {
    return object : Session() {
        // ...

        init {
            lifecycle.addObserver(
                LifecycleEventObserver { _, event ->
                    if (event == ON_CREATE) {
                        val token = getMediaSessionToken() // MediaSessionCompat.Token
                        (carContext.getCarService(CarContext.MEDIA_PLAYBACK_SERVICE) as MediaPlaybackManager)
                            .registerMediaPlaybackToken(token)
                    }
                }
            )
        }
    }
}
```

<br />

`.registerMediaPlaybackToken` is necessary for exposing media playback
information and controls to Android Auto. This is also important for the host to
create media specific notifications.

For apps using the Media3 library, which use a `PlatformToken` rather than a
standard `MediaSessionCompat.Token`, you will need to implement a custom
`SessionCommand` in your `MediaLibrarySession.Callback` that returns the
session's underlying platform token: `session.platformToken`. In your
`CarAppService` send this custom command to the session. Once you receive the
platform token, convert it using
`MediaSessionCompat.Token.fromToken(platformToken)` and pass this compat token
to the Car App Library in `.registerMediaPlaybackToken()`.

## Organize media using templates

To organize media for browsing such as songs or albums, we recommend using the
[`SectionedItemTemplate`](https://developer.android.com/reference/androidx/car/app/model/SectionedItemTemplate.md.txt),
which lets you use the [`GridSection`](https://developer.android.com/reference/androidx/car/app/model/GridSection.md.txt) and
[`RowSection`](https://developer.android.com/reference/androidx/car/app/model/RowSection.md.txt) together to create layouts that mix lists of images
and text items.

> [!CAUTION]
> **Caution:** The screen stack can have a maximum depth of five screens. See [Template restrictions](https://developer.android.com/training/cars/apps/library/template-restrictions.md.txt).

![A music app interface displays recently played songs and albums,
including two vertical rows and three horizontal album art portraits.](https://developer.android.com/static/training/cars/images/sectioned-item.png)

**Figure 2:** A
`SectionedItemTemplate` containing a `RowSection`
followed by a `GridSection`

<br />

### Using SectionedItemTemplate inside a TabTemplate

One convenient way to categorize media within your app, is using the
[`SectionedItemTemplate`](https://developer.android.com/reference/androidx/car/app/model/SectionedItemTemplate.md.txt) inside a
[`TabTemplate`](https://developer.android.com/reference/androidx/car/app/model/TabTemplate.md.txt).


```kotlin
val template = SectionedItemTemplate.Builder()
    // ...
    .build()
val tabTemplate = TabTemplate.Builder(tabCallback)
    .setTabContents(TabContents.Builder(template).build())
    .setHeaderAction(Action.APP_ICON)
    // ...
    .build()
```

<br />

### Car app library 1.9 components and features

[Car App Library API Version 1.9](https://developer.android.com/jetpack/androidx/releases/car-app.md.txt) introduces customized
components for unique browsing capabilities, such as [Chips](https://developer.android.com/reference/kotlin/androidx/car/app/model/Chip.md.txt),
[Progress Bars](https://developer.android.com/reference/kotlin/androidx/car/app/model/CarProgressBar.md.txt), [Condensed Items](https://developer.android.com/reference/kotlin/androidx/car/app/model/CondensedItem.md.txt),
[Interactive and Expanded Header](https://developer.android.com/reference/kotlin/androidx/car/app/model/Header.md.txt),
[Spotlight Sections](https://developer.android.com/reference/kotlin/androidx/car/app/model/SpotlightSection.md.txt), and [Banners](https://developer.android.com/reference/kotlin/androidx/car/app/model/Banner.md.txt).

To learn how to style these components, including configuring
[`TabStyle`](https://developer.android.com/training/cars/apps/library/customization.md.txt#tab-styling), [`MediaPlaybackStyle`](https://developer.android.com/training/cars/apps/library/customization.md.txt#progress-and-media-styling),
[`BannerStyle`](https://developer.android.com/training/cars/apps/library/customization.md.txt#banners), and [`ChipStyle`](https://developer.android.com/training/cars/apps/library/customization.md.txt#chip-styling), see
[Customization features in Car App Library 1.9](https://developer.android.com/training/cars/apps/library/customization.md.txt#customization-1-9).

![A music app interface displays recently played songs and albums,
including two vertical rows and three horizontal album art portraits.](https://developer.android.com/static/training/cars/images/HomePage.png)

**Figure 3:** A
`SectionedItemTemplate` containing `Chips`,
`Condensed Items`, an `Interactive Header`,
`Grid Items`, and a `Miniplayer`

<br />

![A music app interface displays recently played songs and albums,
including two vertical rows and three horizontal album art portraits.](https://developer.android.com/static/training/cars/images/NewComponents.png)

**Figure 4:** Two
media browsing screens featuring the `Expanded Header`,
`Spotlight Sections`, and `Progress Bars`

<br />

For more details about how to design your media app's user interface using these
templates, see [Media apps](https://developers.google.com/cars/design/create-apps/app-types/media).

> [!NOTE]
> **Note:** To test your application with the new Car App Library 1.9 features, you must enable the **Enable CAL Beta Features** flag. To access this setting, first [enable Android Auto developer mode](https://developer.android.com/training/cars/testing.md.txt#developer-mode). Once developer mode is active, open the **Developer settings** from the overflow menu and go to the bottom to find the **Enable CAL Beta Features** toggle.

## Navigating to the playback controls

When browsing through media it is important that the user is able to quickly
navigate to the `MediaPlaybackTemplate` with minimal distraction.To meet the
[`MFT-1`](https://developer.android.com/docs/quality-guidelines/car-app-quality.md.txt#car-optimized-tier) quality requirement, your app must have a way to access
the `MediaPlaybackTemplate` from all media browsing screens.

The host automatically shows a [miniplayer](https://developer.android.com/design/ui/cars/guides/components/minimized-control-panel/minimized-control-panel.md.txt)
to get quick access to the playback controls. The intent to open the playback
controls from the miniplayer needs to be handled using the
[`SHOW_MEDIA_PLAYBACK`](https://developer.android.com/training/cars/apps/media.md.txt#sys-media-playback-intents) intent action.

Because `Action.MEDIA_PLAYBACK` is unsupported in Car App Library API 9 and
higher, media apps are discouraged from using the `MEDIA_PLAYBACK` action.
Media apps are permitted to use only one [floating action button](https://developer.android.com/design/ui/cars/guides/components/fab.md.txt), because
the other slot is used to display the miniplayer. For other templates, a header
action is another way to open the playback controls.

### Handle system media playback intents

It is required to direct the user to the `MediaPlaybackTemplate` when an
application is launched from a system playing media surface, such as a media
card. We require that media applications handle this `Intent Action` in order
to provide a seamless experience for users.

Add the `androidx.car.app.media.action.SHOW_MEDIA_PLAYBACK` action to the
intent-filter of your Car App Library component (either `CarAppActivity` or
your trampoline `Activity`).

Ensure your activity uses a `launchMode` of `singleTask` or `singleTop` so that
`onNewIntent()` is invoked.

```xml
<activity
    android:name=".LaunchableTrampoline"
    android:exported="true"
    android:theme="@android:style/Theme.DeviceDefault.NoActionBar"
    android:launchMode="singleTask"
    android:label="@string/app_name_cal"
    android:enabled="false">

    <meta-data android:name="distractionOptimized" android:value="true" />

    <intent-filter>
        <action android:name="android.intent.action.MAIN"/>
        <action android:name="androidx.car.app.media.action.SHOW_MEDIA_PLAYBACK"/>
        <category android:name="android.intent.category.LAUNCHER"/>
    </intent-filter>
</activity>
```

In your `Session` class, override `onNewIntent()` to parse the incoming intent.
If the incoming intent action matches `SHOW_MEDIA_PLAYBACK`, navigate the user
to your Now Playing screen.


```kotlin
override fun onNewIntent(intent: Intent) {
    super.onNewIntent(intent)
    if (SHOW_MEDIA_PLAYBACK == intent.action) {
        val screenManager = carContext.getCarService(ScreenManager::class.java)
        // Avoid redundant navigation if already on the playing screen
        if (screenManager.top is MyMediaPlayScreen) {
            return
        }
        screenManager.push(
            MyMediaPlayScreen.createScreenFromPlaying(
                carContext,
                mediaSessionController
            )
        )
    }
}
```

<br />

If you are using a trampoline activity, check for the intent action within
`onCreate()`. Pass this action to the `CarAppActivity` creation intent before
calling `finish()`.


```kotlin
class LaunchableTrampoline : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        val receivedIntent = intent
        val action = if (SHOW_MEDIA_PLAYBACK == receivedIntent.action) {
            SHOW_MEDIA_PLAYBACK
        } else {
            Intent.ACTION_MAIN
        }

        val intent = Intent(action)
        intent.setClassName(packageName, "androidx.car.app.activity.CarAppActivity")
        startActivity(intent)
        finish()
    }

    companion object {
        private const val SHOW_MEDIA_PLAYBACK =
            "androidx.car.app.media.action.SHOW_MEDIA_PLAYBACK"
    }
}
```

<br />