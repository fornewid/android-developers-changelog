---
title: https://developer.android.com/media/ai-enhancement/studio-sound/media3
url: https://developer.android.com/media/ai-enhancement/studio-sound/media3
source: md.txt
---

> Documentation index: https://developer.android.com/media/llms.txt

This page shows how to use Studio Sound in a Media3 app to separate a recorded
clip's audio into stems---individual tracks for speech, music, noise, and other
sounds---and then preview and export a remix of those stems. Studio Sound runs
on-device AI in Google Play services. For an overview of Studio Sound
capabilities, scenarios, and requirements, see the [Studio Sound
overview](https://developer.android.com/media/ai-enhancement/studio-sound/overview).

Media3 is the recommended way to add Studio Sound to your app. Media3
integrates Studio Sound through [`StudioSoundAudioProcessor`](https://developer.android.com/reference/androidx/media3/effect/playservices/StudioSoundAudioProcessor.md.txt) in the
[`media3-effect-play-services`](https://developer.android.com/reference/androidx/media3/effect/playservices/package-summary.md.txt) module. You can use it
with [`Transformer`](https://developer.android.com/reference/androidx/media3/transformer/Transformer.md.txt) and [`CompositionPlayer`](https://developer.android.com/reference/androidx/media3/transformer/CompositionPlayer.md.txt)
to separate, preview, and export remixed audio with the
[`Composition`](https://developer.android.com/reference/androidx/media3/transformer/Composition.md.txt) APIs. Media3 extracts and decodes the media,
converts the audio to the PCM format that Studio Sound requires, and exports the
remix in a variety of encodings and containers. Media3 also manages the Studio
Sound session for you, including the module download, error handling, and
release.

Only if a strong technical limitation prevents your app from using Media3, see
the advanced guide [Separate audio with the Studio Sound API in Google Play
services](https://developer.android.com/media/ai-enhancement/studio-sound/play-services).

> [!NOTE]
> **Note:** `StudioSoundAudioProcessor` is annotated with [`@ExperimentalApi`](https://developer.android.com/reference/androidx/media3/common/util/ExperimentalApi.md.txt), and other APIs on this page are annotated with [`@UnstableApi`](https://developer.android.com/reference/androidx/media3/common/util/UnstableApi.md.txt) or `@ExperimentalApi`. These APIs might change in future releases.

## How it works

Media3 exposes two operations for sound separation:

1. **Separation** : `Transformer` uses `StudioSoundAudioProcessor` to classify and separate an audio stream into a single output file that contains up to 8 interleaved stems. After the export finishes, [`StudioSoundAudioProcessor.getResults`](https://developer.android.com/reference/androidx/media3/effect/playservices/StudioSoundAudioProcessor.md.txt#getResults()) provides a [`SeparationResult`](https://developer.android.com/reference/androidx/media3/effect/playservices/StudioSoundAudioProcessor.SeparationResult.md.txt) for each stem with its classification label and its channel index or indexes in the output file.
2. **Remixing** : Add the output of the separation operation to your [`Composition`](https://developer.android.com/reference/androidx/media3/transformer/Composition.md.txt) as an [`EditedMediaItem`](https://developer.android.com/reference/androidx/media3/transformer/EditedMediaItem.md.txt), and use [`ChannelMixingAudioProcessor`](https://developer.android.com/reference/androidx/media3/common/audio/ChannelMixingAudioProcessor.md.txt) to set the gain of each stem. You can then preview the `Composition` with `CompositionPlayer`, export it to a file with `Transformer`, or both.

## Before you begin

`StudioSoundAudioProcessor` is available starting in Media3 `1.12.0`. Add the
following dependencies to your app module's `build.gradle.kts` file, and keep
all Media3 modules on the same version:

```kotlin
dependencies {
    implementation("androidx.media3:media3-effect-play-services:$media3Version")
    implementation("androidx.media3:media3-transformer:$media3Version")
    implementation("androidx.media3:media3-muxer:$media3Version")
}
```

For brevity, the examples on this page omit imports and opt-in annotations.
They also await `ListenableFuture` results with `kotlinx-coroutines-guava`.

[`StudioSoundAudioProcessor.create`](https://developer.android.com/reference/androidx/media3/effect/playservices/StudioSoundAudioProcessor.md.txt#create(android.content.Context)) checks whether the device
supports Studio Sound and downloads the Google Play services module if needed.
To check device support before you show Studio Sound UI controls, or to show
download progress while the module installs, use
[`StudioSoundClient`](https://developers.google.com/android/reference/com/google/android/gms/media/effect/studiosound/StudioSoundClient) as shown in [Check device
compatibility and module availability](https://developer.android.com/media/ai-enhancement/studio-sound/play-services#check-compatibility).

## Separate audio into stems

To separate an audio stream, add `StudioSoundAudioProcessor` to the
[`Effects`](https://developer.android.com/reference/androidx/media3/transformer/Effects.md.txt) of an [`EditedMediaItem`](https://developer.android.com/reference/androidx/media3/transformer/EditedMediaItem.md.txt), and export
the item with `Transformer`.

`StudioSoundAudioProcessor` outputs 8 interleaved channels for mono input or 16
interleaved channels for stereo input, encoded as 16-bit PCM. Use
[`WavMuxer`](https://developer.android.com/reference/androidx/media3/muxer/WavMuxer.md.txt) to export the separated stems into a WAV file.

1. Create the processor. `StudioSoundAudioProcessor.create` checks device
   support and installs the Google Play services module if needed. The future
   fails if the device isn't supported or the install fails.

   ```kotlin
   val separator = StudioSoundAudioProcessor.create(context).await()
   ```
2. Add the processor to the list of audio processors of an `EditedMediaItem`.
   Studio Sound processes only the audio, which `Transformer` saves to a
   temporary WAV file. Remove the item's video to prevent `Transformer` from
   processing any video track.

   ```kotlin
   val editedMediaItem = EditedMediaItem.Builder(MediaItem.fromUri(inputUri))
       .setRemoveVideo(true)
       .setEffects(Effects(listOf(separator), emptyList()))
       .build()
   ```
3. Export the stems as raw PCM audio in a WAV file. `WavMuxerFactory` is a
   [`Muxer.Factory`](https://developer.android.com/reference/androidx/media3/muxer/Muxer.Factory.md.txt) that creates a `WavMuxer` for the output
   path.

   ```kotlin
   class WavMuxerFactory : Muxer.Factory {
       @Throws(MuxerException::class)
       override fun create(path: String): Muxer =
           try {
               WavMuxer(SeekableMuxerOutput.of(path))
           } catch (e: IOException) {
               throw MuxerException("Couldn't open the WAV output file.", e)
           }

       override fun getSupportedSampleMimeTypes(trackType: @C.TrackType Int): ImmutableList<String> =
           ImmutableList.of(MimeTypes.AUDIO_RAW)
   }

   val transformer = Transformer.Builder(context)
       // Studio Sound outputs samples only after it reads the entire audio track.
       .setMaxDelayBetweenMuxerSamplesMs(C.TIME_UNSET)
       .setAudioMimeType(MimeTypes.AUDIO_RAW)
       .setMuxerFactory(WavMuxerFactory())
       .addListener(object : Transformer.Listener {
           override fun onCompleted(composition: Composition, exportResult: ExportResult) {
               // getResults() returns the stems after processing completes.
               val stems: List<SeparationResult> = checkNotNull(separator.results)
           }

           override fun onError(
               composition: Composition,
               exportResult: ExportResult,
               exportException: ExportException
           ) {
               // Handle the error.
           }
       })
       .build()
   transformer.start(editedMediaItem, separatedAudioPath)
   ```

After the export finishes, `separator.results` returns a `SeparationResult` for
each stem that Studio Sound detected. Each `SeparationResult` contains:

- `label`: The stem's audio type, one of the [`StudioSoundAudioProcessor.AudioType`](https://developer.android.com/reference/androidx/media3/effect/playservices/StudioSoundAudioProcessor.AudioType.md.txt) constants, such as `AUDIO_TYPE_SPEECH`.
- `channelIndices`: The channel indexes of the stem in the separated WAV file (one channel for mono input, or two contiguous channels for stereo input). Channels that aren't covered by any `SeparationResult` are empty. Ignore them.

Delete the temporary WAV file after you export the remix, or if the separation
export fails or is canceled.

## Remix the stems

To remix the stems, build a `Composition` from the separated stems and, if the
input has a video track, the original video. Apply a
`ChannelMixingAudioProcessor` to the `EditedMediaItem` that contains the
separated stems. The processor uses a [`ChannelMixingMatrix`](https://developer.android.com/reference/androidx/media3/common/audio/ChannelMixingMatrix.md.txt)
that scales each stem's channels by its gain and mixes the 8 or 16 separated
channels back down to the input's channel count.

1. Build a `ChannelMixingMatrix` from the stems and a list of gains, one per
   stem. Each stem writes its own channels, so stems with the same audio type,
   such as two `SPEECH` stems, can have different gains. Coefficients are in
   row-major order, with one row per input channel. Channels that don't belong
   to a stem stay silent.

   ```kotlin
   fun buildMixingMatrix(
       stems: List<SeparationResult>,
       separatedChannelCount: Int,
       gains: List<Float>
   ): ChannelMixingMatrix {
       val outputChannelCount = stems.first().channelIndices.size
       val coefficients = FloatArray(separatedChannelCount * outputChannelCount)
       stems.forEachIndexed { index, stem ->
           val gain = gains.getOrElse(index) { 1f }
           stem.channelIndices.forEachIndexed { outputChannel, inputChannel ->
               coefficients[inputChannel * outputChannelCount + outputChannel] = gain
           }
       }
       return ChannelMixingMatrix(separatedChannelCount, outputChannelCount, coefficients)
   }
   ```
2. Build a `Composition` with an audio-only sequence for the separated stems.
   If the input has a video track, add a video-only sequence for the original
   video.

   ```kotlin
   fun buildRemixComposition(
       videoUri: Uri?,
       separatedAudioUri: Uri,
       durationUs: Long,
       stems: List<SeparationResult>,
       gains: List<Float>
   ): Composition {
       // 8 output channels for mono input, 16 for stereo.
       val separatedChannelCount = 8 * stems.first().channelIndices.size
       val mixer = ChannelMixingAudioProcessor().apply {
           putChannelMixingMatrix(buildMixingMatrix(stems, separatedChannelCount, gains))
       }
       val sequences = mutableListOf<EditedMediaItemSequence>()
       if (videoUri != null) {
           val video = EditedMediaItem.Builder(MediaItem.fromUri(videoUri))
               .setRemoveAudio(true)
               .setDurationUs(durationUs)
               .build()
           sequences += EditedMediaItemSequence.withVideoFrom(listOf(video))
       }
       val audio = EditedMediaItem.Builder(MediaItem.fromUri(separatedAudioUri))
           .setDurationUs(durationUs)
           .setEffects(Effects(listOf(mixer), emptyList()))
           .build()
       sequences += EditedMediaItemSequence.withAudioFrom(listOf(audio))
       return Composition.Builder(sequences).build()
   }
   ```
3. Preview the remix, export it, or both:

   - **Preview** : Play the `Composition` with `CompositionPlayer`. When the
     gains change, build a new `Composition` and pass it to `setComposition`
     at the current playback position. Call `player.release()` when the
     preview ends.

     ```kotlin
     val player = CompositionPlayer.Builder(context).build()
     player.setComposition(buildRemixComposition(videoUri, separatedAudioUri, durationUs, stems, gains))
     player.prepare()
     player.play()

     fun onGainsChanged(newGains: List<Float>) {
         val remix = buildRemixComposition(videoUri, separatedAudioUri, durationUs, stems, newGains)
         player.setComposition(remix, player.currentPosition)
     }
     ```
   - **Export** : Export the final `Composition` with `Transformer`.

     ```kotlin
     val finalRemix = buildRemixComposition(videoUri, separatedAudioUri, durationUs, stems, finalGains)
     val transformer = Transformer.Builder(context).addListener(exportListener).build()
     transformer.start(finalRemix, outputPath)
     ```

## Limitations

In addition to the general [Studio Sound requirements and
limitations](https://developer.android.com/media/ai-enhancement/studio-sound/overview#requirements), each `StudioSoundAudioProcessor` instance
isn't reusable and can process only one input stream. Create a new instance for
each clip that you separate.