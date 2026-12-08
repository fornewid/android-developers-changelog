---
title: https://developer.android.com/media/media3/exoplayer
url: https://developer.android.com/media/media3/exoplayer
source: md.txt
---

> Documentation index: https://developer.android.com/media/media3/exoplayer/llms.txt

A media player is an app-level component that allows playback of video and audio
files. Such files can be stored locally or streamed over the Internet. Jetpack
Media3 provides a [`Player`](https://developer.android.com/reference/androidx/media3/common/Player.md.txt) interface that defines basic functionality such
as the ability to play, pause, seek, and display track information.

[`ExoPlayer`](https://developer.android.com/reference/androidx/media3/exoplayer/ExoPlayer.md.txt) is the default implementation of this interface in Media3.
Compared to Android's [`MediaPlayer`](https://developer.android.com/reference/android/media/MediaPlayer.md.txt) API, it adds additional conveniences
such as support for multiple streaming protocols, default audio and video
renderers, and components that handle media buffering. ExoPlayer is designed to
be customized and extended and can be updated through Play Store application
updates.

> [!TIP]
> **Tip:** If you are new to ExoPlayer, check out the [Getting started](https://developer.android.com/media/media3/exoplayer/hello-world.md.txt) page for an introduction to using ExoPlayer. If you already use the standalone ExoPlayer library, see the [migration guide](https://developer.android.com/media/media3/exoplayer/migration-guide.md.txt) for instructions on moving to Media3.