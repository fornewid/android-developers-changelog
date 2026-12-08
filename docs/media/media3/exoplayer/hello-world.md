---
title: https://developer.android.com/media/media3/exoplayer/hello-world
url: https://developer.android.com/media/media3/exoplayer/hello-world
source: md.txt
---

> Documentation index: https://developer.android.com/media/media3/exoplayer/llms.txt

Getting started with [`ExoPlayer`](https://developer.android.com/reference/androidx/media3/exoplayer/ExoPlayer.md.txt) consists of implementing the following
steps:

1. Add ExoPlayer as a dependency to your project.
2. Create an `ExoPlayer` instance.
3. Attach the player to a view (for video output and user input).
4. Prepare the player with a [`MediaItem`](https://developer.android.com/reference/androidx/media3/common/MediaItem.md.txt) to play.
5. Release the player when done.

These steps are described in more detail later. For a complete example, refer to
[`PlayerActivity`](https://github.com/androidx/media/tree/release/demos/main/src/main/java/androidx/media3/demo/main/PlayerActivity.java) in the [main demo app](https://github.com/androidx/media/tree/release/demos/main/).

## Add ExoPlayer as a dependency

To use ExoPlayer in your app, add the required modules and enable Java 8
support.

### Add ExoPlayer modules

The easiest way to get started using AndroidX Media3 is to add gradle
dependencies on the libraries you need in the `build.gradle` file of your app
module.

For example, to depend on ExoPlayer with DASH playback support and UI components
you can add dependencies on the modules like this:

### Kotlin

```kotlin
implementation("androidx.media3:media3-exoplayer:1.11.1")
implementation("androidx.media3:media3-exoplayer-dash:1.11.1")
// Include either the Views or Jetpack Compose UI module
implementation("androidx.media3:media3-ui:1.11.1")
implementation("androidx.media3:media3-ui-compose-material3:1.11.1")
```

### Groovy

```groovy
implementation "androidx.media3:media3-exoplayer:1.11.1"
implementation "androidx.media3:media3-exoplayer-dash:1.11.1"
// Include either the Views or Jetpack Compose UI module
implementation "androidx.media3:media3-ui:1.11.1"
implementation "androidx.media3:media3-ui-compose-material3:1.11.1"
```

where 1.11.1 is your preferred version (the latest version can be
found by consulting the [release notes](https://github.com/androidx/media/tree/release/RELEASENOTES.md)). All modules must be of
the same version.

AndroidX Media3 has library modules that depend on external libraries to provide
additional functionality. Some are available from the Maven repository, whereas
others must be built manually. Browse the [libraries directory](https://github.com/androidx/media/tree/main/libraries)
and see individual READMEs for details.

More information on the library modules that are available can be found on the
[Google Maven AndroidX Media page](https://maven.google.com/web/index.html#androidx.media3).

### Turn on Java 8 support

If not enabled already, you need to turn on at least Java 8 support in all
`build.gradle` files that depend on ExoPlayer, by adding the following to the
`android` section:

```groovy
compileOptions {
  targetCompatibility JavaVersion.VERSION_1_8
}
```

## Create the player

You can create an `ExoPlayer` instance using [`ExoPlayer.Builder`](https://developer.android.com/reference/androidx/media3/exoplayer/ExoPlayer.Builder.md.txt), which
provides a range of customization options. The following code is the simplest
example of creating an instance.


### Kotlin

```kotlin
val player = ExoPlayer.Builder(context).build()
```

### Java

```java
ExoPlayer player = new ExoPlayer.Builder(context).build();
```

<br />

### A note on threading

ExoPlayer instances must be accessed from a single application thread. For the
vast majority of cases, this should be the application's main thread. Using the
application's main thread is a requirement when using ExoPlayer's UI components
or the IMA extension.

The thread on which an ExoPlayer instance must be accessed can be explicitly
specified by passing a [`Looper`](https://developer.android.com/reference/android/os/Looper.md.txt) when creating the player. If no `Looper` is
specified, then the `Looper` of the thread that the player is created on is
used, or if that thread does not have a `Looper`, the `Looper` of the
application's main thread is used. In all cases, the `Looper` of the thread from
which the player must be accessed can be queried using
[`Player.getApplicationLooper`](https://developer.android.com/reference/androidx/media3/common/Player.md.txt#getApplicationLooper()).

> [!NOTE]
> **Note:** If you see [`IllegalStateException`](https://developer.android.com/reference/java/lang/IllegalStateException.md.txt) being thrown with the message "Player is accessed on the wrong thread", then some code in your app is accessing an `ExoPlayer` instance on the wrong thread (the exception's stack trace shows you where).

For more information about ExoPlayer's threading model, see the
[Threading model](https://developer.android.com/reference/androidx/media3/exoplayer/ExoPlayer.md.txt#threading-model) section of the ExoPlayer Javadoc.

## Attach the player to a view

The `media3-ui` library provides a range of prebuilt UI components for media
playback. These include [`PlayerView`](https://developer.android.com/reference/androidx/media3/ui/PlayerView.md.txt), which encapsulates a
[`PlayerControlView`](https://developer.android.com/reference/androidx/media3/ui/PlayerControlView.md.txt), a [`SubtitleView`](https://developer.android.com/reference/androidx/media3/ui/SubtitleView.md.txt), and a [`Surface`](https://developer.android.com/reference/android/view/Surface.md.txt) onto which
video is rendered. A `PlayerView` can be included in your application's layout
xml. For example, to bind the player to the view:


### Kotlin

```kotlin
// Bind the player to the view.
playerView.player = player
```

### Java

```java
// Bind the player to the view.
playerView.setPlayer(player);
```

<br />

Use of Media3's prebuilt UI components is optional. For video apps that
implement their own UI, the target [`SurfaceView`](https://developer.android.com/reference/android/view/SurfaceView.md.txt), [`TextureView`](https://developer.android.com/reference/android/view/TextureView.md.txt),
[`SurfaceHolder`](https://developer.android.com/reference/android/view/SurfaceHolder.md.txt) or `Surface` can be set using Player's
[`setVideoSurfaceView`](https://developer.android.com/reference/androidx/media3/common/Player.md.txt#setVideoSurfaceView(android.view.SurfaceView)), [`setVideoTextureView`](https://developer.android.com/reference/androidx/media3/common/Player.md.txt#setVideoTextureView(android.view.TextureView)),
[`setVideoSurfaceHolder`](https://developer.android.com/reference/androidx/media3/common/Player.md.txt#setVideoSurfaceHolder(android.view.SurfaceHolder)), and [`setVideoSurface`](https://developer.android.com/reference/androidx/media3/common/Player.md.txt#setVideoSurface(android.view.Surface)) methods respectively.
The [`Listener.onCues`](https://developer.android.com/reference/androidx/media3/common/Player.Listener.md.txt#onCues(androidx.media3.common.text.CueGroup)) callback can be used to receive captions that should
be rendered during playback and [`setImageOutput`](https://developer.android.com/reference/androidx/media3/exoplayer/ExoPlayer.md.txt#setImageOutput(androidx.media3.exoplayer.image.ImageOutput)) can be used to receive
decoded images.

For a more comfortable user experience, consider adding the [`keepScreenOn`](https://developer.android.com/reference/android/view/View.md.txt#attr_android:keepScreenOn)
attribute. You can investigate other actions that keep the device awake in the
[background work pages](https://developer.android.com/develop/background-work/background-tasks/awake.md.txt).

```xml
android:keepScreenOn="true"
```

If your app uses Jetpack Compose for its UI, you can use the
[`Player` composable](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/Player.composable.md.txt) from the `media3-ui-compose-material3`
library. `Player` displays video, artwork, subtitles, and prebuilt playback
control slots. Because `showControls` defaults to `false` so controls don't
occlude the video, pass `showControls` (requiring
`@OptIn(UnstableApi::class, ExperimentalApi::class)`) and toggle it when the
user interacts with the player:


```kotlin
// Bind the player to the composable and toggle controls on tap.
var showControls by remember { mutableStateOf(true) }
Player(
  player = player,
  modifier = Modifier.clickable { showControls = !showControls },
  showControls = showControls,
)
```

<br />

Read more about using Media3 UI components and their customization in the
[Getting started guide for Media3 UI modules](https://developer.android.com/media/media3/ui/overview.md.txt), and the
[Material3 Composables guide](https://developer.android.com/media/media3/ui/compose-material3.md.txt).

## Populate the playlist and preparing the player

In ExoPlayer, every piece of media is represented by a `MediaItem`. To play a
piece of media, you need to build a corresponding `MediaItem`, add it to the
player, prepare the player, and call [`play`](https://developer.android.com/reference/androidx/media3/common/Player.md.txt#play()) to start the playback:


### Kotlin

```kotlin
// Build the media item.
val mediaItem = MediaItem.fromUri(videoUri)
// Set the media item to be played.
player.setMediaItem(mediaItem)
// Prepare the player.
player.prepare()
// Start the playback.
player.play()
```

### Java

```java
// Build the media item.
MediaItem mediaItem = MediaItem.fromUri(videoUri);
// Set the media item to be played.
player.setMediaItem(mediaItem);
// Prepare the player.
player.prepare();
// Start the playback.
player.play();
```

<br />

ExoPlayer supports playlists directly, so it's possible to prepare the player
with multiple media items to be played one after the other:


### Kotlin

```kotlin
// Build the media items.
val firstItem = MediaItem.fromUri(firstVideoUri)
val secondItem = MediaItem.fromUri(secondVideoUri)
// Add the media items to be played.
player.addMediaItem(firstItem)
player.addMediaItem(secondItem)
// Prepare the player.
player.prepare()
// Start the playback.
player.play()
```

### Java

```java
// Build the media items.
MediaItem firstItem = MediaItem.fromUri(firstVideoUri);
MediaItem secondItem = MediaItem.fromUri(secondVideoUri);
// Add the media items to be played.
player.addMediaItem(firstItem);
player.addMediaItem(secondItem);
// Prepare the player.
player.prepare();
// Start the playback.
player.play();
```

<br />

The playlist can be updated during playback without the need to prepare the
player again. Read more about populating and manipulating the playlist on the
[Playlists page](https://developer.android.com/guide/topics/media/exoplayer/playlists). Read more about the different options available when
building media items, such as clipping and attaching subtitle files, on the
[Media items page](https://developer.android.com/guide/topics/media/exoplayer/media-items).

> [!NOTE]
> **Note:** Media3 ExoPlayer converts media items to [`MediaSource`](https://developer.android.com/reference/androidx/media3/exoplayer/source/MediaSource.md.txt) instances that it needs internally. Read more about this process and how it can be customized on the [Media sources page](https://developer.android.com/guide/topics/media/exoplayer/media-sources). You can provide a `MediaSource` directly to the player using [`ExoPlayer.setMediaSource(s)`](https://developer.android.com/reference/androidx/media3/exoplayer/ExoPlayer.md.txt#setMediaSource(androidx.media3.exoplayer.source.MediaSource)) and [`ExoPlayer.addMediaSource(s)`](https://developer.android.com/reference/androidx/media3/exoplayer/ExoPlayer.md.txt#addMediaSource(androidx.media3.exoplayer.source.MediaSource)).

## Control the player

Once the player has been prepared, playback can be controlled by calling methods
on the player. Here are some of the most commonly used methods:

- `play` and [`pause`](https://developer.android.com/reference/androidx/media3/common/Player.md.txt#pause()) start and pause playback.
- [`seekTo`](https://developer.android.com/reference/androidx/media3/common/Player.md.txt#seekTo(long)) allows seeking within the media.
- [`hasPreviousMediaItem`](https://developer.android.com/reference/androidx/media3/common/Player.md.txt#hasPreviousMediaItem()), [`hasNextMediaItem`](https://developer.android.com/reference/androidx/media3/common/Player.md.txt#hasNextMediaItem()), [`seekToPrevious`](https://developer.android.com/reference/androidx/media3/common/Player.md.txt#seekToPrevious()), and [`seekToNext`](https://developer.android.com/reference/androidx/media3/common/Player.md.txt#seekToNext()) allow navigating through the playlist.
- [`setRepeatMode`](https://developer.android.com/reference/androidx/media3/common/Player.md.txt#setRepeatMode(int)) controls if and how media is looped.
- [`setShuffleModeEnabled`](https://developer.android.com/reference/androidx/media3/common/Player.md.txt#setShuffleModeEnabled(boolean)) controls playlist shuffling.
- [`setPlaybackParameters`](https://developer.android.com/reference/androidx/media3/common/Player.md.txt#setPlaybackParameters(androidx.media3.common.PlaybackParameters)) adjusts playback speed and audio pitch.
- [`setScrubbingModeEnabled`](https://developer.android.com/reference/androidx/media3/exoplayer/ExoPlayer.md.txt#setScrubbingModeEnabled(boolean)) optimizes the player for frequent seeks while a user drags a scrubber bar. For details, see [Scrubbing mode](https://developer.android.com/media/media3/exoplayer/scrubbing.md.txt).

If the player is bound to a `PlayerView`, `PlayerControlView`, or Compose UI
components from `media3-ui-compose-material3`, user interaction with these
components invokes the corresponding methods on the player.

## Release the player

Call [`ExoPlayer.release`](https://developer.android.com/reference/androidx/media3/exoplayer/ExoPlayer.md.txt#release()) when you no longer need the player to free up
limited resources, such as video decoders, for other apps.