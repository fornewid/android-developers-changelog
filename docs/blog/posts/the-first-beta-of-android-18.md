---
title: https://developer.android.com/blog/posts/the-first-beta-of-android-18
url: https://developer.android.com/blog/posts/the-first-beta-of-android-18
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[Product News](https://developer.android.com/blog/categories/product-news.md.txt)

# The first beta of Android 18

13 min read ![](https://developer.android.com/static/blog/assets/ABL_178_The_First_Beta_of_Android_18_DESIGN_Header_and_metadata_6c20f654c2_13fsc9.webp) 04 Dec 2026 [![View Matthew McCullough's profile](https://developer.android.com/static/blog/assets/matthew_mccullough_dc22050a18_51Njy.webp)](https://developer.android.com/blog/authors/matthew-mccullough.md.txt) [Matthew McCullough](https://developer.android.com/blog/authors/matthew-mccullough.md.txt) Vice President, Product Management, Android Developer Today we're releasing the first Beta of [Android 18](https://developer.android.com/about/versions), continuing our work to build a platform that prioritizes privacy, security, and refined performance. This build kicks off our biweekly Android 18 Beta release cycle, running in parallel with the conclusion of the Android 17 QPR3 Beta program.

Android 18 extends the memory management foundation we built across Android 17, with Beta 1 introducing per-process soft memory limits for background services. Other Beta 1 highlights include:

- New capabilities in Photo Picker including an inline camera tile
- New system I/O APIs
- A lock-free `MessageQueue` for all apps
- Default time-based garbage collection and verification updates in the Android Runtime (ART)
- Continued refinements for desktop windowing and adaptive form factors

## Continuous improvement and the Android 18 release cycle

Building on our transition to an always-on [Android Canary channel](https://android-developers.googleblog.com/2025/07/android-canary.html), the Android 18 Beta program plans to release approximately every two weeks in a continuous improvement cycle:

- **Regular biweekly drops:** New features, APIs, and stability fixes land in Beta through frequent over-the-air (OTA) updates as soon as they pass internal validation, rather than waiting for larger monthly milestones.
- **Parallel Beta cycles:** Android 18 Beta 1 begins while the Android 17 QPR3 Beta cycle wraps up, giving you an early window to start testing against our next platform release without interrupting ongoing quarterly validation.
- **Streamlined CI and OTA testing:** Once enrolled on a supported Pixel device, or configured with our 64-bit Android Emulator system images, you'll receive regular drops automatically as the platform matures.

### Our annual major SDK release

Over the past year, Android has delivered new capabilities and minor SDK releases continuously across quarterly platform updates. Android 18 (API level 38) is our annual major SDK release, which includes planned app-breaking behavior changes. This allows us to continue evolving the platform across performance, memory efficiency, security, privacy, and device form factors. It's also the only release that includes updates to Android's NDK.

### The Android 18 schedule

We're going to be moving quickly from this Beta to our Platform Stability milestone, targeted for February. At this milestone, we plan to deliver final SDK/NDK APIs and largely final app-facing behaviors. From that time you'll have several months before the final release to complete your testing.
![](https://developer.android.com/static/blog/assets/Screenshot_2026_12_03_at_11_55_39_AM_d821e54e1d_1dUUQj.webp)

### A year of releases

We plan for Android 18 to continue to get updates in a series of quarterly releases, with the upcoming release in Q2 being the only one where we introduce planned app breaking behavior changes. Continue to watch this space as we reveal more of the story of Android 18, and join the Beta program to get regular drops of new features and APIs.
![](https://developer.android.com/static/blog/assets/Screenshot_2026_12_03_at_11_56_40_AM_f8f48245a3_Z1t9yWj.webp)

## Keeping apps fast and warm with memory updates

When a user switches away from your app to quickly snap a photo or reply to a message and returns to a cold splash screen, the culprit is usually wasted background RAM. Even as apps, games, and on-device AI workloads do more, most mainstream phones still have between 4 GB and 8 GB of RAM. Much of what evicts cached apps from memory isn't active user work. It's leftover full-resolution bitmaps from closed screens, one-time startup data, unreleased game assets held in the background, or hidden UI hierarchies pinned alongside a small background service.

In Android 18, we're extending our multi-release memory roadmap from catching extreme runaway leaks to helping keep background processes closer to their active working set. This helps more apps stay warm in RAM and resume quickly. Watch for more memory efficiency features planned in future Android 18 Beta releases.

### Soft memory limits for background services in Beta 1

Many apps and games run [foreground services](https://developer.android.com/develop/background-work/services/fgs.md.txt), such as data syncs, asset downloads, media playback, or location updates, inside their main UI process. Once the user leaves the screen, that active service keeps the entire process pinned at an elevated priority, holding onto stopped `Activity` hierarchies, decoded images, and graphics buffers.

Android will be rolling out **per-process soft memory limits** across the Android 18 Beta that apply when an app process runs a service with no visible UI. These limits are scaled by service role and device RAM.

- **Non-fatal kernel reclaim:** **Crossing a soft limit will not terminate your app on its own.** Instead, the kernel quietly evicts cold file-backed pages (such as unused code and assets) from RAM and compresses idle private heap pages into swap (`zRAM`). In upcoming Android 18 Beta builds, the platform plans to pair soft limits with app-scoped [`TRIM_MEMORY_RUNNING_LOW`](https://developer.android.com/reference/android/content/ComponentCallbacks2.md.txt#TRIM_MEMORY_RUNNING_LOW) and [`TRIM_MEMORY_RUNNING_CRITICAL`](https://developer.android.com/reference/android/content/ComponentCallbacks2.md.txt#TRIM_MEMORY_RUNNING_CRITICAL) callbacks in [`ComponentCallbacks2.onTrimMemory()`](https://developer.android.com/reference/android/content/ComponentCallbacks2.md.txt#onTrimMemory(int)), immediate post-broadcast cached refreezing, per-process broadcast timeout budgets, and staggered non-urgent [`BOOT_COMPLETED`](https://developer.android.com/reference/android/content/Intent.md.txt#ACTION_BOOT_COMPLETED) delivery.
- **Covered roles:** Applies to most foreground service types (such as [`dataSync`](https://developer.android.com/reference/android/content/pm/ServiceInfo.md.txt#FOREGROUND_SERVICE_TYPE_DATA_SYNC), [`mediaPlayback`](https://developer.android.com/reference/android/content/pm/ServiceInfo.md.txt#FOREGROUND_SERVICE_TYPE_MEDIA_PLAYBACK), [`location`](https://developer.android.com/reference/android/content/pm/ServiceInfo.md.txt#FOREGROUND_SERVICE_TYPE_LOCATION), [`connectedDevice`](https://developer.android.com/reference/android/content/pm/ServiceInfo.md.txt#FOREGROUND_SERVICE_TYPE_CONNECTED_DEVICE), and [`specialUse`](https://developer.android.com/reference/android/content/pm/ServiceInfo.md.txt#FOREGROUND_SERVICE_TYPE_SPECIAL_USE)) as well as persistent system-bound services such as [`NotificationListenerService`](https://developer.android.com/reference/android/service/notification/NotificationListenerService.md.txt). When a single process holds multiple active roles simultaneously, the most generous limit applies.
- **Exemptions:** Processes displaying visible UI (including split-screen and Picture-in-Picture), along with real-time capture and communication service types ([`camera`](https://developer.android.com/reference/android/content/pm/ServiceInfo.md.txt#FOREGROUND_SERVICE_TYPE_CAMERA), [`microphone`](https://developer.android.com/reference/android/content/pm/ServiceInfo.md.txt#FOREGROUND_SERVICE_TYPE_MICROPHONE), and [`phoneCall`](https://developer.android.com/reference/android/content/pm/ServiceInfo.md.txt#FOREGROUND_SERVICE_TYPE_PHONE_CALL)), remain exempt.

For most apps whose background service simply shares a process with leftover UI state, **Android pages out untouched allocations automatically, typically with no code changes needed**. Background tasks generally slow down only if the service's own active working set exceeds its soft limit, triggering page faults as evicted files reload or swapped pages decompress.

If your background service experiences memory pressure under its soft limit:

- **Release hidden UI state promptly:** [Decode bitmaps](https://developer.android.com/topic/performance/memory/guide/bitmaps.md.txt) to exact display sizes, [release hidden UI caches](https://developer.android.com/topic/performance/memory/manage-app-memory.md.txt#release) in `Activity.onStop()` (`TRIM_MEMORY_UI_HIDDEN` is not dispatched while an active foreground or system-bound service keeps your process running), and call `stopSelf()` as soon as background work completes.
- **Match architecture to workload:** Media apps can keep playback in the main process while releasing unused video codecs and UI bitmap caches on backgrounding. 3D games should stream audio/asset banks on demand and unload level assets on pause. Large downloads should move to [WorkManager](https://developer.android.com/develop/background-work/background-tasks/persistent.md.txt) or [user-initiated data transfer jobs](https://developer.android.com/develop/background-work/background-tasks/uidt.md.txt). Long-lived UI-free sync or messaging services can move into a [lightweight worker process](https://developer.android.com/topic/performance/memory/guide/process-splitting.md.txt) (such as `android:process=":bg"`) so the main UI process freezes cleanly.

You can inspect your app's active service roles, thresholds, and live budget sources today on an Android 18 Beta 1 device via ADB:

```bash
# System thresholds and active limit stats
adb shell am memory-limiter status                    

# Process importance and active service state
adb shell dumpsys activity processes <package-name>

# Live memory usage and active budget source
adb shell dumpsys meminfo <package-name>              
```

For details on interpreting these outputs and managing memory budgets, see the [Memory Limiter](https://source.android.com/docs/core/perf/memory-limiter#status), [App Memory Budgets](https://developer.android.com/topic/performance/memory/app-memory-budgets.md.txt#inspect-process-state), [Android Memory Optimization Guide](https://developer.android.com/topic/performance/memory/guide/tools-overview.md.txt#memory-budget), and [MemoryBudgetManager](https://developer.android.com/reference/android/app/MemoryBudgetManager.md.txt) docs.

Because per-process soft memory limits and the new dumpsys meminfo Memory Budget section are rolling out gradually during the Beta, your Beta 1 device may not have them active on day one. If dumpsys meminfo does not yet show a Memory Budget section (or Limit Source: Process role while your service runs without visible UI), the rollout has not reached your device yet. You can still test a limit deterministically on any Beta 1 build by running:

```bash
# Test soft limits deterministically in Android 18 beta 1
adb shell am memory-limiter manual -p <pid> <size>MB

# Clear the manual limit override by passing none
adb shell am memory-limiter manual -p <pid> none
```

Note: Manual overrides set both the soft and hard limits to that size, so going below your app's active working set can terminate the process rather than just reclaiming memory.

### Building on Android 17's memory architecture

Android 18's soft memory limits build directly on a full year of continuous platform memory and diagnostic upgrades introduced across Android 17, 17 **QPR1 (** `SDK 37.1`**)** , and 17 **QPR2 (** `SDK 37.2`**)**, all of which you can use today to measure, budget, and optimize your app's footprint:

- **Per-app memory limits and generational GC (Android 17):** Android 17 introduced [per-app hard memory limits](https://developer.android.com/about/versions/17/behavior-changes-all.md.txt#app-memory-limits) to stop extreme runaway leaks, enforced size limits on custom notification views, and added **generational garbage collection** to ART's Concurrent Mark-Compact collector (delivered back to Android 12+ via Google Play system updates) to cut GC CPU overhead and pause times.
- **App Memory Budgets (** `MemoryBudgetManager`**, QPR2):** While platform soft limits act as a system safety net, [App Memory Budgets](https://developer.android.com/topic/performance/memory/app-memory-budgets.md.txt) introduced in Android 17 QPR2 (`SDK 37.2`) let you declare tighter, self-defined memory targets across `"foreground"`, `"perceptible"`, and `"background"` states via `<memory-budget>` tags in `AndroidManifest.xml` (inspectable through `PackageManager.getMemoryBudgets()`), or manage process and package budgets dynamically via [MemoryBudgetManager](https://developer.android.com/reference/android/app/MemoryBudgetManager.md.txt) to prune caches proactively before system limits intervene:

```kotlin
val memoryBudgetManager = context.getSystemService(MemoryBudgetManager::class.java)
val usageBytes: Long = memoryBudgetManager.packageCurrentUsageBytes
val budgetBytes: Long = memoryBudgetManager.packageBudgetBytes

val cleanupThread = HandlerThread("MemoryBudgetCleanup").apply { start() }
// Register on a background Looper before tightening a dynamic process budget (e.g., 128 MB)
memoryBudgetManager.registerProcessOverBudgetListener(cleanupThread.looper) { budgetBytes ->
    trimInMemoryCaches(budgetBytes)
}
memoryBudgetManager.setProcessBudgetBytes(128L * 1024 * 1024)
```

- **Granular exit reasons and microsecond session tracking (Android 17 \& QPR2):** Android 17 QPR2 expanded [`ApplicationExitInfo`](https://developer.android.com/reference/android/app/ApplicationExitInfo.md.txt) with `REASON_MEMORY_LIMITER` (replacing generic `REASON_OTHER` `"MemoryLimiter:AnonSwap"` descriptions when an app exceeds per-device memory limits) and `REASON_ANOMALY` (flagging terminations from file-descriptor, thread, or binder leaks, alongside Android 17's structured ANR details via `getAnrInfo()`). Pair these with [ProfilingManager](https://developer.android.com/topic/performance/tracing/profiling-manager/overview.md.txt) triggers introduced in Android 17 (`TRIGGER_TYPE_OOM` and `TRIGGER_TYPE_ANOMALY`) and the [androidx.core.os.MemorySnapshot](https://developer.android.com/reference/kotlin/androidx/core/os/MemorySnapshot.md.txt) Jetpack API. It captures resident memory and swap in microseconds across Android versions, and on Android 17 QPR2+ it reports exact process and package totals counted toward Android's budgets and limits.
- **System-level memory protections (QPR2):** Under the hood, Android 17 QPR2 also introduced **NPU memory preemption and buffer reuse** underneath LiteRT and AICore to help keep foreground on-device AI models from triggering background app evictions, **idle** [`NotificationListenerService`](https://developer.android.com/reference/android/service/notification/NotificationListenerService.md.txt)**freezing** between notification events, and **in-process memory-safe software audio decoders** ([`MediaCodecInfo.SECURITY_MODEL_MEMORY_SAFE`](https://developer.android.com/reference/android/media/MediaCodecInfo.md.txt#SECURITY_MODEL_MEMORY_SAFE) for FLAC and MP3, joining Android 17's AAC) that help avoid isolated media-sandbox IPC overhead.

**Adopting** these budgeting and profiling tools also helps **prepare your apps and games** for [Google Play's February 2027 Android Vitals quality thresholds](https://developer.android.com/blog/posts/elevating-app-quality-reducing-memory-usage-and-improving-device-migration.md.txt) covering [memory usage](https://developer.android.com/google/play/vitals/memory-usage.md.txt) (anonymous RSS + swap), background and cached [bitmap memory usage](https://developer.android.com/google/play/vitals/bitmap-memory-usage.md.txt), and [DEX code optimization](https://developer.android.com/google/play/vitals/code-optimization.md.txt).

### Time-based garbage collection triggering by default in ART

First rolled out on Pixel devices in Android 17, **time-based garbage collection triggering** is now enabled by default in ART on Android 18. Previously, ART scheduled concurrent garbage collection primarily from static byte-allocation watermarks controlled by seven interdependent heap-sizing properties. As a result, an app that allocated a burst of temporary objects during startup or screen transitions and then went idle could hold unreachable garbage in RAM indefinitely. ART's time-based controller instead adapts GC cadence continuously to both allocation rate and elapsed time since the previous collection, including reclaiming unused heap memory concurrently once an app goes idle. In Pixel Beta testing, time-based GC triggering helped deliver:

- Reduced CPU time spent swapping memory (`kswapd`)
- Fewer low-memory app kills
- Fewer cold app startups on memory-constrained phones
- Smoother UI performance with neutral battery impact

No code changes are required, though two runtime behaviors are worth keeping in mind when profiling your app:

- **Avoid manual idle** `System.gc()`**calls:** ART's concurrent time-based collector automatically reclaims unreachable allocations after bursty work settles, at lower CPU overhead than explicit [`System.gc()`](https://developer.android.com/reference/java/lang/System.md.txt#gc()) invocations.
- **Don't use** `Runtime.totalMemory()`**to predict GC timing:** Because ART no longer relies on a shrinking byte-utilization target to trigger collection, [`Runtime.totalMemory()`](https://developer.android.com/reference/java/lang/Runtime.md.txt#totalMemory()) now reports the heap growth limit (and the ART `Heap Size` in `dumpsys meminfo` appears larger), while live allocation footprint is reflected by [`totalMemory()`](https://developer.android.com/reference/java/lang/Runtime.md.txt#totalMemory()) - [`freeMemory()`](https://developer.android.com/reference/java/lang/Runtime.md.txt#freeMemory()) and Heap Alloc.

## Core Runtime and App Compatibility

Alongside memory management, Android 18 Beta 1 continues expanding Android 17's concurrency and garbage collection upgrades across all apps, modernizing the Android Runtime (ART), and cleaning up legacy SDK surfaces.

### Lock-free MessageQueue for all apps

In Android 17, we introduced a [`lock-free MessageQueue`](https://android-developers.googleblog.com/2026/02/under-hood-android-17s-lock-free.html) for apps targeting API level 37 or higher to help eliminate main-thread lock contention and priority inversion when background threads post work to UI handlers. Starting in Android 18 Beta 1, the legacy monitor-locked implementation is removed and [`android.os.MessageQueue`](https://developer.android.com/reference/android/os/MessageQueue.md.txt) runs lock-free for **every app regardless of** `targetSdkVersion`, alongside new fast-path consumer and wakeup optimizations. As we shared when introducing Android 17's lock-free MessageQueue, internal beta traces showed a 15% reduction in app main-thread time spent in lock contention, 4% fewer missed frames in apps, 7.7% fewer missed frames in System UI and Launcher interactions, and a 9.1% reduction in 95th-percentile time from app startup to first frame drawn. Extending this architecture to apps targeting API level 36 and lower helps bring those lock-free benefits to more apps.

Most apps benefit automatically with zero code changes. However, if you maintain an app targeting API level 36 or lower, or ship an SDK, that still uses unsupported reflection to inspect private `MessageQueue` fields (such as `mMessages`), those fields now return `null` on Android 18. Migrate custom main-thread watchdogs and frame monitors to public [Looper](https://developer.android.com/reference/android/os/Looper.md.txt) logging or [ProfilingManager](https://developer.android.com/topic/performance/tracing/profiling-manager/overview.md.txt), and update UI testing libraries such as Espresso and Robolectric to current releases.

### Sealed class verification in ART

The Android Runtime now enforces OpenJDK 17 `sealed` class and interface restrictions when loading classes and interfaces. This also means that the SDK jars are built for Java language version 17. Previously, compilers such as `javac` and D8/R8 validated sealed class hierarchies at compile time and recorded permitted subclass metadata in DEX files (minSdk 34 and higher), but ART did not enforce those constraints at runtime.

When loading a class or interface, ART now verifies that:

- A `sealed` class is not also marked `final`.
- Any class or interface that directly extends a sealed superclass or implements a sealed interface is listed in that supertype's permitted subclasses.
- A sealed supertype is defined by the same `ClassLoader` as its permitted subtype
- Subtypes in a different package from a sealed supertype are declared `public`.

A class that fails these checks is rejected with a VerifyError.

If you compile your app and its dependencies together using standard build tools, your app should be unaffected in production. However, if your app:

- Dynamically loads DEX code,
- Uses custom `ClassLoader` implementations
- Uses a sealed type and its subtypes loaded by different ClassLoaders
- Relies on bytecode instrumentation tools that alter sealed hierarchies

Recompile dependent modules together when sealed hierarchies change and verify that your tooling preserves valid permitted-subclass metadata. You are also affected if code generates subclasses of sealed types at runtime (for example, mocking a sealed class or interface with Mockito in instrumented tests).

### Disallowing synchronization on value-based classes

To prepare the runtime for future Java programming language and ART memory-layout optimizations, ART no longer permits monitor `synchronization `(such as synchronized blocks) on instances of value-based classes across apps running on and targeting Android 18.

#### Identifying impact

If you are targeting Android 18 and see a runtime exception that has a message similar to `"java.lang.Integer is not an identity class"` then you are trying to synchronize on a value-based class. To find out explicit synchronization attempts in your app, you can adb push the apk to e.g. /data/local/tmp and run

```bash
dex2oat --dex-file=/data/local/tmp/app.apk
--oat-file=/data/local/tmp/output.oat
```

in the adb shell session. Then in adb logcat you'll see entries such as:

```bash
10-02 13:33:40.062  3608  3629 W dex2oat : void edt.b(): 
monitor-enter on value-class (Ljava/lang/Boolean;).
```

Make sure you're testing the same APK that will be distributed to users, with all obfuscation libraries and frameworks applied.

#### What you need to do

You should instead use an object that is an instance of a non-value class. For example, you can replace code such as this:

```bash
    private Integer lock = new Integer(1);
    ...
    synchronized (lock) { ... }
```

with code that uses non-value classes for synchronization:

```bash
    private final Object lock = new Object();
    ...
    synchronized (lock) { ... }
```

### SDK deprecations and compile-time cleanup

- **Deprecation of dynamic permission tree APIs:** [`PackageManager.addPermission()`](https://developer.android.com/reference/android/content/pm/PackageManager.md.txt#addPermission(android.content.pm.PermissionInfo)), [`addPermissionAsync()`](https://developer.android.com/reference/android/content/pm/PackageManager.md.txt#addPermissionAsync(android.content.pm.PermissionInfo)), and [`removePermission()`](https://developer.android.com/reference/android/content/pm/PackageManager.md.txt#removePermission(java.lang.String)) are now deprecated and slated to become no-ops in a future release. Apps should declare permissions statically in their `AndroidManifest.xml` instead.

## Media and Photo Picker

Android 18 Beta 1 expands developer control over embedded media selection and improves image format compatibility in Photo Picker.

### New customizable navigation options in the Embedded Photo Picker

We've added new APIs to `android.widget.photopicker` that give host apps finer control over navigation and user actions inside an [Embedded Photo Picker](https://developer.android.com/training/data-storage/shared/photopicker) session:

- **Programmatic and restricted tab navigation:** Use [`EmbeddedPhotoPickerFeatureInfo.Builder.setAllowedNavigationTabs()`](https://developer.android.com/reference/kotlin/android/widget/photopicker/EmbeddedPhotoPickerFeatureInfo.Builder.md.txt#setallowednavigationtabs) with [`NavigationTabConstants`](https://developer.android.com/reference/kotlin/android/widget/photopicker/NavigationTabConstants.md.txt) (`NAV_TAB_PHOTOS`, `NAV_TAB_COLLECTIONS`, and `NAV_TAB_SEARCH`) to define which tabs users and host code can access, navigate directly to an allowed tab via [`EmbeddedPhotoPickerSession.navigateTo()`](https://developer.android.com/reference/kotlin/android/widget/photopicker/EmbeddedPhotoPickerSession.md.txt#navigateto), and listen for completion in [`EmbeddedPhotoPickerClient.onNavigationCompleted()`](https://developer.android.com/reference/kotlin/android/widget/photopicker/EmbeddedPhotoPickerClient.md.txt#onnavigationcompleted).
- **Expanded-mode bar visibility:** Customize whether the navigation bar or search bar appears when the embedded picker expands using [`setNavigationBarVisibleInExpandedMode()`](https://developer.android.com/reference/kotlin/android/widget/photopicker/EmbeddedPhotoPickerUiCustomizationParams.Builder.md.txt#setnavigationbarvisibleinexpandedmode) and [`setSearchBarVisibleInExpandedMode()`](https://developer.android.com/reference/kotlin/android/widget/photopicker/EmbeddedPhotoPickerUiCustomizationParams.Builder.md.txt#setsearchbarvisibleinexpandedmode) on `EmbeddedPhotoPickerUiCustomizationParams.Builder.`
- **Inline camera tile and search status callbacks:** Enable an inline camera button tile in the media grid with [`setCameraButtonEnabled(true)`](https://developer.android.com/reference/kotlin/android/widget/photopicker/EmbeddedPhotoPickerFeatureInfo.Builder.md.txt#setcamerabuttonenabled) to handle capture flows in [`onCameraButtonClicked()`](https://developer.android.com/reference/kotlin/android/widget/photopicker/EmbeddedPhotoPickerClient.md.txt#oncamerabuttonclicked), and opt into search availability updates via [`setSearchStatusEventsEnabled(true)`](https://developer.android.com/reference/kotlin/android/widget/photopicker/EmbeddedPhotoPickerFeatureInfo.Builder.md.txt#setsearchstatuseventsenabled) and [`onSearchStatusChanged()`](https://developer.android.com/reference/kotlin/android/widget/photopicker/EmbeddedPhotoPickerClient.md.txt#onsearchstatuschanged).

```kotlin
val uiParams = EmbeddedPhotoPickerUiCustomizationParams.Builder()
    .setNavigationBarVisibleInExpandedMode(true)
    .setSearchBarVisibleInExpandedMode(false)
    .build()

val featureInfo = EmbeddedPhotoPickerFeatureInfo.Builder()
    .setAllowedNavigationTabs(
        setOf(
            NavigationTabConstants.NAV_TAB_PHOTOS,
            NavigationTabConstants.NAV_TAB_COLLECTIONS
        )
    )
    .setEmbeddedUiCustomizationParams(uiParams)
    .setCameraButtonEnabled(true)
    .build()
```

### On-the-fly HEIF to JPEG conversion in Photo Picker

When a user launches the Photo Picker activity from your app and previews a HEIF or HEIC photo, a new **Use supported format** option in the preview menu lets them convert selected images to JPEG on the fly. Converted copies are stored in a temporary on-device system cache without altering the user's original gallery items, preserve key EXIF metadata (including location, subject to standard sharing restrictions), and return a standard JPEG URI to your app with no code changes required. Because conversion is user-selected per photo and falls back to the original file if a conversion times out, your app should continue handling HEIF/HEIC inputs where supported.

## On-Device Search and System I/O

### Pre-quantized embeddings and multi-signer packages in AppSearch

[AppSearch](https://developer.android.com/guide/topics/search/appsearch) introduces two enhancements in `android.app.appsearch`:

- **Pre-quantized embedding vectors:** The new [`EmbeddingVector.QuantizedData`](https://developer.android.com/reference/kotlin/android/app/appsearch/EmbeddingVector.QuantizedData.md.txt) class and [`EmbeddingVector.getQuantizedData()`](https://developer.android.com/reference/kotlin/android/app/appsearch/EmbeddingVector.md.txt#getquantizeddata) let your app index and retrieve pre-quantized byte-level embeddings alongside their `scale` and `minValue` parameters, cutting memory and IPC overhead for on-device semantic search workloads.
- **Multi-signer** `PackageIdentifier`**:** A new [`PackageIdentifier(String, List\<byte\[\]\>)`](https://developer.android.com/reference/kotlin/android/app/appsearch/PackageIdentifier.md.txt) constructor and [`getMultiSignerSha256Certificates()`](https://developer.android.com/reference/kotlin/android/app/appsearch/PackageIdentifier.md.txt#getmultisignersha256certificates) allow you to grant schema visibility to applications simultaneously signed by multiple active certificates under AND-logic, such as multi-certificate Progressive Web Apps (PWAs).

### File access hints with Os.posix_fadvise

Android 18 exposes [`Os.posix_fadvise()`](https://developer.android.com/reference/kotlin/android/system/Os.md.txt#posix_fadvise) and its accompanying [`OsConstants`](https://developer.android.com/reference/kotlin/android/system/OsConstants.md.txt#posix_fadv_normal) (`POSIX_FADV_NORMAL`, `POSIX_FADV_SEQUENTIAL`, `POSIX_FADV_RANDOM`, `POSIX_FADV_WILLNEED`, `POSIX_FADV_DONTNEED`, and `POSIX_FADV_NOREUSE`) directly to managed code. Apps that manage large media files, databases, or on-device ML model weights can declare expected file access patterns, and advise the kernel when pages are no longer needed, to optimize page-cache behavior without custom JNI wrappers.

## Privacy and Security

### Restrict implicit URI grants

Previously, when an app sent an [`ACTION_SEND`](https://developer.android.com/reference/android/content/Intent.md.txt#ACTION_SEND) or [`ACTION_SEND_MULTIPLE`](https://developer.android.com/reference/android/content/Intent.md.txt#ACTION_SEND_MULTIPLE) intent with content URIs in `EXTRA_STREAM`, the system automatically granted the receiving app read access to them. For [`ACTION_IMAGE_CAPTURE`](https://developer.android.com/reference/android/provider/MediaStore.md.txt#ACTION_IMAGE_CAPTURE) and related capture actions, it granted read and write access to the URI in `EXTRA_OUTPUT`. **Starting in Android 18, the system no longer adds these grants when the sending app targets Android 18 (API level 38) or higher.**

Beta 1 doesn't enforce the restriction yet. To find affected intents, turn on [`detectImplicitUriPermissionGrant()`](https://developer.android.com/reference/android/os/StrictMode.VmPolicy.Builder.md.txt#detectImplicitUriPermissionGrant()) in [`StrictMode`](https://developer.android.com/reference/android/os/StrictMode.md.txt), available since Android 17, or look for `Please set the grant explicitly in the app in logcat`. Then add `Intent.FLAG_GRANT_READ_URI_PERMISSION` to send intents, and both `FLAG_GRANT_READ_URI_PERMISSION and FLAG_GRANT_WRITE_URI_PERMISSION` to capture intents. If your app receives these intents, handle the case where the sender didn't grant access. For details, see [Restrict implicit URI grants](https://developer.android.com/about/versions/18/features-and-changes.md.txt#restrict-implicit-uri-grants).

### Rust PNG codec in Skia

Under the hood, Android's graphics stack now uses a Rust PNG implementation in Skia in place of the previous C++ `libpng` library when decoding and encoding PNGs and PNG-embedded ICO files. This drop-in replacement is designed to preserve pixel and feature parity, including NinePatch assets, gainmaps, and HDR metadata, while helping harden apps against memory-corruption vulnerabilities when rendering untrusted image data.

## Adaptive UI, Form Factors, and System Integration

### Standardized default system font customization

Device manufacturers can now customize the default system typeface through a standardized platform mechanism so generic font families such as `sans-serif` dynamically map to the configured font across both System UI and apps. Avoid hardcoding fixed container heights, strict line counts, or layout calculations tailored to Roboto glyph metrics. Building flexible text layouts helps your UI adapt cleanly across devices to avoid clipping or unexpected wrapping.

### Desktop windowing and input refinements

- **Desktop windowing rotation continuity:**Rotating a device during a desktop windowing session (such as on a tablet or a phone connected to an external display) now proportionally repositions freeform windows within visible bounds and preserves left/right tiled split layouts, making responsive resize handling and state restoration increasingly important.
- **New hardware input keycodes:** The input framework adds mappings for new hardware keys, including the USB HID Contextual Assistance specification. Apps with custom hardware keyboard handlers should verify they handle newly introduced keycodes gracefully.

### Health Connect and web apps

- **Manage Health Connect permissions in-app:** Apps can launch [`HealthConnectManager.ACTION_SHOW_HEALTH_PERMISSIONS`](https://developer.android.com/reference/kotlin/android/health/connect/HealthConnectManager.md.txt#action_show_health_permissions) (optionally passing `Intent.EXTRA_PACKAGE_NAME`) to send users to the Health Connect permission settings page. When `EXTRA_PACKAGE_NAME` is provided for an app that already has at least one granted health permission, it navigates directly to that app's permission screen; otherwise, it opens the Connected apps list.
- **On-device Web App Installer enabled by default:** The system Web App Installer service is now enabled out of the box (removing the previous Developer options toggle), enabling browsers to package and install Progressive Web Apps as standalone Trusted Web Activities directly on the device.

## Get started with Android 18

You can [enroll an eligible Pixel device](https://www.google.com/android/beta) today to receive Android 18 Beta 1 and upcoming biweekly Beta updates over-the-air. If you don't have a supported Pixel device, you can [use the 64-bit system images with the Android Emulator](https://developer.android.com/about/versions/18/get.md.txt#on_emulator) in Android Studio.

If you are already enrolled in the Android Beta program, your device will automatically be offered an over-the-air update to Android 18 Beta 1.

If your device is currently running Android 17 QPR3 Beta and you prefer to receive the final stable public release of QPR3 and exit the Beta program without wiping your data, **do not install** the Android 18 Beta 1 update. Instead:

- Opt out at [google.com/android/beta](https://www.google.com/android/beta)
- Ignore the downgrade OTA update
- Wait for the stable public Android 17 QPR3 release.

To develop and test with Android 18, we recommend using the latest preview of [Android Studio (Stingray)](https://developer.android.com/studio/preview.md.txt). Once you're set up, here are the first steps to take:

- **Test your active working set and runtime compatibility:** Install your current app on a Pixel device or Android Emulator running Android 18 Beta 1 to evaluate background services under soft memory limits (`adb shell am memory-limiter status`), calibrate App Memory Budgets, and test against universal lock-free `MessageQueue` behavior (especially in pre-API-37 apps or SDKs that reflect on `MessageQueue`), ART sealed-class verification, and `StrictMode` detection of implicit URI grants.
- **Compile against the preview SDK**, integrate with your CI workflows, and try out new APIs.
- **Report issues and requests** through our [developer feedback page](https://developer.android.com/about/versions/18/feedback.md.txt). The earlier we hear from you in our biweekly Beta cycle, the more feedback we can incorporate ahead of Platform Stability and the final release.

We plan to update the [preview/beta system images](https://developer.android.com/about/versions/18/download.md.txt) and SDK on a regular biweekly cadence throughout the Android 18 release cycle. For complete details on build `DP21.261120.004`, visit the [Android 18 developer site](https://developer.android.com/about/versions/18).

### Join the conversation

As we kick off the road to **Platform Stability** and the major release of Android 18 next year, make sure to stay tuned for more on Android 18's new features, APIs, and planned behavior changes. Whether you're testing bleeding-edge builds on the [Android Canary channel](https://www.reddit.com/r/android_canary/) or validating your apps on [Android 18 Beta](https://www.reddit.com/r/android_beta/), thank you in advance for sharing your feedback with us. We're listening!
- [#Android](https://developer.android.com/blog/topics/android.md.txt)
- [#beta](https://developer.android.com/blog/topics/beta.md.txt)
- [#Android 18](https://developer.android.com/blog/topics/android-18.md.txt)
Written by:

-

  ## [Matthew McCullough](https://developer.android.com/blog/authors/matthew-mccullough.md.txt)

  ###### Vice President, Product Management, Android Developer

  [read_more
  View profile](https://developer.android.com/blog/authors/matthew-mccullough) ![View Matthew McCullough's profile](https://developer.android.com/static/blog/assets/matthew_mccullough_dc22050a18_51Njy.webp) ![View Matthew McCullough's profile](https://developer.android.com/static/blog/assets/matthew_mccullough_dc22050a18_51Njy.webp)
Continue reading
- ![](https://developer.android.com/static/blog/assets/Mesa_de_trabajo_1_copy_8_3f8cf8a935_Z1799P4.webp) [![View Matthew McCullough's profile](https://developer.android.com/static/blog/assets/matthew_mccullough_dc22050a18_51Njy.webp)](https://developer.android.com/blog/authors/matthew-mccullough.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Agentic and Flexible: A next era of Android development](https://developer.android.com/blog/posts/build-it-your-way-a-next-era-of-android-development.md.txt)

  [Matthew McCullough](https://developer.android.com/blog/authors/matthew-mccullough.md.txt)


  Today, at the Android Dev Summit, we are announcing the broad availability of many tools and APIs designed to remove everyday friction and give you more flexibility to build great Android apps.
  October 28, 2026 4 min read
  - [#Android](https://developer.android.com/blog/topics/android.md.txt)
- ![](https://developer.android.com/static/blog/assets/Tas_Developers_cut_Strapi_3636223c9c_DKPLL.webp) [![View Matthew McCullough's profile](https://developer.android.com/static/blog/assets/matthew_mccullough_dc22050a18_51Njy.webp)](https://developer.android.com/blog/authors/matthew-mccullough.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Building for the Intelligence System on Android](https://developer.android.com/blog/posts/building-for-the-intelligence-system-on-android.md.txt)

  [Matthew McCullough](https://developer.android.com/blog/authors/matthew-mccullough.md.txt)


  Announced today during The Android Show, Android is transitioning from an operating system to an intelligence system, creating more opportunities for engagement with your apps.
  May 12, 2026 4 min read
  - [#Android](https://developer.android.com/blog/topics/android.md.txt)
- ![](https://developer.android.com/static/blog/assets/android17banner_359909419a_1M5BEL.webp) [![View Matthew McCullough's profile](https://developer.android.com/static/blog/assets/matthew_mccullough_dc22050a18_51Njy.webp)](https://developer.android.com/blog/authors/matthew-mccullough.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [The Third Beta of Android 17](https://developer.android.com/blog/posts/the-third-beta-of-android-17.md.txt)

  [Matthew McCullough](https://developer.android.com/blog/authors/matthew-mccullough.md.txt)


  Android 17 has officially reached platform stability today with Beta 3. That means that the API surface is locked; you can perform final compatibility testing and push your Android 17-targeted apps to the Play Store.
  March 26, 2026 5 min read
  - [#Android 17](https://developer.android.com/blog/topics/android-17.md.txt)
  - [#beta](https://developer.android.com/blog/topics/beta.md.txt)
- ![](https://developer.android.com/static/blog/assets/IO_25_Blog_Hero_Template_Art_Long_01_126026f6a9_ZPukDs.webp) [![View Matthew McCullough's profile](https://developer.android.com/static/blog/assets/matthew_mccullough_dc22050a18_51Njy.webp)](https://developer.android.com/blog/authors/matthew-mccullough.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Updates to the Android XR SDK: Introducing Developer Preview 2](https://developer.android.com/blog/posts/updates-to-the-android-xr-sdk-introducing-developer-preview-2.md.txt)

  [Matthew McCullough](https://developer.android.com/blog/authors/matthew-mccullough.md.txt)


  Since launching the Android XR SDK Developer Preview alongside Samsung, Qualcomm, and Unity last year, we've been blown away by all of the excitement we've been hearing from the broader Android community.
  May 20, 2025 4 min read
  - [#Android](https://developer.android.com/blog/topics/android.md.txt)
Stay in the loop


Get the latest Android development insights delivered to your inbox
weekly.
[mail
Subscribe](https://developer.android.com/subscribe) ![A 3D illustration of the Android mascot, wearing a jetpack that's emitting a large cloud of bubbles](https://developer.android.com/static/blog/assets/rocket-android.CVJQZOf1_1zVtXW.webp)