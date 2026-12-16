---
title: https://developer.android.com/blog/posts/get-your-wear-os-apps-ready-for-the-64-bit-requirement
url: https://developer.android.com/blog/posts/get-your-wear-os-apps-ready-for-the-64-bit-requirement
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[Product News](https://developer.android.com/blog/categories/product-news.md.txt)

# Get your Wear OS apps ready for the 64-bit requirement

2 min read ![](https://developer.android.com/static/blog/assets/wear_os_64_1de6378905_Z2fNN6j.webp) 01 Apr 2026 [![View Michael Stillwell's profile](https://developer.android.com/static/blog/assets/default-avatar.DvQ_6oi6_Z1SMg9h.svg)](https://developer.android.com/blog/authors/michael-stillwell.md.txt)[![View Dimitris Kosmidis's profile](https://developer.android.com/static/blog/assets/dimitris_kosmidis_08bb21b8a2_Z2oix8v.webp)](https://developer.android.com/blog/authors/dimitris-kosmidis.md.txt) [Michael Stillwell](https://developer.android.com/blog/authors/michael-stillwell.md.txt) \& [Dimitris Kosmidis](https://developer.android.com/blog/authors/dimitris-kosmidis.md.txt) 64-bit architectures provide performance improvements and a foundation for future innovation, delivering faster and richer experiences for your users. We've supported 64-bit CPUs since Android 5. This aligns Wear OS with recent updates for [Google TV and other form factors](https://android-developers.googleblog.com/2025/08/64-bit-app-compatibility-for-google-tv-android-tv.html), building on the 64-bit requirement first introduced for [mobile](https://android-developers.googleblog.com/2019/01/get-your-apps-ready-for-64-bit.html) in 2019.

Today, we are extending this 64-bit requirement to Wear OS. This blog provides guidance to help you prepare your apps to meet these new requirements.

### The 64-bit requirement: timeline for Wear OS developers

Starting September 15, 2026:

- All new apps and app updates that include native code will be required to provide 64-bit versions in addition to 32-bit versions when publishing to Google Play.
- Google Play will start blocking the upload of non-compliant apps to the Play Console.

We are not making changes to our policy on 32-bit support, and Google Play will continue to deliver apps to existing 32-bit devices.

The vast majority of Wear OS developers has already made this shift, with 64-bit compliant apps already available. For the remaining apps, we expect the effort to be small.

### Preparing for the 64-bit requirement

Many apps are written entirely in non-native code (i.e. Kotlin or Java) and do not need any code changes. However, it is important to note that even if you do not write native code yourself, a dependency or SDK could be introducing it into your app, so you still need to check whether your app includes native code.

## Assess your app

- **Inspect your APK or app bundle** for native code using the [APK Analyzer](https://developer.android.com/studio/debug/apk-analyzer.md.txt) in Android Studio.
- **Look for .so files** within the lib folder. For ARM devices, 32-bit libraries are located in lib/armeabi-v7a, while the 64-bit equivalent is lib/arm64-v8a.
- **Ensure parity:** The goal is to ensure that your app runs correctly in a 64-bit-only environment. While specific configurations may vary, for most apps this means that for each native 32-bit architecture you support, you should include the corresponding 64-bit architecture by providing the relevant .so files for both [ABIs](https://developer.android.com/ndk/guides/abis.md.txt).
- **Upgrade SDKs:** If you only have 32-bit versions of a third-party library or SDK, reach out to the provider for a 64-bit compliant version.

### How to test 64-bit compatibility

The 64-bit version of your app should offer the same quality and feature set as the 32-bit version. The [Wear OS Android Emulator](https://developer.android.com/training/wearables/get-started/emulator.md.txt) can be used to verify that your app behaves and performs as expected in a 64-bit environment.

**Note:** Since Wear OS apps are [required to target Wear OS 4](https://support.google.com/googleplay/android-developer/answer/11926878) or higher to be submitted to Google Play, you are likely already testing on these newer, 64-bit only images.

When testing, pay attention to [native code loaders](https://support.google.com/googleplay/android-developer/answer/11926878) such as [SoLoader](https://github.com/facebook/SoLoader) or older versions of [OpenSSL](https://developer.android.com/google/play/requirements/64-bit.md.txt#openssl), which may require updates to function correctly on 64-bit only hardware.

### Next steps

We are announcing this requirement now to give developers a six-month window to bring their apps into compliance before enforcement begins in September 2026. For more detailed guidance on the transition, please refer to our in-depth [documentation on supporting 64-bit architectures](https://developer.android.com/google/play/requirements/64-bit.md.txt).

This transition marks an exciting step for the future of Wear OS and the benefits that 64-bit compatibility will bring to the ecosystem.
Written by:

-

  ## [Michael Stillwell](https://developer.android.com/blog/authors/michael-stillwell.md.txt)

  ###### Developer Relations Engineer

  [read_more
  View profile](https://developer.android.com/blog/authors/michael-stillwell) ![](https://developer.android.com/static/blog/assets/default-avatar.DvQ_6oi6_Z1SMg9h.svg) ![View Michael Stillwell's profile](https://developer.android.com/static/blog/assets/default-avatar.DvQ_6oi6_Z1SMg9h.svg)
-

  ## [Dimitris Kosmidis](https://developer.android.com/blog/authors/dimitris-kosmidis.md.txt)

  ###### Product Manager

  [read_more
  View profile](https://developer.android.com/blog/authors/dimitris-kosmidis) ![View Dimitris Kosmidis's profile](https://developer.android.com/static/blog/assets/dimitris_kosmidis_08bb21b8a2_Z2oix8v.webp) ![View Dimitris Kosmidis's profile](https://developer.android.com/static/blog/assets/dimitris_kosmidis_08bb21b8a2_Z2oix8v.webp)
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