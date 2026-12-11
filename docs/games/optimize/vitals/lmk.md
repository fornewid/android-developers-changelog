---
title: https://developer.android.com/games/optimize/vitals/lmk
url: https://developer.android.com/games/optimize/vitals/lmk
source: md.txt
---

> Documentation index: https://developer.android.com/games/optimize/vitals/llms.txt

The Android [low memory killer (LMK) daemon](https://source.android.com/docs/core/perf/lmkd) monitors the memory state of
a running Android system and reacts to high memory pressure by terminating the
least essential processes. Android vitals tracks and reports user-perceived LMK
terminations in Google Play Console on devices running **Android 12 (API level
31) and higher** to help you identify memory pressure issues affecting your
users.

> [!NOTE]
> **Note:** For information on how to diagnose and resolve this issue, see [Low memory killers](https://developer.android.com/topic/performance/issues/lmk.md.txt).

## LMK metric on Android vitals

Android vitals can help you monitor and improve your app's LMK rate. Android
vitals measures one LMK metric: **User-perceived LMK rate**.

The metric reflects the percentage of your daily active users who experienced
at least one user-perceived LMK. Android vitals counts an LMK as user-perceived
when the termination occurs while your app is running the top
foreground activity (`oom_score_adj = 0`). These terminations result in an
immediate, non-graceful process exit. To the user, it looks like the app
crashed, often bypassing standard lifecycle state-saving callbacks and losing
unsaved progress.

Android vitals focuses on foreground activity terminations because they serve
as a signal of severe device memory pressure. User-perceived LMK rate is an
informational stability metric and does not have a bad behavior threshold.
However, a low user-perceived LMK rate doesn't necessarily mean your app's
memory usage is healthy: the LMK daemon can still terminate your processes
while they are in the background, degrading warm-start performance and
multitasking fluidity.

You can find the metric under the **Stability** section in Android vitals:
![User-perceived LMK rate under Stability in Android vitals.](https://developer.android.com/static/google/play/vitals/images/lmk-in-vital.png) **Figure 1.** Access **User-perceived LMK rate** in Android vitals.

Like other stability metrics in Android vitals, you can filter the metric,
compare your performance with peer apps, and monitor trends over time (up to 3
years). Historical data is available starting from January 28, 2025.
![Overview chart of User-perceived LMK rate in Android vitals.](https://developer.android.com/static/google/play/vitals/images/lmk-overview.png) **Figure 2.** Overview of User-perceived LMK rate in Android vitals.

## How the low memory killer daemon works

The Android platform runs on the premise that free memory is wasted memory.
Android tries to use all available memory at all times. For example, the system
keeps apps in memory after they've been closed so the user can quickly switch
back to them. For this reason, Android devices often run with very little free
memory (see [Memory allocation among processes](https://developer.android.com/topic/performance/memory-management.md.txt)).

To decide which process to kill when free memory runs low, the
[low memory killer (LMK) daemon](https://source.android.com/docs/core/perf/lmkd) uses an *out of memory* score called
[`oom_adj_score`](https://android.googlesource.com/platform/system/memory/lmkd/+/master/README.md) to
[prioritize the running processes](https://developer.android.com/topic/performance/memory-management.md.txt#low-memory-killer). Processes with a high
score are killed first. Background apps are killed first; system processes,
last. The following table lists the LMK scoring categories from high to low.
Items in the highest-scoring category, in row one, are killed first:
![Android processes ranked from highest score to lowest: Background apps, previous app, home app,
services, perceptible apps, foreground app, persistent, system, and native.](https://developer.android.com/static/topic/performance/issues/images/oom-score.png) **Figure 3.** Android processes, with high scores at the top and low scores at the bottom.

## Memory profiling tools

The following tools can help you find and diagnose memory issues in the
following ways:

- See how your app allocates memory over time. You can find a real-time graph of how much memory your app is using, the number of allocated Java objects, and when garbage collection occurs.
- Initiate garbage collection events and take a snapshot of the Java heap while your app runs.
- Record your app's memory allocations, inspect all allocated objects, and view the stack trace for each allocation.

If your game is running on a native engine, use
[HWAddress Sanitizer](https://developer.android.com/ndk/guides/hwasan.md.txt) to debug native memory allocation.

### Android Studio Memory Profiler

Android Studio provides the [Memory Profiler](https://developer.android.com/studio/profile/memory-profiler) as a
component of the [Android Profiler](https://developer.android.com/studio/profile.md.txt) that helps you identify
memory leaks and memory churn that can lead to stutter, freezes, and even app
crashes. The profiler shows a real-time graph of your app's memory use and lets
you capture a heap dump, force garbage collection, and track memory allocation.
![Android Studio Memory Profiler showing global JNI references in the heap.](https://developer.android.com/static/studio/images/memory-profiler-jni-heap_2x.png) **Figure 4.** Viewing global JNI references in Android Studio Memory Profiler.

### Unity memory profiling tools

If you're using Unity Engine to build your apps, you can follow
[Unity memory profiling guidance](https://unity.com/how-to/use-memory-profiling-unity). Unity
offers two tools to analyze memory usage in your application in Unity.

The first is the [Memory Profiler module](https://docs.unity3d.com/Manual/ProfilerMemory.html),
which is a built-in profiler that gives you basic information about where your
application uses memory.
![Memory module shows memory allocations such as texture memory and mesh memory.](https://developer.android.com/static/topic/performance/issues/images/unity-profiler-memory-module.png) **Figure 5.** Unity Profiler window with the **Memory** module selected.

The second tool is the
[Memory Profiler package](https://docs.unity3d.com/Packages/com.unity.memoryprofiler@1.1/manual/index.html), which is a Unity
package that you can add to your project. The package adds an additional Memory
Profiler window to the Unity Editor. The Memory Profiler lets you analyze memory
usage in your application in even more detail. You can store and compare
snapshots to find memory leaks or see the memory layout to find memory
fragmentation issues.
![Unity Memory Profiler window showing a memory snapshot breakdown.](https://developer.android.com/static/topic/performance/issues/images/unity-memory-snapshot.png) **Figure 6.** Analyzing a memory snapshot using the Memory Profiler window.

For Android-specific Unity workflows, see
[Check memory usage with Unity tools](https://developer.android.com/games/engines/unity/unity-memory-usage.md.txt),
[Optimize memory usage in Unity](https://developer.android.com/games/engines/unity/unity-reduce-memory.md.txt), and
[Debug LMKs for Unity games](https://developer.android.com/games/engines/unity/unity-lmks.md.txt).

### Unreal Memory Insights

Apps built by Unreal Engine can use
[Unreal Memory Insights](https://dev.epicgames.com/documentation/en-us/unreal-engine/memory-insights-in-unreal-engine) to see detailed
information about memory allocation and deallocation, including the Low Level
Memory (LLM) tags and callstacks associated with blocks of memory.

The Memory Insights query system can find live allocations at any
point in time, identify changes in memory usage, locate memory leaks, and
differentiate short-term from long-term allocations.

From UE 5.4, Memory Insights supports memory tracing with callstacks for
Android projects.
![Memory Insights tracker showing main memory graph, live allocation count, and alloc/free event count.](https://developer.android.com/static/topic/performance/issues/images/unreal-memory-insights.png) **Figure 7.** Unreal's Memory Insights tracker.

For Android-specific Unreal workflows, see
[Check memory usage with Unreal](https://developer.android.com/games/engines/unreal/unreal-memory-usage.md.txt) and
[Optimize memory usage in Unreal](https://developer.android.com/games/engines/unreal/unreal-reduce-memory.md.txt).

## Low memory insights

Android provides callbacks and APIs that let you reduce your game's memory
usage and determine why previous game runs were terminated.

### Callbacks

Don't register for deprecated [trim](https://developer.android.com/reference/android/content/ComponentCallbacks2.md.txt#summary) callbacks. Android doesn't
provide APIs for detecting native memory pressure events before the system
reclaims memory, and fine-grained running-memory trim callbacks
(`TRIM_MEMORY_RUNNING_*`) haven't been effective at preventing low-memory kills.
As a result, Android deprecated [all trim levels](https://developer.android.com/reference/android/content/ComponentCallbacks2.md.txt#summary) other than
[`TRIM_MEMORY_UI_HIDDEN`](https://developer.android.com/reference/android/content/ComponentCallbacks2.md.txt#TRIM_MEMORY_UI_HIDDEN) and
[`TRIM_MEMORY_BACKGROUND`](https://developer.android.com/reference/android/content/ComponentCallbacks2.md.txt#TRIM_MEMORY_BACKGROUND). Use these remaining callbacks---or
engine lifecycle equivalents such as Unity's `OnApplicationPause` and
Unreal's `ApplicationWillEnterBackgroundDelegate`---to release UI and auxiliary
resources when your game moves to the background. For implementation details,
see [Reduce memory in games](https://developer.android.com/games/optimize/memory-reduction.md.txt#auxiliary).

### Game termination

Android tries to use all available memory to cache apps and games to ensure they
load quickly (improving the user experience), but when memory becomes limited,
the system kills the most memory-intensive apps and games to free up memory for
normal device operation.

Information, insights, and best practices to help you achieve better game memory
usage include the following:

- Use [`ApplicationExitInfo`](https://developer.android.com/reference/android/app/ApplicationExitInfo.md.txt): This API returns the reason why the previous game run was killed by the Android system. Use `ApplicationExitInfo` to check for low memory ([`REASON_LOW_MEMORY`](https://developer.android.com/reference/android/app/ApplicationExitInfo.md.txt#REASON_LOW_MEMORY)) or memory limiter terminations (`REASON_MEMORY_LIMITER`) as the reason for a previous process exit (see [ApplicationExitInfo for games](https://developer.android.com/games/optimize/memory-monitoring.md.txt#applicationexitinfo)). Check whether the game was terminated due to memory pressure so the game can be optimized to use less memory on that device.
- Look at total [physical RAM](https://developer.android.com/reference/android/app/ActivityManager.MemoryInfo.md.txt#totalMem): To prevent games from being killed when in the foreground and to match the device's capabilities, look at the total physical RAM per device for fine granularity to adjust game memory usage based on that. If the goal is to prevent apps from being killed shortly after moving to the background (to allow the player to multitask), use the [trim](https://developer.android.com/reference/android/content/ComponentCallbacks2.md.txt#constants_1) callbacks ([`TRIM_MEMORY_UI_HIDDEN`](https://developer.android.com/reference/android/content/ComponentCallbacks2.md.txt#TRIM_MEMORY_UI_HIDDEN) specifically) to reduce your game memory usage.

## Additional resources

- [About memory management for games](https://developer.android.com/games/optimize/memory-overview.md.txt)
- [How to monitor memory usage in games](https://developer.android.com/games/optimize/memory-monitoring.md.txt)
- [How to reduce memory in games](https://developer.android.com/games/optimize/memory-reduction.md.txt)
- [Overview of memory management](https://developer.android.com/topic/performance/memory.md.txt)