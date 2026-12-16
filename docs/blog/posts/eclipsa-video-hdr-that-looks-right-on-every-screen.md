---
title: https://developer.android.com/blog/posts/eclipsa-video-hdr-that-looks-right-on-every-screen
url: https://developer.android.com/blog/posts/eclipsa-video-hdr-that-looks-right-on-every-screen
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[Product News](https://developer.android.com/blog/categories/product-news.md.txt)

# Eclipsa Video: HDR That Looks Right on Every Screen

2 min read ![](https://developer.android.com/static/blog/assets/Eclipsa_Video_V01_White_Strapi_10c5296e18_iWco4.webp) 29 Jun 2026 [![View Tibian Elsheikh's profile](https://developer.android.com/static/blog/assets/unnamed_7_643878a583_1HAjtj.webp)](https://developer.android.com/blog/authors/tibian-elsheikh.md.txt)[![View Jeffrey Jose's profile](https://developer.android.com/static/blog/assets/unnamed_8_3d27b8b0cb_z21t8.webp)](https://developer.android.com/blog/authors/jeffrey-jose.md.txt) [Tibian Elsheikh](https://developer.android.com/blog/authors/tibian-elsheikh.md.txt) \& [Jeffrey Jose](https://developer.android.com/blog/authors/jeffrey-jose.md.txt) We've all been there: You're scrolling through your favorite social media feed in a dim room, and suddenly an HDR video pops up. It's so intensely bright that you have to squint, or maybe you find yourself turning down your screen brightness just to read the caption. Other times, a video that looks vibrant on your phone looks flat, dark, or washed out when you watch it on your living room TV.

While High Dynamic Range (HDR) technology was designed to make videos look richer and more lifelike, the lack of unified industry guidelines means that the exact same clip can render in unexpected and jarring ways depending on the display you're using.

To solve this, we're introducing Eclipsa Video---a new standard built to make your favorite videos look consistent, balanced, and comfortable on every screen. Eclipsa Video builds on the open [SMPTE ST 2094-50 specification](https://github.com/SMPTE/st2094-50), which Google developed in collaboration with Apple and NBCUniversal.
![](https://developer.android.com/static/blog/assets/Eclipsa_9_16_Transparent_2_7c4afb39db_d6DHn.webp) Sudden brightness spikes during feed scrolling---fixed with Eclipsa Video.

### **More consistency, comfort, and creative control**

Eclipsa Video moves past individual display guesswork. Instead of leaving it up to your device to interpret a video's brightness on its own, our format carries precise guidelines that tell compatible displays exactly how to render the image.

Designed to scale with your hardware, Eclipsa Video provides three core benefits:

- **A consistent baseline:** Eclipsa Video introduces a shared rulebook for screens. It establishes a consistent benchmark for normal brightness---known as the **HDR reference white**. This ensures standard text, app interfaces, and standard-range colors remain vibrant and readable without causing uncomfortable screen glare.
- **Adaptive headroom:** Screens have different physical brightness limits, or "headroom." Eclipsa Video guides how displays handle highlights dynamically. Bright details remain brilliant on a premium television, while being scaled intelligently on a mobile screen to prevent sudden blinding transitions.
- **Preserved creative intent:** Rather than applying a single static setting to an entire video, Eclipsa Video carries adaptive, frame-by-frame instructions. Think of it as a set of digital notes from the creator traveling with the video, ensuring the exact colors, contrast, and mood they graded are preserved on your display.

![](https://developer.android.com/static/blog/assets/Eclpsa_Blog_post_image_Alpha_B_cde0e1f2c6_19sJz1.webp) Eclipsa Video preserves true highlight detail on any screen you watch.

### **Built natively into Android 17**

Starting with **Android 17**, support for Eclipsa Video is built directly into the platform. This means a more comfortable, true-to-life HDR experience is coming natively to the phones, tablets, and TVs you rely on every day. The video you capture carries its creative intent with it, and the video you watch is shown exactly the way it was meant to be seen.

### **Guidelines for developers \& creators**

We're inviting the developer and creator ecosystem to help build a more reliable HDR environment:

- **Get started with implementation:** Learn how to configure playback and capture in your apps with our [official guide.](https://developer.android.com/media/platform/integrate-eclipsa-video.md.txt)
- **ExoPlayer \& Media3 integration:** Standard playback handling built directly into [Jetpack Media3](https://developer.android.com/media/media3/exoplayer.md.txt), allowing ExoPlayer to support Eclipsa Video metadata automatically with no additional player configuration.
- **Explore open source tools:** View and inspect [SMPTE ST 2094-50](https://github.com/SMPTE/st2094-50) metadata and dynamic gain curves in real time using [HDR Explorer](https://webmproject.github.io/hdr-explorer/).

### **What's next**

Eclipsa Video is rolling out now, and you'll see more apps and devices supporting it over time. Because it's an open standard, any app developer or hardware manufacturer can integrate it to elevate the viewing experience.

Try out the new tools in Android 17, explore the open-source metadata, and let us know what you think on our developer channels. We can't wait to see what you create.

#### **Notes \& Availability**

1. **Device Compatibility:** Eclipsa Video playback and capture are supported natively on devices running Android 17 (API level 37) and above with HDR displays passing Eclipsa Video Compliance tests.
2. **Developer Resources:** The[SMPTE ST 2094-50 Specification](https://github.com/SMPTE/st2094-50) is openly accessible for technical evaluation.
Written by:

-

  ## [Tibian Elsheikh](https://developer.android.com/blog/authors/tibian-elsheikh.md.txt)

  ###### Product Manager

  [read_more
  View profile](https://developer.android.com/blog/authors/tibian-elsheikh) ![View Tibian Elsheikh's profile](https://developer.android.com/static/blog/assets/unnamed_7_643878a583_1HAjtj.webp) ![View Tibian Elsheikh's profile](https://developer.android.com/static/blog/assets/unnamed_7_643878a583_1HAjtj.webp)
-

  ## [Jeffrey Jose](https://developer.android.com/blog/authors/jeffrey-jose.md.txt)

  ###### Product Manager

  [read_more
  View profile](https://developer.android.com/blog/authors/jeffrey-jose) ![View Jeffrey Jose's profile](https://developer.android.com/static/blog/assets/unnamed_8_3d27b8b0cb_z21t8.webp) ![View Jeffrey Jose's profile](https://developer.android.com/static/blog/assets/unnamed_8_3d27b8b0cb_z21t8.webp)
Continue reading
- [![View Simona Milanovic's profile](https://developer.android.com/static/blog/assets/Screenshot_2026_05_19_at_9_30_31_AM_4ebf3b750d_OxFbo.webp)](https://developer.android.com/blog/authors/simona-milanovic.md.txt) 15 Dec 2026 15 Dec 2026 ![](https://developer.android.com/static/blog/assets/ABL_186_1_24313f7522_Z1EOl0B.webp) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Compose Previews, Crashlytics signals, profiling, and 40+ skills --- what's new in Android CLI and skills](https://developer.android.com/blog/posts/android-cli-skills-compose-previews-crashlytics-profiling.md.txt)

  [arrow_forward](https://developer.android.com/blog/posts/android-cli-skills-compose-previews-crashlytics-profiling.md.txt) Today, we're sharing the latest updates to Android CLI.
  [Simona Milanovic](https://developer.android.com/blog/authors/simona-milanovic.md.txt) • 5 min read
- [![View Irene Ang's profile](https://developer.android.com/static/blog/assets/unnamed_35_b07a3afb30_ZO3dCX.webp)](https://developer.android.com/blog/authors/irene-ang.md.txt)[![View Austin Delgado's profile](https://developer.android.com/static/blog/assets/image_10_c89504c38f_Z1CgfRp.webp)](https://developer.android.com/blog/authors/austin-delgado.md.txt) 15 Dec 2026 15 Dec 2026 ![](https://developer.android.com/static/blog/assets/ABL_170_Refreshed_Android_X_Biometric_Libraries_Blog_DESIGN_Header_and_metadataai_17a76cfc68_Z9IsWh.webp) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Introducing the Refreshed AndroidX Biometric Libraries: Built for Jetpack Compose and Modern Android](https://developer.android.com/blog/posts/androidx-biometric-libraries-jetpack-compose-android.md.txt)

  [arrow_forward](https://developer.android.com/blog/posts/androidx-biometric-libraries-jetpack-compose-android.md.txt) Today, we are thrilled to announce the release of the refreshed AndroidX Biometric (version 1.4.0) and the brand-new AndroidX Biometric Compose (version 1.4.0) libraries, redesigned from the ground up for modern Android app development.
  [Irene Ang](https://developer.android.com/blog/authors/irene-ang.md.txt), [Austin Delgado](https://developer.android.com/blog/authors/austin-delgado.md.txt) • 2 min read
  - [#Android X](https://developer.android.com/blog/topics/android-x.md.txt)
- 3 Authors 10 Dec 2026 10 Dec 2026 ![](https://developer.android.com/static/blog/assets/image_7_41c39ddd7d_Z1jLBOK.webp) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Start building audio experiences for intelligent eyewear today](https://developer.android.com/blog/posts/start-building-audio-experiences-for-intelligent-eyewear-today.md.txt)

  [arrow_forward](https://developer.android.com/blog/posts/start-building-audio-experiences-for-intelligent-eyewear-today.md.txt) Android XR unlocks an exciting way to build helpful audio experiences using the Android tools and code patterns you already know. And today, Gentle Monster and Warby Parker Intelligent Eyewear collections are available for purchase.
  [Loryn Hairston](https://developer.android.com/blog/authors/loryn-hairston.md.txt), [Amy Zeppenfeld](https://developer.android.com/blog/authors/amy-zeppenfeld.md.txt), [Stevan Silva](https://developer.android.com/blog/authors/stevan-silva.md.txt) • 3 min read
  - [#Android XR](https://developer.android.com/blog/topics/android-xr.md.txt)
Stay in the loop


Get the latest Android development insights delivered to your inbox
weekly.
[mail
Subscribe](https://developer.android.com/subscribe) ![A 3D illustration of the Android mascot, wearing a jetpack that's emitting a large cloud of bubbles](https://developer.android.com/static/blog/assets/rocket-android.CVJQZOf1_1zVtXW.webp)