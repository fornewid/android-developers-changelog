---
title: https://developer.android.com/blog/posts/media3-1-10-is-out
url: https://developer.android.com/blog/posts/media3-1-10-is-out
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[Product News](https://developer.android.com/blog/categories/product-news.md.txt)

# Media3 1.10 is out

2 min read ![](https://developer.android.com/static/blog/assets/Androidmedia3_1_10_6c365d70f6_VsSP0.webp) 30 Mar 2026 [![View Andrew Lewis's profile](https://developer.android.com/static/blog/assets/andrew_lewis_1f4294eade_Z1SE2GD.webp)](https://developer.android.com/blog/authors/andrew-lewis.md.txt) [Andrew Lewis](https://developer.android.com/blog/authors/andrew-lewis.md.txt) Software Engineer Media3 1.10 includes new features, bug fixes and feature improvements, including Material3-based playback widgets, expanded format support in ExoPlayer and improved speed adjustment when exporting media with Transformer. Read on to find out more, and check out the [full release notes](https://github.com/androidx/media/releases/tag/1.10.0) for a comprehensive list of changes.

#### Playback UI and Compose

We are continuing to expand the media3-ui-compose-material3 module to help you build Compose UIs for playback.  

We've added a new [Player Composable](https://developer.android.com/reference/kotlin/androidx/media3/ui/compose/material3/package-summary.md.txt#Player(androidx.media3.common.Player,androidx.compose.ui.Modifier,kotlin.Int,androidx.compose.ui.layout.ContentScale,kotlin.Boolean,kotlin.Function0,kotlin.Boolean,kotlin.Function3,kotlin.Function3,kotlin.Function3)) that combines a ContentFrame with customizable playback controls, giving you an out-of-the-box player widget with a modern UI.

This release also adds a ProgressSlider Composable for displaying player progress and performing seeks using dragging and tapping gestures. For playback speed management, a new PlaybackSpeedControl is available in the base media3-ui-compose module, alongside a styled PlaybackSpeedToggleButton in the Material 3 module.

We'll continue working on new additions like track selection utils, subtitle support and more customization options in the upcoming Media3 releases. We're eager to hear your feedback so please share your thoughts on the project [issue tracker](https://github.com/androidx/media/issues).
![](https://developer.android.com/static/blog/assets/large_media31_102_bc259f4117_1JaiNG.webp) Player Composable in the Media3 Compose demo app

#### Playback feature enhancements

Media3 1.10 includes a variety of additions and improvements across the playback modules:

- Format support: ExoPlayer now supports extracting Dolby Vision Profile 10 and Versatile Video Coding (VVC) tracks in MP4 containers, and we've introduced MPEG-H UI manager support in the decoder_mpeghextension. The IAMF extension now seamlessly supports binaural output, either through the decoder viaiamf_tools or through the Android OS Spatializer, with new logic to match the output layout of the speakers.
- Ad playback: Improvements to reliability, improved HLS interstitial support forX-PLAYOUT-LIMIT and X-SNAP, and with the latest IMA SDK dependency you can control whether ad click-through URLs open in custom tabs with setEnableCustomTabs.

HLS: ExoPlayer now allows location fallback upon encountering load errors if redundant streams from different locations are available.

- Session: MediaSessionService now extends LifecycleService, allowing apps to access the lifecycle scoping of the service.

One of our key focus areas this year is on playback efficiency and performance. Media3 1.10 includes experimental support for scheduling the core playback loop in a more efficient way. You can try this out by enabling experimentalSetDynamicSchedulingEnabled() via the ExoPlayer.Builder. We plan to make further improvements in future releases so stay tuned!

#### Media editing and Transformer

For developers building media editing experiences, we've made speed adjustments more robust. EditedMediaItem.Builder.setFrameRate()can now set a maximum output frame rate for video. This is particularly helpful for controlling output size and maintaining performance when increasing media speed with setSpeed().

#### New modules for frame extraction and applying Lottie effects

In this release we've split some functionality into new modules to reduce the scope of some dependencies:

- FrameExtractor has been removed from the main media3-inspector module, so please migrate your code to use the new media3-inspector-framemodule and update your imports toandroidx.media3.inspector.frame.FrameExtractor.
- We have also moved theLottieOverlayeffect to a separate media3-effect-lottie module. As a reminder, this gives you a straightforward way to apply vector-based Lottie animations directly to video frames.

Please get in touch via the [issue tracker](https://github.com/androidx/media/issues) if you run into any bugs, or if you have questions or feature requests. We look forward to hearing from you!
Written by:

-

  ## [Andrew Lewis](https://developer.android.com/blog/authors/andrew-lewis.md.txt)

  ###### Software Engineer

  [read_more
  View profile](https://developer.android.com/blog/authors/andrew-lewis) ![View Andrew Lewis's profile](https://developer.android.com/static/blog/assets/andrew_lewis_1f4294eade_Z1SE2GD.webp) ![View Andrew Lewis's profile](https://developer.android.com/static/blog/assets/andrew_lewis_1f4294eade_Z1SE2GD.webp)
Continue reading
- ![](https://developer.android.com/static/blog/assets/Strapi_12_28_26_1_c4a6059682_QHttS.webp) [![View Bram Bonné's profile](https://developer.android.com/static/blog/assets/unnamed_36_9de586e13b_Z2f8V4J.webp)](https://developer.android.com/blog/authors/bram-bonne.md.txt)[![View Sebastian Poreba's profile](https://developer.android.com/static/blog/assets/IMG_20260405_130722_dccd84bda6_Z2drvae.webp)](https://developer.android.com/blog/authors/sebastian-poreba.md.txt)[![View Shuaibo Huang's profile](https://developer.android.com/static/blog/assets/unnamed_38_f089ad0c15_2gy4WN.webp)](https://developer.android.com/blog/authors/shuaibo-huang.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Securing Android's network connections for the quantum era](https://developer.android.com/blog/posts/securing-androids-network-connections-for-the-quantum-era.md.txt)

  [Bram Bonné](https://developer.android.com/blog/authors/bram-bonne.md.txt), [Sebastian Poreba](https://developer.android.com/blog/authors/sebastian-poreba.md.txt), [Shuaibo Huang](https://developer.android.com/blog/authors/shuaibo-huang.md.txt)


  We are upgrading Android's network stack to be quantum-resistant to help protect users against future quantum computing threats.
  December 29, 2026 3 min read
  - [#Android Security](https://developer.android.com/blog/topics/android-security.md.txt)
- ![](https://developer.android.com/static/blog/assets/Timed_Garbage_strapi_83efb00db9_19jIPH.webp) [![View Richard Uhler's profile](https://developer.android.com/static/blog/assets/Code_Generated_Image_ca4815efd8_1BGS8B.webp)](https://developer.android.com/blog/authors/richard-uhler.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [How it works: time-based garbage collection triggering](https://developer.android.com/blog/posts/time-based-garbage-collection-triggering.md.txt)

  [Richard Uhler](https://developer.android.com/blog/authors/richard-uhler.md.txt)


  Android is fundamentally changing the way garbage collection is triggered in apps managed by the Android Runtime (ART).
  December 17, 2026 19 min read
  - [#Performance](https://developer.android.com/blog/topics/performance.md.txt)
  - [#Memory](https://developer.android.com/blog/topics/memory.md.txt)
- ![](https://developer.android.com/static/blog/assets/04_Blog_Strapi_Banner_V6_cb105d2df4_1qAgX9.webp) [![View Sam Bright's profile](https://developer.android.com/static/blog/assets/Sam_Bright_Headshot_2023_ca4877d69c_Gv1hT.webp)](https://developer.android.com/blog/authors/sam-bright.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Notes from Google Play 2026: Broader reach, smarter tools, lasting growth](https://developer.android.com/blog/posts/notes-from-google-play-2026.md.txt)

  [Sam Bright](https://developer.android.com/blog/authors/sam-bright.md.txt)


  Thank you for making 2026 our best year yet. Together, we continued to deliver delightful experiences to over 3 billion users and make Google Play so much more than a store.
  December 16, 2026 7 min read
  - [#Google Play](https://developer.android.com/blog/topics/google-play.md.txt)
- ![](https://developer.android.com/static/blog/assets/ABL_186_1_24313f7522_Z1EOl0B.webp) [![View Simona Milanovic's profile](https://developer.android.com/static/blog/assets/Screenshot_2026_05_19_at_9_30_31_AM_4ebf3b750d_OxFbo.webp)](https://developer.android.com/blog/authors/simona-milanovic.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Compose Previews, Crashlytics signals, profiling, and 40+ skills --- what's new in Android CLI and skills](https://developer.android.com/blog/posts/android-cli-skills-compose-previews-crashlytics-profiling.md.txt)

  [Simona Milanovic](https://developer.android.com/blog/authors/simona-milanovic.md.txt)


  Today, we're sharing the latest updates to Android CLI.
  December 15, 2026 5 min read
Stay in the loop


Get the latest Android development insights delivered to your inbox
weekly.
[mail
Subscribe](https://developer.android.com/subscribe) ![A 3D illustration of the Android mascot, wearing a jetpack that's emitting a large cloud of bubbles](https://developer.android.com/static/blog/assets/rocket-android.CVJQZOf1_1zVtXW.webp)