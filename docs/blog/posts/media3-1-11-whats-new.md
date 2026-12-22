---
title: https://developer.android.com/blog/posts/media3-1-11-whats-new
url: https://developer.android.com/blog/posts/media3-1-11-whats-new
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[How-tos](https://developer.android.com/blog/categories/how-tos.md.txt)

# Media3 1.11 - What's new?

3 min read ![](https://developer.android.com/static/blog/assets/AFD_ABL_101_Media3_1_11_is_out_Strapi_bebd1c9efc_Zpob7z.webp) 11 Aug 2026 [![View Toni Heidenreich's profile](https://developer.android.com/static/blog/assets/profile_picture_6cdbf09ec9_Z1i2yxW.webp)](https://developer.android.com/blog/authors/toni-heidenreich.md.txt) [Toni Heidenreich](https://developer.android.com/blog/authors/toni-heidenreich.md.txt) Software Engineer, Android Media3 1.11 is out. Powering the vast majority of top Android media apps, this release brings new features, bug fixes, and improvements across playback, editing, and UI components. We're expanding our Jetpack Compose UI modules with customizable `Player` slots and easy to use defaults, interactive gestures, state observers, and short-form video preloading using `PlayerPool`. We also modernized the Media3 Cast integration with SystemUI Output Switcher support, introduced a new Ktor HTTP client network extension, and added new muxing utilities for Ogg and WAV files.

Read on for key highlights, and check out the full [release notes](https://github.com/androidx/media/releases/tag/1.11.0) for a comprehensive list of changes.

## Playback UI and Compose

With Android becoming Compose-first, we are continuing to expand the `media3-ui-compose` and `media3-ui-compose-material3` modules. This update introduces more granular control over your player layout, richer interaction patterns, and deeper integration with Material3.

### Customizable Player layout

The Material 3 Player Composable now supports dedicated content slots for `topControls`, `centerControls`, `bottomControls`, and `errorOverlay`. You can drop in your own Composables or use the ready-made defaults published in `PlayerDefaults`:

```kotlin
Player(
  player = player,
  topControls = { PlayerDefaults.TopControls(player) },
  centerControls = { PlayerDefaults.CenterControls(player) },
  bottomControls = { PlayerDefaults.BottomControls(player) },
)
```

The `Player` Composable also integrates `FocusRequester` support, enabling seamless D-pad and keyboard navigation on Android TV, foldables, and desktop environments.
![](https://developer.android.com/static/blog/assets/player_video_98aaa49b87_Zy2iwt.webp) Example for a Composable Player with customized controls

### Gestures and playback speed control

`PlaybackSpeedState` now provides a fast-forward/slow-motion API. The [`demo-compose app`](https://github.com/androidx/media/tree/release/demos/compose) showcases this with a long-press gesture to fast-forward playback and seeking with double tap. Combined with the `ProgressSlider` introduced in 1.10, the Compose player UI now offers rich touch and gesture interactions out of the box.

### Short-form video preloading with PlayerPool

For apps with sliding-window media feeds (for example, short-form vertical video), managing multiple `ExoPlayer` instances efficiently is a common challenge. Media3 1.11 introduces `PlayerPool` (in `common-ktx`) and `rememberPooledPlayer` (in `ui-compose`) to handle player recycling and preloading automatically.

The new `ShortFormPlayerScreen` in `demo-compose` shows this in action, a vertically paging feed where players are pooled, preloaded, and seamlessly recycled as the user scrolls.

### MiniController

A new `MiniController` Composable in `media3-ui-compose-material3` provides a compact playback bar displaying the current item's title, artist, artwork, and progress alongside play/pause controls. As all our default Composables in `media3-ui-compose-material3`, the `MiniController` supports Material3 Dynamic Color integration, allowing it to automatically adapt to the user's wallpaper theme.This is ideal for persistent bottom-sheet or mini-player affordances, for example while the user browses content or during active Cast sessions.
![](https://developer.android.com/static/blog/assets/mini_player_642c57d3da_24a76l.webp) The Media3 MiniController showing album art, media metadata and basic controls

### Expanded state holders for metadata and errors

We added several new reactive state holders to `media3-ui-compose`:

- `rememberCurrentMediaItemState` -- observe metadata about the currently playing item
- `rememberPlaylistState` -- observe the full playlist and active indices
- `rememberErrorState` -- track playback errors, with a matching `ErrorText` Composable and default `ErrorOverlay` in Material3

We'll continue working on new additions and more customization options in upcoming releases. Please share your thoughts on the [project issue tracker](https://github.com/androidx/media/issues).

## Modernized Cast integration

Media3 1.11 updates the Cast extension with programmatic configuration options and support for OS-level routing.

### CastParams and SystemUI Output Switcher

You can now configure the Cast extension using `CastParams`:

```kotlin
val castParams = CastParams.Builder()
  .setShowSystemOutputSwitcherOnCastButtonClick(true)
  .build()


Cast.getSingletonInstance(context).initialize(castParams)
```

Setting `setShowSystemOutputSwitcherOnCastIconClick(true)` configures the `MediaRouteButton` to open Android's native **SystemUI Output Switcher** on supported platform versions, providing a unified output picker experience.

### Reactive MediaRouteButton state in Compose

Apps using Jetpack Compose can now easily add the Media routing button (also known as Cast button), which automatically observes the dialog state and updates accordingly. No further logic needed when used together with Media3's `CastPlayer`!

```kotlin
@Composable
fun TopAppBarWithCast() {
  Row {
    Text(text = "App Title")
    MediaRouteButton()
  }
}
```
![](https://developer.android.com/static/blog/assets/cast_button_2_196135917f_Z1r52Rb.webp) Media3 media route button in an app launching the default output switcher dialog

## Core playback and session enhancements

### Eclipsa Video - HAGC dynamic HDR metadata (API 37+)

[Eclipsa Video](https://developer.android.com/blog/posts/eclipsa-video-hdr-that-looks-right-on-every-screen.md.txt) promises a more consistent HDR experience across devices, with a consistent baseline HDR white, adaptive headroom depending on the screen and the surroundings, ensuring the creative intent is preserved on all devices.

ExoPlayer now supports playback of the necessary HAGC (ST 2094-50) timed metadata for progressive media (MP4, Matroska). The player automatically merges HAGC metadata tracks with the associated video track and delivers the metadata out-of-band to the decoder on API 37+ devices. On older devices, ExoPlayer seamlessly falls back to providing a standard HDR playback experience without the adjustments.
![](https://developer.android.com/static/blog/assets/eclipsa_90a4444436_Z12VbAb.webp) Illustration to show benefits of Eclipsa Video HDR, like more consistent color contract

### New Ktor HTTP client extension

A new `media3-datasource-ktor` extension module provides `KtorDataSource`, backed by the [Ktor](https://ktor.io/) HTTP stack. This offers a Kotlin-first, coroutine-friendly alternative to the existing Cronet and OkHttp data source modules.

### Asynchronous MediaSession connections

`MediaSession.Callback` now includes `onConnectAsync()`, which lets you process controller connection attempts asynchronously --- for example, to verify authorization before accepting a connection. You can return an immediate `Future` with `Futures.immediateFuture(ConnectionResult)` for the same behavior as the existing `onConnect`.

```kotlin
override fun onConnectAsync(
  session: MediaSession,
  controller: MediaSession.ControllerInfo
): ListenableFuture<MediaSession.ConnectionResult> {
  return authenticateControllerAsync(controller)
}
```

### Safer MediaSession defaults

For apps that don't override `onConnect` or `onConnectAsync` in `MediaSession.Callback`, the library now defaults to a more secure configuration. Specifically, session data is no longer shared by default with untrusted controllers, meaning third-party or non-system apps lacking notification access are restricted from accessing session data unless you explicitly implement these callback methods to authorize the connection.

## New Muxer implementations \& container parsing

### OggMuxer and WavMuxer

We've added two new dedicated muxers: `OggMuxer` for muxing `OPUS` and `VORBIS` streams into standard .ogg files, and `WavMuxer` for generating uncompressed and floating-point PCM `.wav` audio files.

### Container parsing and track references

- **MP4 Track References (** `tref`**):** `Mp4Muxer.addTrackReference` allows linking dependent metadata or aux tracks to primary video streams.
- **Chapter Extraction:** QuickTime and Nero chapter from MP4 files (`.m4a`, `.m4b`), and Matroska chapters, are now extracted as `Chapter` metadata entries for audiobook and podcast navigation.

Please use the [issue tracker](https://github.com/androidx/media/issues) to report any bugs, or if you have questions or feature requests. We look forward to hearing from you!
- [#Media3](https://developer.android.com/blog/topics/media3.md.txt)
- [#Jetpack](https://developer.android.com/blog/topics/jetpack.md.txt)
- [#ExoPlayer](https://developer.android.com/blog/topics/exo-player.md.txt)
Written by:

-

  ## [Toni Heidenreich](https://developer.android.com/blog/authors/toni-heidenreich.md.txt)

  ###### Software Engineer

  [read_more
  View profile](https://developer.android.com/blog/authors/toni-heidenreich) ![View Toni Heidenreich's profile](https://developer.android.com/static/blog/assets/profile_picture_6cdbf09ec9_Z1i2yxW.webp) ![View Toni Heidenreich's profile](https://developer.android.com/static/blog/assets/profile_picture_6cdbf09ec9_Z1i2yxW.webp)
Continue reading
- ![](https://developer.android.com/static/blog/assets/blog_hero_2000x1000_f8bfada59e_ZCw5m0.webp) [![View Rebecca Franks's profile](https://developer.android.com/static/blog/assets/unnamed_12_b05cc1bf55_Z1XnKqa.webp)](https://developer.android.com/blog/authors/rebecca-franks.md.txt) [How-tos](https://developer.android.com/blog/categories/how-tos.md.txt)

  ## [Catching Jetpack Compose performance gotchas with your AI coding agent](https://developer.android.com/blog/posts/jetpack-compose-performance-skill-ai-agent.md.txt)

  [Rebecca Franks](https://developer.android.com/blog/authors/rebecca-franks.md.txt)


  On a modern 120 Hz Android phone, your app gets roughly 8.3 milliseconds to produce each frame. Meet that metric every time and everything feels smooth. Miss it, and your users feel the stutter right away.
  December 15, 2026 10 min read
- ![](https://developer.android.com/static/blog/assets/ABL_167_Strapi_264096a359_1cAtKp.webp) [![View Dohyun Kim 's profile](https://developer.android.com/static/blog/assets/unnamed_9_32194bcd5a_1BsIwy.webp)](https://developer.android.com/blog/authors/dohyun-kim.md.txt) [How-tos](https://developer.android.com/blog/categories/how-tos.md.txt)

  ## [Vulkan: The Essential Standard for High-Performance Android Gaming](https://developer.android.com/blog/posts/vulkan-high-performance-android-gaming.md.txt)

  [Dohyun Kim](https://developer.android.com/blog/authors/dohyun-kim.md.txt)


  Vulkan is not just a replacement for older APIs; it is a fundamental shift in how software communicates with graphics hardware. By shifting direct control from the driver to the application, Vulkan empowers developers to unlock key advantages.
  December 2, 2026 5 min read
- ![](https://developer.android.com/static/blog/assets/1109_ABL_160_Ship_smarter_keep_rules_How_library_providers_can_unblock_app_level_DEX_code_optimization_1_44aba4f3cd_1kr2I.webp) [![View Breana Tate's profile](https://developer.android.com/static/blog/assets/Breana_Tate_24c1d03bf2_1PpSPG.webp)](https://developer.android.com/blog/authors/breana-tate.md.txt) [How-tos](https://developer.android.com/blog/categories/how-tos.md.txt)

  ## [Ship smarter keep rules: How library providers can unblock app-level DEX code optimization](https://developer.android.com/blog/posts/ship-smarter-keep-rules-unblock-dex-optimization.md.txt)

  [Breana Tate](https://developer.android.com/blog/authors/breana-tate.md.txt)


  As Android app and library developers, we all strive for the same goal: performant apps that provide a smooth user experience. A major part of that involves R8, Android's app optimizer. R8 improves app performance by removing unused code, and optimizing and obfuscating the rest.

  November 17, 2026 6 min read
  - [#Adaptive \& Differentiated](https://developer.android.com/blog/topics/adaptive-and-differentiated.md.txt)
- ![](https://developer.android.com/static/blog/assets/0817_Booking_assistant_agentic_cloud_Strapi_36710f6e0c_hrRjy.webp) [![View Jolanda Verhoef's profile](https://developer.android.com/static/blog/assets/jolanda_b0e2beee3e_1gwMmp.webp)](https://developer.android.com/blog/authors/jolanda-verhoef.md.txt) [How-tos](https://developer.android.com/blog/categories/how-tos.md.txt)

  ## [Build intelligent Android apps: In-app agentic workflows](https://developer.android.com/blog/posts/build-intelligent-android-apps-in-app-agentic-workflows.md.txt)

  [Jolanda Verhoef](https://developer.android.com/blog/authors/jolanda-verhoef.md.txt)


  Welcome back to the blog post series "Build intelligent Android apps" where you take a basic Android app and transform it into a personalized, intelligent, and agentic experience. In our previous post you learned how to connect to the intelligence system using AppFunctions.
  September 28, 2026 9 min read
  - [#Intelligent Apps](https://developer.android.com/blog/topics/intelligent-apps.md.txt)
Stay in the loop


Get the latest Android development insights delivered to your inbox
weekly.
[mail
Subscribe](https://developer.android.com/subscribe) ![A 3D illustration of the Android mascot, wearing a jetpack that's emitting a large cloud of bubbles](https://developer.android.com/static/blog/assets/rocket-android.CVJQZOf1_1zVtXW.webp)