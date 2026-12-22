---
title: https://developer.android.com/blog/posts/5-things-you-need-to-know-about-publishing-and-distributing-your-app-for-android-xr
url: https://developer.android.com/blog/posts/5-things-you-need-to-know-about-publishing-and-distributing-your-app-for-android-xr
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[How-tos](https://developer.android.com/blog/categories/how-tos.md.txt)

# 5 things you need to know about publishing and distributing your app for Android XR

4 min read ![](https://developer.android.com/static/blog/assets/xr_Week3_12c745cd96_1A4z99.webp) 24 Oct 2025 [![View Jan Kleinert's profile](https://developer.android.com/static/blog/assets/Jan_Kleinert_044ab3d483_va23A.webp)](https://developer.android.com/blog/authors/jan-kleinert.md.txt) [Jan Kleinert](https://developer.android.com/blog/authors/jan-kleinert.md.txt) Developer Relations Engineer [*Samsung Galaxy XR is here*](https://android-developers.googleblog.com/2025/10/giving-your-apps-new-home-on-samsung.html)*, powered by Android XR! This blog post is part of our *[*Android XR Spotlight Week*](https://android-developers.googleblog.com/2025/10/welcome-to-android-xr-spotlight-week.html)*, where we provide resources---blog posts, videos, sample code, and more---all designed to help you learn, build, and prepare your apps for Android XR. *

Today, we're focusing on one of the last steps in your development journey, ensuring these experiences successfully reach your users. Publishing correctly ensures your app is packaged efficiently, discovered by the right devices, and presented in the best possible light.

Here are 5 things you need to know about publishing and distributing your app for Android XR on Google Play.

## 1. Uphold quality with the Android XR app quality guidelines

One of the most important steps before publishing is ensuring your app delivers a safe, comfortable, and performant user experience.

Following the[Android XR App Quality Guidelines](https://developer.android.com/docs/quality-guidelines/android-xr.md.txt) helps ensure that your app provides users with a great experience on devices like the Galaxy XR.

## Why quality matters

These guidelines build upon the [large screen app quality guidelines](https://developer.android.com/docs/quality-guidelines/large-screen-app-quality), and focus on critical XR-specific criteria including:

- **Safety and comfort:** This is paramount. These guidelines help you avoid causing motion sickness by setting standards for camera movement and frame rates, and by limiting visual elements like strobing.
- **Performance:** Your app must hit performance metrics, such as target frame rates, to prevent lag and ensure a fluid, comfortable experience.
- **Interaction:** The guidelines specify recommended minimum sizes for interactive targets (e.g., 48dp minimum, 56dp recommended) to work well with eye-tracking and hand-tracking inputs.

*** ** * ** ***

## 2. Configure your app manifest correctly

The [AndroidManifest.xml file](https://developer.android.com/guide/topics/manifest/manifest-intro.md.txt) describes important information about your app. The Android build tools, Android system, and Google Play use this information to know what kind of experience you've built and which hardware features it requires. Proper configuration is vital for correct device targeting and app launch.

## Specify which Android XR SDK your app uses

In your app manifest, include `android.software.xr.api.spatial` or `android.software.xr.api.openxr` to indicate whether you're building with the Jetpack XR SDK or building with OpenXR or Unity.

|---|---|
| **SDK used** | **Manifest declaration** |
| Jetpack XR SDK | [`android.software.xr.api.spatial`](https://developer.android.com/develop/xr/get-started.md.txt#android.software.xr.api.spatial) |
| OpenXR or Unity | [`android.software.xr.api.openxr`](https://developer.android.com/develop/xr/get-started.md.txt#android.software.xr.api.openxr) |

If your app is built using OpenXR or Unity, you must set the `android:required` attribute to `true`**.** For apps built with the Jetpack XR SDK, set `android:required` attribute to `true` if your app is published to the Android XR dedicated release track and set `android:required` attribute to `false`if your app is published to the mobile release track.

## Set the activity start mode

Use the `android.window.PROPERTY_XR_ACTIVITY_START_MODE` property on your main activity to define the default user environment:

|---|---|---|
| **Start mode** | **Purpose** | **SDK** |
| `XR_ACTIVITY_START_MODE_HOME_SPACE` | Launches your app in Home Space, the shared multitasking environment. | Jetpack XR SDK |
| `XR_ACTIVITY_START_MODE_FULL_SPACE_MANAGED` | Launches in Full Space, a full-immersion, single-app environment. | Jetpack XR SDK |
| `XR_ACTIVITY_START_MODE_FULL_SPACE_UNMANAGED` | Launches in Full Space, a full-immersion, single-app environment. Note that apps built with OpenXR or Unity **always** run in Full Space. | OpenXR or Unity |

## Check for optional hardware features at runtime

Avoid setting optional XR features (like hand tracking or controllers) to `android:required="true"` unless they are truly required for your app. If a device doesn't support a required feature, Google Play will hide your app from that device. If you have features set as required but your app could operate without them, then you could unnecessarily limit your audience.

Instead, check for advanced features dynamically at runtime using the `PackageManager` class with `hasSystemFeature()`:

```kotlin
Kotlin

val hasHandTracking = packageManager.hasSystemFeature("android.hardware.xr.input.hand_tracking")

if (hasHandTracking) {

    // Enable high-fidelity hand tracking features

} else {

    // Provide a fallback experience

}
```

This ensures your app is broadly compatible and leverages advanced features when they're available.

*** ** * ** ***

## 3. Use Play Asset Delivery (PAD) to deliver large assets

Immersive apps and games often contain large assets that might exceed the standard [size limits](https://support.google.com/googleplay/android-developer/answer/9859372#size_limits). Use[Play Asset Delivery](https://developer.android.com/guide/playcore/asset-delivery) (PAD) to manage large, high-fidelity assets. PAD offers flexible delivery modes: install-time, fast follow, and on demand for progressive download of content. Apps that are built for Android XR are allowed to deliver additional asset packs: instead of a cumulative total of 4 GB for asset packs delivered on demand or fast follow, these apps are afforded a higher cumulative total of 30 GB.

For developers building with Unity, use [Unity Addressables](https://developer.android.com/guide/playcore/asset-delivery/integrate-unity.md.txt) along with Play Asset Delivery to manage asset packs.

*** ** * ** ***

## 4. Showcase your app with spatial video previews

To capture the attention of users browsing the Play Store on their XR headsets, you can provide an immersive preview of your app using a [spatial video asset](https://support.google.com/googleplay/android-developer/answer/9866151#zippy=%2Cpreview-video). This must be a 180°, 360°, or stereoscopic video. On Android XR devices, the Play Store will automatically display this as an immersive 3D preview, allowing users to experience the depth and scale of your content before they install the app.

*** ** * ** ***

## 5. Choose your Google Play release track

Google Play provides two pathways for publishing your Android XR app, both using the same Play Console account:

## Option A: Continue on the mobile release track (for spatialized mobile apps)

If you are adding spatial XR features to an existing mobile app, you can often bundle the XR features or content into your existing Android App Bundle (AAB).

This approach is ideal if your app maintains most of its core functionality across both mobile and XR devices, and you can continue publishing the same AAB to the mobile track. Review [this guidance](https://developer.android.com/develop/xr/package-and-distribute.md.txt#mobile-track) to be sure you are properly configuring your app's manifest file to support this use case.

## Option B: Publish to the dedicated Android XR release track

If you are building a brand-new app for XR or if the XR version is functionally too different for a single AAB, you should [publish to the Android XR dedicated release track](https://developer.android.com/develop/xr/package-and-distribute.md.txt#xr-track).

Apps published to the Android XR dedicated release track are only visible to Android XR devices that support the [`android.software.xr.api.spatial`](https://developer.android.com/develop/xr/get-started.md.txt#android.software.xr.api.spatial) feature or the [`android.software.xr.api.openxr`](https://developer.android.com/develop/xr/get-started.md.txt#android.software.xr.api.openxr) feature, giving you control over distribution.

By following this guidance, you can help ensure your innovative Android XR apps provide a quality user experience, are packaged efficiently, are delivered smoothly using PAD, and are targeted to the devices that can run them. Happy publishing!
Written by:

-

  ## [Jan Kleinert](https://developer.android.com/blog/authors/jan-kleinert.md.txt)

  ###### Developer Relations Engineer

  [read_more
  View profile](https://developer.android.com/blog/authors/jan-kleinert) ![View Jan Kleinert's profile](https://developer.android.com/static/blog/assets/Jan_Kleinert_044ab3d483_va23A.webp) ![View Jan Kleinert's profile](https://developer.android.com/static/blog/assets/Jan_Kleinert_044ab3d483_va23A.webp)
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