---
title: https://developer.android.com/blog/posts/deeper-performance-considerations
url: https://developer.android.com/blog/posts/deeper-performance-considerations
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[How-tos](https://developer.android.com/blog/categories/how-tos.md.txt)

# Deeper Performance Considerations

8 min read ![](https://developer.android.com/static/blog/assets/performance_Week11_efe6dd10be_1ULXct.webp) 19 Nov 2025 3 Authors [Ben Weiss,](https://developer.android.com/blog/authors/ben-weiss.md.txt) [Breana Tate,](https://developer.android.com/blog/authors/breana-tate.md.txt) [Jossi Wolf](https://developer.android.com/blog/authors/jossi-wolf.md.txt) Compose yourselves and let us guide you through more background on performance.

Welcome to day 3 of Performance Spotlight Week. Today we're continuing to share details and guidance on important areas of app performance. We're covering Profile Guided Optimization, Jetpack Compose performance improvements and considerations on working behind the scenes. Let's dive right in.

## **Profile Guided Optimization**

[Baseline Profiles](https://developer.android.com/topic/performance/baselineprofiles/overview.md.txt) and [Startup Profiles](https://developer.android.com/topic/performance/baselineprofiles/dex-layout-optimizations) are foundational to improve an Android app's startup and runtime performance. They are part of a group of performance optimizations called Profile Guided Optimization.

When an app is packaged, the d8 dexer takes classes and methods and populates your app's `classes.dex` files. When a user opens the app, these dex files are loaded, one after the other until the app can start. By providing a **Startup Profile** you let d8 know which classes and methods to pack in the first `classes.dex` files. This structure allows the app to load fewer files, which in turn improves startup speed.

Baseline Profiles effectively move the Just in Time (JIT) compilation steps away from user devices and onto developer machines. The generated Ahead Of Time (AOT) compiled code has proven to reduce startup time and rendering issues alike.

## **Trello and Baseline Profiles**

We asked engineers on the Trello app how Baseline Profiles affected their app's performance. After applying Baseline Profiles to their main user journey, Trello saw a significant 25 % reduction in app startup time.
![](https://developer.android.com/static/blog/assets/image_be5bddd852_Z1GsjQe.webp)

Trello was able to improve their app's startup time by 25 % by using baseline profiles.

## **Baseline Profiles at Meta**

Also, engineers at Meta recently published an article on how they are [accelerating their Android apps with Baseline Profiles](https://engineering.fb.com/2025/10/01/android/accelerating-our-android-apps-with-baseline-profiles/).
![](https://developer.android.com/static/blog/assets/image_557c651300_Z1G2nKs.webp)

Across Meta's apps the teams have seen various critical metrics improve by up to 40 % after applying Baseline Profiles.

**Technical improvements like these help you improve user satisfaction and business success as well. Sharing this with your product owners, CTOs and decision makers can also help speed up your app's performance.**

## **Get started with Baseline Profiles**

To generate either a Baseline or Startup Profile, you write a [macrobenchmark](https://developer.android.com/topic/performance/benchmarking/macrobenchmark-overview.md.txt) test that exercises the app. During the test profile data is collected which will be used during app compilation. The tests are written using the new [UiAutomator API](https://developer.android.com/training/testing/other-components/ui-automator.md.txt), which we'll cover tomorrow.

Writing a benchmark like this is straightforward and you can see the full sample on [GitHub](https://github.com/android/performance-samples/tree/main/MacrobenchmarkSample).

```
@Test

fun profileGenerator() {

    rule.collect(

        packageName = TARGET_PACKAGE,

        maxIterations = 15,

        stableIterations = 3,

        includeInStartupProfile = true

    ) {

        uiAutomator {

            startApp(TARGET_PACKAGE)

        }

    }


}
```

## Considerations

Start by writing a macrobenchmark tests Baseline Profile and a Startup Profile for the path most traveled by your users. This means the main entry point that your users take into your app which usually is *after they logged in*. Then continue to write more test cases to capture a more complete picture only for Baseline Profiles. You do not need to cover everything with a Baseline Profile. Stick to the most used paths and measure performance in the field. More on that in tomorrow's post.

## Get started with Profile Guided Optimization

To learn how Baseline Profiles work under the hood, watch this video from the Android Developers Summit:
[Video](https://www.youtube.com/watch?v=yJm5On5Gp4c)

And check out the Android Build Time episode on Profile Guided Optimization for another in-depth look:
[Video](https://www.youtube.com/watch?v=8zgNN0Z44TE)

We also have extensive guidance on [Baseline Profiles](https://developer.android.com/topic/performance/baselineprofiles/overview.md.txt) and [Startup Profiles](https://developer.android.com/topic/performance/baselineprofiles/dex-layout-optimizations) available for further reading.

## **Jetpack Compose performance improvements**

The UI framework for Android has seen the performance investment of the engineering team pay off. From version 1.9 of Jetpack Compose, scroll jank has dropped to 0.2 % during an internal long scrolling benchmark test.
![](https://developer.android.com/static/blog/assets/janky_Frames_69aa7bc2c6_Z28vaGh.webp)

These improvements were made possible because of several features packed into the most recent releases.

## Customizable cache window

By default, lazy layouts only compose one item ahead of time in the direction of scrolling, and after something scrolls off screen it is discarded. You can now customize the amount of items to retain through a fraction of the viewport or dp size. This helps your app perform more work upfront, and after enabling pausable composition in between frames, using the available time more efficiently.

To start using customizable cache windows, instantiate a `LazyLayoutCacheWindow` and pass it to your lazy list or lazy grid. Measure your app's performance using different cache window sizes, for example 50% of the viewport. The optimal value will depend on your content's structure and item size.

```
val dpCacheWindow = LazyLayoutCacheWindow(ahead = 150.dp, behind = 100.dp)

val state = rememberLazyListState(cacheWindow = dpCacheWindow)

LazyColumn(state = state) {

    // column contents

}
```

## Pausable composition

This feature allows compositions to be paused, and their work split up over several frames. The APIs landed in 1.9 and it is now used by default in 1.10 in lazy layout prefetch. You should see the most benefit with complex items with longer composition times.
![](https://developer.android.com/static/blog/assets/image_d2fb84104a_Z1LvixT.webp)

## More Compose performance optimizations

In the versions 1.9 and 1.10 of Compose the team also made several optimizations that are a bit less obvious.

Several APIs that use coroutines under the hood have been improved. For example, when using `Draggable` and `Clickable`, developers should see faster reaction times and improved allocation counts.

Optimizations in layout rectangle tracking have improved performance of Modifiers like `onVisibilityChanged()` and `onLayoutRectChanged()`. This speeds up the layout phase, even when not explicitly using these APIs.

Another performance improvement is using cached values when observing positions via `onPlaced()`.

## Prefetch text in the background

Starting with version 1.9, Compose adds the ability to prefetch text on a background thread. This enables you to pre-warm caches to enable faster text layout and is relevant for app rendering performance. During layout, text has to be passed into the Android framework where a word cache is populated. By default this runs on the Ui thread. Offloading prefetching and populating the word cache onto a background thread can speed up layout, especially for longer texts. To prefetch on a background thread you can pass a custom executor to any composable that's using `BasicText` under the hood by passing a `LocalBackgroundTextMeasurementExecutor` to a `CompositionLocalProvider` like so.

```
val defaultTextMeasurementExecutor = Executors.newSingleThreadExecutor()

CompositionLocalProvider(

    LocalBackgroundTextMeasurementExecutor provides DefaultTextMeasurementExecutor

) {

    BasicText("Some text that should be measured on a background thread!")


}
```

Depending on the text, this can provide a performance boost to your text rendering. To make sure that it improves your app's rendering performance, benchmark and compare the results.

## **Background work performance considerations**

Background Work is an essential part of many apps. You may be using libraries like WorkManager or JobScheduler to perform tasks like:

- Periodically uploading analytical events
- Syncing data between a backend service and a database
- Processing media (i.e. resizing or compressing images)

A key challenge while executing these tasks is balancing performance and power efficiency. WorkManager allows you to achieve this balance. It's designed to be power-efficient, and allow work to be deferred to an optimal execution window influenced by a number of factors, including constraints you specify or constraints imposed by the system.

WorkManager is not a one-size-fits-all solution, though. Android also has a number of power-optimized APIs that are designed specifically with certain common Core User Journeys (CUJs) in mind.

Reference the [Background Work landing page](https://developer.android.com/develop/background-work) for a list of just a few of these, including updating a widget and getting location in the background.

## Local Debugging tools for Background Work: Common Scenarios

To debug Background Work and understand why a task may have been delayed or failed, you need visibility into how the system has scheduled your tasks.

To help with this, WorkManager has several related[tools to help you debug locally](https://developer.android.com/develop/background-work/background-tasks/testing/persistent/debug.md.txt) and optimize performance (some of these work for JobScheduler as well)! Here are some common scenarios you might encounter when using WorkManager, and an explanation of tools you can use to debug them.

## Debugging why scheduled work is not executing

Scheduled work being delayed or not executing at all can be due to a number of factors, including specified constraints not being met or constraints having been [imposed by the system](https://developer.android.com/topic/performance/power/power-details.md.txt).

The first step in investigating why scheduled work is not running is to **confirm the work was successfully scheduled**. After confirming the scheduling status, determine whether there are any unmet constraints or preconditions preventing the work from executing.

There are several tools for debugging this scenario.

### **Background Task Inspector**

The Background Task Inspector is a powerful tool integrated directly into Android Studio. It provides a visual representation of all WorkManager tasks and their associated states (Running, Enqueued, Failed, Succeeded).

To debug why scheduled work is not executing with the Background Task Inspector, consult the listed Work status(es). An 'Enqueued' status indicates your Work was scheduled, but is still waiting to run.

**Benefits:** Aside from providing an easy way to view all tasks, this tool is especially useful if you have chained work. The Background Task inspector offers a graph view that can visualize if a previous task failing may have impacted the execution of the following task.
![](https://developer.android.com/static/blog/assets/image_33bce8e74c_Z20211q.webp)

*Background Task Inspector list view*
![](https://developer.android.com/static/blog/assets/image_2ae46bdf75_27oKYP.webp)

*Background Task Inspector graph view*

### **adb shell dumpsys jobscheduler**

This [command](https://developer.android.com/develop/background-work/background-tasks/testing/persistent/debug.md.txt#use-alb-shell0dumpsys-jobscheduler) returns a list of all active JobScheduler jobs (which includes WorkManager Workers) along with specified constraints, and system-imposed constraints. It also returns job history.

Use this if you want a different way to view your scheduled work and associated constraints. For WorkManager versions earlier than WorkManager 2.10.0, `adb shell dumpsys jobscheduler` will return a list of Workers with this name:

```
[package name]/androidx.work.impl.background.systemjob.SystemJobService
```

If your app has multiple workers, updating to WorkManager 2.10.0 will allow you to see Worker names and easily distinguish between workers:

```
#WorkerName#@[package name]/androidx.work.impl.background.systemjob.SystemJobService
```

**Benefits:** This command is useful for understanding if there were any *system-imposed constraints, *which you cannot determine with the Background Task Inspector. For example, this will return your [app's standby bucket](https://developer.android.com/topic/performance/power/power-details.md.txt#app-stdby-bucket), which can affect the window in which scheduled work completes.

### **Enable Debug logging**

You can enable [custom logging](https://developer.android.com/develop/background-work/background-tasks/testing/persistent/debug.md.txt#enable-logging) to see verbose WorkManager logs, which will have `WM---` attached.

**Benefits:** This allows you to gain visibility into when work is scheduled, constraints are fulfilled, and lifecycle events, and you can consult these logs while developing your app.

### **WorkInfo.StopReason**

If you notice unpredictable performance with a specific worker, you can programmatically observe the reason your worker was stopped on the previous run attempt with [`WorkInfo.getStopReason`](https://developer.android.com/reference/androidx/work/WorkInfo.md.txt).

It's a good practice to configure your app to observe WorkInfo using getWorkInfoByIdFlow to identify if your work is being affected by background restrictions, constraints, frequent timeouts, or even stopped by the user.

**Benefits:** You can use WorkInfo.StopReason to collect field data about your workers' performance.

## Debugging WorkManager-attributed high wake lock duration flagged by Android vitals

Android vitals features an excessive partial wake locks metric, which highlights wake locks contributing to battery drain. You may be surprised to know that [WorkManager acquires wake locks to execute tasks](https://developer.android.com/develop/background-work/background-tasks/awake/wakelock/identify-wls.md.txt#workmanager), and if the wake locks exceed the threshold set by Google Play, can have impacts to your app's visibility. How can you debug why there is so much wake lock duration attributed to your work? You can use the following tools.

### **Android vitals dashboard**

First confirm in the [Android vitals excessive wake lock dashboard](https://play.google.com/console/developers/app/vitals/metrics/details?metric=EXCESSIVE_BACKGROUND_WAKELOCKS&days=28) that the high wake lock duration *is* from WorkManager and not an alarm or other wake lock. You can use the [Identify wake locks created by other APIs](https://developer.android.com/develop/background-work/background-tasks/awake/wakelock/identify-wls.md.txt) documentation to understand which wake locks are held due to WorkManager.

### **Perfetto**

[Perfetto](http://ui.perfetto.dev/) is a tool for analyzing system traces. When using it for debugging WorkManager specifically, you can view the "Device State" section to see when your work started, how long it ran, and how it contributes to power consumption.

Under "Device State: Jobs" track, you can see any workers that have been executed and their associated wake locks.
![](https://developer.android.com/static/blog/assets/device_State_08fad1075f_2dENc5.webp)

*Device State section in Perfetto, showing CleanupWorker and BlurWorker execution.*

### **Resources**

Consult the [Debug WorkManager page](https://developer.android.com/develop/background-work/background-tasks/testing/persistent/debug.md.txt) for an overview of the available debugging methods for other scenarios you might encounter.

And to try some of these methods hands on and learn more about debugging WorkManager, check out the[Advanced WorkManager and Testing](https://developer.android.com/codelabs/basic-android-kotlin-compose-verify-background-work#0) codelab.

## **Next steps**

Today we moved beyond code shrinking and explored how the Android Runtime and Jetpack Compose actually render your app. Whether it's pre-compiling critical paths with Baseline Profiles or smoothing out scroll states with the new Compose 1.9 and 1.10 features, these tools focus on the *feel* of your app. And we dove deep into best practices on debugging background work.

## Ask Android

On Friday we're hosting a live AMA on performance. Ask your questions now using #AskAndroid and get them answered by the experts.
[Video](https://www.youtube.com/watch?v=RMnZuoozZ5w)

## The challenge

We challenged you on Monday to enable R8. Today, we are asking you to **generate one Baseline Profile** for your app.

With **Android Studio Otter**, the Baseline Profile Generator module wizard makes this easier than ever. Pick your most critical user journey---even if it's just your app startup and login---and generate a profile.

Once you have it, run a Macrobenchmark to compare `CompilationMode.None` vs. `CompilationMode.Partial`.

Share your startup time improvements on social media using **#optimizationEnabled**.

## Tune in tomorrow

You have shrunk your app with R8 and optimized your runtime with Profile Guided Optimization. But how do you *prove* these wins to your stakeholders? And how do you catch regressions before they hit production?

Join us tomorrow for **Day 4: The Performance Leveling Guide**, where we will map out exactly how to measure your success, from field data in Play Vitals to deep local tracing with Perfetto.
Written by:

-

  ## [Ben Weiss](https://developer.android.com/blog/authors/ben-weiss.md.txt)

  ###### Developer Relations Engineer

  [read_more
  View profile](https://developer.android.com/blog/authors/ben-weiss) ![View Ben Weiss's profile](https://developer.android.com/static/blog/assets/1_1_U4_K_Lr4r_A_Kx_Pq0_Crp_L3vr_Q_a4d1920594_2fRTbq.webp) ![View Ben Weiss's profile](https://developer.android.com/static/blog/assets/1_1_U4_K_Lr4r_A_Kx_Pq0_Crp_L3vr_Q_a4d1920594_2fRTbq.webp)
-

  ## [Breana Tate](https://developer.android.com/blog/authors/breana-tate.md.txt)

  ###### Developer Relations Engineer

  [read_more
  View profile](https://developer.android.com/blog/authors/breana-tate) ![View Breana Tate's profile](https://developer.android.com/static/blog/assets/Breana_Tate_24c1d03bf2_1PpSPG.webp) ![View Breana Tate's profile](https://developer.android.com/static/blog/assets/Breana_Tate_24c1d03bf2_1PpSPG.webp)
-

  ## [Jossi Wolf](https://developer.android.com/blog/authors/jossi-wolf.md.txt)

  ###### Software Engineer

  [read_more
  View profile](https://developer.android.com/blog/authors/jossi-wolf) ![View Jossi Wolf's profile](https://developer.android.com/static/blog/assets/Jossi_Wolf_d703979815_M1Gw1.webp) ![View Jossi Wolf's profile](https://developer.android.com/static/blog/assets/Jossi_Wolf_d703979815_M1Gw1.webp)
Continue reading
- ![](https://developer.android.com/static/blog/assets/1109_ABL_160_Ship_smarter_keep_rules_How_library_providers_can_unblock_app_level_DEX_code_optimization_1_44aba4f3cd_1kr2I.webp) [![View Breana Tate's profile](https://developer.android.com/static/blog/assets/Breana_Tate_24c1d03bf2_1PpSPG.webp)](https://developer.android.com/blog/authors/breana-tate.md.txt) [How-tos](https://developer.android.com/blog/categories/how-tos.md.txt)

  ## [Ship smarter keep rules: How library providers can unblock app-level DEX code optimization](https://developer.android.com/blog/posts/ship-smarter-keep-rules-unblock-dex-optimization.md.txt)

  [Breana Tate](https://developer.android.com/blog/authors/breana-tate.md.txt)


  As Android app and library developers, we all strive for the same goal: performant apps that provide a smooth user experience. A major part of that involves R8, Android's app optimizer. R8 improves app performance by removing unused code, and optimizing and obfuscating the rest.

  November 17, 2026 6 min read
  - [#Adaptive \& Differentiated](https://developer.android.com/blog/topics/adaptive-and-differentiated.md.txt)
- ![](https://developer.android.com/static/blog/assets/AFD_ABL_104_Jet_Packer_App_Functions_Strapi_6b8d975401_ZRbYap.webp) [![View Ben Weiss's profile](https://developer.android.com/static/blog/assets/1_1_U4_K_Lr4r_A_Kx_Pq0_Crp_L3vr_Q_a4d1920594_2fRTbq.webp)](https://developer.android.com/blog/authors/ben-weiss.md.txt) [How-tos](https://developer.android.com/blog/categories/how-tos.md.txt)

  ## [Build intelligent Android apps: Integrate into Android's intelligence system using AppFunctions](https://developer.android.com/blog/posts/build-intelligent-android-apps-integrate-into-android-s-intelligence-system-using-app-functions.md.txt)

  [Ben Weiss](https://developer.android.com/blog/authors/ben-weiss.md.txt)


  Welcome back to the blog post series "Build intelligent Android apps" where we take a basic Android app and transform it into a personalized, intelligent, and agentic experience. In our previous post, we explored how to leverage Firebase AI Logic to build cloud-hosted and hybrid AI features.
  July 21, 2026 6 min read
  - [#Intelligent Apps](https://developer.android.com/blog/topics/intelligent-apps.md.txt)
- ![](https://developer.android.com/static/blog/assets/performance_Week9_2c643934fa_1VESew.webp) [![View Ben Weiss's profile](https://developer.android.com/static/blog/assets/1_1_U4_K_Lr4r_A_Kx_Pq0_Crp_L3vr_Q_a4d1920594_2fRTbq.webp)](https://developer.android.com/blog/authors/ben-weiss.md.txt) [How-tos](https://developer.android.com/blog/categories/how-tos.md.txt)

  ## [Get your app on the fast track with Android Performance Spotlight Week!](https://developer.android.com/blog/posts/get-your-app-on-the-fast-track-with-android-performance-spotlight-week.md.txt)

  [Ben Weiss](https://developer.android.com/blog/authors/ben-weiss.md.txt)


  When working on new features, app performance often takes a back seat. However, while it's not always top of mind for developers, users can see exactly where your app's performance lags behind.
  November 17, 2025 3 min read
  - [#Performance](https://developer.android.com/blog/topics/performance.md.txt)
  - [#R8](https://developer.android.com/blog/topics/r8.md.txt)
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