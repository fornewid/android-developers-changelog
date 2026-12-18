---
title: https://developer.android.com/games/distribute/game-trials
url: https://developer.android.com/games/distribute/game-trials
source: md.txt
---

> Documentation index: https://developer.android.com/games/distribute/llms.txt

Game Trials is a monetization and discovery feature for premium, paid titles on
Google Play. It lets players download and experience part of your paid game for
a limited, risk-free trial before purchasing the full version.

> [!NOTE]
> **Note:** Time-based Game Trials are available to all developers with eligible paid games in Google Play Console. Progression-based trials and the Play Trials SDK are in an Early Access Program (EAP) and are subject to change. To request access to progression-based trials or the Play Trials SDK, complete the [Game Trials application form](https://docs.google.com/forms/d/e/1FAIpQLSePB3TpyDceV-8dNHHm9BZJgpBrEZ1cFb1ZlI7es0as-JvcGQ/viewform?fbzx=3729745370698043414). After your developer account is added to the EAP allowlist, Google enables progression-based trial support for your app and provides the Play Trials SDK artifacts and engine plugins during onboarding.

## Choose a trial type

Google Play supports two trial models for paid games: *time-based trials* and
*progression-based trials*. The following table compares the two options so
you can choose the model that best fits your game:

| Dimension | Time-based trial | Progression-based trial |
| How the trial ends | Fixed elapsed duration (for example, 30 or 60 minutes) managed by Google Play. The timer runs continuously after first launch, even when the game is closed. | Developer-defined gameplay milestone (for example, finishing Level 1 or the tutorial) triggered by calling `stopTrial`. Google Play can enforce a fallback time limit if the player doesn't reach the milestone. |
| SDK integration | Optional: no SDK required to run a trial; integrate the Play Trials SDK if you want to query trial status with `checkTrialStatus` | Required: Play Trials SDK (`stopTrial` and `checkTrialStatus`) and the `PROGRESSION_TRIAL_ENABLED` manifest property |
| Best suited for | Games where a fixed playtime window demonstrates core value without code changes | Story-driven, level-based, or onboarding-heavy games where ending at a natural narrative or level boundary improves conversion |
| Save handling | Frequent autosaves and checkpoints (no advance warning or callback before expiration) | Explicit save immediately before calling `stopTrial`, plus regular autosaves as a fallback |
| Trial status query | Supported through `checkTrialStatus` (`UNKNOWN`, `UNDER_TRIAL`, `NOT_UNDER_TRIAL`) when the Play Trials SDK is integrated | Supported through `checkTrialStatus` (`UNKNOWN`, `UNDER_TRIAL`, `NOT_UNDER_TRIAL`) |
|---|---|---|

### Time-based trials

In a time-based trial, Google Play enforces a fixed elapsed duration starting
when the player first launches the game. Time-based trials don't require SDK
integration to run---you turn on the trial in Google Play Console and focus on
reliable autosave and checkpoint continuity. If you want your game to detect
active trial sessions (for example, to tailor UI, gate trial-restricted
features, or segment analytics), you can optionally integrate the
[Play Trials SDK](https://developer.android.com/games/distribute/game-trials.md.txt#integrate-play-trials-sdk) and call `checkTrialStatus`.

### Progression-based trials

In a progression-based trial, your game decides when the trial concludes based
on an in-game milestone---such as finishing the onboarding tutorial, completing
Level 1, or reaching a designated checkpoint. Google Play serves a
progression-based trial when your app is configured for progression trials
through EAP onboarding and your published Android App Bundle (`.aab`) integrates
the Play Trials SDK with `PROGRESSION_TRIAL_ENABLED` set to `true`. If a player
doesn't reach the milestone, Google Play can enforce a fallback time limit.

## Game trial phases

The player flow for both trial types follows three phases: *pre-trial* ,
*in-trial* , and *post-trial*.

### Pre-trial experience

Before starting a trial, the player discovers the game on Google Play and reads
the trial terms on the store listing details page.

- **Storefront discovery and details page**. The product details page shows a
  free trial install option alongside the regular purchase option.

  ![Wishlist screen showing Try button next to game titles](https://developer.android.com/static/games/distribute/images/storefront-wishlist.png)
  ![Game details page with Try button and purchase price button](https://developer.android.com/static/games/distribute/images/storefront-detail-page.png)
  ![Game details page expanding on trial duration and terms](https://developer.android.com/static/games/distribute/images/storefront-detail-expanded.png)
- **Pre-trial splash screen** . When the player launches the game for the first
  time, a dedicated Google Play splash screen outlines the trial terms. For a
  time-based trial, the screen shows the fixed duration (for example, 60
  minutes) and starts the countdown timer when the player taps **Play**. For a
  progression-based trial, the screen explains that the player can try the
  beginning of the game at no cost and keep their progress if they buy the full
  version.

  ![Game details page showing Play button after installation](https://developer.android.com/static/games/distribute/images/pre-trial-installed.png)
  ![Pre-trial system splash screen showing time limit disclosure and Play button](https://developer.android.com/static/games/distribute/images/pre-trial-splash.png)

### In-trial experience

During active gameplay, trial tracking depends on your trial type:

- **Time-based trials** . Google Play tracks elapsed wall-clock time and sends an
  Android system notification warning the player before the trial expires. If
  your game integrates the Play Trials SDK, it can also call `checkTrialStatus`
  during gameplay to check whether the session is running under an active trial.

  ![Android push notification warning the player of pending trial expiration](https://developer.android.com/static/games/distribute/images/in-trial-notification.png)
- **Progression-based trials**. Gameplay continues until your game signals
  milestone completion through the Play Trials SDK, or until any Google Play
  fallback time limit expires. While playing, your game can query the Play
  Trials SDK to check whether the session is running under an active trial.

### Post-trial experience

When the trial ends---either when the timer expires or when your game triggers the
progression stop call---gameplay transitions into the Google Play purchase flow.
Gameplay is blocked, and Google Play presents a commercial paywall prompting the
player to buy the full game to continue playing or to uninstall the app:

![Post-trial paywall blocking gameplay and providing a Buy call to action](https://developer.android.com/static/games/distribute/images/post-trial-paywall.png)

## Distribution prerequisites

To offer Game Trials for a paid title, your app must meet the following
requirements:

- **Paid app model** . Your game must be configured as a **Paid** app in Google Play Console.
- **Play App Signing** . You must enroll your app in [Google Play App Signing](https://support.google.com/googleplay/android-developer/answer/9842756) to manage and protect your release keys.
- **Android App Bundles** . You must publish all releases using the [Android App Bundle](https://developer.android.com/guide/app-bundle.md.txt) (`.aab`) format rather than legacy APKs.
- **Automatic protection (installer checks)** . You must turn on [automatic protection](https://support.google.com/googleplay/android-developer/answer/10183279) in Google Play Console to include runtime installer checks.
- **Minimum API level** . Your app must set `minSdkVersion` to Android 7.0 (API level 24) or higher to support Play installer checks and the Play Trials SDK.

> [!NOTE]
> **Note:** Game Trials is supported on phones, tablets, ChromeOS, and Android XR devices. It isn't supported on Android TV, Wear OS, or Android Auto.

To request access to progression-based trials or obtain the Play Trials SDK
packages, complete the [Game Trials application form](https://docs.google.com/forms/d/e/1FAIpQLSePB3TpyDceV-8dNHHm9BZJgpBrEZ1cFb1ZlI7es0as-JvcGQ/viewform?fbzx=3729745370698043414).

## Enable or disable Game Trials in Play Console

You can turn Game Trials on or off for eligible paid games in Google Play
Console from the **App pricing** page.

### Prerequisites and permissions

- Confirm that your app is set to **Paid** and enrolled in [Google Play App Signing](https://support.google.com/googleplay/android-developer/answer/9842756).
- If automatic protection isn't already enabled for your app, make sure that your Play Console account has the **Release to production, exclude devices,
  and use Play App Signing** permission.

### Enable Game Trials

To turn on Game Trials in Google Play Console, follow these steps:

1. Open Google Play Console and select your paid game.
2. Go to **Monetize with Play \> Products \> App pricing** and select the **Pricing** tab.
3. Confirm that **Your app is** shows **Paid**.
4. Under **Free trial** , turn on the **Free trial** toggle.
   - Turning on **Free trial** configures a time-based trial by default. If Play Console prompts you to set a trial duration, select one of the available durations (10, 15, 30, 60, or 90 minutes).
   - If automatic protection isn't already enabled, turning on **Free trial** also turns on automatic protection to help protect your app's distribution. Play Console might also recommend turning on anti-tampering protection.
5. Click **Save changes**.
6. If you're enabling free trials and automatic protection for an existing game for the first time, upload and publish a new Android App Bundle (`.aab`) release so that Google Play applies automatic protection and trial support to your app.

> [!IMPORTANT]
> **Important:** Turning on **Free trial** in Play Console enables a time-based trial. Serving a progression-based trial requires *both* EAP progression configuration with Google and an `.aab` with the [Play Trials SDK](https://developer.android.com/games/distribute/game-trials.md.txt#integrate-play-trials-sdk) and `PROGRESSION_TRIAL_ENABLED`.

If a progression-configured app serves an `.aab` that omits
`PROGRESSION_TRIAL_ENABLED`, Google Play doesn't serve a trial for that release
and doesn't fall back to a time-based trial.

The following screenshot shows the **Free trial** toggle turned on with
duration selection options under **App pricing** in Google Play Console:
![Google Play Console App pricing page showing a Paid app with the Free trial toggle turned on and duration options of 10, 15, 30, 60, and 90 minutes.](https://developer.android.com/static/games/distribute/images/console-free-trial.png) **Figure 1.** The **Free trial** toggle and trial duration options on the **App pricing** page in Google Play Console.

### Disable Game Trials

To stop offering free trials to prospective players, follow these steps:

1. In Google Play Console, go to **Monetize with Play \> Products \> App
   pricing**.
2. Under **Free trial** , turn off the **Free trial** toggle.
3. Click **Save changes**.

> [!NOTE]
> **Note:** Turning off **Free trial** requires prospective players to purchase your game without a trial. Any existing active free trials remain active until those players purchase the game or their trial ends.

## Key developer requirements

To deliver a smooth player experience that maximizes post-trial conversion,
follow these technical practices.

### Progress retention and continuity

- **Saved progress integration** . Verifying that gameplay progress carries over seamlessly is the single largest driver of post-trial conversion. Preserve local or cloud saves---such as [Google Play Games Services Saved Games](https://developer.android.com/games/pgs/savedgames.md.txt)---so players who buy the full game don't have to restart.
- **Time-based autosave strategy**. In a time-based trial, gameplay is blocked when the timer expires without an advance warning or callback to initiate a save. Implement regular autosaves or frequent checkpoints throughout gameplay to minimize lost progress.
- **Progression-based save strategy**. Explicitly save and flush player progress right before calling the SDK stop method at your milestone, and keep regular autosaves in place in case the session ends unexpectedly or a fallback time limit expires first.

### Automatic protection

Game Trials works with Google Play's
[automatic protection](https://support.google.com/googleplay/android-developer/answer/10183279). Turning on automatic protection
adds runtime installer checks that prompt players to install the game from
Google Play if the game was acquired from an untrusted source, helping prevent
unauthorized redistribution and enforce trial limits.

## Integrate the Play Trials SDK

The Play Trials SDK provides a general-purpose trial status API
(`checkTrialStatus`) that works for both time-based and progression-based
trials, along with a stop method (`stopTrial`) for progression-based trials:

- **Time-based trials (optional)** . Integrate the Play Trials SDK if you want to call `checkTrialStatus` to customize trial UI, gate restricted features, or track trial analytics. Don't call `stopTrial`, and omit the `PROGRESSION_TRIAL_ENABLED` manifest property when integrating manually.
- **Progression-based trials (required)** . Integrate the Play Trials SDK to query `checkTrialStatus` and call `stopTrial` at your gameplay milestone, and declare the `PROGRESSION_TRIAL_ENABLED` property in your Android manifest.

The Play Trials SDK is available through the EAP. After your developer account
is added to the EAP allowlist through the
[Game Trials application form](https://docs.google.com/forms/d/e/1FAIpQLSePB3TpyDceV-8dNHHm9BZJgpBrEZ1cFb1ZlI7es0as-JvcGQ/viewform?fbzx=3729745370698043414), Google shares the EAP SDK artifacts
and engine plugins for your target platform.

### Trial status and API behavior

All platform wrappers (Kotlin, Java, Native C/C++, Unity, and Unreal Engine)
expose the same underlying behavior:

- **Checking trial status** . Queries the cached trial state immediately without blocking the calling thread for both time-based and progression-based trials, returning one of three values:
  - `UNKNOWN` (`0`): Trial status can't be determined. This value is returned on local sideloaded builds, in the Unity or Unreal Editor, on non-Android platforms, if runtime initialization hasn't completed, or on a tampered build where the Play runtime is absent. Recheck status when the app gains focus or resumes, and right before gating post-trial content.
  - `UNDER_TRIAL` (`1`): The player is running an active Google Play trial (either time-based or progression-based). In progression-based trials, status can temporarily remain `UNDER_TRIAL` right after calling the stop method.
  - `NOT_UNDER_TRIAL` (`2`): The player isn't under a trial (for example, they purchased or own the full game).
- **Fail-closed gating and security boundary** . Protect post-trial content with both client-side and Play integrity checks:
  - **Fail closed** . Check explicitly for `NOT_UNDER_TRIAL` rather than treating `UNKNOWN` as unlocked (for example, don't use `status != UNDER_TRIAL`).
  - **Client-side signal** . Treat `checkTrialStatus` as a client-side state signal rather than a standalone authorization check, and pair it with Google Play's anti-tampering protection.
  - **Play Integrity API caveat** . If you also use the [Play Integrity API](https://developer.android.com/google/play/integrity/overview.md.txt), `accountDetails.appLicensingVerdict` returns `LICENSED` for both full-game owners and players in an active trial (and `UNLICENSED` after a trial ends or on unauthorized installs). The Play Integrity API verifies an unmodified Play-distributed binary (`PLAY_RECOGNIZED`), device integrity, and an active license or trial, but doesn't separate an active trial from full paid ownership. Don't grant irreversible, full-game-only backend entitlements based solely on `appLicensingVerdict == "LICENSED"` while trials are enabled.
- **Stopping a progression trial** . Used only for progression-based trials to notify Google Play that the player reached your designated milestone. Google Play verifies trial status and shows the purchase paywall if the player hasn't purchased the full game:
  - **Execution behavior**. The call is asynchronous, nonblocking, safe to call on the main thread, and a safe no-op on local non-Play builds.
  - **Full-game owners on Play builds** . Calling the stop method for full-game owners re-verifies the license with Google Play rather than acting as a local no-op. While verification is in flight, `checkTrialStatus` can briefly return `UNKNOWN`, and an offline or failed check can disrupt the session.
  - **Guard with `NOT_UNDER_TRIAL`** . Skip the stop call when `checkTrialStatus` already returns `NOT_UNDER_TRIAL`. Guard the call with `status != NOT_UNDER_TRIAL` so that it still covers `UNDER_TRIAL` and early-launch `UNKNOWN` states.
  - **Idempotent milestone enforcement** . Because the stop call is asynchronous and requires connectivity to record expiration on Google Play, don't rely on a one-shot equality check. When `status != NOT_UNDER_TRIAL`, reinvoke the stop method for milestones at or beyond the trial limit and whenever loaded save state is already at or beyond the milestone, while gating post-milestone content on `NOT_UNDER_TRIAL`.
  - **Permanence and process restrictions** . Stopping a trial is permanent and one-way for that device and Google Account. Don't call the stop method from an isolated process (`android:isolatedProcess="true"`).
- **Manifest property** . Required only for progression-based trials. Google Play verifies that a release supports progression trials through a `<property>` entry named `com.google.android.play.trials.PROGRESSION_TRIAL_ENABLED` set to `true` inside `<application>` in `AndroidManifest.xml`. For Kotlin, Java, and Native C/C++ builds, add this property for progression-based trials and omit it if you only use `checkTrialStatus` in a time-based trial. The Unity and Unreal Engine plugins inject this property automatically during packaging; for apps configured for time-based trials, Google Play continues serving a time-based trial even when the property is present. Both this manifest property and progression-trial configuration through EAP onboarding are required for Google Play to serve a progression-based trial.

### Platform integration guides

Select your development environment to view setup steps, code samples, and
manifest configuration:

### Kotlin and Java

Use the EAP-provided `playcore_trials_proguarded.aar` library to
query trial status in time-based or progression-based trials, and to conclude
progression-based trials, in Android games written in Kotlin or Java.

**Add the AAR dependency**

1. Copy `playcore_trials_proguarded.aar` (provided during EAP onboarding) into your app module's `libs/` directory.
2. Add the library dependency to your module's `build.gradle.kts` or `build.gradle` file:

Kotlin DSL (`build.gradle.kts`):

```kotlin
dependencies {
    implementation(files("libs/playcore_trials_proguarded.aar"))
}
```

Groovy (`build.gradle`):

```groovy
dependencies {
    implementation files('libs/playcore_trials_proguarded.aar')
}
```

**Check status and stop the trial**

Use `PlayTrials.checkTrialStatus` to inspect the player's
`TrialStatus` (`TrialStatus.UNKNOWN`,
`TrialStatus.UNDER_TRIAL`, or
`TrialStatus.NOT_UNDER_TRIAL`) in either time-based or
progression-based trials. For progression-based trials, call
`PlayTrials.stopTrial` when the player reaches your gameplay
milestone and the status isn't `TrialStatus.NOT_UNDER_TRIAL`.

Kotlin:

```kotlin
import android.content.Context
import com.google.android.play.trials.PlayTrials
import com.google.android.play.trials.TrialStatus

fun onResumeGame(context: Context) {
    when (PlayTrials.checkTrialStatus(context)) {
        TrialStatus.UNDER_TRIAL -> {
            // Player is in an active trial (time-based or progression-based).
        }
        TrialStatus.NOT_UNDER_TRIAL -> {
            // Full game is unlocked.
        }
        TrialStatus.UNKNOWN -> {
            // Local build or status not initialized yet; recheck later.
        }
    }
}

// Progression-based trials only: call when the player reaches your milestone.
fun onTrialMilestoneReached(context: Context) {
    // Skip stopTrial() when full ownership is already verified; checking
    // != NOT_UNDER_TRIAL still handles UNDER_TRIAL and early-launch UNKNOWN.
    if (PlayTrials.checkTrialStatus(context) != TrialStatus.NOT_UNDER_TRIAL) {
        // Save player progress before concluding the trial.
        PlayTrials.stopTrial(context)
    }
}
```

Java:

```java
import android.content.Context;
import com.google.android.play.trials.PlayTrials;
import com.google.android.play.trials.TrialStatus;

public void onResumeGame(Context context) {
    @TrialStatus int status = PlayTrials.checkTrialStatus(context);
    if (status == TrialStatus.UNDER_TRIAL) {
        // Player is in an active trial (time-based or progression-based).
    } else if (status == TrialStatus.NOT_UNDER_TRIAL) {
        // Full game is unlocked.
    } else {
        // TrialStatus.UNKNOWN: local build or status not initialized yet.
    }
}

// Progression-based trials only: call when the player reaches your milestone.
public void onTrialMilestoneReached(Context context) {
    // Skip stopTrial() when full ownership is already verified; checking
    // != NOT_UNDER_TRIAL still handles UNDER_TRIAL and early-launch UNKNOWN.
    if (PlayTrials.checkTrialStatus(context) != TrialStatus.NOT_UNDER_TRIAL) {
        // Save player progress before concluding the trial.
        PlayTrials.stopTrial(context);
    }
}
```

Don't call `PlayTrials.stopTrial` from an isolated process
(`android:isolatedProcess="true"`).

**Configure `AndroidManifest.xml` (progression-based trials
only)**

If you're implementing a progression-based trial, add the following
`<property>` element inside the `<application>`
element of your `AndroidManifest.xml` file (omit this property if you
only call `PlayTrials.checkTrialStatus` in a time-based trial):

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <application>
        <property
            android:name="com.google.android.play.trials.PROGRESSION_TRIAL_ENABLED"
            android:value="true" />
    </application>
</manifest>
```

### Native C/C++

Use the Native C/C++ Prefab library
(`com.google.android.play:trials-native-c:1.1.0`, distributed as
`playcore-trials-native-c-1.1.0.aar` during EAP onboarding) to call
the Play Trials SDK directly from C or C++ code.

**Requirements and package contents**

- **Minimum SDK**: Android 7.0 (API level 24) or higher.
- **Supported ABIs** : `arm64-v8a`, `armeabi-v7a`, `x86`, and `x86_64`, compiled with `ANDROID_STL=none` and 16 KB ELF page alignment for devices running Android 15 (API level 35) and higher.
- **Package contents** : Prefab headers (`<play/trials.h>` and compatibility header `<play_trials.h>`), `libplaycore_trials_native.so`, embedded `PlayTrials` Java bytecode (`classes.jar`), and consumer R8 and ProGuard rules.
- **Sample project** : The EAP distribution includes a self-contained `GameActivity` sample project (`GameTrialSample.zip`) showing OpenGL status rendering and touch-triggered API calls.

**Configure Gradle, Prefab, and CMake**

1. Point `settings.gradle.kts` to the bundled local `m2repository` directory scoped with `exclusiveContent` so it resolves only the EAP library without shadowing remote dependencies, or copy `playcore-trials-native-c-1.1.0.aar` into your module's `libs/` directory:

   ```kotlin
   dependencyResolutionManagement {
       repositories {
           exclusiveContent {
               forRepository {
                   maven { url = file("m2repository").toURI() }
               }
               filter {
                   includeModule("com.google.android.play", "trials-native-c")
               }
           }
           google()
           mavenCentral()
       }
   }
   ```
2. Enable Prefab and add the dependency in `app/build.gradle.kts` (or declare `implementation(files("libs/playcore-trials-native-c-1.1.0.aar"))` if using a local `libs/` copy):

   ```kotlin
   android {
       buildFeatures {
           prefab = true
       }
   }

   dependencies {
       implementation("com.google.android.play:trials-native-c:1.1.0")
   }
   ```
3. Link the Prefab library in `CMakeLists.txt`, replacing `YOUR_GAME_TARGET` with your CMake library target name:

   ```cmake
   find_package(playcore-trials-native-c REQUIRED CONFIG)

   target_link_libraries(YOUR_GAME_TARGET
       playcore-trials-native-c::playcore_trials_native
   )
   ```

**C/C++ API reference (`<play/trials.h>`)**

`PlayTrials_checkTrialStatus` returns one of the following
`PlayTrialsStatus` values:

- `PLAY_TRIALS_STATUS_UNKNOWN` (`0`): Status can't be determined (SDK not initialized, JNI error, or local non-Play build).
- `PLAY_TRIALS_STATUS_UNDER_TRIAL` (`1`): Active Google Play trial (time-based or progression-based).
- `PLAY_TRIALS_STATUS_NOT_UNDER_TRIAL` (`2`): Full game owned or not under trial.

Functions returning a status code use the following
`PlayTrialsErrorCode` values:

- `PLAY_TRIALS_NO_ERROR` (`0`): Operation succeeded.
- `PLAY_TRIALS_ERROR_NOT_INITIALIZED` (`-1`): `PlayTrials_init` hasn't been called.
- `PLAY_TRIALS_ERROR_JNI_FAILURE` (`-2`): JNI lookup or invocation failed.
- `PLAY_TRIALS_ERROR_INVALID_ARGUMENT` (`-3`): A required argument was null or invalid.

The native C header exposes the following functions:

- `PlayTrials_init(JavaVM* vm, jobject android_context)`: Initializes the SDK and caches the application `Context` and `ClassLoader` so subsequent calls are safe from any native thread.
- `PlayTrials_checkTrialStatus(void)`: Synchronously returns the cached `PlayTrialsStatus`.
- `PlayTrials_checkTrialStatusAsync(PlayTrials_StatusCallback callback,
  void* user_data)`: Invokes `typedef void (*PlayTrials_StatusCallback)(PlayTrialsStatus status,
  void* user_data)` with the status.
- `PlayTrials_stopTrial(void)`: For progression-based trials, notifies Google Play that the trial milestone has been reached.
- `PlayTrials_destroy(void)`: Releases cached JNI global references at shutdown.
- **Stateless helpers** : `PlayTrials_checkTrialStatusWithEnv(JNIEnv* env, jobject
  android_context)` and `PlayTrials_stopTrialWithEnv(JNIEnv* env, jobject
  android_context)` let you call the API without calling `PlayTrials_init`.

**Example using `GameActivity`**

The following example shows how to initialize the Play Trials SDK in
`android_main`, recheck status on focus or resume, trigger trial
completion at your gameplay milestone when full ownership isn't already
verified, and release resources on shutdown:

```c++
#include <play/trials.h>
#include <game-activity/native_app_glue/android_native_app_glue.h>

void refreshTrialUI() {
    PlayTrialsStatus status = PlayTrials_checkTrialStatus();
    if (status == PLAY_TRIALS_STATUS_NOT_UNDER_TRIAL) {
        // Full game is unlocked.
    } else {
        // Treat UNDER_TRIAL and UNKNOWN conservatively when gating features.
    }
}

void onTrialMilestoneReached() {
    // Skip PlayTrials_stopTrial() when full ownership is already verified;
    // checking != NOT_UNDER_TRIAL still handles UNDER_TRIAL and UNKNOWN.
    if (PlayTrials_checkTrialStatus() != PLAY_TRIALS_STATUS_NOT_UNDER_TRIAL) {
        // Save player progress before concluding the trial.
        PlayTrials_stopTrial();
    }
}

void android_main(struct android_app* pApp) {
    PlayTrials_init(pApp->activity->vm, pApp->activity->javaGameActivity);

    // Run the main game loop. Call refreshTrialUI() on focus or resume, and
    // call onTrialMilestoneReached() when the player reaches your milestone.

    PlayTrials_destroy();
}
```

Don't call `PlayTrials_stopTrial` from an isolated process
(`android:isolatedProcess="true"`).

**Configure `AndroidManifest.xml` (progression-based trials
only)**

If you're implementing a progression-based trial, add the following
`<property>` element inside the `<application>`
element of your `AndroidManifest.xml` file (omit this property if you
only call `PlayTrials_checkTrialStatus` in a time-based trial):

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <application>
        <property
            android:name="com.google.android.play.trials.PROGRESSION_TRIAL_ENABLED"
            android:value="true" />
    </application>
</manifest>
```

### Unity

Use the Google Play Game Trials Unity package
(`com.google.gametrials`, distributed as a `.tgz` tar file
such as `com.google.gametrials-0.1.1.tgz` during EAP onboarding) for
Unity 2022.3 LTS or later targeting Android 7.0 (API level 24) or higher.

The C# API compiles across Android, iOS, desktop, console, and Unity Editor
targets without requiring `#if UNITY_ANDROID` preprocessor blocks. On
non-Android platforms and in the Unity Editor, the plugin executes safe no-op
stubs and returns `TrialStatus.Unknown`.

**Install the Unity package**

1. In the Unity Editor, open **Window \> Package Manager**.
2. Click **+** and select **Add package from tarball** (or **Install
   package from tarball** in Unity 6).
3. Select the EAP-provided `com.google.gametrials-*.tgz` package file to install **Google Play Game Trials**.
4. Optional: To inspect reference scenes, open **Window \> Package Manager** , select **Google Play Game Trials** , open the **Samples** tab, and import **Check Trial UI Sample** or **End Trial UI Sample**.

**Check trial status**

Import the `Google.GameTrials` namespace and query
`PlayTrials.CheckTrialStatus` on launch, before gating restricted or
post-trial content, and inside `OnApplicationFocus`. This works in
both time-based and progression-based trials so your game detects full ownership
right after returning from the Google Play purchase flow:

```c#
using UnityEngine;
using Google.GameTrials;

public class TrialEntitlementObserver : MonoBehaviour
{
    private void Start()
    {
        RefreshTrialStatus();
    }

    private void OnApplicationFocus(bool hasFocus)
    {
        if (hasFocus)
        {
            RefreshTrialStatus();
        }
    }

    private void RefreshTrialStatus()
    {
        TrialStatus status = PlayTrials.CheckTrialStatus();
        switch (status)
        {
            case TrialStatus.UnderTrial:
                Debug.Log("Active Google Play trial session.");
                break;
            case TrialStatus.NotUnderTrial:
                Debug.Log("Full game unlocked.");
                break;
            case TrialStatus.Unknown:
                Debug.Log("Trial status unknown (Editor or non-Play build).");
                break;
        }
    }
}
```

**Stop a progression trial**

For progression-based trials, when the player reaches your milestone and the
status isn't `TrialStatus.NotUnderTrial`, save player progress and
call `PlayTrials.StopTrial` on Unity's main thread:

```c#
using UnityEngine;
using Google.GameTrials;

public class GameManager : MonoBehaviour
{
    public void OnLevelCompleted(int levelIndex)
    {
        // Use a range check (>=) so that an interrupted or offline stop call
        // is retried, and skip StopTrial() when full ownership is already
        // verified.
        if (levelIndex >= 1 &&
            PlayTrials.CheckTrialStatus() != TrialStatus.NotUnderTrial)
        {
            // Save player progress before concluding the trial.
            PlayTrials.StopTrial();
        }
    }
}
```

Call `PlayTrials.StopTrial` on Unity's main thread, and don't call
it from an isolated process.

**Automatic manifest and ProGuard configuration**

No manual `AndroidManifest.xml` edits are required. During Android
Gradle project generation, the Unity plugin automatically injects the
`com.google.android.play.trials.PROGRESSION_TRIAL_ENABLED` property
into `AndroidManifest.xml` and adds R8 and ProGuard keep rules for
`com.google.android.play.trials.**` to
`proguard-unity.txt`.

Because the plugin automatically adds the
`PROGRESSION_TRIAL_ENABLED` property, if your app is configured for
progression-based trials, confirm that `PlayTrials.StopTrial` is
wired to your gameplay milestone before publishing a release. If your app is
configured for time-based trials, Google Play continues serving a time-based
trial even with this property present.

### Unreal Engine

Use the EAP-provided Google Play Plugins Unreal Engine package
(containing the `GameTrials` runtime module) to query trial status in
time-based or progression-based trials and to conclude progression-based trials
using Blueprints or C++.

**Install and enable the plugin**

1. Extract the EAP plugin files into your project's `PROJECT_DIR/Plugins/` directory (where `PROJECT_DIR` is the root folder of your Unreal project).
2. Regenerate your project files.
3. In Unreal Editor, open **Edit \> Plugins** and turn on **Google Play Plugins** (`GooglePlay`).
4. Relaunch Unreal Editor.

**Blueprint integration**

- **Check trial status** . In your `GameInstance`, `GameMode`, `PlayerController`, or UI Widget Blueprint, add the **Check Trial Status** node (under **Google Play \| Trials** ). Drag off the **Return Value** (`ETrialStatus`) pin and connect a **Switch on ETrialStatus** node to handle **Unknown** , **Under Trial** , and **Not Under Trial**.
- **Stop a progression trial** . In the Blueprint handling your milestone event, check **Check Trial Status** and wire the **Stop Progression Trial** node (under **Google Play \| Trials** ) to the **Under Trial** and **Unknown** branches, saving player progress first and skipping **Not Under Trial**.

**C++ integration**

1. Add `"GameTrials"` to `PublicDependencyModuleNames` in your `PROJECT_NAME.Build.cs` file (where `PROJECT_NAME` is your Unreal module name):

   ```c#
   PublicDependencyModuleNames.AddRange(new string[] {
       "Core", "CoreUObject", "Engine", "InputCore", "GameTrials"
   });
   ```
2. Include `"GameTrialsFunctionLibrary.h"` and call the static methods on `UGameTrialsFunctionLibrary` (`UPlayTrialsFunctionLibrary` is also available as a type alias for backward compatibility):

   ```c++
   #include "GameTrialsFunctionLibrary.h"

   void AMyGameMode::RefreshTrialUI()
   {
       const ETrialStatus CurrentStatus =
           UGameTrialsFunctionLibrary::CheckTrialStatus();
       switch (CurrentStatus)
       {
       case ETrialStatus::NotUnderTrial:
           // Full game is unlocked.
           break;
       case ETrialStatus::UnderTrial:
           // Show trial-specific UI or messaging.
           break;
       case ETrialStatus::Unknown:
       default:
           // Treat unknown status conservatively when gating features.
           break;
       }
   }

   void AMyGameMode::OnLevelCompleted(int32 CompletedLevelIndex)
   {
       // Use a range check (>=) so that an interrupted or offline stop call is
       // retried, and skip StopTrial() when full ownership is already verified.
       if (CompletedLevelIndex >= 1 &&
           UGameTrialsFunctionLibrary::CheckTrialStatus() !=
               ETrialStatus::NotUnderTrial)
       {
           // Save player progress before concluding the trial.
           UGameTrialsFunctionLibrary::StopTrial();
       }
   }
   ```

The plugin dispatches `PlayTrials.checkTrialStatus` and
`PlayTrials.stopTrial` to the Android main activity automatically and
acts as a safe no-op in Unreal Editor and on non-Android platforms. Don't invoke
these methods from an isolated process.

**Android manifest configuration**

During Android packaging, `GameTrials_APL.xml` automatically
injects the
`com.google.android.play.trials.PROGRESSION_TRIAL_ENABLED` property
into `AndroidManifest.xml` (if not already present) along with the
required R8 and ProGuard keep rules.

Optional: To declare the property manually for a progression-based trial in
Unreal Editor, open **Project Settings \> Platforms \> Android** , scroll
to **Advanced APK Packaging** , and add the following snippet to
**Extra Settings for \<application\> section**
(`ExtraApplicationSettings`):

```xml
<property
    android:name="com.google.android.play.trials.PROGRESSION_TRIAL_ENABLED"
    android:value="true" />
```

## Test your Play Trials SDK integration

Verify your Play Trials SDK integration end to end before releasing to
production.

### Local sideloaded builds and Google Play builds

- **Local sideloaded APKs and engine editors** . On builds not installed through Google Play (and in the Unity or Unreal Editor), the status check returns `UNKNOWN` and the stop call completes as a safe no-op without crashing.
- **Google Play-delivered builds** . On builds installed through Google Play (such as a Play Console Closed or Open testing track) with Game Trials configured, the status check returns `UNDER_TRIAL` or `NOT_UNDER_TRIAL` for both time-based and progression-based trials, and the stop call ends a progression-based trial and displays the purchase paywall.

### End-to-end testing steps

Before testing, verify that your app meets these testing prerequisites:

- Play App Signing and automatic protection (installer checks) are turned on in Google Play Console, and **Free trial** is turned on under **App pricing**.
- Your app sets `minSdkVersion` to Android 7.0 (API level 24) or higher.
- An Android App Bundle (`.aab`) with the Play Trials SDK integrated is uploaded with a new `versionCode` after you turn on automatic protection, targeting a **Closed testing** (recommended) or **Open testing** track. Don't use Internal testing (which grants testers free ownership without a trial) or Internal App Sharing (which doesn't apply automatic protection).
- Your test device is signed in to a Google Account enrolled in the testing track and has accepted the tester opt-in invitation.

To run an end-to-end test, follow these steps:

1. Open the Google Play Store on your test device using the enrolled tester account and open your game's store listing.
2. Tap **Try** (or **Install trial**) to download the trial build.
3. Launch the game and accept the Google Play pre-trial screen by tapping **Play**.
4. Verify that your status check reports `UNDER_TRIAL`.
5. End the trial:
   - For a progression-based trial, play until your game reaches the progression milestone and calls the stop method.
   - For a time-based trial, play until the configured trial duration expires.
6. Confirm that gameplay stops and Google Play displays the purchase paywall.
7. Optional: Configure the tester account under **Settings \> License testing** (see [Configure license testers](https://developer.android.com/google/play/billing/test/setup.md.txt#license-testers)) to complete the post-trial purchase at no cost with a test card, return to the game, and verify that your status check reports `NOT_UNDER_TRIAL` and that saved progress carries over.

If Google Play Store shows **Install** instead of **Try** on your test device,
check the following common causes:

- **Prior Internal testing install**. Any account that ever installed the app through Internal testing retains permanent free ownership even after you pause the track or remove the tester. Make sure that shared tester email lists are unchecked on the Internal testing track, and test with an account that hasn't previously owned the app.
- **Another signed-in account owns the app** . If any other Google Account signed in on the test device already owns the app, Google Play Store continues to show **Install** even after switching accounts until you remove the owning account from device settings.
- **Stale Play Store cache** . If **Try** doesn't appear right after opting in to a testing track, clear Google Play Store app storage or cache and reopen the store listing.

### Verify with Logcat

To confirm that Google Play receives your progression trial stop request,
connect your test device and filter `adb logcat` by `PlayTrials` and
`LicenseClient`. Include your engine tag: `PlayTrialsNative` for C/C++,
`GooglePlayTrials` for Unity, or `LogGameTrials` and `GameTrials` for Unreal
Engine:

```bash
adb logcat -s PlayTrials LicenseClient PlayTrialsNative GooglePlayTrials LogGameTrials GameTrials
```

When your game calls the stop method at your milestone, look for output similar
to the following:

    LicenseClient com.example.game I Trial end event triggered; initiating full license check.
    PlayTrials com.example.game D Successfully requested trial stop.
    LicenseClient com.example.game D Connecting to the main licensing service...

### Reset for retesting

Trial expiration is permanently associated with the test device and tester
Google Account. To test the trial flow again after expiring a trial, use a
different test device and tester account. Refunding a test purchase in Play
Console under **Order management** (**Refund** with **Remove entitlement**
selected) revokes full-game ownership without resetting trial history.

## Additional resources

For more information about the Google Play features that work with Game Trials,
see the following resources:

- [Offer free trials of your paid games](https://support.google.com/googleplay/android-developer/answer/16923846)
- [About Android App Bundles](https://developer.android.com/guide/app-bundle.md.txt)
- [Use Play App Signing](https://support.google.com/googleplay/android-developer/answer/9842756)
- [Turn on automatic protection in Play Console](https://support.google.com/googleplay/android-developer/answer/10183279)