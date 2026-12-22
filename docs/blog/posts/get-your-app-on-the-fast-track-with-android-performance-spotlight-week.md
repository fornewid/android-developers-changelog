---
title: https://developer.android.com/blog/posts/get-your-app-on-the-fast-track-with-android-performance-spotlight-week
url: https://developer.android.com/blog/posts/get-your-app-on-the-fast-track-with-android-performance-spotlight-week
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[How-tos](https://developer.android.com/blog/categories/how-tos.md.txt)

# Get your app on the fast track with Android Performance Spotlight Week!

3 min read ![](https://developer.android.com/static/blog/assets/performance_Week9_2c643934fa_1VESew.webp) 17 Nov 2025 [![View Ben Weiss's profile](https://developer.android.com/static/blog/assets/1_1_U4_K_Lr4r_A_Kx_Pq0_Crp_L3vr_Q_a4d1920594_2fRTbq.webp)](https://developer.android.com/blog/authors/ben-weiss.md.txt) [Ben Weiss](https://developer.android.com/blog/authors/ben-weiss.md.txt) Developer Relations Engineer When working on new features, app performance often takes a back seat. However, while it's not always top of mind for developers, users can see exactly where your app's performance lags behind. When that new feature takes a long time to load or is slow to render, your users can become frustrated. And unhappy users are more likely to abandon the feature you spent so much time on.

**App performance is a core part of user experience and app quality, and recent studies and research shows that it's highly correlated with increased user satisfaction, higher retention, and better review scores.**

And we're here to help... Welcome to **Android Performance Spotlight Week**! All week long, we're providing you with low-effort, high-impact tools and guidance to get your app on the fast track to better performance. We help you lay the foundation and then dive deeper into helping your app become a better version of itself.

The R8 optimizer and Profile Guided Optimizations are foundational tools to improve overall app performance. And that's why we just released significant improvements to Android Studio tooling for performance and with the [Android Gradle Plugin 9.0](https://developer.android.com/build/releases/agp-preview) we're introducing new APIs to make it easier for you to do the right thing when configuring the R8 Android app optimizer. Jetpack Compose version 1.10, which is now in [beta](https://developer.android.com/jetpack/androidx/releases/compose-animation.md.txt#1.10.0-beta02), ships with several features that improve app rendering performance. In addition to these updates, we're bringing you a refresher on improving app health and performance monitoring. Some of our partners are going to tell their performance improvement stories as well.

[Video](https://www.youtube.com/watch?v=iohKX5gI5Kw)

**Stay tuned to the blog all week as we'll be updating this post with a digest of all the content released.** We're excited to share these updates and help you improve your app's performance.

Here's a closer look at what we'll be covering:

## Monday: Deliberate performance optimization with R8

*November 17, 2025*

We're kicking off with a deep dive into the R8 optimizer. It's not just about shrinking your app's size, it's about gaining a fundamental understanding of how the R8 optimizer can improve performance in your app and why you should use it right away. We just published the largest overhaul of [new technical guidance](http://d.android.com/r8) to date. The guides cover how to enable, configure and troubleshoot the R8 optimizer. On Monday you'll also see case studies from top partners showing the real-world gains they achieved.

[Video](https://www.youtube.com/watch?v=QqO2jZ-NZko)

**Read the** [**blog post**](https://android-developers.googleblog.com/2025/11/use-r8-to-shrink-optimize-and-fast.html)**and** [**developer guide**](http://d.android.com/r8)**.**

## Tuesday: Debugging and troubleshooting R8

*November 18, 2025*

We tackle the "Why does my app crash after enabling R8?" question head-on. We know advanced optimization can sometimes reveal edge cases, so we're focusing on [debugging and troubleshooting R8 related issues](https://developer.android.com/topic/performance/app-optimization/test-and-troubleshoot-the-optimization). We'll show you how to use new features in Android Studio to de-obfuscate stack traces, identify common configuration problems, and implement best practices to get the most out of R8. We want you to feel confident, not just hopeful, when you flip the switch.

[Video](https://www.youtube.com/watch?v=A0I6pNSM14o)

**Read the** [**blog post**](https://android-developers.googleblog.com/2025/11/configure-and-troubleshoot-r8-keep-rules.html)**and developer guide on** [**testing**](https://developer.android.com/topic/performance/app-optimization/test-the-optimization.md.txt)**and** [**troubleshooting**](https://developer.android.com/topic/performance/app-optimization/troubleshoot-the-optimization.md.txt)**R8.**

## Wednesday: Deeper performance considerations

*November 19, 2025*

Mid-week, we explore high-impact performance offerings *beyond* the R8 optimizer. We'll show you how to supercharge your app's startup and interactions using Profile Guided Optimization with [Baseline Profiles](https://developer.android.com/topic/performance/baselineprofiles/overview.md.txt) and [Startup Profiles](https://developer.android.com/topic/performance/baselineprofiles/dex-layout-optimizations).They are ready and proven to deliver another massive boost. We also have exciting news on [Jetpack Compose](https://developer.android.com/develop/ui/compose/performance.md.txt) rendering performance improvements. Plus, we'll share how to optimize your app's health by [managing background work effectively](https://developer.android.com/develop/background-work/background-tasks.md.txt).

**Read the** [**blog post**](https://android-developers.googleblog.com/2025/11/deeper-performance-considerations.html)**.**

## Thursday: Measure and improve

*November 20, 2025*

It's not an improvement if you can't prove it. Thursday is dedicated to performance measurement. We'll share our complete guide, starting from local measurement and debugging with tools like [Jetpack Macrobenchmark](https://developer.android.com/topic/performance/benchmarking/macrobenchmark-overview.md.txt) and the new [UiAutomator API](https://developer.android.com/training/testing/other-components/ui-automator.md.txt) to capture jank and startup times, all the way to monitoring your app in the wild. You'll learn about [Play Vitals](https://play.google.com/intl/de/console/about/vitals/) andother new APIsto understand your *real user* performance and quantify your success.

**Read the** [**blog post**](https://android-developers.googleblog.com/2025/11/leveling-guide-for-your-performance.html)**.**

## Friday: Ask Android Live

*November 21, 2025*

We cap off the week with an in-depth, live conversation. This is your chance to talk directly with the engineers and Developer Relations team who build and use these tools every day. We'll have a panel of experts from the **R8 and other performance teams** ready to answer your toughest questions live. Get your questions ready!

**Read the** [**blog post**](https://android-developers.googleblog.com/2025/11/fully-optimized-wrapping-up-performance.html)**and watch the recording of our Ask Android Session.**

[Video](https://www.youtube.com/watch?v=RMnZuoozZ5w)

*** ** * ** ***

### 📣 Take the Performance Challenge!

We're not just sharing guidance. We're challenging you to put it into action!

Here's our challenge for you this week: **Enable R8 full mode for your app.**

1. Follow our developer guides to get started:[**Enable app optimization**](https://developer.android.com/topic/performance/app-optimization/enable-app-optimization.md.txt).
2. Then, **measure the impact** . Don't just *feel* the difference, *verify* it. Measure your performance gains by using or adapting the code from our[**Macrobenchmark sample app on GitHub**](https://github.com/android/performance-samples/blob/main/MacrobenchmarkSample/macrobenchmark/src/main/kotlin/com/example/macrobenchmark/benchmark/startup/FullyDrawnStartupBenchmark.kt) to measure your startup times before and after.

We're confident you'll see a meaningful improvement in your app's performance.

While you're at it, use the social tags #AskAndroid to bring your questions. Throughout the week our experts are monitoring and answering your questions.
- [#Performance](https://developer.android.com/blog/topics/performance.md.txt)
- [#R8](https://developer.android.com/blog/topics/r8.md.txt)
Written by:

-

  ## [Ben Weiss](https://developer.android.com/blog/authors/ben-weiss.md.txt)

  ###### Developer Relations Engineer

  [read_more
  View profile](https://developer.android.com/blog/authors/ben-weiss) ![View Ben Weiss's profile](https://developer.android.com/static/blog/assets/1_1_U4_K_Lr4r_A_Kx_Pq0_Crp_L3vr_Q_a4d1920594_2fRTbq.webp) ![View Ben Weiss's profile](https://developer.android.com/static/blog/assets/1_1_U4_K_Lr4r_A_Kx_Pq0_Crp_L3vr_Q_a4d1920594_2fRTbq.webp)
Continue reading
- ![](https://developer.android.com/static/blog/assets/AFD_ABL_104_Jet_Packer_App_Functions_Strapi_6b8d975401_ZRbYap.webp) [![View Ben Weiss's profile](https://developer.android.com/static/blog/assets/1_1_U4_K_Lr4r_A_Kx_Pq0_Crp_L3vr_Q_a4d1920594_2fRTbq.webp)](https://developer.android.com/blog/authors/ben-weiss.md.txt) [How-tos](https://developer.android.com/blog/categories/how-tos.md.txt)

  ## [Build intelligent Android apps: Integrate into Android's intelligence system using AppFunctions](https://developer.android.com/blog/posts/build-intelligent-android-apps-integrate-into-android-s-intelligence-system-using-app-functions.md.txt)

  [Ben Weiss](https://developer.android.com/blog/authors/ben-weiss.md.txt)


  Welcome back to the blog post series "Build intelligent Android apps" where we take a basic Android app and transform it into a personalized, intelligent, and agentic experience. In our previous post, we explored how to leverage Firebase AI Logic to build cloud-hosted and hybrid AI features.
  July 21, 2026 6 min read
  - [#Intelligent Apps](https://developer.android.com/blog/topics/intelligent-apps.md.txt)
- ![](https://developer.android.com/static/blog/assets/Engineering_Memory_Blog_Strapi_3_bfd74f43e5_Z1unXc4.webp) [![View Alice Yuan's profile](https://developer.android.com/static/blog/assets/Alice_Yuan_552a4dd4ee_Z1cHgMW.webp)](https://developer.android.com/blog/authors/alice-yuan.md.txt)[![View Ajesh Pai's profile](https://developer.android.com/static/blog/assets/Ajesh_R_Pai_fc75c62777_1XcV4X.webp)](https://developer.android.com/blog/authors/ajesh-pai.md.txt)[![View Fung Lam's profile](https://developer.android.com/static/blog/assets/Fung_Lam_profile_633041f048_viwYX.webp)](https://developer.android.com/blog/authors/fung-lam.md.txt) [How-tos](https://developer.android.com/blog/categories/how-tos.md.txt)

  ## [Prioritizing Memory Efficiency: Essential Steps for Android 17](https://developer.android.com/blog/posts/prioritizing-memory-efficiency-essential-steps-for-android-17.md.txt)

  [Alice Yuan](https://developer.android.com/blog/authors/alice-yuan.md.txt), [Ajesh Pai](https://developer.android.com/blog/authors/ajesh-pai.md.txt), [Fung Lam](https://developer.android.com/blog/authors/fung-lam.md.txt)


  While app performance is often equated with a smooth UI and fast start times, memory serves as the silent foundation upon which these visible metrics are built. It's no secret that we're seeing a shift where device memory is more important than ever.
  June 2, 2026 10 min read
  - [#Memory](https://developer.android.com/blog/topics/memory.md.txt)
  - [#Android](https://developer.android.com/blog/topics/android.md.txt)
  - [#Performance](https://developer.android.com/blog/topics/performance.md.txt)
  - +1 ↩
- ![](https://developer.android.com/static/blog/assets/performance_Week11_efe6dd10be_1ULXct.webp) [![View Ben Weiss's profile](https://developer.android.com/static/blog/assets/1_1_U4_K_Lr4r_A_Kx_Pq0_Crp_L3vr_Q_a4d1920594_2fRTbq.webp)](https://developer.android.com/blog/authors/ben-weiss.md.txt)[![View Breana Tate's profile](https://developer.android.com/static/blog/assets/Breana_Tate_24c1d03bf2_1PpSPG.webp)](https://developer.android.com/blog/authors/breana-tate.md.txt)[![View Jossi Wolf's profile](https://developer.android.com/static/blog/assets/Jossi_Wolf_d703979815_M1Gw1.webp)](https://developer.android.com/blog/authors/jossi-wolf.md.txt) [How-tos](https://developer.android.com/blog/categories/how-tos.md.txt)

  ## [Deeper Performance Considerations](https://developer.android.com/blog/posts/deeper-performance-considerations.md.txt)

  [Ben Weiss](https://developer.android.com/blog/authors/ben-weiss.md.txt), [Breana Tate](https://developer.android.com/blog/authors/breana-tate.md.txt), [Jossi Wolf](https://developer.android.com/blog/authors/jossi-wolf.md.txt)


  We're covering Profile Guided Optimization, Jetpack Compose performance improvements and considerations on working behind the scenes.
  November 19, 2025 8 min read
- ![](https://developer.android.com/static/blog/assets/blog_hero_2000x1000_f8bfada59e_ZCw5m0.webp) [![View Rebecca Franks's profile](https://developer.android.com/static/blog/assets/unnamed_12_b05cc1bf55_Z1XnKqa.webp)](https://developer.android.com/blog/authors/rebecca-franks.md.txt) [How-tos](https://developer.android.com/blog/categories/how-tos.md.txt)

  ## [Catching Jetpack Compose performance gotchas with your AI coding agent](https://developer.android.com/blog/posts/jetpack-compose-performance-skill-ai-agent.md.txt)

  [Rebecca Franks](https://developer.android.com/blog/authors/rebecca-franks.md.txt)


  On a modern 120 Hz Android phone, your app gets roughly 8.3 milliseconds to produce each frame. Meet that metric every time and everything feels smooth. Miss it, and your users feel the stutter right away.
  December 15, 2026 10 min read
Stay in the loop


Get the latest Android development insights delivered to your inbox
weekly.
[mail
Subscribe](https://developer.android.com/subscribe) ![A 3D illustration of the Android mascot, wearing a jetpack that's emitting a large cloud of bubbles](https://developer.android.com/static/blog/assets/rocket-android.CVJQZOf1_1zVtXW.webp)