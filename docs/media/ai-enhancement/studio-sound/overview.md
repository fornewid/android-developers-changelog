---
title: https://developer.android.com/media/ai-enhancement/studio-sound/overview
url: https://developer.android.com/media/ai-enhancement/studio-sound/overview
source: md.txt
---

> Documentation index: https://developer.android.com/media/llms.txt

Studio Sound is an on-device AI feature for audio separation and denoising.
Studio Sound helps creators get clearer audio from recordings made in noisy
environments, so your users spend less time on manual audio cleanup and costly
re-recording sessions. Because all inference runs on the device in Google Play
services, the audio that your app passes to Studio Sound isn't sent to Google
servers.

[Studio Sound in Jetpack Media3](https://developer.android.com/media/ai-enhancement/studio-sound/media3.md.txt) is the recommended way to add Studio
Sound to your app. Media3 extracts and decodes the encoded media, converts the
audio to the PCM format that Studio Sound requires, and remixes and exports the
stems in a variety of encodings and containers. Media3 also manages the Studio
Sound session for you, including the module download and installation, error
handling, and release. Use the Studio Sound API in Google Play services
directly only if a strong technical limitation prevents your app from using
Media3. For more information, see
[Choose an integration path](https://developer.android.com/media/ai-enhancement/studio-sound/overview.md.txt#choose-integration).

> [!WARNING]
> **Beta:** Studio Sound in Media3 is [experimental](https://developer.android.com/reference/androidx/media3/common/util/ExperimentalApi.md.txt), and the Studio Sound API in Google Play services is in beta. Both APIs might change in future versions of the libraries.

## Understand core audio separation capabilities

Studio Sound analyzes an audio stream and separates it into up to eight tracks,
called *stems* , that each contain a different type of content. Each stem is
labeled with one of seven audio types: `SPEECH`, `CROWD`, `MUSIC`, `NATURE`,
`WIND`, `NOISE`, or `UNSPECIFIED`. `UNSPECIFIED` stems contain sounds that
don't fit the other types. Your app can control each stem individually to make
certain content more or less prominent in the audio stream.

Studio Sound returns only the stems that it detects in each clip and drops
near-silent stems. It can also return more than one stem with the same audio
type, such as two `SPEECH` stems for two speakers. Each stem has the same
channel count, sample rate, and length as the input.

## Explore real-world audio editing scenarios

Your app can use the separated stems for one-tap fixes, such as muting all
background noise, and for detailed mixing of individual stems. The following
table shows examples for challenging field recordings, such as videos that
users capture with an in-app camera:

| Recording scenario | Detected audio type stems | Editing outcome |
|---|---|---|
| Cooking indoors | `SPEECH` (creator's voice) `MUSIC` (background speaker) `NOISE` (range hood, chopping, kitchen clatter) | **Option 1** : Mute only `NOISE` (range hood, chopping, and kitchen clatter) while keeping `SPEECH` and subtle `MUSIC` for natural ambience. **Option 2** : Mute both `NOISE` and `MUSIC` to isolate clean `SPEECH`. |
| Highway driving | `SPEECH` (driver's voice) `MUSIC` (car radio) `NOISE` (traffic and road noise) | **Option 1** : Lower the gain of `NOISE` (traffic and road noise) and `MUSIC` to keep natural road ambience while improving the intelligibility of `SPEECH`. **Option 2** : Mute `NOISE` and `MUSIC` while preserving clear `SPEECH`. |
| Outdoor walking | `SPEECH` (creator's voice) `NATURE` (birds, water, leaves) `WIND` (wind turbulence) `NOISE` (traffic, sirens) | **Option 1** : Mute only `WIND` and `NOISE` (traffic and sirens) while keeping `SPEECH` and `NATURE` sounds for natural outdoor ambience. **Option 2** : Mute `WIND`, `NOISE`, and `NATURE` to isolate clean `SPEECH`. |

The stems in your results can differ from these examples.

## Check the requirements and limitations

Studio Sound has the following requirements and limitations:

- **Android version**: The device must run Android 8.1 (API level 27) or
  higher. This is a device requirement, not your app's minimum SDK version.

- **Supported device** : Studio Sound support varies by device hardware and
  Google Play services, and the set of supported devices can change over
  time. Call [`StudioSoundClient.isDeviceSupported`](https://developers.google.com/android/reference/com/google/android/gms/media/effect/studiosound/StudioSoundClient#isDeviceSupported()) at
  runtime instead of maintaining your own device list. In Media3,
  [`StudioSoundAudioProcessor.create`](https://developer.android.com/reference/androidx/media3/effect/playservices/StudioSoundAudioProcessor.md.txt#create(android.content.Context)) fails on an
  unsupported device. Emulators aren't supported.

- **Network connection**: Studio Sound runs in an optional Google Play
  services module that is downloaded on demand. This requires a network
  connection when your app uses the module for the first time on the device.

- **Audio format**: Studio Sound processes 32-bit float PCM audio, mono or
  stereo, with a sample rate from 8,000 Hz to 48,000 Hz. Media3 also accepts
  other linear PCM encodings and converts them for you.

- **Clip length** : Studio Sound processes clips of up to 2 minutes. To
  process a segment of a longer recording in Media3, [trim the input
  `MediaItem`](https://developer.android.com/media/media3/transformer/transformations#trim). Studio Sound processes each clip independently, so
  stems from consecutive clips aren't guaranteed to join seamlessly.

- **Offline processing**: Studio Sound processes a clip as a batch and
  returns the separated stems only after it reads the whole clip. It doesn't
  separate audio in a real-time pipeline, such as during live playback or
  recording.

- **One session per device**: Only one Studio Sound session can be active on a
  device at a time, across all apps. Media3 releases the session for you after
  it separates a clip, and the service frees the session slot asynchronously.

## Choose an integration path

Use [Studio Sound in Media3](https://developer.android.com/media/ai-enhancement/studio-sound/media3.md.txt). [`Transformer`](https://developer.android.com/reference/androidx/media3/transformer/Transformer.md.txt) runs
[`StudioSoundAudioProcessor`](https://developer.android.com/reference/androidx/media3/effect/playservices/StudioSoundAudioProcessor.md.txt) to separate the audio and export the
stems, and you can preview remixes with
[`CompositionPlayer`](https://developer.android.com/reference/androidx/media3/transformer/CompositionPlayer.md.txt) and export the final media with
`Transformer`. Media3 handles the following for you:

- Extraction and decoding of encoded media.
- Conversion of the audio to the PCM format that Studio Sound requires.
- Studio Sound session management, including the module download and installation, error handling, and release.
- Remixing and exporting the stems into a variety of encodings and containers.

Call the [Studio Sound API in Google Play services](https://developer.android.com/media/ai-enhancement/studio-sound/play-services.md.txt) directly only
if a strong technical limitation prevents your app from using Media3, such as an
existing PCM audio pipeline that can't go through `Transformer`. This is an
advanced and more error-prone integration: your app decodes the audio to 32-bit
float PCM, manages the module download, the session, and its buffers, handles
errors, and remixes and encodes the stems itself.