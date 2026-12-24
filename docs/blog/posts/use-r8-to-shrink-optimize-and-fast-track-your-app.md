---
title: https://developer.android.com/blog/posts/use-r8-to-shrink-optimize-and-fast-track-your-app
url: https://developer.android.com/blog/posts/use-r8-to-shrink-optimize-and-fast-track-your-app
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[Events \& Programs](https://developer.android.com/blog/categories/events-and-programs.md.txt)

# Use R8 to shrink, optimize, and fast-track your app

5 min read ![](https://developer.android.com/static/blog/assets/performance_Week10_467f2693b4_19FhE4.webp) 17 Nov 2025 [![View Ben Weiss's profile](https://developer.android.com/static/blog/assets/1_1_U4_K_Lr4r_A_Kx_Pq0_Crp_L3vr_Q_a4d1920594_2fRTbq.webp)](https://developer.android.com/blog/authors/ben-weiss.md.txt) [Ben Weiss](https://developer.android.com/blog/authors/ben-weiss.md.txt) Developer Relations Engineer **Use R8 to shrink, optimize, and fast-track your app**

Welcome to day one of Android Performance Spotlight Week!

We're kicking things off with the single most impactful, low-effort change you can make to improve your app's performance: enabling the R8 optimizer in **full mode**.

You probably already know R8 as a tool to shrink your app's size. It does a fantastic job of removing unused code and resources, reducing your app's size. But its real power, the one it's really *g-R8* at, is as an **optimizer**.

When you enable full mode and allow optimizations, R8 performs deep, whole-program optimizations, rewriting your code to be fundamentally more efficient. This isn't just a minor tweak.

After reading this article, check out the Performance Spotlight Week introduction to the R8 optimizer on YouTube.
[Video](https://www.youtube.com/watch?v=QqO2jZ-NZko)

## **How R8 makes your app more performant**

![](https://developer.android.com/static/blog/assets/image_dca3cc5295_Vx19b.webp)

Let's shine a spotlight on the largest steps that the R8 optimizer takes to improve app performance.

**Tree shaking** is the most important step to reduce app size. During this phase the R8 optimizer removes unused code from libraries that your app depends on as well as dead code from your own codebase.

**Method inlining** replaces a method call with the actual code, which improves runtime performance.

**Class merging**, and other strategies are applied to make the code more compact. All your beautiful abstractions, such as interfaces and class hierarchies don't matter at this point and are likely to be removed.

**Code minification** is used to change the names of classes, fields, and methods to shorter, meaningless ones. So instead of `MyDataModel` you might end up with a class called `a`. This is what causes the most confusion when reading stack traces from an R8 optimized app. (Note that we have [improved this in AGP 9.0](https://developer.android.com/studio/preview/features.md.txt#logcat-retrace)!)

**Resource shrinking** further reduces an app's size by removing unused resources such as xml files and drawables.

By applying these steps the R8 optimizer improves **app startup times** , enables **smoother UI rendering**, with fewer slow and frozen frames and improves overall on-device resource usage.

## **Case Study: Reddit's performance improvements with R8**

As one example of the performance improvements that R8 can bring, let's take a look at an example from Reddit. After enabling R8 in full mode, the Reddit for Android app saw significant performance improvements in various areas.
![](https://developer.android.com/static/blog/assets/image_a2ed383169_Z17LStM.webp)

Caption: How R8 improved Reddit's app performance

The team observed a **40% faster cold startup** , a **30% reduction in "Application Not Responding" (ANR) errors** , a **25% improvement in frame rendering** , and a **14% reduction in app size**.

These enhancements are crucial for user satisfaction. A faster startup means less waiting and quicker access to content. Fewer ANRs lead to a more stable and reliable app, reducing user frustration. Smoother frame rendering removes UI jank, making scrolling and animations feel fluid and responsive. This positive technical impact was also clearly visible in user sentiment.

You can read more about their improvements [on our blog](https://android-developers.googleblog.com/2025/11/how-reddit-used-r8-optimizer-for-high.html).

## **Non-technical side effects of using R8**

During our work with partners we have seen that these technical improvements have a direct impact on user satisfaction and can be reflected in user retention, engagement and session length. User stickiness, which can be measured with daily, weekly or monthly active users, has also been positively affected by technical performance improvements. And we've seen app ratings on the Play Store rise in correlation with R8 adoption. Sharing this with your product owners, CTOs and decision makers can help speed up your app's performance.
![](https://developer.android.com/static/blog/assets/image_68c1afc874_21jc99.webp)

So let's call it what it is: Deliberate performance optimization is a **virtue**.

## **Guiding you to a more performant app**

We heard that our developer guidance for R8 needed to be improved. So we went to work. The [developer guidance](https://developer.android.com/topic/performance/app-optimization/enable-app-optimization.md.txt) for the R8 optimizer now is much more actionable and provides comprehensive guidance to enable and debug R8.

The documentation guides you on the high-level strategy for adoption, emphasizing the importance of choosing optimization-friendly libraries and, crucially, adopting R8's features incrementally to ensure stability. This phased approach allows you to safely unlock the benefits of R8 while providing you with guidance on difficult-to-debug issues.

We have significantly expanded our [guidance on Keep Rules](https://developer.android.com/topic/performance/app-optimization/keep-rules-overview.md.txt), which are the primary mechanism for controlling the R8 optimizer. We now provide a section on what Keep Rules are, how to apply them and guide you with best practices for writing and maintaining them. We also provide practical and actionable use cases and examples, helping you understand how to correctly prevent R8 from removing code that is needed at runtime, such as code accessed via reflection or use of the JNI native interface.

The documentation now also covers essential follow-up steps and advanced scenarios. We added a section on [testing and troubleshooting](https://developer.android.com/topic/performance/app-optimization/test-and-troubleshoot-the-optimization), so you can verify the performance gains and debug any potential issues that arise. The [advanced configurations](https://developer.android.com/topic/performance/app-optimization/target-a-build-variant.md.txt) section explains how to target specific build variants, customize which resources are kept or removed, and offers special optimization instructions for library authors, ensuring you can provide an optimized and R8-friendly package for other developers to use.

## **Enable the R8 optimizer's full potential**

The R8 optimizer defaults to using "full mode" since version 8.0 of the Android Gradle Plugin. If your project has been developed over many years, it might still include a legacy flag to disable it. Check your `gradle.properties` file for this line and remove it.

`android.enableR8.fullMode=false // delete this line to enable R8's full potential`

Now check whether you have enabled R8 in your app's build.gradle.kts file for the release variant. It's enabled by setting isMinifyEnabled and isShrinkResources to true. You can also pass default and custom configuration files at this step.

```
release {

   isMinifyEnabled = true

   isShrinkResources = true

   proguardFiles(

       getDefaultProguardFile("proguard-android-optimize.txt"),

       "keep-rules.pro"

   )

}
```

## **Case Study: Disney+ performance improvements**

Engineers at **Disney+** invest in app performance and are optimizing the app's user experience. Sometimes even seemingly small changes can make a huge impact. While inspecting their R8 configuration, the team found that the `-dontoptimize` flag was being used. It was brought in by a default configuration file, which is still used in many apps today.

After replacing `proguard-android.txt` with `proguard-android-optimize.txt`, the Disney+ team saw significant improvements in their app's performance.
![](https://developer.android.com/static/blog/assets/image_e1c31bed94_ug9p6.webp)

After a new version of the app containing this change was rolled out to users, Disney+ saw 30% faster app startup and 25% fewer user-perceived ANRs.

Today many apps still use the `proguard-android.txt` file which contains the -`dontoptimize` flag. And that's where our tooling improvements come in.

## **Tooling support**

Starting with [Android Studio Narwhal 3 Feature Drop](https://developer.android.com/studio/releases/past-releases/as-narwhal-3-feature-drop-release-notes.md.txt#r8-inspections), you will see a lint warning when using `proguard-android.txt`
![](https://developer.android.com/static/blog/assets/image_d82ca43ebb_Z13Hm6l.webp)

And from AGP 9.0 onwards we are **entirely dropping support** for the file. This means you will have to migrate to `proguard-android-optimize.txt`.

We've also invested in **new Android Studio features** to make debugging R8-optimized code easier than ever. Starting in AGP 9.0 you can now automatically de-obfuscate stack traces within Android Studio's logcat for R8-processed builds, helping you pinpoint the exact line of code causing an issue, even in a fully optimized app. This will be covered in more depth in tomorrow's blog post on this Android Performance Spotlight Week.

## **Next Steps**

Check out the Performance Spotlight Week introduction to the R8 optimizer on YouTube.
[Video](https://www.youtube.com/watch?v=QqO2jZ-NZko)

## 📣 Take the Performance Challenge!

It's time to see the benefits for yourself.

We challenge you to enable R8 full mode for your app *today*.

1. Follow our developer guides to get started:[**Enable app optimization**](https://developer.android.com/topic/performance/app-optimization/enable-app-optimization.md.txt).
2. Check if you still use `proguard-android.txt` and replace it with `proguard-android-optimize.txt`.
3. Then, **measure the impact** . Don't just *feel* the difference, *verify* it. Measure your performance gains by adapting the code from our[**Macrobenchmark sample app on GitHub**](https://github.com/android/performance-samples/blob/main/MacrobenchmarkSample/macrobenchmark/src/main/kotlin/com/example/macrobenchmark/benchmark/startup/FullyDrawnStartupBenchmark.kt) to measure your startup times before and after.

We're confident you'll see a meaningful improvement in your app's performance. Use #optimizationEnabled for any questions on enabling or troubleshooting R8. We're here to help.

## Bring your questions for the Ask Android session on Friday

Use the social tag #AskAndroid to bring any performance questions. Throughout the week we are monitoring your questions and will answer several in the Ask Android session on performance on Friday, November 21. Stay tuned for tomorrow, where we'll dive even deeper into debugging and troubleshooting. But for now, get started with R8 and get your app on the fast track.
Written by:

-

  ## [Ben Weiss](https://developer.android.com/blog/authors/ben-weiss.md.txt)

  ###### Developer Relations Engineer

  [read_more
  View profile](https://developer.android.com/blog/authors/ben-weiss) ![View Ben Weiss's profile](https://developer.android.com/static/blog/assets/1_1_U4_K_Lr4r_A_Kx_Pq0_Crp_L3vr_Q_a4d1920594_2fRTbq.webp) ![View Ben Weiss's profile](https://developer.android.com/static/blog/assets/1_1_U4_K_Lr4r_A_Kx_Pq0_Crp_L3vr_Q_a4d1920594_2fRTbq.webp)
Continue reading
- ![](https://developer.android.com/static/blog/assets/performance_Week12_b8eed5b989_RfccU.webp) [![View Ben Weiss's profile](https://developer.android.com/static/blog/assets/1_1_U4_K_Lr4r_A_Kx_Pq0_Crp_L3vr_Q_a4d1920594_2fRTbq.webp)](https://developer.android.com/blog/authors/ben-weiss.md.txt)[![View Prateek Batra's profile](https://developer.android.com/static/blog/assets/default-avatar.DvQ_6oi6_Z1SMg9h.svg)](https://developer.android.com/blog/authors/sara-hamilton.md.txt) [Events \& Programs](https://developer.android.com/blog/categories/events-and-programs.md.txt)

  ## [Fully Optimized: Wrapping up Performance Spotlight Week](https://developer.android.com/blog/posts/fully-optimized-wrapping-up-performance-spotlight-week.md.txt)

  [Ben Weiss](https://developer.android.com/blog/authors/ben-weiss.md.txt), [Sara Hamilton](https://developer.android.com/blog/authors/sara-hamilton.md.txt)


  From the foundational powers of the R8 optimizer and Profile Guided Optimizations, to performance improvements with Jetpack Compose, to a new guide on leveling up your app's performance, we've covered the low effort, high impact tools you need to build a performant app.
  November 21, 2025 3 min read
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