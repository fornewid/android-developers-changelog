---
title: https://developer.android.com/media/implement/editing-app
url: https://developer.android.com/media/implement/editing-app
source: md.txt
---

> Documentation index: https://developer.android.com/media/implement/llms.txt

The Transformer APIs in Jetpack Media3 are designed to make media editing
performant and reliable. Transformer supports a number of operations, including:

- Modifying a video with trimming, scaling, and rotating
- Adding effects like overlays and filters
- Processing special formats like HDR and slow-motion video
- Exporting a media item after applying edits

This page walks you through some of the key use cases covered by Transformer.
For more details you can head to our full guides on [Media3 Transformer](https://developer.android.com/media/media3/transformer.md.txt).

## Get started

To get started, add a dependency on the Transformer, Effect, and Common modules
of Jetpack Media3:

### Kotlin

```kotlin
implementation("androidx.media3:media3-transformer:1.11.1")
implementation("androidx.media3:media3-effect:1.11.1")
implementation("androidx.media3:media3-common:1.11.1")
```

### Groovy

```groovy
implementation "androidx.media3:media3-transformer:1.11.1"
implementation "androidx.media3:media3-effect:1.11.1"
implementation "androidx.media3:media3-common:1.11.1"
```

Make sure to replace `1.11.1` with your preferred version of the
library. You can refer to the [release notes](https://github.com/androidx/media/tree/release/RELEASENOTES.md) to see the latest
version.

### Important classes

| Class | Purpose |
|---|---|
| [`Transformer`](https://developer.android.com/reference/androidx/media3/transformer/Transformer.md.txt) | Start and stop transformations and check for progress updates on a running transformation. |
| [`EditedMediaItem`](https://developer.android.com/reference/androidx/media3/transformer/EditedMediaItem.md.txt) | Represents a media item to process and the edits to apply to it. |
| [`Composition`](https://developer.android.com/reference/androidx/media3/transformer/Composition.md.txt) | Combines one or more sequences of `EditedMediaItem` instances with composition-level settings and effects. |
| [`CompositionPlayer`](https://developer.android.com/reference/androidx/media3/transformer/CompositionPlayer.md.txt) | Previews a `Composition` in real time before exporting. |
| [`Effects`](https://developer.android.com/reference/androidx/media3/transformer/Effects.md.txt) | A collection of audio and video effects. |

## Configure the output

With `Transformer.Builder`, you can specify the output video and audio MIME
types by calling `setVideoMimeType` and `setAudioMimeType`.

### Transcode between formats

The following code shows how to configure a `Transformer` object to output
H.265/HEVC video and AAC audio:


### Kotlin

```kotlin
val transformer =
  Transformer.Builder(context)
    .setVideoMimeType(MimeTypes.VIDEO_H265)
    .setAudioMimeType(MimeTypes.AUDIO_AAC)
    .build()
```

### Java

```java
Transformer transformer =
    new Transformer.Builder(context)
        .setVideoMimeType(MimeTypes.VIDEO_H265)
        .setAudioMimeType(MimeTypes.AUDIO_AAC)
        .build();
```

<br />

If the input media format already matches the configured output format for audio
or video, Transformer automatically switches to *transmuxing*, that is, copying
the compressed samples from the input container to the output container without
modification. This avoids the computational cost and potential quality loss of
decoding and re-encoding in the same format.

### Set HDR mode

If the input media file is in an HDR format, you can choose between several
modes for how Transformer processes the HDR information. You'll typically use
either `HDR_MODE_KEEP_HDR` or `HDR_MODE_TONE_MAP_HDR_TO_SDR_USING_OPEN_GL` (see
[Tone mapping](https://developer.android.com/media/media3/transformer/tone-mapping.md.txt) for all available HDR modes).

|   | `HDR_MODE_KEEP_HDR` | `HDR_MODE_TONE_MAP_HDR_TO_SDR_USING_OPEN_GL` |
|---|---|---|
| Description | Preserve the HDR data, meaning that the HDR output format is the same as the HDR input format. | Tone-map HDR input to SDR using an OpenGL tone-mapper, meaning that the output format will be in SDR. |
| Support | Supported on API levels 31+ for devices that include an encoder with the [`FEATURE_HdrEditing`](https://developer.android.com/reference/android/media/MediaCodecInfo.CodecCapabilities.md.txt#FEATURE_HdrEditing) capability. | Supported on API levels 29+. |
| Errors | If not supported, attempts to use `HDR_MODE_TONE_MAP_HDR_TO_SDR_USING_OPEN_GL` instead. | If not supported, throws an [`ExportException`](https://developer.android.com/reference/androidx/media3/transformer/ExportException.md.txt). |

On devices that support the required encoding capabilities and run Android 12
(API level 31) or higher, `Transformer` lets you edit HDR videos.
`HDR_MODE_KEEP_HDR` is the default mode when building a `Composition`, as shown
in the following code:


### Kotlin

```kotlin
val videoSequence = EditedMediaItemSequence.withAudioAndVideoFrom(listOf(editedMediaItem))
val composition =
  Composition.Builder(videoSequence).setHdrMode(Composition.HDR_MODE_KEEP_HDR).build()
```

### Java

```java
EditedMediaItemSequence videoSequence =
    EditedMediaItemSequence.withAudioAndVideoFrom(ImmutableList.of(editedMediaItem));
Composition composition =
    new Composition.Builder(videoSequence).setHdrMode(Composition.HDR_MODE_KEEP_HDR).build();
```

<br />

## Prepare a media item

A [`MediaItem`](https://developer.android.com/media/media3/exoplayer/media-items.md.txt) represents an audio or video item in your app. An
`EditedMediaItem` collects a `MediaItem` along with the transformations to apply
to it.

### Trim a video

To remove unwanted portions of a video, you can set custom start and end
positions by adding a `ClippingConfiguration` to the `MediaItem`.


### Kotlin

```kotlin
val clippingConfiguration =
  MediaItem.ClippingConfiguration.Builder()
    .setStartPositionMs(10_000) // start at 10 seconds
    .setEndPositionMs(20_000) // end at 20 seconds
    .build()
val mediaItem =
  MediaItem.Builder().setUri(videoUri).setClippingConfiguration(clippingConfiguration).build()
```

### Java

```java
ClippingConfiguration clippingConfiguration =
    new MediaItem.ClippingConfiguration.Builder()
        .setStartPositionMs(10_000) // start at 10 seconds
        .setEndPositionMs(20_000) // end at 20 seconds
        .build();
MediaItem mediaItem =
    new MediaItem.Builder()
        .setUri(videoUri)
        .setClippingConfiguration(clippingConfiguration)
        .build();
```

<br />

### Use built-in effects

Media3 includes a number of built-in video effects for common transformations,
for example:

| Class | Effect |
|---|---|
| [`Presentation`](https://developer.android.com/reference/androidx/media3/effect/Presentation.md.txt) | Scale the media item by resolution or aspect ratio |
| [`ScaleAndRotateTransformation`](https://developer.android.com/reference/androidx/media3/effect/ScaleAndRotateTransformation.md.txt) | Scale the media item by a multiplier and/or rotate the media item |
| [`Crop`](https://developer.android.com/reference/androidx/media3/effect/Crop.md.txt) | Crop the media item to a smaller or larger frame |
| [`OverlayEffect`](https://developer.android.com/reference/androidx/media3/effect/OverlayEffect.md.txt) | Add a [text](https://developer.android.com/reference/androidx/media3/effect/TextOverlay.md.txt), [image](https://developer.android.com/reference/androidx/media3/effect/DrawableOverlay.md.txt), or [Lottie](https://developer.android.com/reference/androidx/media3/effect/lottie/LottieOverlay.md.txt) overlay on top of the media item |

For audio effects, you can add a sequence of [`AudioProcessor`](https://developer.android.com/reference/androidx/media3/common/audio/AudioProcessor.md.txt) instances that
will transform the raw (PCM) audio data. For example, you can use a
[`ChannelMixingAudioProcessor`](https://developer.android.com/reference/androidx/media3/common/audio/ChannelMixingAudioProcessor.md.txt) with a [`ChannelMixingMatrix`](https://developer.android.com/reference/androidx/media3/common/audio/ChannelMixingMatrix.md.txt) to mix and scale
audio channels.

To use these effects, create an instance of the effect or audio processor, build
an instance of `Effects` with the audio and video effects you want to apply to
the media item, then add the `Effects` object to an `EditedMediaItem`.


### Kotlin

```kotlin
val channelMixingProcessor = ChannelMixingAudioProcessor()
channelMixingProcessor.putChannelMixingMatrix(
  ChannelMixingMatrix.createForConstantGain(
    /* inputChannelCount= */ 2,
    /* outputChannelCount= */ 1,
  )
)
val rotateEffect = ScaleAndRotateTransformation.Builder().setRotationDegrees(60f).build()
val cropEffect = Crop(-0.5f, 0.5f, -0.5f, 0.5f)
val effects = Effects(listOf(channelMixingProcessor), listOf(rotateEffect, cropEffect))

val editedMediaItem = EditedMediaItem.Builder(mediaItem).setEffects(effects).build()
```

### Java

```java
ChannelMixingAudioProcessor channelMixingProcessor = new ChannelMixingAudioProcessor();
channelMixingProcessor.putChannelMixingMatrix(
    ChannelMixingMatrix.createForConstantGain(
        /* inputChannelCount= */ 2, /* outputChannelCount= */ 1));
ScaleAndRotateTransformation rotateEffect =
    new ScaleAndRotateTransformation.Builder().setRotationDegrees(60f).build();
Crop cropEffect = new Crop(-0.5f, 0.5f, -0.5f, 0.5f);
Effects effects =
    new Effects(
        ImmutableList.of(channelMixingProcessor), ImmutableList.of(rotateEffect, cropEffect));

EditedMediaItem editedMediaItem =
    new EditedMediaItem.Builder(mediaItem).setEffects(effects).build();
```

<br />

### Create custom effects

By extending the effects included in Media3, you can create custom effects
specific to your use cases. In the following example, implement
`MatrixTransformation` to zoom the video into filling the frame over the first
second (`1,000,000` microseconds) of playback:


### Kotlin

```kotlin
val zoomEffect = MatrixTransformation { presentationTimeUs ->
  val transformationMatrix = Matrix()
  // Set the scaling factor based on the playback position
  val scale = min(1f, presentationTimeUs / 1_000_000f)
  transformationMatrix.postScale(/* sx= */ scale, /* sy= */ scale)
  transformationMatrix
}

val editedMediaItem =
  EditedMediaItem.Builder(inputMediaItem)
    .setEffects(Effects(listOf(), listOf(zoomEffect)))
    .build()
```

### Java

```java
MatrixTransformation zoomEffect =
    presentationTimeUs -> {
      Matrix transformationMatrix = new Matrix();
      // Set the scaling factor based on the playback position
      float scale = min(1f, presentationTimeUs / 1_000_000f);
      transformationMatrix.postScale(/* sx= */ scale, /* sy= */ scale);
      return transformationMatrix;
    };

EditedMediaItem editedMediaItem =
    new EditedMediaItem.Builder(inputMediaItem)
        .setEffects(new Effects(ImmutableList.of(), ImmutableList.of(zoomEffect)))
        .build();
```

<br />

To further customize the behavior of a video effect using OpenGL shaders,
implement [`GlEffect`](https://developer.android.com/reference/androidx/media3/effect/GlEffect.md.txt) and [`GlShaderProgram`](https://developer.android.com/reference/androidx/media3/effect/GlShaderProgram.md.txt) (for example, by subclassing
[`BaseGlShaderProgram`](https://developer.android.com/reference/androidx/media3/effect/BaseGlShaderProgram.md.txt)). The `queueInputFrame` method is used to process
input frames. See the [Transformer demo app](https://github.com/androidx/media/tree/release/demos/transformer) for examples of custom
OpenGL shader effects.

### Preview effects

You can use [`CompositionPlayer`](https://developer.android.com/reference/androidx/media3/transformer/CompositionPlayer.md.txt) to preview a [`Composition`](https://developer.android.com/reference/androidx/media3/transformer/Composition.md.txt)---including its
video effects, audio processors, clipping, and multi-asset sequences---in real
time before starting the export process. For more details, see
[Preview edits with `CompositionPlayer`](https://developer.android.com/media/media3/transformer/compositionplayer.md.txt).


### Kotlin

```kotlin
val compositionPlayer = CompositionPlayer.Builder(context).build()
compositionPlayer.setComposition(composition)
compositionPlayer.prepare()
compositionPlayer.play()
```

### Java

```java
CompositionPlayer compositionPlayer = new CompositionPlayer.Builder(context).build();
compositionPlayer.setComposition(composition);
compositionPlayer.prepare();
compositionPlayer.play();
```

<br />

Alternatively, for single-item playback with [ExoPlayer](https://developer.android.com/media/media3/exoplayer.md.txt), you can preview video
effects by calling `setVideoEffects` on your `ExoPlayer` instance using the
same `Effect` objects as for the `EditedMediaItem`:


### Kotlin

```kotlin
val player =
  ExoPlayer.Builder(context).build().also { exoPlayer ->
    exoPlayer.setMediaItem(inputMediaItem)
    exoPlayer.setVideoEffects(listOf(zoomEffect))
    exoPlayer.prepare()
  }
```

### Java

```java
ExoPlayer player = new ExoPlayer.Builder(context).build();
player.setMediaItem(inputMediaItem);
player.setVideoEffects(ImmutableList.of(zoomEffect));
player.prepare();
```

<br />

You can also preview audio effects with `ExoPlayer`. When building your
`ExoPlayer` instance, pass in a custom `RenderersFactory` that configures the
player's audio renderers to output audio to an `AudioSink` that uses your
`AudioProcessor` sequence. In the following example, override the
`buildAudioSink` method of a `DefaultRenderersFactory`:


### Kotlin

```kotlin
val player =
  ExoPlayer.Builder(
      context,
      object : DefaultRenderersFactory(context) {
        override fun buildAudioSink(
          context: Context,
          enableFloatOutput: Boolean,
          enableAudioOutputPlaybackParams: Boolean,
        ): AudioSink {
          return DefaultAudioSink.Builder(context)
            .setEnableFloatOutput(enableFloatOutput)
            .setEnableAudioOutputPlaybackParameters(enableAudioOutputPlaybackParams)
            .setAudioProcessors(arrayOf(channelMixingProcessor))
            .build()
        }
      },
    )
    .build()
```

### Java

```java
ExoPlayer player =
    new ExoPlayer.Builder(
            context,
            new DefaultRenderersFactory(context) {
              @Override
              protected AudioSink buildAudioSink(
                  Context context,
                  boolean enableFloatOutput,
                  boolean enableAudioOutputPlaybackParams) {
                return new DefaultAudioSink.Builder(context)
                    .setEnableFloatOutput(enableFloatOutput)
                    .setEnableAudioOutputPlaybackParameters(enableAudioOutputPlaybackParams)
                    .setAudioProcessors(new AudioProcessor[] {channelMixingProcessor})
                    .build();
              }
            })
        .build();
```

<br />

## Start a transformation

Lastly, create a `Transformer` to apply your edits and start exporting the
resulting media item or `Composition`.


### Kotlin

```kotlin
val transformer = Transformer.Builder(context).addListener(listener).build()
transformer.start(editedMediaItem, outputPath)
```

### Java

```java
Transformer transformer = new Transformer.Builder(context).addListener(listener).build();
transformer.start(editedMediaItem, outputPath);
```

<br />

You can similarly cancel the export process if needed with
[`Transformer.cancel()`](https://developer.android.com/reference/androidx/media3/transformer/Transformer.md.txt#cancel()).

### Check for progress updates

`Transformer.start` returns immediately and runs asynchronously. To query the
current progress of a transformation, call [`Transformer.getProgress()`](https://developer.android.com/reference/androidx/media3/transformer/Transformer.md.txt#getProgress(androidx.media3.transformer.ProgressHolder)). This
method takes a `ProgressHolder`, and if the progress state is available, that
is, if the method returns `PROGRESS_STATE_AVAILABLE`, then the provided
`ProgressHolder` will be updated with the current progress percentage.

You can also attach a [listener](https://developer.android.com/reference/androidx/media3/transformer/Transformer.Listener.md.txt) to your `Transformer` to be notified about
completion or error events.