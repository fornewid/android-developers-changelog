---
title: https://developer.android.com/topic/performance/appstartup/analysis-optimization
url: https://developer.android.com/topic/performance/appstartup/analysis-optimization
source: md.txt
---

This document shows you how to analyze a system trace of your app's startup to
find the work that delays it, and how to reduce or defer that work. The guidance
applies to any Android app, and the UI examples use Jetpack Compose.

App startup is the first impression your app makes on users. If your app takes
too long to start, users might leave before they can use it.

We recommend using the Macrobenchmark library to [measure
startup](https://developer.android.com/topic/performance/benchmarking/macrobenchmark-metrics#startup-timing).
The library reports startup timing and records system traces that show what
your app and the device are doing during startup, which helps you identify
potential areas for optimization.

Before you begin, do the following:

- [Set up an environment](https://developer.android.com/topic/performance/appstartup/setup-env.md.txt) to record traces for app startup.
- Learn about [system traces](https://developer.android.com/topic/performance/tracing.md.txt).
- Learn how to navigate a trace report using the Android Studio [profiler](https://developer.android.com/studio/profile.md.txt) or the [Perfetto UI](https://perfetto.dev/docs/visualization/perfetto-ui).

## Steps to analyze and optimize startup

Apps often need to load specific resources during startup that are critical to
end users. Non-essential resources can wait to load until after startup
completes.

To decide which work stays in app startup, do the following:

1. Use the Macrobenchmark library to measure the time taken by each operation,
   and identify the operations that take a long time to complete. The later
   sections of this document describe what to look for in the trace.

2. Confirm that each resource-intensive operation is critical to app startup.
   If the operation can wait until the app is fully drawn, defer it to help
   minimize resource constraints at startup.

3. Confirm that you expect the operation to run at app startup. Outdated
   initialization code or third-party libraries often run operations that
   startup doesn't need.

4. Move long-running operations to the background, if possible. Background
   work can still affect CPU usage during startup.

5. Measure startup again, and repeat these steps until you're satisfied with
   the startup time for your app.

After you fully investigate an operation, you can decide on the trade-off
between the time it takes to load and the necessity of including it in app
startup. When you change the startup workflow of your app, account for the
potential for regressions or breaking changes.

For more information, see [Use metrics to inspect and improve startups](https://developer.android.com/topic/performance/issues/launch-time.md.txt#ddp).

## Measure TTID and TTFD

To see the time it takes the app to produce its first frame, measure the [time
to initial display](https://developer.android.com/topic/performance/issues/launch-time#time-initial) (TTID).
However, this metric doesn't necessarily reflect the time until the user can
start interacting with your app. The [time to full
display](https://developer.android.com/topic/performance/issues/launch-time#time-full) (TTFD) metric is more
useful in measuring and optimizing the code paths necessary to have a fully
usable app state.

When you measure startup with the Macrobenchmark library,
[`StartupTimingMetric`](https://developer.android.com/reference/kotlin/androidx/benchmark/macro/StartupTimingMetric.md.txt) reports TTID. It also reports TTFD if your app
signals when it's fully drawn. For strategies on reporting when the app UI is
fully drawn, see [Improve startup timing accuracy](https://developer.android.com/topic/performance/issues/launch-time.md.txt#startup-accuracy).

Optimize for both TTID and TTFD, because both are important in their own areas.
A short TTID helps the user see that the app is actually launching. Keeping the
TTFD short is important to help ensure that the user can start interacting with
the app quickly.

## Measure and analyze time spent in major operations

After you record a complete app startup trace, open the trace in the [Perfetto
UI](https://ui.perfetto.dev/) or the Android Studio [profiler](https://developer.android.com/studio/profile.md.txt), and measure the time
taken for major operations like `bindApplication` or `activityStart`.

Look at the overall time spent during app startup to identify any operations
that do the following:

- Take a long time and can be optimized. For example, look for [`Choreographer`](https://developer.android.com/reference/kotlin/android/view/Choreographer.md.txt) draw times, initial composition times, library load times, [`Binder`](https://developer.android.com/reference/kotlin/android/os/Binder.md.txt) transactions, or resource load times. As a starting point, look at all operations that take longer than 20 ms.
- Block the main thread. For more information, see [Analyze overall thread
  state](https://developer.android.com/topic/performance/appstartup/analysis-optimization#thread-state).
- Don't need to run during startup.
- Can wait until after your first frame is drawn.

Investigate each of these operations further to find performance gaps.

### Identify expensive operations on the main thread

It's best practice to keep expensive operations such as file I/O and network
access off the main thread. This is equally important during app startup,
because expensive operations on the main thread can make the app unresponsive
and delay other critical operations.
[`StrictMode.ThreadPolicy`](https://developer.android.com/reference/kotlin/android/os/StrictMode.ThreadPolicy.md.txt) can
help identify cases where expensive operations are happening on the main thread.
It's good practice to enable [`StrictMode`](https://developer.android.com/reference/kotlin/android/os/StrictMode.md.txt) on
debug builds to identify problems as early as possible, as shown in the
following example:

```kotlin
class MyApplication : Application() {

    override fun onCreate() {
        super.onCreate()

        ...
        if (BuildConfig.DEBUG)
            StrictMode.setThreadPolicy(
                StrictMode.ThreadPolicy.Builder()
                    .detectAll()
                    .penaltyDeath()
                    .build()
            )
        ...
    }
}
```

Using `StrictMode.ThreadPolicy` enables the thread policy on all debug builds
and crashes the app whenever violations of the thread policy are detected, which
makes it difficult to miss thread policy violations.

## Analyze overall thread state

In the trace, select the time range of the app startup and look at the thread
states of the main thread. To find that time range in Perfetto, see [How to
identify app startup in Perfetto](https://developer.android.com/topic/performance/issues/launch-time#app-startup-perfetto). The main thread needs to be responsive
at all times.

The Android Studio profiler and the Perfetto UI both show the state of the main
thread over time and how much time the thread spends in each state.

### Identify major chunks of main thread sleeping state

If the main thread spends a lot of time sleeping, it's likely waiting for other
work to complete. If you have a multithreaded app, identify the thread that
your main thread is waiting on and consider optimizing the operations on that
thread. Also check for unnecessary lock contention that causes delays in your
critical path.

### Reduce main thread blocking and uninterruptible sleep

Look for every instance of the main thread going into a blocked state. The
Perfetto UI labels this thread state **Uninterruptible Sleep** , and the Android
Studio profiler labels I/O waits **Waiting on IO**. Both tools typically show
the state in orange on the thread state timeline. Identify the operations that
block the thread, check whether they're expected or can be avoided, and
optimize where necessary.

I/O-related uninterruptible sleep is often an opportunity for improvement.
Other processes doing I/O, even if they're unrelated apps, can contend with the
I/O that the top app is doing.

## Analyze UI performance

App startup includes a splash screen and the loading time of your main
activity. To optimize app startup, inspect traces to understand the time taken
for your UI to be drawn.

### Limit work on initialization

Certain frames might take more time to draw than others. These frames are
expensive draws for the app.

To optimize initialization, do the following:

- Prioritize slow composition and layout phases for improvement.
- Add [custom trace events](https://developer.android.com/topic/performance/tracing/custom-events.md.txt) around the work that runs during expensive frames, so that the trace shows which of your code causes the delay.

### Measure frame data

There are multiple ways to measure frame data. Choose a collection method based
on where you need the data:

- **Local collection using `dumpsys gfxinfo`** : Not all frames observed in the `dumpsys` data are responsible for the slow rendering of your app or have any effect on end users. However, this is a good measure to look at across different release cycles to understand the general trend of performance. To learn more about the `gfxinfo` and `framestats` options, see [Test UI performance](https://developer.android.com/tools/dumpsys.md.txt#ui) in the `dumpsys` documentation.
- **Field collection using JankStats** : Collect frame render times from specific parts of your app with the [JankStats library](https://developer.android.com/topic/performance/jankstats.md.txt), and then record and analyze the data.
- **In tests using Macrobenchmark** : Use [`FrameTimingMetric`](https://developer.android.com/reference/kotlin/androidx/benchmark/macro/FrameTimingMetric.md.txt) to capture frame timing from the Perfetto traces that Macrobenchmark records.
- **In a Perfetto trace using FrameTimeline** : On Android 12 (API level 31) and higher, inspect the **Expected Timeline** and **Actual Timeline** tracks in Perfetto to identify which work causes jank or dropped frames. For trace configuration, UI track details, and SQL queries, see [Android Jank
  detection with FrameTimeline](https://perfetto.dev/docs/data-sources/frametimeline).
- **In Android Studio using jank detection** : On devices that run Android 12 and higher, use [UI jank detection](https://developer.android.com/studio/profile/jank-detection.md.txt) in the Android Studio profiler to find frames that miss their rendering deadline.

### Check main activity load time

Your app's main activity might contain a large amount of information that is
loaded from multiple sources. Check the main `Activity` UI, and specifically
look at the `Choreographer#doFrame` event. Do the following:

- Report when your app is fully drawn so that tools can measure TTFD. Call [`reportFullyDrawn`](https://developer.android.com/reference/kotlin/android/app/Activity.md.txt#reportFullyDrawn()). If your app uses Jetpack Compose, use the `ReportDrawn`, `ReportDrawnWhen`, or `ReportDrawnAfter` composables instead. For more information, see [Improve startup timing accuracy](https://developer.android.com/topic/performance/issues/launch-time.md.txt#startup-accuracy).
- Measure activity and app launches using [`StartupTimingMetric`](https://developer.android.com/reference/kotlin/androidx/benchmark/macro/StartupTimingMetric.md.txt) with the Macrobenchmark library.
- Look at frame drops.
- Identify layouts taking a long time to render or measure.
- Identify assets taking a long time to load.
- Identify unnecessary UI elements that are included in the initial composition.

Consider these possible solutions to optimize main activity load time:

- Make your initial composition as lightweight as possible. For more information, see [Jetpack Compose Performance](https://developer.android.com/develop/ui/compose/performance.md.txt).
- Add custom trace events to provide more information about dropped frames and complex layouts.
- Minimize the number and size of bitmap resources loaded during startup. For more information, see [Optimizing bitmap images](https://developer.android.com/develop/ui/compose/graphics/images/optimization.md.txt).
- If you're using [Jetpack Compose](https://developer.android.com/compose), consider using
  conditional composition to defer loading parts of your UI that aren't
  immediately visible on launch, such as error screens, optional details, or
  secondary tabs. By wrapping heavy components in a simple state check, you
  avoid executing their composition logic during the critical startup window,
  keeping your initial layout lightweight.

  ```kotlin
  var shouldLoad by remember {mutableStateOf(false)}

  if (shouldLoad) {
   MyComposable()
  }
  ```

  Load the composables inside the conditional block by modifying
  `shouldLoad`:

  ```kotlin
  LaunchedEffect(Unit) {
   shouldLoad = true
  }
  ```

  This triggers a recomposition that includes the code inside the conditional
  block in the first snippet.

  For more information about optimizing Compose performance, see
  [Compose performance best practices](https://developer.android.com/develop/ui/compose/performance.md.txt#best-practices).

## Improve startup time

After you identify an opportunity for optimization, explore possible solutions
to help improve startup times:

- Load content lazily and asynchronously to reduce [TTID](https://developer.android.com/topic/performance/issues/launch-time.md.txt#time-initial).
- Minimize calls to functions that make binder calls. If the calls are unavoidable, cache values instead of repeating calls, or move non-blocking work to background threads.
- To make your app startup appear faster, display something that requires minimal rendering as quickly as possible until the rest of the screen finishes loading.
- Use the Jetpack [App Startup library](https://developer.android.com/topic/libraries/app-startup.md.txt) to streamline the initialization of components during app startup.

In addition, use the following build-time optimizations in your release build:

- Add a [Baseline Profile](https://developer.android.com/topic/performance/baselineprofiles/overview.md.txt) that covers app startup so that Android Runtime (ART) compiles those code paths ahead of time.
- Create and add a [Startup Profile](https://developer.android.com/topic/performance/startupprofiles/dex-layout-optimizations.md.txt) to your app to optimize the DEX layout for startup.
- [Enable app optimization with R8](https://developer.android.com/topic/performance/app-optimization/enable-app-optimization.md.txt) to remove unused code and resources and optimize the remaining code.

For more ways to improve startup, see [Best practices for app
optimization](https://developer.android.com/topic/performance/appstartup/best-practices).

## Recommended for you

- Note: link text is displayed when JavaScript is off
- [Capture Macrobenchmark metrics](https://developer.android.com/topic/performance/benchmarking/macrobenchmark-metrics.md.txt)
- [Overview of measuring
  app
  performance](https://developer.android.com/topic/performance/measuring-performance) \* [Frozen
  frames](https://developer.android.com/topic/performance/issues/render#frozen-frames)