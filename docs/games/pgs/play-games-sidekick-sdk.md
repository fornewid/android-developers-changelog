---
title: https://developer.android.com/games/pgs/play-games-sidekick-sdk
url: https://developer.android.com/games/pgs/play-games-sidekick-sdk
source: md.txt
---

> Documentation index: https://developer.android.com/games/llms.txt

> [!NOTE]
> **Note:** You must complete the [Sidekick SDK registration form](https://forms.gle/HbSayip7NBrTsmL49) to publish APKs on Google Play using the Sidekick SDK.

The Sidekick SDK is available to developers who:

- Publish releases as an APK, rather than an Android App Bundle (AAB).
- Need access to Sidekick, but use an incompatible anti-tampering solution.

To add Sidekick SDK, add the `com.google.android.play:sidekick`
to your dependencies. Make sure that you include Google's Maven repository
([`maven.google.com`](https://maven.google.com)) as one of your listed repositories.

For example, in your project's `settings.gradle.kts` file, add Google's Maven
repository:

```
dependencyResolutionManagement {
  repositories {
    google()
    // Other repositories
  }
}
```

<br />

Then, in your module's `build.gradle.kts` file, add the
Sidekick SDK dependency:

```
dependencies {
  // Other dependencies
  implementation("com.google.android.play:sidekick:+")
}
```

<br />

### Implementation requirements

- **Minimum SDK and runtime requirements:** Compiling with the Sidekick SDK requires a `minSdkVersion` of 23 or higher. At runtime, the Sidekick overlay appears on supported Android devices running Android 13 (API level 33) or higher with 3 GB of RAM or higher when installed from Google Play. For details, see [Software and
  hardware requirements](https://developer.android.com/games/pgs/play-games-sidekick#software-hardware).
- **Testing workflow:** Test pre-release builds using [internal or closed
  testing](https://support.google.com/googleplay/android-developer/answer/9845334) tracks in Google Play Console and [turn on Play Games
  Sidekick in Play Store developer options](https://developer.android.com/games/pgs/play-games-sidekick#switch-sidekick) on your test device. Before a full production launch, validate metrics with the [5%
  staged rollout playbook](https://developer.android.com/games/pgs/play-games-sidekick#staged-rollout-playbook).
- **Feature disabling:** If you need to disable the feature, you must either deploy your application again after removing the SDK or contact [support](https://play.google.com/console/help-and-support) to request remote disablement.

### Games using multiple processes

If your game activities run in a separate process (using the `android:process`
attribute on `<activity>` elements in your `AndroidManifest.xml`), you must
update the manifest by adding the following content providers. No other code
changes are needed.

```xml
<application>
  [...]
  <provider
      android:name="com.google.android.play.deku.DekuContentProvider$Process1"
      android:authorities="insert.your.package.name.here.deku.contentprovider1"
      android:exported="false"
      android:process=":insert_name_of_process1_here" />

  <provider
      android:name="com.google.android.play.deku.DekuContentProvider$Process2"
      android:authorities="insert.your.package.name.here.deku.contentprovider2"
      android:exported="false"
      android:process=":insert_name_of_process2_here" />

  [...] <!-- Up to 5 processes ($Process1, $Process2, ..., $Process5) -->
</application>
```

### Publish on Google Play

- To publish releases on Google Play using the Sidekick SDK, complete the [Sidekick SDK registration form](https://forms.gle/HbSayip7NBrTsmL49). Your game will be approved within 1-2 weeks, after which you can upload releases that have integrated the Sidekick SDK as normal.
- Even after integrating the Sidekick SDK into your APK or app bundle, you must enable Sidekick in Play Console. For first-time setup, go to **Test and release \> Advanced settings \> Play Games
  Sidekick** and select **Automatically make Sidekick default on for new app
  bundles you upload** . When creating a release for an app enrolled in Play App Signing with Sidekick enabled at the app level, make sure **Sidekick is
  on by default** is selected. For legacy APK apps without Play App Signing where Sidekick isn't enabled at the app level, select **Add Play Games
  Sidekick to app bundles you upload** on the release page. Play Console verifies the release's SDK status without duplicating it.

[![The Sidekick is on by default setting in Play Console.](https://developer.android.com/static/images/games/pgs/sidekickon.png)](https://developer.android.com/static/images/games/pgs/sidekickon.png) Select **Sidekick is on by default** in Play Console (click to enlarge).

- If you use the Sidekick SDK to enable Sidekick, you might see a "Play Games Sidekick is off" status message when you upload your app bundle. This is expected because Play Console doesn't inject code into app bundles that bundle the SDK directly.

[![The Play Games Sidekick is off status message in Play Console.](https://developer.android.com/static/images/games/pgs/sidekick_warning.png)](https://developer.android.com/static/images/games/pgs/sidekick_warning.png) The **Play Games Sidekick is off** status message in Play Console (click to enlarge).