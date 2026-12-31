---
title: https://developer.android.com/media/grow/spatial-audio
url: https://developer.android.com/media/grow/spatial-audio
source: md.txt
---

> Documentation index: https://developer.android.com/media/grow/llms.txt

Spatial Audio is an immersive audio experience that puts your users at the
center of the action, making your content sound more realistic. The platform
spatializes audio to create a multi-speaker surround sound effect over
compatible headphones using binaural rendering, or over supported built-in
speakers on devices such as tablets, foldables, and Googlebooks using transaural
crosstalk cancellation.

For example, in a movie, the sound from a car might start behind the user, move
forward, and trail off into the distance. In a video chat, voices can be
separated and placed around the user, making it easier to identify speakers.

If your content uses a supported audio format, you can add spatial audio to your
app starting with Android 13 (API level 33). For desktop routing, multitasking,
and testing guidance on Googlebook laptops, see
[Spatial Audio on Googlebook](https://developer.android.com/develop/adaptive-apps/guides/googlebook/spatial-audio.md.txt).

## Why support spatial audio

Keeping multi-channel positional audio (such as 5.1 or 7.1) in your app instead
of collapsing playback to stereo-only streams lets the Android audio framework
optimize rendering and fallback for each listening device:

- **Wider, more immersive sound on headphones and built-in speakers**: On compatible headphones, the platform applies binaural rendering (with optional head tracking on supported headsets). On supported built-in speakers (such as on tablets, foldables, and Googlebooks), hardware-tuned transaural crosstalk cancellation expands the soundstage beyond the physical speaker spacing without requiring headphones.
- **Platform-managed rendering without custom per-device DSP** : You don't need to bundle proprietary virtualization libraries or tune digital signal processing (DSP) filters for individual form factors. Deliver standard positional multi-channel PCM using Jetpack Media3, `AudioTrack`, or AAudio, and the platform applies the appropriate rendering mode for the active output.
- **Standards-compliant multi-channel downmixing on fallback**: When your app outputs multi-channel positional PCM while spatialization is inactive (for example, if the user turns off spatial audio, routes to an unsupported stereo sink, or sends a layout with fewer channels than the device spatializes), Android's built-in downmixer folds center-channel dialogue, low-frequency effects (LFE), surround, and height channels into stereo using an ITU-R BS.775-2 and ATSC A/52 matrix instead of dropping channels to front-left and front-right.
- **Automatic adaptation with minimal integration effort** : Apps using Jetpack Media3 (`DefaultTrackSelector`) automatically choose multi-channel tracks when spatial audio is active and switch back to stereo when routing changes or the user turns spatial audio off, saving bandwidth without custom switching logic.

> [!NOTE]
> **Note:** By default, platform spatialization and built-in speaker crosstalk cancellation apply only to eligible multi-channel positional audio, not to 2-channel stereo tracks. Stereo content continues to play through the standard output path unchanged.

## Query for capabilities

Use the [`Spatializer`](https://developer.android.com/reference/android/media/Spatializer.md.txt) class to
query the device's spatialization capabilities and behavior. Start by retrieving
an instance of the `Spatializer` from the
[`AudioManager`](https://developer.android.com/reference/android/media/AudioManager.md.txt#getSpatializer()):


```kotlin
val spatializer = audioManager.spatializer
```

<br />

After you get the `Spatializer`, check for the four conditions that must hold
true for the device to output spatialized audio:

| Criteria | Check |
|---|---|
| Does the device support spatialization? | [`getImmersiveAudioLevel()`](https://developer.android.com/reference/android/media/Spatializer.md.txt#getImmersiveAudioLevel()) is not [`SPATIALIZER_IMMERSIVE_LEVEL_NONE`](https://developer.android.com/reference/android/media/Spatializer.md.txt#SPATIALIZER_IMMERSIVE_LEVEL_NONE) |
| Is spatialization available? Availability depends on compatibility with the current audio output routing. | [`isAvailable()`](https://developer.android.com/reference/android/media/Spatializer.md.txt#isAvailable()) is `true` |
| Is spatialization [enabled](https://developer.android.com/media/grow/spatial-audio.md.txt#testing)? | [`isEnabled()`](https://developer.android.com/reference/android/media/Spatializer.md.txt#isEnabled()) is `true` |
| Can an audio track with the [given parameters](https://developer.android.com/media/grow/spatial-audio.md.txt#content) be spatialized? | [`canBeSpatialized()`](https://developer.android.com/reference/android/media/Spatializer.md.txt#canBeSpatialized(android.media.AudioAttributes,%20android.media.AudioFormat)) is `true` |

These conditions might not be met, for example, if spatialization is unavailable
for the current audio track or disabled on the audio output device altogether.

Starting with Android 16 (API level 36), call
[`getSpatializedChannelMasks`](https://developer.android.com/reference/android/media/Spatializer.md.txt#getSpatializedChannelMasks()) to retrieve the
widest positional channel masks that the spatializer renders with individual
virtual speaker positions, such as `CHANNEL_OUT_5POINT1` or
`CHANNEL_OUT_7POINT1_SURROUND`. This helps you pick an optimal multi-channel
rendition without delivering extra channels that the spatializer downmixes.

### Head tracking

With supported headsets, the platform can adjust the audio's
spatialization based on the user's head position. To check if a head tracker is
available for the current audio output routing, call
[`isHeadTrackerAvailable()`](https://developer.android.com/reference/android/media/Spatializer.md.txt#isHeadTrackerAvailable()).

> [!NOTE]
> **Note:** When testing spatial audio with head tracking on Android 13 or later, make sure that the head tracking on the headset you are using is compatible with your mobile device. For example, you can use Pixel Buds Pro with Pixel phones.

## Compatible content

[`Spatializer.canBeSpatialized()`](https://developer.android.com/reference/android/media/Spatializer.md.txt#canBeSpatialized(android.media.AudioAttributes,%20android.media.AudioFormat))
indicates whether audio with the given properties can be spatialized with the
current output device routing. This method takes an [`AudioAttributes`](https://developer.android.com/reference/android/media/AudioAttributes.md.txt)
and an [`AudioFormat`](https://developer.android.com/reference/android/media/AudioFormat.md.txt), both of which are
described in more detail below.

### `AudioAttributes`

An [`AudioAttributes`](https://developer.android.com/reference/android/media/AudioAttributes.md.txt) object
describes the [usage](https://developer.android.com/reference/android/media/AudioAttributes.md.txt#getUsage()) of an
audio stream (for example, [game audio](https://developer.android.com/reference/android/media/AudioAttributes.md.txt#USAGE_GAME)
or [standard media](https://developer.android.com/reference/android/media/AudioAttributes.md.txt#USAGE_MEDIA)),
along with its playback behaviors and [content type](https://developer.android.com/reference/android/media/AudioAttributes.md.txt#getContentType()).

When calling [`canBeSpatialized()`](https://developer.android.com/reference/android/media/Spatializer.md.txt#canBeSpatialized(android.media.AudioAttributes,%20android.media.AudioFormat)), use the same
`AudioAttributes` instance as set for your `Player`. For example, if
you're using the Jetpack Media3 library and haven't customized the
`AudioAttributes`, use [`AudioAttributes.DEFAULT`](https://github.com/androidx/media/blob/50475814f700d08519c88585c9583f2aba5d702e/libraries/common/src/main/java/androidx/media3/common/AudioAttributes.java#L71).

> [!NOTE]
> **Note:** When using the Media3 `AudioAttributes` class, make sure to call [`AudioAttributes.getAudioAttributesV21().audioAttributes`](https://github.com/androidx/media/blob/50475814f700d08519c88585c9583f2aba5d702e/libraries/common/src/main/java/androidx/media3/common/AudioAttributes.java#L48) to obtain the platform's equivalent `AudioAttributes`.

#### Disabling spatial audio

To indicate that your content has already been spatialized, call
[`setIsContentSpatialized(true)`](https://developer.android.com/reference/android/media/AudioAttributes.Builder.md.txt#setIsContentSpatialized(boolean))
so that the audio isn't double-processed. Alternatively, adjust the
spatialization behavior to disable spatialization altogether by calling
[`setSpatializationBehavior(AudioAttributes.SPATIALIZATION_BEHAVIOR_NEVER)`](https://developer.android.com/reference/android/media/AudioAttributes.Builder.md.txt#setSpatializationBehavior(int)).

### `AudioFormat`

An [`AudioFormat`](https://developer.android.com/reference/android/media/AudioFormat.md.txt) object describes
details about the format and channel configuration of an audio track.

When instantiating the `AudioFormat` to pass into [`canBeSpatialized()`](https://developer.android.com/reference/android/media/Spatializer.md.txt#canBeSpatialized(android.media.AudioAttributes,%20android.media.AudioFormat)),
set the [encoding](https://developer.android.com/reference/android/media/AudioFormat.Builder.md.txt#setEncoding(int))
to the same as the output format expected from the decoder. You should also set
a [channel mask](https://developer.android.com/reference/android/media/AudioFormat.Builder.md.txt#setChannelMask(int))
that matches your content's channel configuration. Refer to the
[Default spatialization behavior](https://developer.android.com/media/grow/spatial-audio.md.txt#default-behavior) section for guidance on
specific values to use.

## Listen for changes to the `Spatializer`

To listen for changes in the `Spatializer`'s state, you can add a listener
with [`Spatializer.addOnSpatializerStateChangedListener()`](https://developer.android.com/reference/android/media/Spatializer.md.txt#addOnSpatializerStateChangedListener(java.util.concurrent.Executor,%20android.media.Spatializer.OnSpatializerStateChangedListener)).
Similarly, to listen for changes in the availability of a head tracker,
call [`Spatializer.addOnHeadTrackerAvailableListener()`](https://developer.android.com/reference/android/media/Spatializer.md.txt#addOnHeadTrackerAvailableListener(java.util.concurrent.Executor,%20android.media.Spatializer.OnHeadTrackerAvailableListener)).

This can be useful if you want to adjust your track selection during playback
using the listener's callbacks. For example, when a user connects or disconnects their
headset from the device, the [`onSpatializerAvailableChanged`](https://developer.android.com/reference/android/media/Spatializer.OnSpatializerStateChangedListener.md.txt#onSpatializerAvailableChanged(android.media.Spatializer,%20boolean))
callback indicates whether the spatializer effect is available for the new
audio output routing. At this point, you may consider updating your player's
track selection logic to match the device's new capabilities. For details on
ExoPlayer's track selection behavior, refer to the [ExoPlayer and spatial audio](https://developer.android.com/media/grow/spatial-audio.md.txt#exoplayer)
section.

## ExoPlayer and spatial audio

Recent releases of ExoPlayer make it easier to adopt spatial audio. If you use
the standalone ExoPlayer library (package name `com.google.android.exoplayer2`),
version 2.17 configures the platform to output spatialized audio, and version
2.18 introduces [audio channel count constraints](https://developer.android.com/media/grow/spatial-audio.md.txt#channel-count-constraints).
If you use the ExoPlayer module from the Media3 library, (package name
`androidx.media3`), versions [`1.0.0-beta01`](https://developer.android.com/jetpack/androidx/releases/media3.md.txt#1.0.0-beta01)
and newer include these same updates.

After updating your ExoPlayer dependency to the latest release, your app just
needs to include content that can be spatialized.

### Audio channel count constraints

When [all four conditions](https://developer.android.com/media/grow/spatial-audio.md.txt#query) for spatial audio are met, ExoPlayer picks
a multi-channel audio track. If not, ExoPlayer chooses a stereo track instead.
If the `Spatializer` properties change, ExoPlayer
will trigger a new track selection to select an audio track that matches the
current properties. Note that this new track selection may cause a short
rebuffering period.

> [!IMPORTANT]
> **Important:** `DefaultTrackSelector` enables audio channel count constraints by default across all Android versions on non-TV devices, including phones, tablets, foldables, and Googlebooks. On Android 12L (API level 32) and higher, `DefaultTrackSelector` checks `Spatializer` capabilities; on earlier versions of Android, it skips `Spatializer` checks and exempts Dolby surround formats, while non-Dolby multi-channel tracks still fall back to stereo unless you disable the constraints. These constraints don't apply on Android TV, where you can customize track selection as described in [Audio track selection](https://developer.android.com/media/grow/spatial-audio.md.txt#track-selection).

To disable audio channel count constraints, set the track selection parameters
on the player as shown below:


```kotlin
exoPlayer.trackSelectionParameters = DefaultTrackSelector.Parameters.Builder()
    .setConstrainAudioChannelCountToDeviceCapabilities(false)
    .build()
```

<br />

Similarly, you can update an existing track selector's parameters to disable
audio channel count constraints as follows:


```kotlin
val trackSelector = DefaultTrackSelector(context)
// ...
trackSelector.parameters = trackSelector.buildUponParameters()
    .setConstrainAudioChannelCountToDeviceCapabilities(false)
    .build()
```

<br />

With audio channel count constraints disabled, if content has multiple audio
tracks, ExoPlayer initially selects the track that has the highest number of channels and
is playable from the device. For example, if the content contains a
multi-channel audio track and a stereo audio track, and the device supports
playback of both, ExoPlayer selects the multi-channel track. See the
[Audio track selection](https://developer.android.com/media/grow/spatial-audio.md.txt#track-selection) for details on how to customize this behavior.

### Audio track selection

When ExoPlayer's [audio channel count constraints](https://developer.android.com/media/grow/spatial-audio.md.txt#channel-count-constraints)
behavior is disabled, ExoPlayer does not automatically select an audio track
that matches the properties of the device's spatializer. Instead, you can
customize ExoPlayer's track selection logic by setting track selection
parameters before or during playback. By default, ExoPlayer selects audio
tracks that are the same as the initial track with regards to MIME type
(encoding), channel count, and sample rate.

#### Changing the track selection parameters

To change the ExoPlayer's track selection parameters, use
[`Player.setTrackSelectionParameters()`](https://github.com/androidx/media/blob/50475814f700d08519c88585c9583f2aba5d702e/libraries/common/src/main/java/androidx/media3/common/Player.java#L2146).
Likewise, you can get ExoPlayer's current parameters with
[`Player.getTrackSelectionParameters()`](https://github.com/androidx/media/blob/50475814f700d08519c88585c9583f2aba5d702e/libraries/common/src/main/java/androidx/media3/common/Player.java#L2127).
For example, to select a stereo audio track mid-playback:


```kotlin
exoPlayer.trackSelectionParameters = exoPlayer.trackSelectionParameters
    .buildUpon()
    .setMaxAudioChannelCount(2)
    .build()
```

<br />

Note that changing the track selection parameters mid-playback may cause an
interruption in the playback. More information on tuning the player's track
selection parameters is available in the
[track selection](https://exoplayer.dev/track-selection.html#modifying-track-selection-parameters)
section of the ExoPlayer docs.

## Default spatialization behavior

The default spatialization behavior in Android includes the following behaviors
that may be customized by OEMs:

- Only multi-channel content is spatialized, not stereo content.
  If you do not use ExoPlayer, depending on the format of your multi-channel
  audio content, you may need to configure the [maximum number of channels](https://developer.android.com/reference/android/media/MediaFormat.md.txt#KEY_MAX_OUTPUT_CHANNEL_COUNT)
  that can be output by an audio decoder to a large number. This ensures that
  the audio decoder outputs multi-channel PCM for the platform to spatialize.


  ```kotlin
  val mediaFormat = MediaFormat()
  mediaFormat.setInteger(MediaFormat.KEY_MAX_OUTPUT_CHANNEL_COUNT, 99)
  ```

  <br />

  For an example in action, see ExoPlayer's [`MediaCodecAudioRenderer.java`](https://github.com/androidx/media/blob/50475814f700d08519c88585c9583f2aba5d702e/libraries/exoplayer/src/main/java/androidx/media3/exoplayer/audio/MediaCodecAudioRenderer.java#L859). To turn spatialization off yourself, regardless of OEM
  customization, see [Disabling spatial audio](https://developer.android.com/media/grow/spatial-audio.md.txt#disable).
- [`AudioAttributes`](https://developer.android.com/media/grow/spatial-audio.md.txt#audio-attributes): Audio is eligible for spatialization
  if the [`usage`](https://developer.android.com/reference/android/media/AudioAttributes.Builder.md.txt#setUsage(int))
  is set to either [`USAGE_MEDIA`](https://developer.android.com/reference/android/media/AudioAttributes.md.txt#USAGE_MEDIA)
  or [`USAGE_GAME`](https://developer.android.com/reference/android/media/AudioAttributes.md.txt#USAGE_GAME).

- [`AudioFormat`](https://developer.android.com/media/grow/spatial-audio.md.txt#audio-format): Use a positional channel mask that
  contains at least the
  [`AudioFormat.CHANNEL_OUT_QUAD`](https://developer.android.com/reference/android/media/AudioFormat.md.txt#CHANNEL_OUT_QUAD) channels
  (front-left, front-right, back-left, and back-right) for the audio to be
  eligible for spatialization. Many device spatializer implementations require
  at least six positional channels (such as
  [`AudioFormat.CHANNEL_OUT_5POINT1`](https://developer.android.com/reference/android/media/AudioFormat.md.txt#CHANNEL_OUT_5POINT1) or
  [`AudioFormat.CHANNEL_OUT_7POINT1_SURROUND`](https://developer.android.com/reference/android/media/AudioFormat.md.txt#CHANNEL_OUT_7POINT1_SURROUND))
  to render spatial audio instead of downmixing to stereo. Avoid channel index
  masks (which lack speaker position metadata) and query
  [`canBeSpatialized`](https://developer.android.com/reference/android/media/Spatializer.md.txt#canBeSpatialized(android.media.AudioAttributes,%20android.media.AudioFormat)) or
  [`getSpatializedChannelMasks`](https://developer.android.com/reference/android/media/Spatializer.md.txt#getSpatializedChannelMasks()) to verify device
  support. In the following example, `AudioFormat.CHANNEL_OUT_5POINT1` is used
  for a 5.1 audio track. For a stereo audio track, use
  [`AudioFormat.CHANNEL_OUT_STEREO`](https://developer.android.com/reference/android/media/AudioFormat.md.txt#CHANNEL_OUT_STEREO).

  If you use Media3, call
  [`Util.getAudioTrackChannelConfig`](https://github.com/androidx/media/blob/50475814f700d08519c88585c9583f2aba5d702e/libraries/common/src/main/java/androidx/media3/common/util/Util.java#L1720) to convert
  a channel count to a positional channel mask.

  Set the encoding to
  [`AudioFormat.ENCODING_PCM_16BIT`](https://developer.android.com/reference/android/media/AudioFormat.md.txt#ENCODING_PCM_16BIT) (or
  [`AudioFormat.ENCODING_PCM_FLOAT`](https://developer.android.com/reference/android/media/AudioFormat.md.txt#ENCODING_PCM_FLOAT)) if your
  decoder outputs multi-channel PCM. Common immersive source formats include
  Dolby Digital Plus with Atmos (`AudioFormat.ENCODING_E_AC3_JOC`), AC-4
  (`AudioFormat.ENCODING_AC4`), and Immersive Audio Model and Formats (IAMF)
  streams decoded to multi-channel PCM.


  ```kotlin
  val audioFormat = AudioFormat.Builder()
      .setEncoding(AudioFormat.ENCODING_PCM_16BIT)
      .setChannelMask(AudioFormat.CHANNEL_OUT_5POINT1)
      .build()
  ```

  <br />

## Test spatial audio

Verify that spatial audio is turned on for your test device:

- For wired headsets on phones and tablets, go to **Settings \> Sound \&
  vibration \> Spatial audio**.
- For wireless headsets on phones and tablets, go to **Settings \> Connected
  devices** , select the settings icon for your wireless device, and turn on **Spatial audio**.
- For Googlebook built-in speakers and wired or USB-C headphones, go to **Settings \> Device \& accessories \> Sound \> Spatial audio** or open **Quick
  Settings \> Audio**.

To check Spatial Audio availability and capabilities for the current routing,
inspect the Spatial audio section of `adb shell dumpsys audio` while
multi-channel playback is active:

```bash
adb shell dumpsys audio | grep -A 30 "Spatial audio"
```

Verify that the output shows the spatializer effect is present, enabled for the
current route (`mState:5` indicates enabled and available; `mSpatLevel:1`
indicates multi-channel spatialization), lists your spatialized channel layouts
(such as `5.1` and `7.1`), supports the expected mode (`transaural` for built-in
speakers or `binaural` for headphones), and reports a non-zero `mSpatOutput`:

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

To verify the routed output device, check `## Spatial audio events` immediately
following `SpatializerHelper:` in `dumpsys audio` for
`Enabling Spatial Audio since enabled for media device:` (`speaker` uses
transaural rendering; `wired_headset`, `wired_headphone`, or `usb_headset` uses
binaural rendering). You can also inspect the `Spatializer:` section of
`adb shell dumpsys media.audio_policy` to confirm supported
`mSpatializationModes: [ BINAURAL TRANSAURAL ]`, `mSpatializedChannelMasks`, and
`Num Active Tracks: 1` during active multi-channel playback.