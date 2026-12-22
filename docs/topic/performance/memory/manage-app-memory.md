---
title: https://developer.android.com/topic/performance/memory/manage-app-memory
url: https://developer.android.com/topic/performance/memory/manage-app-memory
source: md.txt
---

> Documentation index: https://developer.android.com/topic/performance/memory/llms.txt

This page explains how to proactively reduce memory usage within your app. For
information about how the Android operating system manages memory, see [Overview
of memory management](https://developer.android.com/topic/performance/memory-overview).

Random-access memory (RAM) is a valuable resource for any software development
environment, and it's even more valuable for a mobile operating system where
physical memory is often constrained. Although the Android Runtime (ART)
performs routine garbage collection, this doesn't mean you can ignore when and
where your app allocates and releases memory. You still need to avoid
introducing memory leaks---usually caused by holding onto object references in
static member variables---and release any [`Reference`](https://developer.android.com/reference/java/lang/ref/Reference.md.txt) objects at the
appropriate time as defined by lifecycle callbacks.

## Reduce your app's code and resource footprint

Some resources and libraries within your code can consume memory without you
realizing. The overall size of your app, including third-party libraries or
embedded resources, can affect how much memory your app consumes. You can
improve your app's memory consumption by removing redundant, unnecessary, or
bloated components, resources, and libraries from your code.

### Reduce overall app size by enabling R8

Your compiled application code is an active part of your runtime memory
footprint. Every class, method, library dependency, and string constant must be
loaded into RAM when run. The larger your compiled codebase, the more physical
RAM your app requires to exist.

You can [use R8 to reduce your app's memory footprint](https://developer.android.com/topic/performance/app-optimization/enable-app-optimization.md.txt). While R8 is
traditionally known for [shrinking APK size](https://developer.android.com/topic/performance/reduce-apk-size.md.txt), it has a direct, positive
impact on runtime memory (RAM). R8 analyzes your app's bytecode to strip away
dead code, merge redundant classes and inline methods, and minify identifiers.
Loading less compiled bytecode from the APK into RAM decreases the app's
overall baseline memory footprint. Additionally, minifying class, method, and
field names into shorter identifiers directly reduces RAM overhead.
Optimizations like class merging and extensive method inlining also replace
costly runtime lookups and allocation patterns, resulting in optimized heap and
stack memory.

#### Understand keep rules

Keep rules are configuration instructions that tell R8 which parts of your code
to preserve during optimization, preventing it from removing or minifying code
that your app relies on. For more information, see [About keep rules](https://developer.android.com/topic/performance/app-optimization/keep-rules-overview.md.txt).

Poorly written keep rules prevent R8 from optimizing large portions of your
codebase. Avoid over-broad keep rules and follow these best practices:

- **Global rules to avoid:**
  - `-dontoptimize`: Completely disables optimization for the entire app, resulting in larger, slower executables.
  - `-dontshrink`: Prevents the removal of unused code and resources.
  - `-dontobfuscate`: Prevents name minification, missing out on valuable memory savings (especially in large apps).
- **Avoid package-wide wildcards:** Broad rules like `-keep class
  com.example.package.** { *; }` force R8 to preserve every class, field, and
  method in that package. This completely halts R8's ability to remove,
  optimize, or minify code in that package.

- **Use the default R8 configuration file:** Always use
  `proguard-android-optimize.txt`.

For more information about writing keep rules, see [About keep rules](https://developer.android.com/topic/performance/app-optimization/keep-rules-overview.md.txt).
For specific patterns to use and avoid, see the
[best practices for keep rules](https://developer.android.com/topic/performance/app-optimization/keep-rules-best-practices.md.txt).

The R8 Configuration Analyzer provides insights into your R8 configuration and
how each keep rule impacts your app. For more information about how to identify
rules that block optimization, see [Use R8 Configuration Analyzer](https://developer.android.com/topic/performance/app-optimization/r8-configuration-analyzer.md.txt).

### Be careful about using external libraries

External library code often isn't written for mobile environments and can be
inefficient for working on a mobile client. When you use an external library,
you might need to optimize that library for mobile devices. Plan for this work
ahead of time and analyze the library in terms of code size and RAM footprint
before using it.

Even some mobile-optimized libraries can cause problems due to differing
implementations. For example, one library might use lite protobufs while another
uses micro protobufs, resulting in two different protobuf implementations in
your app. This can happen with different implementations of logging, analytics,
image-loading frameworks, caching, and many other things.

While [optimizing your app using R8](https://developer.android.com/topic/performance/app-optimization/enable-app-optimization.md.txt) can remove unused code from
dependencies, its effectiveness is often limited by the library's internal
configuration. For example, broad keep rules or the use of reflection within a
library can prevent R8 from shrinking its code, leading to a larger memory
footprint. For strategies on selecting efficient libraries, see [Choose
libraries wisely](https://developer.android.com/topic/performance/app-optimization/choose-libraries-wisely).

Avoid using a shared library for just one or two features out of dozens. Don't
pull in a large amount of code and overhead that you don't use. When you
consider whether to use a library, look for an implementation that strongly
matches what you need. Otherwise, you might decide to create your own
implementation.

### Use Hilt for dependency injection

Dependency injection frameworks can simplify the code you write and provide an
adaptive environment that's useful for testing and other configuration changes.

If you intend to use a dependency injection framework in your app, consider
using [Hilt](https://developer.android.com/training/dependency-injection/hilt-android.md.txt), the [recommended injection library](https://developer.android.com/training/dependency-injection.md.txt#hilt) for
Android that runs on top of Dagger. Hilt doesn't use reflection to scan your
app's code. You can use Hilt's static compile-time implementation in Android
apps without needless runtime cost or memory usage.

Other dependency injection frameworks that use reflection initialize processes
by scanning your code for annotations. This process can require significantly
more CPU cycles and RAM and can cause a noticeable lag when the app launches.

When using dependency injection, be careful to avoid memory leaks by ensuring
that objects are scoped appropriately. Retaining objects longer than necessary
by binding them to the wrong lifecycle can lead to memory leaks.

### Be intentional with image loading

Graphic bitmaps are usually the largest common objects residing in your app's
memory. Even if you're working with compressed files like JPEGs, the file has to
be inflated into an uncompressed bitmap to be displayed on screen. A small
compressed image file can expand into a very large bitmap.

For example, most bitmaps use the `ARGB_8888` configuration, which means each
pixel requires 4 bytes of memory---one byte each for red, green, blue, and alpha
(transparency). A 100 KB JPEG in a 1000 × 1000 pixel view requires 4 bytes per
pixel: 4,000,000 bytes (about 3.8 MiB) of memory.

There are several things you can do to optimize your use of images. For example,
using image loading libraries can help you release memory when it isn't needed.
For information on how to handle images efficiently, see [Optimize bitmap
memory](https://developer.android.com/topic/performance/memory/bitmaps).

## Monitor available memory and memory usage

You must find your app's memory usage problems before you can fix them. The
Android Studio [memory profiler](https://developer.android.com/studio/profile/memory-profiler) helps you find and diagnose memory issues
in the following ways:

- [See how your app allocates memory over time.](https://developer.android.com/studio/profile/inspect-app-live.md.txt) The memory profiler shows a realtime graph of how much memory your app is using, the number of allocated Java objects, and when garbage collection occurs.
- Initiate garbage collection events and [take a snapshot of the Java heap](https://developer.android.com/studio/profile/capture-heap-dump.md.txt) while your app runs.
- [Record your app's memory allocations](https://developer.android.com/studio/profile/record-java-kotlin-allocations.md.txt), inspect all allocated objects, view the stack trace for each allocation, and jump to the corresponding code in the Android Studio editor.

The memory profiler also integrates with the [LeakCanary](https://square.github.io/leakcanary/) leak detection
library. By using LeakCanary, you can move memory leak analysis from the test
device to your development machine, which can significantly speed up your
workflow. For more information, see [LeakCanary in Android Studio
Profiler](https://developer.android.com/studio/releases/past-releases/as-quail-2-release-notes#leakcanary).

There are other tools you can use to diagnose memory issues based on data from
users running your production app:

- [Use Android Vitals to track low memory kill events.](https://developer.android.com/topic/performance/memory/manage-app-memory.md.txt#lmk)
- [Use `ProfilingManager`](https://developer.android.com/topic/performance/memory/manage-app-memory.md.txt#profiling-triggers) to track out of memory errors as well as anomalous app behavior that might be caused by memory leaks.

### Release memory in response to events

Android can reclaim memory from your app or stop your app entirely if necessary
to free up memory for critical tasks, as explained in [Overview of memory
management](https://developer.android.com/topic/performance/memory-overview). To further balance system memory and avoid the system's
need to stop your app process, override [`onTrimMemory`](https://developer.android.com/reference/kotlin/android/content/ComponentCallbacks2.md.txt#ontrimmemory) in your
[`Activity`](https://developer.android.com/reference/kotlin/android/app/Activity.md.txt) classes (which already implement [`ComponentCallbacks2`](https://developer.android.com/reference/kotlin/android/content/ComponentCallbacks2.md.txt)).
This callback notifies your app of lifecycle or memory-related events that
present a good opportunity for your app to voluntarily reduce its memory usage.
Freeing memory may reduce the frequency of your app being killed by the
[low-memory killer](https://developer.android.com/topic/performance/memory-management.md.txt#low-memory-killer).

In your implementation of `onTrimMemory`, focus exclusively on the
`TRIM_MEMORY_UI_HIDDEN` and `TRIM_MEMORY_BACKGROUND` events. (Beginning with
Android 14, the system no longer delivers notifications for the other, legacy
constants. Those constants were formally deprecated in Android 15.)

- `TRIM_MEMORY_UI_HIDDEN`: This signal indicates that your app's UI has
  transitioned out of the user's view. This transition provides an opportunity
  to release substantial memory allocations tied strictly to the UI, such as
  bitmaps, video playback buffers, or complex animation resources.

- `TRIM_MEMORY_BACKGROUND`: This signal indicates that your process is
  residing in the background and is now a candidate for termination to satisfy
  the system's global memory needs. To extend the duration your process
  remains in the cached state, and reduce the number of app cold starts, you
  should aggressively release any resources that can be easily reconstructed
  once the user resumes their session.

> [!IMPORTANT]
> **Important:** When a foreground service runs in the same process, the system delivers neither `TRIM_MEMORY_UI_HIDDEN` nor `TRIM_MEMORY_BACKGROUND`. If your app runs a foreground service in its UI process, also observe [`ProcessLifecycleOwner`](https://developer.android.com/reference/androidx/lifecycle/ProcessLifecycleOwner.md.txt) `ON_STOP` to release UI-bound caches once all activities stop, as shown in [Defeat the `ForegroundService` trap with
> `ProcessLifecycleOwner`](https://developer.android.com/topic/performance/memory/bitmaps#fgs-trap).

This code sample shows how to override the `onTrimMemory` callback in an
activity to respond to different memory-related events:

```kotlin
import android.content.ComponentCallbacks2
// Other import statements.

class MainActivity : AppCompatActivity() {

    // Other activity code.

    /**
    * Release memory when the UI becomes hidden or when system resources become low.
    * @param level the memory-related event that is raised.
    */
    override fun onTrimMemory(level: Int) {
        super.onTrimMemory(level)

        // The app's UI is no longer visible to the user.
        if (level >= ComponentCallbacks2.TRIM_MEMORY_UI_HIDDEN) {
            // Release memory related to UI elements.
            // Example: Clear image loading libraries' memory caches,
            // release video player buffers, or drop large custom view bitmaps.
        }

        // The app is in the background and the system is running low on memory.
        if (level >= ComponentCallbacks2.TRIM_MEMORY_BACKGROUND) {
            // Release memory related to background processing, such as by
            // closing a database connection or dropping network caches.
        }
    }
}
```

The `TRIM_MEMORY_UI_HIDDEN` event indicates that your app's UI is no longer
visible to the user. Because the UI is hidden, you can free up large UI-bound
resources that can be easily reconstructed when the user navigates back to your
app. Keeping this logic in your `Activity` or `Fragment` (rather than your
`ViewModel`) ensures you don't accidentally leak your `Context`.

When this occurs, focus on releasing heavy visual elements:

- Bitmap caches: Images consume large amounts of memory. Third-party image libraries such as Coil and Glide don't clear their full memory caches on `TRIM_MEMORY_UI_HIDDEN` by default. Configure explicit background cache eviction, including `ON_STOP` cleanup when running a foreground service in the same process, as shown in [Optimize bitmap memory](https://developer.android.com/topic/performance/memory/bitmaps.md.txt#recycle).
- Media buffers: If your UI includes video or audio playback (such as ExoPlayer), release the player or clear its media buffers.
- Custom view caches: If you have highly customized UI components that pre-render or cache `Bitmap` or `Canvas` objects for complex animations, nullify those caches.

### Plan for memory limits

To allow multiple running processes, Android sets a hard limit on the heap size
allotted for each app. The exact heap size limit varies between devices based on
how much RAM the device has available overall. If your app reaches the heap
capacity and tries to allocate more memory, the system throws an
[`OutOfMemoryError`](https://developer.android.com/reference/java/lang/OutOfMemoryError.md.txt).

Avoid gating work on `ActivityManager.MemoryInfo.lowMemory` or calling
`ActivityManager.getMemoryInfo` to estimate safe allocation headroom. The
`ActivityManager.MemoryInfo` fields reflect a point-in-time, device-wide
snapshot rather than your app's per-process budget or heap limit. Instead, take
the following approaches:

- Size caches and allocations to your app's active working set, and release them reactively when your UI leaves the foreground. For more information, see [Release memory in response to events](https://developer.android.com/topic/performance/memory/manage-app-memory.md.txt#release) and [Optimize bitmap
  memory](https://developer.android.com/topic/performance/memory/bitmaps).
- On devices running Android 17 QPR2 (API level 37.2) and higher, declare [app memory budgets](https://developer.android.com/topic/performance/memory/app-memory-budgets.md.txt) and register an [`OnOverBudgetListener`](https://developer.android.com/reference/kotlin/android/app/MemoryBudgetManager.OnOverBudgetListener.md.txt). When your app exceeds its budget, the system reclaims cold pages and notifies your app.
- To monitor your process's own memory usage at runtime, use [`MemorySnapshot`](https://developer.android.com/reference/kotlin/androidx/core/os/MemorySnapshot.md.txt) as described in [At
  runtime](https://developer.android.com/topic/performance/memory/manage-app-memory#track-runtime).

### Monitor low memory kills

User-visible low memory kills (LMKs) occur when system memory gets critically
low. When memory is low, the
[`lmkd`](https://source.android.com/docs/core/perf/lmkd) (low memory killer
daemon) terminates processes based on their `oom_adj_score`. Apps that are
cached, or are running a service with no associated UI (such as a job), have the
highest scores and are terminated first. If memory remains critically low, the
daemon is forced to reclaim memory from processes with an `oom_adj_score` of 0.
Because that score is reserved for visible apps, their termination results in an
immediate, non-graceful process exit. To the end user, it looks like the app
crashed, often bypassing standard lifecycle state-saving mechanisms and
resulting in lost user progress.

Kills of foreground processes are a primary focus in Android Vitals because they
serve as a high-fidelity proxy for memory mismanagement. While an LMK rate
higher than 1% indicates a critical need for immediate action, a low rate is not
necessarily an indicator of health. A low user-perceived LMK rate might mean
that the LMK daemon is frequently killing processes while they are in the
background, which degrades "warm start" performance and multitasking fluidity.
Therefore, we recommend adhering to memory best practices regardless of your
current LMK score to ensure long-term stability and device health.
![Four-tier ladder mapping Android oom_score_adj bands from 0 to 199
for foreground visible UI, through the TRIM_MEMORY_UI_HIDDEN transition
and legacy constant deprecation in Android 14 and higher, to 200 to
249 for user-perceived services that suppress trim callbacks and
require ProcessLifecycleOwner ON_STOP cleanup, 250 to 699 and 800 to
899 for background processes receiving TRIM_MEMORY_BACKGROUND, and 700
to 799 and 900 and higher for cached processes where lmkd kills highest
scores first.](https://developer.android.com/static/topic/performance/memory/images/manage-memory-trim-ladder.svg) **Figure 1.** Process priority tiers, OOM score bands, and trim ladder.

### Use `ProfilingManager` to track memory issues

The Android platform provides [`ProfilingManager`](https://developer.android.com/topic/performance/tracing/profiling-manager/overview.md.txt), an
advanced observability API that lets you capture user data in production based
on triggers you set. Doing this can help you identify hard-to-reproduce memory
issues.

Two triggers [introduced with Android 17](https://developer.android.com/about/versions/17/features.md.txt#profilingmanager-new-triggers) are especially
useful for spotting memory problems:

- [`TRIGGER_TYPE_OOM`](https://developer.android.com/reference/kotlin/android/os/ProfilingTrigger.md.txt#trigger_type_oom) indicates that the app has thrown an `OutOfMemoryError`. It triggers the next time the app starts *after* the crash, when the app registers for profiling triggers.
- [`TRIGGER_TYPE_ANOMALY`](https://developer.android.com/reference/kotlin/android/os/ProfilingTrigger.md.txt#trigger_type_anomaly) triggers when the system detects anomalous behavior from the app. Among other things, this can be triggered by excessive memory usage. It triggers after the app has exhibited excessive memory usage and *before* the system takes any action to stop the offending process. For example, if the app exceeds the [memory limits introduced in Android
  17](https://developer.android.com/about/versions/17/behavior-changes-all#app-memory-limits), `TRIGGER_TYPE_ANOMALY` triggers before the system kills the app.

![Two-lane timeline comparing Android 17 and higher ProfilingManager
memory triggers. Top lane shows TRIGGER_TYPE_ANOMALY firing after
memory crosses a threshold to capture a live heap dump or profile
before system or MemoryLimiter action. Bottom lane shows
TRIGGER_TYPE_OOM firing on the next app launch after an
OutOfMemoryError crash.](https://developer.android.com/static/topic/performance/memory/images/manage-memory-profiling-triggers.svg) **Figure 2.** ProfilingManager trigger timelines for live anomalies and post-OOM restarts.

For more information on using `ProfilingManager` to programmatically register
and retrieve triggers, see the [trigger-based
profiling](https://developer.android.com/topic/performance/tracing/profiling-manager/trigger-based-capture)
documentation. Firebase Crashlytics [also supports](https://firebase.google.com/support/release-notes/android#crashlytics_v20-1-0) both the
`TRIGGER_TYPE_OOM` and `TRIGGER_TYPE_ANOMALY` triggers, correlating them with
other diagnostic metadata.

You can also [use app-driven
profiling](https://developer.android.com/topic/performance/tracing/profiling-manager/how-to-capture) to
manually define start and end trace points. We recommend doing this to manually
capture heap dumps or heap profiles in areas you suspect might have memory leaks
or excessive memory usage.

### Track process state and memory

In addition to memory callbacks and events, you can explicitly query the state
and priority of your app's processes. This is particularly useful for
understanding how the operating system classifies your app's current
state (for example, whether your app is foregrounded, user-perceived, or cached)
and whether it is at risk of being killed by the low-memory killer.

#### With a Python dashboard for continuous monitoring

Use the [Android Memory Monitor](https://github.com/android/platform-samples/tree/main/utilities) Python script while running your app for a
continuous monitoring view of your app's processes and memory footprint. This is
a command-line tool that uses `adb` commands to display terminal and web
dashboards to help you understand the state and memory usage of your app's
processes. To launch the dashboards, run the script with your app's package
name:

```bash
python3 android_mem_monitor.py your.package.name
```

For detailed instructions on dashboard features and usage, see the
README file or the script's inline comments.

#### At runtime

To retrieve information about your running processes at runtime, you can query
[`ActivityManager.getRunningAppProcesses`](https://developer.android.com/reference/kotlin/android/app/ActivityManager.md.txt#getRunningAppProcesses()). This returns a list of objects
containing basic information about each of your app processes. The
[`importance`](https://developer.android.com/reference/kotlin/android/app/ActivityManager.RunningAppProcessInfo.md.txt#importance) field indicates the relative importance that the system
places on the process, and maps to constants such as:

- [`IMPORTANCE_FOREGROUND`](https://developer.android.com/reference/kotlin/android/app/ActivityManager.RunningAppProcessInfo.md.txt#IMPORTANCE_FOREGROUND): The process is actively running the foreground UI.
- [`IMPORTANCE_FOREGROUND_SERVICE`](https://developer.android.com/reference/kotlin/android/app/ActivityManager.RunningAppProcessInfo.md.txt#IMPORTANCE_FOREGROUND_SERVICE): The process is running a foreground service (like active background music or large downloads), which is an example of a user-perceived service.
- [`IMPORTANCE_CACHED`](https://developer.android.com/reference/kotlin/android/app/ActivityManager.RunningAppProcessInfo.md.txt#IMPORTANCE_CACHED): This process contains cached code. The process is frozen and its unused memory is reclaimed by Android. In this state, the OS [`MemoryLimiter`](https://source.android.com/docs/core/perf/memory-limiter) won't terminate the app for exceeding its app-specific memory threshold. However, if the overall system runs low on memory, the app is a prime candidate for the low-memory killer.

> [!NOTE]
> **Note:** Querying `ActivityManager` requires inter-process communication with the system server, which can add latency and garbage collection overhead.

For low-overhead runtime memory metrics, such as periodic telemetry, use
Jetpack's [`MemorySnapshot`](https://developer.android.com/reference/kotlin/androidx/core/os/MemorySnapshot.md.txt), added in `androidx.core:core`
1.20.0. Prefer `MemorySnapshot` over manually reading `/proc/PID/status` with
`FileReader`, where `PID` is the process ID.

`MemorySnapshot.capture` returns a nullable `MemorySnapshot` reporting resident
memory and swap, with `-1L` for unavailable properties. For the current process,
`capture` returns `null` if kernel memory stats can't be read or either `VmRSS`
or `VmSize` is unavailable. A `null` result for the current process indicates a
persistent error, so avoid subsequent calls. For another PID in your app,
`capture` returns `null` if the process exited or its memory stats can't be
read.

On Android 17 QPR2 (API level 37.2) and higher, `MemorySnapshot` also reports
process and package [memory control group](https://developer.android.com/topic/performance/memory/guide/concepts.md.txt#memcg) usage when available, or `-1L`
otherwise. You can also [query usage and budgets](https://developer.android.com/topic/performance/memory/app-memory-budgets.md.txt#query-usage) through
`MemoryBudgetManager` on Android 17 QPR2 and higher.

Sample sparingly---for example, when starting or stopping a foreground service or
`WorkManager` job, or in response to lifecycle callbacks---rather than polling
continuously.

#### For debugging with `adb`

When you are debugging memory behavior and process lifecycles, you can also use
`adb` commands to help you investigate your app's [OOM scores](https://developer.android.com/topic/performance/memory-management.md.txt#low-memory-killer) and memory
footprint in real-time. To monitor your app's processes and memory states, you
can use the following commands:

- **Find active process IDs (PIDs):** First, find all the processes your app
  is currently running by using the `ps` command filtered by your package
  name.

  ```bash
  adb shell ps -A | grep your.package.name
  ```
- **Check the current OOM score:** Use a process's PID to read its OOM score
  from the process file system. In Android vitals, scores of 0 to 199 map to
  foreground, 200 to 249 to user-perceived services, 250 to 699 and 800 to 899
  to background (which includes background services alongside states like
  backup and home), and 700 to 799 and 900+ to cached processes likely to be
  killed.

  ```bash
  adb shell cat /proc/pid/oom_score_adj
  ```
- **Continuously monitor OOM scores:** To continuously monitor UID state
  transitions and `oom_score_adj` changes for an app, pass its numeric UID
  (from `adb shell pm list packages -U`) to `watch-uids` with `--oom`:

  ```bash
  adb shell cmd activity watch-uids --oom uid
  ```
- **Measure memory footprints:** To get a fast reading of a process's core
  memory footprint, such as [anonymous RSS and swap memory usage](https://developer.android.com/topic/performance/issues/memory-usage.md.txt), read
  its status directly from the Linux process file system.

  ```bash
  adb shell cat /proc/pid/status | grep -E "VmRSS|RssAnon|VmSwap"
  ```

  For a more detailed and comprehensive breakdown of the memory allocations,
  use the `dumpsys meminfo` command:

  ```bash
  adb shell dumpsys meminfo pid
  ```
- **Investigate active components:** If your process is maintaining an
  unexpectedly high priority (such as staying at an OOM score of `200`
  instead of dropping to cached), you can inspect exactly what the process is
  running. The `dumpsys activity processes` command reveals the specific
  Activities, Services, Providers, and Receivers keeping the process alive.

  ```bash
  adb shell dumpsys activity processes your.package.name
  ```

## Use more memory-efficient code constructs

Some Android features, Java classes, and code constructs use more memory than
others. You can minimize how much memory your app uses by choosing more
efficient alternatives in your code.

### Use services sparingly

We strongly recommend you don't leave services running unnecessarily.
Leaving unnecessary services running is one of the worst memory-management
mistakes an Android app can make. If your app needs a
[service](https://developer.android.com/guide/components/services) to work in the background, don't
leave it running unless it needs to run a job. Stop your service when it
completes its task. Otherwise, you might cause a memory leak.

When you start a service, the system prefers to keep the process for that
service running. This behavior makes service processes very expensive, because
the RAM used by a service remains unavailable for other processes. This reduces
the number of cached processes that the system can keep in the LRU cache, making
app switching less efficient. It can even lead to thrashing in the system when
memory is tight and the system can't maintain enough processes to host all the
services currently running.

Generally, avoid using persistent services because of the ongoing demands they
place on available memory. Instead, we recommend you use an alternative
implementation, such as [`WorkManager`](https://developer.android.com/reference/kotlin/androidx/work/WorkManager.md.txt).
For more information about how to use `WorkManager` to schedule background
processes, see [Task scheduling](https://developer.android.com/guide/background/persistent).

### Use optimized data containers

Some of the classes provided by the programming language aren't optimized for
use on mobile devices. For example, the generic
[`HashMap`](https://developer.android.com/reference/kotlin/java/util/HashMap.md.txt) implementation can be memory
inefficient because it needs a separate entry object for every mapping.

The Android framework includes several optimized data containers, including
[`SparseArray`](https://developer.android.com/reference/kotlin/android/util/SparseArray.md.txt),
[`SparseBooleanArray`](https://developer.android.com/reference/kotlin/android/util/SparseBooleanArray.md.txt), and
[`LongSparseArray`](https://developer.android.com/reference/kotlin/androidx/collection/LongSparseArray.md.txt). For
example, the `SparseArray` classes are more efficient because they avoid the
system's need to autobox the key and sometimes the value, which creates yet
another object or two per entry.

If necessary, you can always switch to raw arrays for a lean data structure.

### Be careful with code abstractions

Developers often use abstractions as a good programming practice because they
can improve code flexibility and maintenance. However, abstractions generally
require more code to be executed. As detailed in [Reduce your app's code and
resource footprint](https://developer.android.com/topic/performance/memory/manage-app-memory#reduce-footprint), a larger compiled codebase directly
increases the physical RAM your app requires. If your abstractions aren't
significantly beneficial, avoid them.

### Use lite protobufs for serialized data

[Protocol buffers
(protobufs)](https://developers.google.com/protocol-buffers/docs/overview) are a
language-neutral, platform-neutral, extensible mechanism designed by Google for
serializing structured data---similar to XML or JSON, but smaller, faster, and
simpler. If you use protobufs for your data, always use lite protobufs in your
client-side code. Regular protobufs generate extremely verbose code, which
increases your app's code footprint in RAM (see [Reduce your app's code and
resource footprint](https://developer.android.com/topic/performance/memory/manage-app-memory#reduce-footprint)) and contributes to APK size increase.

For more information, see the [protobuf
readme](https://android.googlesource.com/platform/external/protobuf/+/master/java/README.md#installation-lite-version-with-maven).

### Be cautious about memory leaks

Improper reference management can lead to memory leaks where objects outlive
their useful lifespans, preventing the garbage collector from reclaiming the
leaked object's memory. To avoid memory leaks, implement lifecycle-aware design.

### Avoid memory churn

Occasional garbage collection events typically don't affect your app's
performance. However, many garbage collection events that occur over a short
period of time can quickly
drain the battery as well as marginally increase the time to set up frames due
to necessary interactions between the garbage collector and app threads. The
more time the system spends on garbage collection, the faster the battery
drains.

Often, *memory churn* can cause a large number of garbage collection events to
occur. In practice, memory churn describes the number of allocated temporary
objects that occur in a given amount of time.

For example, you might allocate multiple temporary objects within a `for` loop.
Or, you might instantiate [`Brush`](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Brush.md.txt), [`Path`](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Path.md.txt), or data formatting
objects during a composable's recomposition or inside a [`DrawScope`](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/drawscope/DrawScope.md.txt) call
(such as [`Canvas`](https://developer.android.com/reference/kotlin/androidx/compose/foundation/Canvas.composable.md.txt)). In both cases, the app creates a lot of objects
quickly. These can quickly consume all the available memory in the young
generation, forcing a garbage collection event to occur.

Use the [memory profiler](https://developer.android.com/studio/profile/memory-profiler) to find the
places in your code where the memory churn is high so you can fix them.

After you identify the problem areas in your code, try to reduce the number of
allocations within performance-critical areas. Consider moving things out of
inner loops or perhaps moving them into a
[factory-based](https://en.wikipedia.org/wiki/Factory_method_pattern) allocation
structure.

You can also evaluate whether object pools benefit the use case. With an object
pool, instead of dropping an object instance on the floor, you release it into a
pool after it's no longer needed. The next time an object instance of that type
is needed, you can acquire it from the pool rather than allocating it.

Thoroughly evaluate performance to determine whether an object pool is suitable
in a given situation. There are cases in which object pools might make
performance worse. Even though pools avoid allocations, they introduce other
overheads. For example, maintaining the pool usually involves synchronization,
which has non-negligible overhead. Also, clearing the pooled object instance to
avoid memory leaks during release and then its initialization during acquisition
can have non-zero overhead.

Holding back more object instances in the pool than needed also puts a burden on
the garbage collection. While object pools reduce the number of garbage
collection invocations, they end up increasing the amount of work needed for
every invocation, as it is proportional to the number of live (reachable) bytes.