---
title: https://developer.android.com/blog/posts/fully-optimized-wrapping-up-performance-spotlight-week
url: https://developer.android.com/blog/posts/fully-optimized-wrapping-up-performance-spotlight-week
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[Events \& Programs](https://developer.android.com/blog/categories/events-and-programs.md.txt)

# Fully Optimized: Wrapping up Performance Spotlight Week

3 min read ![](https://developer.android.com/static/blog/assets/performance_Week12_b8eed5b989_RfccU.webp) 21 Nov 2025 [![View Ben Weiss's profile](https://developer.android.com/static/blog/assets/1_1_U4_K_Lr4r_A_Kx_Pq0_Crp_L3vr_Q_a4d1920594_2fRTbq.webp)](https://developer.android.com/blog/authors/ben-weiss.md.txt)[![View Prateek Batra's profile](https://developer.android.com/static/blog/assets/default-avatar.DvQ_6oi6_Z1SMg9h.svg)](https://developer.android.com/blog/authors/sara-hamilton.md.txt) [Ben Weiss](https://developer.android.com/blog/authors/ben-weiss.md.txt) \& [Sara Hamilton](https://developer.android.com/blog/authors/sara-hamilton.md.txt) We spent the past week diving deep into sharing best practices and guidance that helps to make Android apps faster, smaller, and more stable. From the foundational powers of the **R8 optimizer** and **Profile Guided Optimizations,** to performance improvements with Jetpack Compose, to a new guide on leveling up your app's performance, we've covered the *low effort, high impact* tools you need to build a performant app.

This post serves as your index and roadmap to revisit these resources whenever you need to optimize. Here are the five key takeaways from our journey together.

## **Use the R8 optimizer to speed up your app**

The single most impactful, low-effort change you can make is fully enabling the **R8 optimizer**. It doesn't just reduce app size; it performs deep, whole-program optimizations to fundamentally rewrite your code for efficiency. Revisit your Keep Rules and get R8 back into your engineering tasks.

Our newly [updated and expanded documentation](http://d.android.com/r8) on the R8 optimizer is here to help.

**Reddit** observed a **40% faster cold startup** and **30% fewer ANR errors** after enabling R8 full mode.

You can read the [full case study on our blog](https://android-developers.googleblog.com/2025/11/how-reddit-used-r8-optimizer-for-high.html).
![](https://developer.android.com/static/blog/assets/image_6786830a66_Z1NRfRX.webp)

Engineers at **Disney+** invest in app performance and are optimizing the app's user experience. Sometimes even seemingly small changes can make a huge impact. While inspecting their R8 configuration, the team found that the `-dontoptimize` flag was being used. After enabling optimizations by removing this flag, the Disney+ team saw significant improvements in their app's performance.
![](https://developer.android.com/static/blog/assets/image_50bd3a4d41_Z1cAlDJ.webp)

So next time someone asks you what you could do to improve app performance, just link them to this post.

*Read more in our Day 1 blog: *[*Use R8 to shrink, optimize, and fast-track your app*](https://android-developers.googleblog.com/2025/11/use-r8-to-shrink-optimize-and-fast.html)
[Video](https://www.youtube.com/watch?v=QqO2jZ-NZko)

## **Guiding you to better performance**

[**Baseline Profiles**](https://developer.android.com/topic/performance/baselineprofiles/overview.md.txt) effectively remove the need for Just in Time compilation, improving startup speed, scrolling, animation and overall rendering performance. [**Startup Profiles**](https://developer.android.com/topic/performance/baselineprofiles/dex-layout-optimizations) make app startup more even more lightweight by bringing an intelligent order to your app's classes.dex files.

And to learn more about just how important Baseline Profiles are for app performance, read [**Meta's engineering blog**](https://engineering.fb.com/2025/10/01/android/accelerating-our-android-apps-with-baseline-profiles) where they shared how Baseline Profiles improved various critical performance metrics by **up to 40%** across their apps.

We continue to make Jetpack Compose more performant for you in **Jetpack Compose 1.10.** Features like [pausable composition](https://developer.android.com/reference/kotlin/androidx/compose/runtime/PausableComposition.md.txt) and the customizable cache window are crucial for maintaining zero scroll jank when dealing with complex list items.Take a look at the latest [episode](https://www.youtube.com/live/0vMDXa2PluY?si=An6wjXF2A9eVp_-J&t=2968) of #TheAndroidShow where we explain this in more detail.

*Read more in our Wednesday's blog: *[*Deeper Performance Considerations*](https://android-developers.googleblog.com/2025/11/deeper-performance-considerations.html)

## **Measuring performance can be easy as 1, 2, 3**

You can't manage what you don't measure. Our **Performance Leveling Guide** breaks down your measurement journey into five steps, starting with easily available data and building up to advanced local tooling.  

Starting at **level 1** , we'll teach you how to use readily available data from [**Android Vitals**](https://developer.android.com/topic/performance/vitals), which provides you with field data on ANRs, crashes, and excessive battery usage.

We'll also teach you how to level up. For example, we'll demonstrate how to reach **level 3** with local performance testingusing [**Jetpack Macrobenchmark**](https://developer.android.com/topic/performance/benchmarking/macrobenchmark-overview.md.txt) and the new [**UiAutomator 2.4 API**](https://developer.android.com/training/testing/other-components/ui-automator.md.txt) to accurately measure and verify any change in your app's performance.

*Read more in our Thursday's blog:* **\[Link to Thursday's Blog: Leveling Guide for your Performance Journey\]**

## **Debugging performance just got an upgrade**

Advanced optimization shouldn't mean unreadable crash reports. New features are designed to help you confidently debug R8 and background work:

**Automatic Logcat Retrace**

Starting in Android Studio Narwhal, stack traces can automatically be de-obfuscated in the Logcat window. This way you can immediately see and debug any crashes in a production-ready build.

**Narrow Keep Rules**

On Tuesday we demystified the Keep Rules needed to fix runtime crashes, emphasizing writing specific, member-level rules over overly-broad wildcards. And because it's an important topic, we made you a video as well.

And with the new lint check for wide Keep Rules, the Android Studio Otter 3 Feature Drop has you covered here as well.
![](https://developer.android.com/static/blog/assets/image_eff7d19348_ZBlcEK.webp)

We also released new guidance on [testing](https://developer.android.com/topic/performance/app-optimization/test-the-optimization.md.txt) and [troubleshooting](https://developer.android.com/topic/performance/app-optimization/troubleshoot-the-optimization.md.txt) your R8 configuration to help you get the configuration right with confidence.
[Video](https://www.youtube.com/watch?v=A0I6pNSM14o)

*Read more in our Tuesday's blog:* [Configure and troubleshoot R8 Keep Rules](https://android-developers.googleblog.com/2025/11/configure-and-troubleshoot-r8-keep-rules.html)

**Background Work**

We shared guidance on debugging common scenarios you may encounter when scheduling tasks with WorkManager.

[Background Task Inspector](https://developer.android.com/studio/inspect/task.md.txt) gives you a visual representation and graph view of WorkManager tasks, helping debug why scheduled work is delayed or failed. And our refreshed Background Work documentation [landing page](https://developer.android.com/develop/background-work) highlights task-specific APIs that are optimized for particular use cases, helping you achieve more reliable execution.  

*Read more in our Wednesday's blog:* [Background work performance considerations](https://android-developers.googleblog.com/2025/11/deeper-performance-considerations.html#:~:text=Background%20work%20performance%20considerations)

## **Performance optimization is an ongoing journey**

If you successfully took our challenge to enable R8 full mode this week, your next step is to integrate performance into your product roadmap using the [**App Performance Score**](https://developer.android.com/topic/performance/app-score.md.txt). This standardized framework helps you find the highest leverage action items for continuous improvement.

We capped off the week with the **#AskAndroid Live** Q\&A session, where engineers answered your toughest questions on R8, Profile Guided Optimizations, and more. If you missed it, look for the replay!
[Video](https://www.youtube.com/watch?v=RMnZuoozZ5w)

*Thank you for joining us! Now, get building and keep that momentum going.*
Written by:

-

  ## [Ben Weiss](https://developer.android.com/blog/authors/ben-weiss.md.txt)

  ###### Developer Relations Engineer

  [read_more
  View profile](https://developer.android.com/blog/authors/ben-weiss) ![View Ben Weiss's profile](https://developer.android.com/static/blog/assets/1_1_U4_K_Lr4r_A_Kx_Pq0_Crp_L3vr_Q_a4d1920594_2fRTbq.webp) ![View Ben Weiss's profile](https://developer.android.com/static/blog/assets/1_1_U4_K_Lr4r_A_Kx_Pq0_Crp_L3vr_Q_a4d1920594_2fRTbq.webp)
-

  ## [Sara Hamilton](https://developer.android.com/blog/authors/sara-hamilton.md.txt)

  ###### Product Manager

  [read_more
  View profile](https://developer.android.com/blog/authors/sara-hamilton) ![](https://developer.android.com/static/blog/assets/default-avatar.DvQ_6oi6_Z1SMg9h.svg) ![View Prateek Batra's profile](https://developer.android.com/static/blog/assets/default-avatar.DvQ_6oi6_Z1SMg9h.svg)
Continue reading
- ![](https://developer.android.com/static/blog/assets/performance_Week10_467f2693b4_19FhE4.webp) [![View Ben Weiss's profile](https://developer.android.com/static/blog/assets/1_1_U4_K_Lr4r_A_Kx_Pq0_Crp_L3vr_Q_a4d1920594_2fRTbq.webp)](https://developer.android.com/blog/authors/ben-weiss.md.txt) [Events \& Programs](https://developer.android.com/blog/categories/events-and-programs.md.txt)

  ## [Use R8 to shrink, optimize, and fast-track your app](https://developer.android.com/blog/posts/use-r8-to-shrink-optimize-and-fast-track-your-app.md.txt)

  [Ben Weiss](https://developer.android.com/blog/authors/ben-weiss.md.txt)


  We're kicking things off with the single most impactful, low-effort change you can make to improve your app's performance: enabling the R8 optimizer in full mode.
  November 17, 2025 5 min read
- ![](https://developer.android.com/static/blog/assets/ADS_Compose_blog_1_9a0f711253_Z2jewd5.webp) [![View Rebecca Gutteridge's profile](https://developer.android.com/static/blog/assets/unnamed_28_42b5e825ea_1MlfGM.webp)](https://developer.android.com/blog/authors/rebecca-gutteridge.md.txt) [Events \& Programs](https://developer.android.com/blog/categories/events-and-programs.md.txt)

  ## [Build for every screen with the latest Jetpack Compose updates from Android Developer Summit](https://developer.android.com/blog/posts/build-for-every-screen-jetpack-compose-updates.md.txt)

  [Rebecca Gutteridge](https://developer.android.com/blog/authors/rebecca-gutteridge.md.txt)


  The Android ecosystem is a multi-device reality that spans phones, foldables, tablets, wearables, in-car displays, XR, and Googlebook. In this landscape, adaptive development is foundational to reaching users wherever they are.
  November 4, 2026 3 min read
  - [#Jetpack Compose](https://developer.android.com/blog/topics/jetpack-compose.md.txt)
- ![](https://developer.android.com/static/blog/assets/ABL_146_ADS_Spotlight_Tools_and_Performance_47f52bd6b1_Zi3DUW.webp) [![View Adarsh Fernando's profile](https://developer.android.com/static/blog/assets/Adarsh_profile_picture_8e88f2831a_Z1Axs64.webp)](https://developer.android.com/blog/authors/adarsh-fernando.md.txt) [Events \& Programs](https://developer.android.com/blog/categories/events-and-programs.md.txt)

  ## [What's new in Android developer tools and performance at Android Dev Summit](https://developer.android.com/blog/posts/android-dev-summit-26-developer-tools-performance.md.txt)

  [Adarsh Fernando](https://developer.android.com/blog/authors/adarsh-fernando.md.txt)


  This year at Android Dev Summit we shared how Android's developer tools are evolving to help you be more productive alongside your agents.
  October 28, 2026 10 min read
  - [#Android](https://developer.android.com/blog/topics/android.md.txt)
- ![](https://developer.android.com/static/blog/assets/Google_For_Developers_Android_Text_Strapi_2000x1000_2d4221d884_2cdxMf.webp) [Events \& Programs](https://developer.android.com/blog/categories/events-and-programs.md.txt)

  ## [Build for the future with the Android XR Developer Catalyst Program --- Apply now!](https://developer.android.com/blog/posts/build-for-the-future-with-the-android-xr-developer-catalyst-program-apply-now.md.txt)


  We're opening applications for the Android XR Developer Catalyst Program, a dedicated initiative to accelerate the development of Android XR apps ready to launch within the next year.
  May 19, 2026 1 min read
  - [#Android XR](https://developer.android.com/blog/topics/android-xr.md.txt)
  - [#intelligent eyewear](https://developer.android.com/blog/topics/intelligent-eyewear.md.txt)
  - [#Wired XR glasses](https://developer.android.com/blog/topics/wired-xr-glasses.md.txt)
  - +1 ↩
Stay in the loop


Get the latest Android development insights delivered to your inbox
weekly.
[mail
Subscribe](https://developer.android.com/subscribe) ![A 3D illustration of the Android mascot, wearing a jetpack that's emitting a large cloud of bubbles](https://developer.android.com/static/blog/assets/rocket-android.CVJQZOf1_1zVtXW.webp)