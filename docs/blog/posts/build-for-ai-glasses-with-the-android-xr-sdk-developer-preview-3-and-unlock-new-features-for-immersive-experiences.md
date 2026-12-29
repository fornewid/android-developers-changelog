---
title: https://developer.android.com/blog/posts/build-for-ai-glasses-with-the-android-xr-sdk-developer-preview-3-and-unlock-new-features-for-immersive-experiences
url: https://developer.android.com/blog/posts/build-for-ai-glasses-with-the-android-xr-sdk-developer-preview-3-and-unlock-new-features-for-immersive-experiences
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[Product News](https://developer.android.com/blog/categories/product-news.md.txt)

# Build for AI Glasses with the Android XR SDK Developer Preview 3 and unlock new features for immersive experiences

3 min read ![](https://developer.android.com/static/blog/assets/buildfor_A_Iglassesxr_5141a407fc_Z1HekUc.webp) 08 Dec 2025 [![View Matthew McCullough's profile](https://developer.android.com/static/blog/assets/matthew_mccullough_dc22050a18_51Njy.webp)](https://developer.android.com/blog/authors/matthew-mccullough.md.txt) [Matthew McCullough](https://developer.android.com/blog/authors/matthew-mccullough.md.txt) Vice President, Product Management, Android Developer In October, Samsung launched [Galaxy XR](https://android-developers.googleblog.com/2025/10/giving-your-apps-new-home-on-samsung.html) - the first device powered by [Android XR](http://d.android.com/xr). And it's been amazing seeing what some of you have been building! Here's what some of our developers have been saying about their journey into Android XR.

*Android XR gave us a whole new world to build our app within. Teams should ask themselves: What is the biggest, boldest version of your experience that you could possibly build? This is your opportunity to finally put into action what you've always wanted to do, because now, you have the platform that can make it real. - *[Kristen Coke, Calm, Lead Product Manager](https://android-developers.googleblog.com/2025/10/how-calm-reimagined-mindfulness-for.html)

You've also seen us share a first look at other upcoming devices that work with Android XR like Project Aura from [XREAL](http://www.xreal.com/aura) and [stylish glasses](https://blog.google/products/android/android-xr-gemini-glasses-headsets/) from Gentle Monster and Warby Parker.

To support the expanding selection of XR devices, we are announcing **Android XR SDK Developer Preview 3!**
![](https://developer.android.com/static/blog/assets/image_8c8c9dea97_Z6lO1L.webp)

With Android XR SDK Developer Preview 3, on top of building [**immersive experiences**](https://developer.android.com/develop/xr/explore/immersive) for devices such as Galaxy XR, you can also now build [**augmented experiences**](https://developer.android.com/develop/xr/explore/augmented) for upcoming AI Glasses with Android XR.

### New tools and libraries for augmented experiences

With developer preview 3, we are unlocking the tools and libraries you need to build intelligent and hands-free augmented experiences for AI Glasses. AI Glasses are lightweight and portable for all day wear. You can extend your existing mobile app to take advantage of the built-in speakers, camera, and microphone to provide new, thoughtful and helpful user interactions. With the addition of a small display on display AI Glasses, you can privately present information to users. AI Glasses are perfect for experiences that can help enhance a user's focus and presence in the real world.
![](https://developer.android.com/static/blog/assets/image_4dc96f367c_2gIHOE.webp)

To power augmented experiences on AI Glasses, we are introducing two new, purpose-built libraries to the Jetpack XR SDK:

- **Jetpack Projected** - built to bridge mobile devices and AI Glasses with features that allow you to [access sensors, speakers, and displays](https://developer.android.com/develop/xr/jetpack-xr-sdk/access-hardware.md.txt) on glasses
- **Jetpack Compose Glimmer** - new design language and [UI components](https://developer.android.com/develop/xr/jetpack-xr-sdk/jetpack-compose-glimmer/whats-included#components) for crafting and styling your augmented experiences on display AI Glasses

Jetpack Compose Glimmer is a demonstration of design best practices for beautiful, optical see-through augmented experiences. With UI components optimized for the input modality and styling requirements of display AI Glasses, Jetpack Compose Glimmer is designed for clarity, legibility, and minimal distraction.
![](https://developer.android.com/static/blog/assets/image_266f9f13a9_Z1DPD9W.webp)

To help visualize and test your Jetpack Compose Glimmer UI we are introducing the AI Glasses emulator in [Android Studio](https://developer.android.com/studio/preview.md.txt). The new AI Glasses emulator can simulate glasses-specific interactions such as touchpad and voice input.
![](https://developer.android.com/static/blog/assets/AI_Glasses_Emulator_301e46b50c_Zx1MYJ.webp)

Beyond the new Jetpack Projected and Jetpack Compose Glimmer libraries, we are also expanding **ARCore for Jetpack XR** to support AI Glasses. We are starting off with [motion tracking](https://developer.android.com/develop/xr/jetpack-xr-sdk/arcore/device-pose.md.txt) and [geospatial capabilities](https://developer.android.com/develop/xr/jetpack-xr-sdk/arcore/geospatial.md.txt) for augmented experiences - the exact features that enable you to create helpful navigation experiences perfect for all-day-wear devices like AI Glasses.
![](https://developer.android.com/static/blog/assets/navigation_961934fb0b_1tEp1M.webp)

### Expanding support for immersive experiences

We continue to invest in the libraries and tooling that power immersive experiences for **XR Headsets** like Samsung Galaxy XR and wired **XR Glasses** like the upcoming Project Aura from XREAL. We've been listening to your feedback and have added several highly-requested features to the **Jetpack XR SDK** since developer preview 2.

**Jetpack SceneCore** now features dynamic [glTF model loading via URIs and improved materials](https://developer.android.com/develop/xr/tas-xr-gltf-model-materials) support for creating new PBR materials at runtime. Additionally, the [SurfaceEntity](https://developer.android.com/reference/androidx/xr/scenecore/SurfaceEntity.md.txt) component has been [enhanced with full Widevine Digital Rights Management](https://developer.android.com/develop/xr/jetpack-xr-sdk/add-spatial-video.md.txt#play-drm) (DRM) support and new shapes, allowing it to [render 360-degree and 180-degree videos](https://developer.android.com/develop/xr/jetpack-xr-sdk/add-spatial-video.md.txt#play-180) in spheres and hemispheres.

In **Jetpack Compose for XR** , you'll find new features like the [UserSubspace](https://developer.android.com/develop/xr/tas-xr-user-subspace) component for follow behavior, ensuring content remains in the user's view regardless of where they look. Additionally, you can now use [spatial animations](https://developer.android.com/reference/kotlin/androidx/xr/compose/subspace/animation/SpatialTransitions) for smooth transitions like sliding or fading. And to support an expanding ecosystem of immersive devices with diverse display capabilities, you can now specify [layout sizes](https://developer.android.com/develop/xr/jetpack-xr-sdk/subspacemodifiers) as fractions of the user's comfortable field of view.

In **Material Design for XR** , new components automatically adapt spatially via [overrides](https://developer.android.com/develop/xr/jetpack-xr-sdk/material-design.md.txt#use-enablexrcomponentoverrides). These include [dialogs](https://developer.android.com/develop/xr/jetpack-xr-sdk/material-design.md.txt#dialogs) that elevate spatially, and [navigation bars](https://developer.android.com/develop/xr/jetpack-xr-sdk/material-design.md.txt#navigation-bar), which pop out into an Orbiter. Additionally, there is a new [SpaceToggleButton](https://developer.android.com/reference/kotlin/androidx/xr/compose/material3/package-summary.md.txt#SpaceToggleButton(androidx.compose.ui.Modifier,androidx.compose.material3.IconToggleButtonColors,kotlin.Function1)) component for easily transitioning to and from full space.

<br />

And in **ARCore for Jetpack XR** , new perception capabilities have been added, including [face tracking](https://developer.android.com/develop/xr/jetpack-xr-sdk/arcore/face.md.txt) with 68 blendshape values unlocking a world of facial gestures. You can also use [eye tracking](https://developer.android.com/reference/kotlin/androidx/xr/arcore/Eye.md.txt) to power virtual avatars, and [depth maps](https://developer.android.com/develop/xr/jetpack-xr-sdk/arcore/depth.md.txt) to enable more-realistic interactions with a user's environment.

For devices like Project Aura from XREAL, we are introducing the [XR Glasses emulator](https://developer.android.com/studio/releases/emulator.md.txt) in Android Studio. This essential tool is designed to give you accurate content visualization, while matching real device specifications for Field of View (FoV), Resolution, and DPI to accelerate your development.
![](https://developer.android.com/static/blog/assets/xrglasses_emulator_haxr_cropped_b46d37d949_1flLCG.webp)

If you build immersive experiences with [Unity](https://unity.com/), we're also expanding your perception capabilities in the **Android XR SDK for Unity**. In addition to lots of bug fixes and other improvements, we are expanding tracking capabilities to include: QR and ArUco codes, planar images, and body tracking (experimental). We are also introducing a much-requested feature: scene meshing. It enables you to have much deeper interactions with your user's environment - your digital content can now bounce off of walls and climb up couches!

And that's just the tip of the iceberg! Be sure to check out our [immersive experiences](https://developer.android.com/develop/xr/explore/immersive) page for more information.

### Get Started Today!

The **Android XR SDK Developer Preview 3 is available today** ! Download the latest [Android Studio Canary](https://developer.android.com/studio/preview.md.txt) (Otter 3, Canary 4 or later) and upgrade to the latest emulator version (36.4.3 Canary or later) and then visit [developer.android.com/xr](http://developer.android.com/xr) to get started with the latest libraries and [samples](https://developer.android.com/develop/xr/samples) you need to build for the growing selection of Android XR devices. We're building Android XR together with you! Don't forget to share your [feedback, suggestions, and ideas](https://developer.android.com/develop/xr/support.md.txt) with our team as you progress on your journey in Android XR.
Written by:

-

  ## [Matthew McCullough](https://developer.android.com/blog/authors/matthew-mccullough.md.txt)

  ###### Vice President, Product Management, Android Developer

  [read_more
  View profile](https://developer.android.com/blog/authors/matthew-mccullough) ![View Matthew McCullough's profile](https://developer.android.com/static/blog/assets/matthew_mccullough_dc22050a18_51Njy.webp) ![View Matthew McCullough's profile](https://developer.android.com/static/blog/assets/matthew_mccullough_dc22050a18_51Njy.webp)
Continue reading
- ![](https://developer.android.com/static/blog/assets/ABL_178_The_First_Beta_of_Android_18_DESIGN_Header_and_metadata_6c20f654c2_13fsc9.webp) [![View Matthew McCullough's profile](https://developer.android.com/static/blog/assets/matthew_mccullough_dc22050a18_51Njy.webp)](https://developer.android.com/blog/authors/matthew-mccullough.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [The first beta of Android 18](https://developer.android.com/blog/posts/the-first-beta-of-android-18.md.txt)

  [Matthew McCullough](https://developer.android.com/blog/authors/matthew-mccullough.md.txt)


  Today we're releasing the first beta of Android 18, continuing our work to build a platform that prioritizes privacy, security, and refined performance. This build kicks off our biweekly Android 18 Beta release cycle, running in parallel with the conclusion of the Android 17 QPR3 Beta program.
  December 4, 2026 13 min read
  - [#Android](https://developer.android.com/blog/topics/android.md.txt)
  - [#beta](https://developer.android.com/blog/topics/beta.md.txt)
  - [#Android 18](https://developer.android.com/blog/topics/android-18.md.txt)
  - +1 ↩
- ![](https://developer.android.com/static/blog/assets/Mesa_de_trabajo_1_copy_8_3f8cf8a935_Z1799P4.webp) [![View Matthew McCullough's profile](https://developer.android.com/static/blog/assets/matthew_mccullough_dc22050a18_51Njy.webp)](https://developer.android.com/blog/authors/matthew-mccullough.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Agentic and Flexible: A next era of Android development](https://developer.android.com/blog/posts/build-it-your-way-a-next-era-of-android-development.md.txt)

  [Matthew McCullough](https://developer.android.com/blog/authors/matthew-mccullough.md.txt)


  Today, at the Android Dev Summit, we are announcing the broad availability of many tools and APIs designed to remove everyday friction and give you more flexibility to build great Android apps.
  October 28, 2026 4 min read
  - [#Android](https://developer.android.com/blog/topics/android.md.txt)
- ![](https://developer.android.com/static/blog/assets/Bench_2_0_Strapi_bench_8767d57564_ZmnAe.webp) [![View Matthew McCullough's profile](https://developer.android.com/static/blog/assets/matthew_mccullough_dc22050a18_51Njy.webp)](https://developer.android.com/blog/authors/matthew-mccullough.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Android Bench 2.0: Pushing the frontier with challenging long-horizon tasks](https://developer.android.com/blog/posts/android-bench-2-0-pushing-the-frontier-with-challenging-long-horizon-tasks.md.txt)

  [Matthew McCullough](https://developer.android.com/blog/authors/matthew-mccullough.md.txt)


  Today we're releasing the first set of long-horizon tasks (LHT), which are tasks of great complexity that take an engineer multiple days or even a week to complete. We are also introducing agentic evaluation, starting with agents from corresponding model providers.
  September 17, 2026 3 min read
  - [#Agentic Android development](https://developer.android.com/blog/topics/agentic-android-development.md.txt)
  - [#Android Bench](https://developer.android.com/blog/topics/android-bench.md.txt)
- ![](https://developer.android.com/static/blog/assets/Strapi_Hero_White_e4dbee04d8_jD3SM.webp) [![View Matthew McCullough's profile](https://developer.android.com/static/blog/assets/matthew_mccullough_dc22050a18_51Njy.webp)](https://developer.android.com/blog/authors/matthew-mccullough.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Android 17 is Here](https://developer.android.com/blog/posts/android-17-is-here.md.txt)

  [Matthew McCullough](https://developer.android.com/blog/authors/matthew-mccullough.md.txt)


  Today we're releasing Android 17 and making it available on most supported Pixel devices. Look for new devices running Android 17 in the coming months.
  June 16, 2026 13 min read
  - [#Android 17](https://developer.android.com/blog/topics/android-17.md.txt)
Stay in the loop


Get the latest Android development insights delivered to your inbox
weekly.
[mail
Subscribe](https://developer.android.com/subscribe) ![A 3D illustration of the Android mascot, wearing a jetpack that's emitting a large cloud of bubbles](https://developer.android.com/static/blog/assets/rocket-android.CVJQZOf1_1zVtXW.webp)