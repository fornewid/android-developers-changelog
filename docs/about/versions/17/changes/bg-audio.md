---
title: https://developer.android.com/about/versions/17/changes/bg-audio
url: https://developer.android.com/about/versions/17/changes/bg-audio
source: md.txt
---

> Documentation index: https://developer.android.com/about/versions/llms.txt

Starting in Android 17, the audio framework enforces restrictions on
background audio interactions including audio playback, [audio focus](https://developer.android.com/media/optimize/audio-focus.md.txt)
requests, and [volume change](https://developer.android.com/reference/android/media/AudioManager.md.txt#adjustStreamVolume(int,%20int,%20int)) APIs to ensure that these changes are started
intentionally by the user.

All apps running on Android 17 that have these background audio
interactions must have a visible activity or must be running a foreground
service that is not of type `SHORT_SERVICE`. This applies whether or not the app
targets API level 37.

If an app targets Android 17 (API level 37), there is an additional
restriction. If the app is running in the background, the app must be running a
foreground service that has [while-in-use](https://developer.android.com/develop/background-work/services/fgs/restrictions-bg-start.md.txt#wiu-restrictions-exemptions) (WIU) capabilities. (A foreground
service is granted WIU capabilities if it is started in response to a
user-initated operation or while the app is visible to the user.) However, the
requirement for WIU capabilities is waived if the app has been granted the
[exact alarm](https://developer.android.com/develop/background-work/services/alarms.md.txt#exact) permission, and it is making changes to audio streams that have
the [`USAGE_ALARM`](https://developer.android.com/reference/android/media/AudioAttributes.md.txt#USAGE_ALARM) attribute.

If the app tries to call audio APIs while the app is not in a valid lifecycle,
the audio playback and volume change APIs fail silently without throwing an
exception or providing a failure message. The audio focus API fails with the
result code `AUDIOFOCUS_REQUEST_FAILED`.

## Why we're making the change

The intention of introducing these restrictions is to reduce unintentional
background audio buggy experiences. Some examples include:

- Apps playing audio without a foreground service can be frozen. When the app is eventually unfrozen, it unexpectedly resumes audio playback, potentially hours later.
- Apps playing audio without a foreground service faced varied run restrictions which result in choppy audio performance.
- Playback detached from the activity lifecycle, which could result in a leaked playback session or leaked focus events which continue with no way for the user to stop playback.

We encourage developers to test their apps and provide feedback to the behavior
change if there's any intentional audio use cases negatively impacted.
Please report any issues using this [Android 17 app compat issue
tracker](https://developer.android.com/about/versions/17/report-issue-appcompat).

## Identify impacted background audio use cases

Audit your audio playback implementation and identify if your app intends to
provide background audio interaction functionality even in conditional
circumstances.

If your app only intends to play audio or utilize audio APIs while it is showing
an activity which is visible to the user, including using [Picture in Picture
(PiP) mode](https://developer.android.com/design/ui/mobile/guides/home-screen/picture-in-picture), then it is not affected by any of these changes.

If your app provides VOIP functionality, including video calling apps, then it
must already meet the requirements being introduced for playback (typically
through utilizing the recommended [telecom APIs](https://developer.android.com/develop/connectivity/telecom.md.txt#integrate-a-calling-solution))) to successfully record
audio, and it is thus unlikely to be impacted.

If your app intends to continue audio playback **while the screen is off** or
**while your activity is not visible**, which is most commonly seen in music
streaming apps or podcast apps, then your app is considered to provide
background audio functionality and must meet the new requirements.

## Background audio scenarios that are likely to see impact

If your app doesn't follow the model of continuing an audio interaction
initiated while your app was open, or in response to an explicit user trigger,
it is likely that your app's functionality will be suppressed silently.

For example, if your app starts a foreground service in response to
`BOOT_COMPLETE` and attempts to interact with audio, it will be suppressed.

## Best background audio practices to mitigate impact

- Use the [media3](https://developer.android.com/media/media3.md.txt) jetpack library's [`MediaSessionService`](https://developer.android.com/reference/androidx/media3/session/MediaSessionService.md.txt) component to
  manage background audio playback.

  If you do so, your app is not likely to be impacted by the background
  hardening due to the library assisting in managing the playback lifecycle.
- If you're not leveraging the media3 library, you will need to manually start
  a `mediaPlayback` FGS. Always start a foreground service while the app is in
  the foreground if background audio may occur.

  For example, if your app is a video streaming app which typically is
  foreground-only but contains a user affordance to continue playing while the
  screen is off, then when the user-initiated playback trigger occurs, your
  app should still start a foreground service.

  Doing this ensures that the foreground service is started with WIU
  capabilities.
- Keep the `mediaPlayback` FGS active during transient failures of under 10
  minutes.

  If your app has a transient failure, such as an issue with buffering due to
  network activity, or there is an expected transient interruption such as
  `AUDIOFOCUS_LOSS_TRANSIENT`, the intent to play should continue. Thus your
  FGS should remain active.
- Stop the foreground service at the end of playback and restart playback only
  if the user explicitly resumes the playback.

  In the case of a permanent signal to end playback (for example, content is
  complete with no auto-play, an `AUDIOFOCUS_LOSS`, a pause event from the
  UMO, or a media key event) or an unrecoverable failure, your app should
  cease the audio interaction, stop the foreground service, and end the media
  session. Doing all of this corresponds to the user's conception of
  "finishing" the desired background audio interaction. After doing this, your
  app no longer has background audio interaction capabilities.

  Subsequently, if the user explicitly resumes playback for example through
  your app's UI or through the Universal Media Object play button, the intent
  to start audio playback should return, resulting in a newly started FGS.
- Test audio playback behavior with adb shell commands.

## Testing changes

You can test your app's compliance on apps running Android 17 or higher
(beginning with Beta 3) by running the following ADB command:

    adb shell cmd audio set-enable-hardening <enable|disable|throw>

This command has the following options:

- `enable`: Enables all audio hardening restrictions for all apps. The
  requirement for WIU foreground services is applied whether or not an app
  targets Android 17 (API level 37). In addition, the requirement is
  enforced even if the app is making changes to alarm streams and has the
  exact alarm permission.

- `disable`: Disables all audio hardening restrictions.

- `throw`: Enables all audio hardening restrictions for all apps, like
  `enable`. In addition, this flag enables loud failures, throwing
  `IllegalStateException` for volume and focus interactions. For audio
  playback, the write method persistently returns an error code. For playback
  modes without explicit writes, the app crashes.

Use `adb dumpsys audio` or `logcat` to identify if the app encountered silent
failures due to audio hardening enforcement. If it did, there will be an entry
prefixed by `AudioHardening` with your package name. If the message contains
`level: full`, your app is running a foreground service, but the service does
not have while-in-use capability. If the message contains `level: partial`, your
app is not running a foreground service at all.

## Understanding FGS with while-in-use capability

Generally, foreground services (FGS) must be launched while an app is in the
foreground to extend user-initiated operations. [In some specific cases](https://developer.android.com/develop/background-work/services/fgs/restrictions-bg-start.md.txt#background-start-restriction-exemptions),
apps are allowed to launch a foreground service while the app is in the
background. However, these foreground services are usually not granted
While-In-Use (WIU) capabilities.

WIU acts as a security gate--it prevents FGS started from the background from
engaging in certain sensitive behaviors when the user might not be aware of the
app's activity. It prevents the app from accessing sensitive data like location,
camera, or microphone, and beginning in Android 17, it also blocks audio APIs
that typically require a visible UI context.

Here's a handy reference:

- Standard FGS: Services started while the app is visible or granted [background activity launch capability](https://developer.android.com/guide/components/activities/background-starts#exceptions) are granted WIU access.
- Background-Started FGS (BFSL): Most do not grant WIU access. The [primary
  exceptions](https://developer.android.com/develop/background-work/services/fgs/restrictions-bg-start#background-start-restriction-exemptions) that grant WIU are interactions involving explicit user intent for example, notification clicks, widget interactions, or media key events from an external device.
- System started FGS: Foreground services are granted WIU access if they are started by system-server delegation (for example, from the Telecom jetpack library), or by system bindings representing an elevated foreground state to perform dedicated functionality (such as for a [`VoiceInteractionService`](https://developer.android.com/reference/android/service/voice/VoiceInteractionService.md.txt)).

Read more in [Restrictions on starting a foreground service from the
background](https://developer.android.com/develop/background-work/services/fgs/restrictions-bg-start).

## Full list of Audio APIs impacted

|---|---|---|
| Audio function | Result | Impacted APIs |
| Audio playback | Playback is silenced No exceptions, no failure message provided by any API | [`AudioTrack.write()`](https://developer.android.com/reference/android/media/AudioTrack.md.txt#write(float[],%20int,%20int,%20int)) (NDK) [`AAudioStream_write`](https://developer.android.com/ndk/reference/group/audio.md.txt#group___audio_1ga052d406b198490072eb04b5f2074c9a3) [OpenSL ES for Android](https://developer.android.com/ndk/guides/audio/opensl/opensl-for-android.md.txt) Any client side media libraries that manage playback such as media3, Exoplayer and Oboe could also be impacted. |
| Audio focus request | Returns `AUDIOFOCUS_REQUEST_FAILED` No effect on audio playback of other apps, no focus acquired | [`AudioManager.requestAudioFocus()`](https://developer.android.com/reference/android/media/AudioManager.md.txt#requestAudioFocus(android.media.AudioFocusRequest)) |
| Volume and ringer mode APIs | No effect on ringer mode or volume (method call is silently ignored) No exceptions, no failure message provided by any API | [`AudioManager.setStreamVolume()`](https://developer.android.com/reference/android/media/AudioManager.md.txt#setStreamVolume(int,%20int,%20int)) [`AudioManager.setStreamMute()`](https://developer.android.com/reference/android/media/AudioManager.md.txt#setStreamMute(int,%20boolean)) [`AudioManager.adjustStreamVolume()`](https://developer.android.com/reference/android/media/AudioManager.md.txt#adjustStreamVolume(int,%20int,%20int)) [`AudioManager.adjustVolume()`](https://developer.android.com/reference/android/media/AudioManager.md.txt#adjustVolume(int,%20int)) [`AudioManager.adjustSuggestedStreamVolume()`](https://developer.android.com/reference/android/media/AudioManager.md.txt#adjustSuggestedStreamVolume(int,%20int,%20int)) [`AudioManager.setRingerMode()`](https://developer.android.com/reference/android/media/AudioManager.md.txt#setRingerMode(int)) |