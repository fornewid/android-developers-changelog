---
title: https://developer.android.com/develop/adaptive-apps/guides/googlebook/spatial-audio
url: https://developer.android.com/develop/adaptive-apps/guides/googlebook/spatial-audio
source: md.txt
---

> Documentation index: https://developer.android.com/develop/llms.txt

Googlebooks bring multi-channel [Spatial Audio](https://developer.android.com/media/grow/spatial-audio.md.txt) to desktop listening across
both built-in laptop speakers and connected headphones. When your app streams
5.1 or 7.1 surround content, the platform renders an immersive soundstage
automatically using standard Android audio APIs.

Because Googlebook runs the Android audio framework, apps built with Jetpack
Media3 or standard platform audio APIs don't require proprietary SDKs to unlock
spatial playback.

## Why support Spatial Audio on Googlebook

Laptop users frequently watch movies, stream shows, and play games over
built-in speakers rather than headsets. Keeping positional 5.1 and 7.1 tracks
available on Googlebook delivers direct listening and engineering benefits:

- **Immersive built-in speaker audio without headphones**: On supported Googlebooks, transaural rendering with hardware-tuned crosstalk cancellation expands the soundstage and improves directional separation directly from the laptop's speakers, while 3.5 mm and USB-C headphones automatically use binaural head-related transfer function (HRTF) rendering.
- **No custom DSP or early stereo collapse**: Instead of pre-mixing your catalog down to stereo or maintaining device-specific digital signal processing (DSP) libraries, pass positional multi-channel audio to Android's platform renderer. The OS matches processing to each active hardware endpoint automatically.
- **Consistent stereo fallback and downmixing** : With Jetpack Media3, playback switches automatically back to a stereo rendition when the user turns Spatial Audio off or docks to an unsupported display. When your app outputs multi-channel positional PCM directly (through `AudioTrack`, AAudio, or unconstrained track selection) while spatialization is inactive or bypassed, Android folds center-channel dialogue, low-frequency effects (LFE), surround, and height channels into stereo using a standards-compliant ITU-R BS.775-2 and ATSC A/52 matrix instead of dropping channels to front-left and front-right.
- **Low integration lift for existing multi-channel catalogs** : If your app already uses Media3 and serves positional 5.1 or 7.1 tracks for TV or mobile headsets, keep those renditions in your manifest for Googlebook. [`DefaultTrackSelector`](https://developer.android.com/reference/kotlin/androidx/media3/exoplayer/trackselection/DefaultTrackSelector.md.txt) handles capability checks and route changes automatically.
- **Clear advantage for native adaptive apps**: Unlike typical stereo browser-tab playback, native apps on Googlebook route positional 5.1 and 7.1 audio straight into the platform spatializer pipeline, giving users a richer reason to install or hand off into your adaptive app.

> [!NOTE]
> **Note:** Spatial rendering and built-in speaker crosstalk cancellation on Googlebook apply only to eligible multi-channel positional tracks (such as 5.1 and 7.1). Two-channel stereo tracks continue to play through the standard non-spatialized output path with no app changes required.

## How Spatial Audio routes on Googlebook

Unlike mobile devices that primarily deliver Spatial Audio over wireless
headsets, Googlebooks switch spatialization modes dynamically as users move
between built-in speakers, wired headphones, external monitors, and Bluetooth
accessories. The following table summarizes how the platform routes
multi-channel audio for each output type:

| Output endpoint | Rendering mode | Head tracking | App action |
|---|---|---|---|
| **Built-in laptop speakers** | Transaural with crosstalk cancellation | Not used | Deliver positional 5.1 or 7.1 audio; don't require head tracking. |
| **3.5 mm or USB-C wired headphones** | Binaural HRTF | Not used | Deliver positional 5.1 or 7.1 audio; query `Spatializer` availability. |
| **External HDMI or DisplayPort monitor** | Bypass or passthrough | Not used | Respect `isAvailable` returning `false` and fall back to stereo or supported passthrough. |
| **Supported Bluetooth headsets** | Binaural HRTF | Optional, hardware-dependent | Check `isHeadTrackerAvailable` only for head-tracking UI indicators. |

Avoid gating multi-channel playback on [`isHeadTrackerAvailable`](https://developer.android.com/reference/kotlin/android/media/Spatializer.md.txt#isHeadTrackerAvailable()) or
Bluetooth-only device checks. On Googlebook, built-in speakers and wired
headphones provide full spatial rendering even when head tracking isn't
present.

> [!NOTE]
> **Note:** Googlebook mixes spatialized media (`USAGE_MEDIA` and `USAGE_GAME`) independently from non-spatialized system audio. Notifications, stereo UI sounds, and voice calls continue to play cleanly alongside an active spatial media session without losing vocal clarity.

## Adopt Spatial Audio with Jetpack Media3

In [Jetpack Media3](https://developer.android.com/media/media3/exoplayer.md.txt), [`DefaultTrackSelector`](https://developer.android.com/reference/kotlin/androidx/media3/exoplayer/trackselection/DefaultTrackSelector.md.txt) sets
`constrainAudioChannelCountToDeviceCapabilities` to `true` by default on non-TV
devices, including Googlebook laptops, and uses [`Spatializer`](https://developer.android.com/reference/kotlin/android/media/Spatializer.md.txt) on Android 12L
(API level 32) and higher.

When your manifest includes both multi-channel (such as 5.1 or 7.1) and stereo
audio tracks, `DefaultTrackSelector` automatically inspects the platform
[`Spatializer`](https://developer.android.com/reference/kotlin/android/media/Spatializer.md.txt) and selects a multi-channel rendition whenever all four
conditions pass:

- [`getImmersiveAudioLevel`](https://developer.android.com/reference/kotlin/android/media/Spatializer.md.txt#getImmersiveAudioLevel()) isn't `SPATIALIZER_IMMERSIVE_LEVEL_NONE`.
- [`isAvailable`](https://developer.android.com/reference/kotlin/android/media/Spatializer.md.txt#isAvailable()) is `true` for the active audio output route.
- [`isEnabled`](https://developer.android.com/reference/kotlin/android/media/Spatializer.md.txt#isEnabled()) is `true` in system settings.
- [`canBeSpatialized`](https://developer.android.com/reference/kotlin/android/media/Spatializer.md.txt#canBeSpatialized(android.media.AudioAttributes,%20android.media.AudioFormat)) returns `true` for the track's [`AudioAttributes`](https://developer.android.com/reference/kotlin/android/media/AudioAttributes.md.txt) and [`AudioFormat`](https://developer.android.com/reference/kotlin/android/media/AudioFormat.md.txt).

If the user switches to an unsupported endpoint or turns off Spatial Audio,
`DefaultTrackSelector` reselects the stereo track automatically.

The following example configures [`ExoPlayer`](https://developer.android.com/reference/kotlin/androidx/media3/exoplayer/ExoPlayer.md.txt) for spatial playback and
queries `Spatializer` capabilities on Android 12L (API level 32) and higher:

```kotlin
import android.content.Context
import android.media.AudioAttributes as PlatformAudioAttributes
import android.media.AudioFormat
import android.media.AudioManager
import android.media.Spatializer
import android.os.Build
import androidx.media3.common.AudioAttributes
import androidx.media3.common.C
import androidx.media3.exoplayer.ExoPlayer

fun createSpatialReadyPlayer(context: Context): ExoPlayer {
    val audioAttributes = AudioAttributes.Builder()
        .setUsage(C.USAGE_MEDIA)
        .setContentType(C.AUDIO_CONTENT_TYPE_MOVIE)
        .build()

    // DefaultTrackSelector enables channel count constraints automatically on
    // Googlebook laptops so ExoPlayer picks 5.1/7.1 tracks when spatialization
    // is available and falls back to stereo otherwise.
    return ExoPlayer.Builder(context)
        .setAudioAttributes(audioAttributes, /* handleAudioFocus= */ true)
        .build()
}

fun canRenderSpatial51(context: Context): Boolean {
    if (Build.VERSION.SDK_INT < Build.VERSION_CODES.S_V2) {
        return false
    }

    val audioManager = context.getSystemService(AudioManager::class.java)
        ?: return false
    val spatializer = audioManager.spatializer

    if (spatializer.immersiveAudioLevel ==
        Spatializer.SPATIALIZER_IMMERSIVE_LEVEL_NONE ||
        !spatializer.isAvailable ||
        !spatializer.isEnabled
    ) {
        return false
    }

    val platformAttributes = PlatformAudioAttributes.Builder()
        .setUsage(PlatformAudioAttributes.USAGE_MEDIA)
        .setContentType(PlatformAudioAttributes.CONTENT_TYPE_MOVIE)
        .build()

    val format51 = AudioFormat.Builder()
        .setEncoding(AudioFormat.ENCODING_PCM_16BIT)
        .setChannelMask(AudioFormat.CHANNEL_OUT_5POINT1)
        .build()

    return spatializer.canBeSpatialized(platformAttributes, format51)
}
```

### Avoid common Googlebook integration pitfalls

Watch for these issues when bringing a mobile media player to Googlebook:

- **Omitting multi-channel renditions on non-TV devices** : Some streaming backends filter out 5.1 or 7.1 tracks when the client isn't Android TV. Keep multi-channel renditions in your HLS or DASH manifests so Media3 can select them when `Spatializer` is active.
- **Using channel index masks or 4-channel layouts** : Always declare a standard positional channel mask such as `CHANNEL_OUT_5POINT1` or `CHANNEL_OUT_7POINT1_SURROUND`. Channel index masks omit speaker geometry, and some hardware spatializers require at least six positional channels (5.1) instead of four-channel `CHANNEL_OUT_QUAD`. Always check individual formats with [`canBeSpatialized`](https://developer.android.com/reference/kotlin/android/media/Spatializer.md.txt#canBeSpatialized(android.media.AudioAttributes,%20android.media.AudioFormat)); on Android 16 (API level 36) and higher, you can also call [`getSpatializedChannelMasks`](https://developer.android.com/reference/kotlin/android/media/Spatializer.md.txt#getSpatializedChannelMasks()) to inspect the widest channel masks the spatializer renders with distinct virtual speaker positions.
- **Double-processing pre-spatialized audio** : If your app already renders its own binaural or object-based mix, call `setIsContentSpatialized(true)` on `AudioAttributes.Builder` so the platform doesn't apply a second spatialization pass. For more information, see [Disabling spatial audio](https://developer.android.com/media/grow/spatial-audio.md.txt#disable).

## Handle desktop multitasking, peripheral switching, and system coexistence

Desktop users resize windows, dock and undock USB-C hubs, switch headphones, and
run background audio alongside productivity apps. Design your spatial audio
lifecycle for continuous playback across these transitions:

- **Scope listeners to playback lifecycles** : Register [`addOnSpatializerStateChangedListener`](https://developer.android.com/reference/kotlin/android/media/Spatializer.md.txt#addOnSpatializerStateChangedListener(java.util.concurrent.Executor,%20android.media.Spatializer.OnSpatializerStateChangedListener)) in a `ViewModel` or `MediaSession` playback service instead of an `Activity`. Free-form window resizing on Googlebook can trigger configuration changes, and keeping the listener with your player prevents dropped callbacks or leaked references. Always call [`removeOnSpatializerStateChangedListener`](https://developer.android.com/reference/kotlin/android/media/Spatializer.md.txt#removeOnSpatializerStateChangedListener(android.media.Spatializer.OnSpatializerStateChangedListener)) when the player releases.
- **Adapt to dynamic availability changes** : Both `isAvailable` and `isEnabled` can toggle mid-playback when the user plugs in an HDMI monitor, toggles Spatial Audio in **Quick Settings \> Audio**, or activates system features such as accessibility audio adjustments or live media translation. Respond to state callbacks without resetting playback position or raising an error.
- **Support background playback and audio switching** : Follow the [Camera and Audio quality guidelines](https://developer.android.com/develop/adaptive-apps/quality-guidelines/adaptive-app-quality/experiences/camera-audio.md.txt) so your app sustains [background playback](https://developer.android.com/develop/adaptive-apps/quality-guidelines/adaptive-app-quality/experiences/camera-audio.md.txt#Audio_Background_Playback) in unfocused windows and provides an in-app [audio switcher](https://developer.android.com/develop/adaptive-apps/quality-guidelines/adaptive-app-quality/experiences/camera-audio.md.txt#Audio_Switcher) when appropriate.

The following example registers a
`Spatializer.OnSpatializerStateChangedListener` that updates player UI state
cleanly on a dedicated executor:

```kotlin
import android.media.Spatializer
import android.os.Build
import androidx.annotation.RequiresApi
import java.util.concurrent.Executor

@RequiresApi(Build.VERSION_CODES.S_V2)
class SpatialAudioMonitor(
    private val spatializer: Spatializer,
    private val callbackExecutor: Executor,
    private val onStateChanged: (isActive: Boolean) -> Unit
) {
    private val listener =
        object : Spatializer.OnSpatializerStateChangedListener {
            override fun onSpatializerEnabledChanged(
                spat: Spatializer,
                enabled: Boolean
            ) {
                onStateChanged(enabled && spat.isAvailable)
            }

            override fun onSpatializerAvailableChanged(
                spat: Spatializer,
                available: Boolean
            ) {
                onStateChanged(available && spat.isEnabled)
            }
        }

    fun start() {
        spatializer.addOnSpatializerStateChangedListener(
            callbackExecutor,
            listener
        )
        onStateChanged(spatializer.isEnabled && spatializer.isAvailable)
    }

    fun stop() {
        spatializer.removeOnSpatializerStateChangedListener(listener)
    }
}
```

## Web apps and hybrid desktop experiences

Native Android apps using Jetpack Media3, `AudioTrack`, or AAudio pass
positional 5.1 and 7.1 tracks directly into the Googlebook platform spatializer,
enabling both transaural built-in speaker rendering and binaural headphone
rendering.

By contrast, media played inside a desktop browser tab is typically decoded to
stereo or spatialized within the browser's Web Audio `PannerNode` pipeline
rather than routed through Android's multi-channel `Spatializer` hardware path.

If your streaming service offers both a web player and an adaptive Android app,
configure [Continue On](https://developer.android.com/develop/better-together/continue-on.md.txt) with app-to-app handoff on Googlebook. When users pick
up a movie or album from their phone on Googlebook, launching your native
adaptive app instead of a browser tab delivers the full multi-channel Spatial
Audio experience. For more information, see [Support cross-device continuity
on Googlebook](https://developer.android.com/develop/adaptive-apps/guides/googlebook/cross-device-continuity).

## Test and verify Spatial Audio on Googlebook

You can verify Spatial Audio end to end on a Googlebook in a few minutes over
ADB. If you haven't paired your device yet, see
[ADB debugging on Googlebook](https://developer.android.com/develop/adaptive-apps/guides/googlebook/adb-debugging.md.txt).

### Inspect platform state with ADB

1. On your Googlebook, open **Settings \> Device \& accessories \> Sound \> Spatial
   audio** (or **Quick Settings \> Audio** ) and turn on **Spatial audio**.
2. Start playback of a 5.1 or 7.1 multi-channel track in your app using `USAGE_MEDIA` or `USAGE_GAME`.
3. Inspect the active spatializer state from your workstation or on-device
   Linux terminal:

   ```bash
   adb shell dumpsys audio | grep -A 30 "Spatial audio"
   ```
4. Confirm that `mHasSpatializerEffect` and `isSpatializerEnabled` are `true`,
   that `mState:5` (`STATE_ENABLED_AVAILABLE`) and `mSpatLevel:1`
   (`SPATIALIZER_IMMERSIVE_LEVEL_MULTICHANNEL`) appear under
   `SpatializerHelper:`, that `spatialized speaker masks` lists your track's
   layout (for example, `5.1` and `7.1`), that
   `supports binaural:true / transaural:true` is reported, and that
   `mSpatOutput` is non-zero:

       # Spatial audio
       mHasSpatializerEffect:true (effect present)
       isSpatializerEnabled:true (routing dependent)
       SpatializerHelper:
         mState:5
         mSpatLevel:1
         mCapableSpatLevel:1
         spatialized speaker masks: 5.1 7.1
         supports binaural:true / transaural:true
         mSpatOutput:13

5. Check `## Spatial audio events` immediately following `SpatializerHelper:`
   in `dumpsys audio` for
   `Enabling Spatial Audio since enabled for media device:` showing the active
   output device (`speaker` uses transaural rendering; `wired_headset`,
   `wired_headphone`, or `usb_headset` uses binaural rendering). You can also
   inspect the `Spatializer:` section of `adb shell dumpsys media.audio_policy`
   to confirm `mSpatializationModes: [ BINAURAL TRANSAURAL ]`,
   `mSpatializedChannelMasks`, and `Num Active Tracks: 1` during active
   multi-channel playback.

### Desktop transition checklist

Before shipping, validate these four desktop audio transitions during active
5.1 or 7.1 playback:

- **Built-in speakers**: Confirm multi-channel playback activates transaural spatial rendering with clear dialogue and balanced surround imaging.
- **Wired headphone hotplug**: Plug in and unplug 3.5 mm or USB-C headphones. Verify that rendering transitions cleanly between transaural and binaural modes without stalling playback.
- **External display docking** : Route audio to an HDMI or DisplayPort monitor. Confirm your app handles `onSpatializerAvailableChanged(false)` and falls back smoothly without distortion.
- **Free-form windowing and backgrounding** : Resize the app window across window size classes and focus another desktop window. Confirm playback continues smoothly and your `Spatializer` listener stays registered.

## Additional resources

- [Spatial Audio](https://developer.android.com/media/grow/spatial-audio.md.txt)
- [Overview of Media3 ExoPlayer](https://developer.android.com/media/media3/exoplayer.md.txt)
- [Track selection in ExoPlayer](https://developer.android.com/media/media3/exoplayer/track-selection.md.txt)
- [Build adaptive apps for Googlebook](https://developer.android.com/develop/adaptive-apps/guides/googlebook/overview.md.txt)
- [Support cross-device continuity on Googlebook](https://developer.android.com/develop/adaptive-apps/guides/googlebook/cross-device-continuity.md.txt)
- [ADB debugging on Googlebook](https://developer.android.com/develop/adaptive-apps/guides/googlebook/adb-debugging.md.txt)
- [Camera and Audio quality guidelines](https://developer.android.com/develop/adaptive-apps/quality-guidelines/adaptive-app-quality/experiences/camera-audio.md.txt)
- [Desktop app quality guidelines](https://developer.android.com/develop/adaptive-apps/quality-guidelines/adaptive-app-quality/experiences/desktop.md.txt)