---
title: https://developer.android.com/topic/performance/memory/app-memory-budgets
url: https://developer.android.com/topic/performance/memory/app-memory-budgets
source: md.txt
---

> Documentation index: https://developer.android.com/topic/performance/memory/llms.txt

App memory budgets let your app set a soft limit on how much memory it keeps
resident. When your app goes over its budget, the system doesn't terminate it.
Instead, the operating system reclaims cold pages outside your active working
set and returns unused memory to the device.

Calibrating a budget to your app's working set protects both your app and the
rest of the device:

- **Fewer low-memory terminations** : Keeping resident memory bounded reduces the chance that the Low Memory Killer terminates your app first within its importance bucket, and helps keep background work within the platform's [app memory limits](https://developer.android.com/about/versions/17/behavior-changes-all.md.txt#app-memory-limits).
- **Longer cached survival and faster warm starts**: Holding less physical RAM in background and cached states lowers device memory pressure, so the system keeps your app cached longer and users see more warm starts instead of cold starts.
- **Lower Android vitals memory usage when paired with cache trimming** : Reclaim alone evicts file-backed pages and swaps cold anonymous pages to zRAM, which leaves [Memory usage (anonymous RSS + swap)](https://developer.android.com/google/play/vitals/memory-usage.md.txt) unchanged. Pairing a budget with [`OnOverBudgetListener`](https://developer.android.com/topic/performance/memory/app-memory-budgets.md.txt#over-budget-listeners) or [`onTrimMemory`](https://developer.android.com/topic/performance/memory/manage-app-memory.md.txt#release) to release in-memory caches reduces both resident memory and anonymous RSS and swap in field telemetry.

Budgets are especially helpful for system and bundled apps, apps with background
work, and apps that target memory-constrained devices.

> [!NOTE]
> **Note:** App memory budgets are supported starting in **Android 17 QPR2 (minor SDK
> release, API level 37.2)** . Test them using the [Android 17 QPR2
> Beta](https://developer.android.com/about/versions/17/qpr2) system images or the Android Emulator in Android Studio.

This page covers the following topics:

- [How memory budgets work](https://developer.android.com/topic/performance/memory/app-memory-budgets.md.txt#over-budget-behavior): learn what happens when your app goes over its budget.
- [Declare budgets in the Android manifest](https://developer.android.com/topic/performance/memory/app-memory-budgets.md.txt#declare-budgets-manifest): set steady-state budgets for each process state. This is the recommended approach.
- [Runtime APIs](https://developer.android.com/topic/performance/memory/app-memory-budgets.md.txt#runtime-apis): query usage, tighten budgets at run time, and listen for memory pressure from Kotlin, Java, or C and C++.
- [Calibrate, test, and release budgets](https://developer.android.com/topic/performance/memory/app-memory-budgets.md.txt#calibrate-test-release): find the right budget for your app, test it, and release it in stages.

## How memory budgets work

The operating system keeps the budget balanced by using [memory eviction and
swap](https://developer.android.com/topic/performance/memory/guide/reclaim) to remove memory pages that weren't recently used, focusing your
app's memory footprint on its active working set. When an app exceeds its
declared budget, the operating system targets reclaim specifically at that app:

1. **Clean file-backed pages** (such as inactive code and mapped assets) are evicted first because they can be re-read from storage if needed.
2. **Dirty file-backed pages** are written back to storage and evicted.
3. **Anonymous memory pages** (such as heap allocations) are compressed and swapped to zRAM.

Reclaim makes room for new allocations and keeps your app's memory use within
its budget.

As long as there is headroom between what the app needs at any given time (its
working set) and the set budget, the app continues to run normally. If an app
sets a budget that is smaller than its working set, the app's performance at
run time can slow down as a result.

To learn how the OS tracks and reclaims memory, see the
[memory architecture guide](https://developer.android.com/topic/performance/memory/guide.md.txt):

- [Memory reclaim and swap](https://developer.android.com/topic/performance/memory/guide/reclaim.md.txt): Explains how the OS charges private anonymous heap and file-backed pages to your app and reclaims cold pages when over budget.
- [Fundamental concepts](https://developer.android.com/topic/performance/memory/guide/concepts.md.txt): Explains why shared [Zygote
  memory](https://developer.android.com/topic/performance/memory/guide/concepts#zygote-process-model) is excluded from your app's budget and how resident budgets relate to [anonymous RSS + swap](https://developer.android.com/topic/performance/memory/guide/concepts.md.txt#rss-pss-uss) in field telemetry.
- [Bitmaps and memory](https://developer.android.com/topic/performance/memory/guide/bitmaps.md.txt): Explains how GPU-backed [hardware
  bitmaps](https://developer.android.com/topic/performance/memory/guide/bitmaps#hardware-bitmaps) and [DMA-BUF allocations](https://developer.android.com/topic/performance/memory/guide/bitmaps.md.txt#system-app-challenges) are accounted outside your app's heap and memory budget.

> [!NOTE]
> **Note:** App memory budgets are distinct from the platform's system-wide [app memory limits](https://developer.android.com/about/versions/17/behavior-changes-all.md.txt#app-memory-limits) ([Memory Limiter](https://source.android.com/docs/core/perf/memory-limiter#standard-platform-limits)), which enforce much higher device-RAM ceilings (such as 2 GB in the foreground and 1 GB in the background on 4 GB devices) to terminate processes with runaway memory leaks.

## Declare budgets in the Android manifest

Use `AndroidManifest.xml` to declare your steady-state memory budgets,
which are the baseline budgets at which your app operates during normal use.
Manifest declarations require no runtime code, take effect upon process
startup, and switch budgets across `foreground`, `perceptible`, and
`background` states. [`PackageManager.getMemoryBudgets`](https://developer.android.com/reference/android/content/pm/PackageManager.md.txt#getMemoryBudgets(android.content.pm.ApplicationInfo)) exposes
static `<application>` budget declarations. To test budgets and release them
with remote rollback before committing them to your manifest, see
[Calibrate, test, and release budgets](https://developer.android.com/topic/performance/memory/app-memory-budgets.md.txt#calibrate-test-release).

`<memory-budget>` declarations take effect on devices running Android 17 QPR2
(API level 37.2) and higher. On lower Android versions, the platform manifest
parser ignores unrecognized XML elements, so you can adopt `<memory-budget>`
without affecting backward compatibility.

> [!NOTE]
> **Note:** Apply `<memory-budget>` declarations only to release (optimized) builds. Unoptimized debug builds carry additional code instrumentation, logging, and debugger allocations that use significantly more memory, which can lead to frequent swap churn and test failures.

### Configure your build

You don't need to raise `minSdk` or `targetSdk` to adopt app memory budgets.
Declaring per-process budgets inside `<processes>` requires Android Gradle
plugin 9.5.0 or higher. To compile `<memory-budget>` manifest attributes,
[`MemoryBudgetManager`](https://developer.android.com/reference/android/app/MemoryBudgetManager.md.txt), and
`Build.VERSION_CODES_FULL.CINNAMON_BUN_2`, set `compileSdk` to API level 37
with `minorApiLevel = 2` in your module's `build.gradle.kts` or `build.gradle`
file:

### Kotlin

```kotlin
android {
    compileSdk {
        version = release(37) {
            minorApiLevel = 2
        }
    }
}
```

### Groovy

```groovy
android {
    compileSdk {
        version = release(37) {
            it.minorApiLevel = 2
        }
    }
}
```

### Declare a baseline budget

For most apps, defining a single budget for the application is all that is
needed. Declare a `<memory-budget>` element directly inside the `<application>`
tag:

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.simpleapp">

    <application
        android:label="@string/app_name">

        <!-- Baseline budget for the application -->
        <memory-budget android:maxMb="256" />

    </application>
</manifest>
```

This sets a 256 MB resident memory budget across all processes and states
for the package. When the app's memory footprint exceeds 256 MB, the
operating system trims inactive memory pages using eviction and swap.

> [!NOTE]
> **Note:** A manifest budget can't exceed system memory limits. If a declared budget exceeds the device's system limit, the system limit is applied instead.

### Vary budgets by process state

An app requires different amounts of memory depending on its user visibility:

- **Foreground**: The process is hosting a visible Activity interacting with the user. This state typically has the largest footprint due to active UI and graphics.
- **Perceptible**: The process is perceptible to the user but doesn't host a visible window (for example, hosting a media playback foreground service, an active background download, turn-by-turn navigation, or an active input method).
- **Background**: The process is running background jobs, receivers, or data syncs. Size this budget to the active working set of those background tasks.

You can declare multiple `<memory-budget>` clauses to match these states:

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.simpleapp">

    <application
        android:label="@string/app_name">

        <!-- Default budget for visible foreground UI -->
        <memory-budget android:maxMb="200" />

        <!-- Tighter budget when playing audio in background -->
        <memory-budget
            android:maxMb="120"
            android:state="perceptible" />

        <!-- Minimal budget when fully in background -->
        <memory-budget
            android:maxMb="48"
            android:state="background" />

    </application>
</manifest>
```

A foreground or omitted-state clause isn't required. If you declare only
`perceptible` or `background` clauses, higher-importance states such as
`foreground` remain unconstrained by an app budget. Omitting `android:state`
defaults to `foreground`, which cascades to `perceptible` and `background`
unless a later clause overrides those states. For details on clause ordering,
see [Resolution rule: last applicable clause takes effect](https://developer.android.com/topic/performance/memory/app-memory-budgets.md.txt#resolution-rule).

Each state's resolved budget is enforced independently when the process enters
that state. A `background` budget doesn't have to be smaller than a
`perceptible` or `foreground` budget. If a process's background work, such as
background indexing or sync jobs, needs a larger active working set than a
lightweight `perceptible` service, size each state to its own working set rather
than inflating `perceptible` or `foreground` to match `background`.

When sizing budgets for each state, target the active working set of that state
rather than the peak resident memory (RSS high-water mark):

- **Size `foreground` budgets for smooth frame rendering** : Give foreground UI enough headroom for its active working set so synchronous reclaim doesn't delay frame rendering. Suppose your app pairs an everyday UI with a memory-intensive workflow, such as a photo viewer with a high-resolution photo editor or a text messaging app with video calling. Run the memory-intensive activity in a [dedicated process](https://developer.android.com/guide/components/processes-and-threads.md.txt#Processes) so its allocations and loaded code are budgeted independently, and the system can terminate that process after it becomes cached when the user exits. For more information, see [Isolate memory-intensive
  workflows](https://developer.android.com/topic/performance/memory/app-memory-budgets#isolate-memory-intensive-workflows).
- **Size `background` budgets tightly for headless work** : High background RSS in field telemetry often reflects UI allocations retained after leaving the foreground (see [Co-locating a bound service with a memory-intensive
  UI](https://developer.android.com/topic/performance/memory/guide/service-bindings#colocated-service-ui) and [Release memory in response to
  events](https://developer.android.com/topic/performance/memory/manage-app-memory#release)) or one-time file reads during background indexing and syncs. Because headless background work has no frame deadlines, evicting one-time file cache pages and swapping inactive heap pages to zRAM when a background sync briefly allocates beyond its budget causes no user-visible jank while preventing background spikes from evicting the user's foreground app.

For a step-by-step workflow, see [Calibrate your budgets](https://developer.android.com/topic/performance/memory/app-memory-budgets.md.txt#calibrate-budgets).

#### How budget states map to process states

The platform maps manifest budget states to runtime process states based on
[`RunningAppProcessInfo.importance`](https://developer.android.com/reference/android/app/ActivityManager.RunningAppProcessInfo.md.txt), which
Activity Manager computes from both the process's own active components and any
incoming [service bindings](https://developer.android.com/topic/performance/memory/guide/service-bindings.md.txt#impact-service-bindings) or content provider
queries from other apps:

- **`foreground`**: Active, visible user interactions, such as hosting a resumed Activity, maintaining the top app state when the screen turns off, or hosting a service or content provider actively bound or queried by the top foreground app.
- **`perceptible`** : Workloads that are perceptible to the user without a visible window, such as active media playback, turn-by-turn navigation, camera or microphone capture, active background downloads, data sync foreground services, or services bound by a foreground client using flags such as [`BIND_NOT_FOREGROUND`](https://developer.android.com/reference/android/content/Context.md.txt#BIND_NOT_FOREGROUND) (see [Controlling
  inheritance with BIND flags](https://developer.android.com/topic/performance/memory/guide/service-bindings#controlling-inheritance-bind-flags)). While internal platform metrics might label some of these workloads `PROCESS_STATE_IMPORTANT_FOREGROUND`, that internal constant doesn't signify a visible window and is governed by the `perceptible` budget.
- **`background`**: Work that isn't immediately perceptible to the user, such as background jobs, alarms, and broadcast receivers.

The following table shows how runtime importance levels map to manifest states:

| Manifest `android:state` | Runtime importance (`RunningAppProcessInfo`) | Typical components |
|---|---|---|
| `foreground` | `IMPORTANCE_FOREGROUND` `IMPORTANCE_TOP_SLEEPING` | Resumed visible Activity, top app with screen locked, service or content provider bound by the top app |
| `perceptible` | `IMPORTANCE_FOREGROUND_SERVICE` `IMPORTANCE_VISIBLE` | Active media playback, navigation, downloads, or sync foreground services; service bound with foreground-service or visible flags |
| `background` | `IMPORTANCE_PERCEPTIBLE` `IMPORTANCE_CANT_SAVE_STATE` `IMPORTANCE_SERVICE` `IMPORTANCE_CACHED` | Background jobs, receivers, background sync, and cached processes |

For details on how client bindings elevate a service or provider host process
and how the process transitions back to `background` or `cached` after the
client unbinds or moves off-screen, see [Service bindings and process
states](https://developer.android.com/topic/performance/memory/guide/service-bindings).

When an app leaves the foreground while keeping a foreground service active,
its process stays in `perceptible` (`IMPORTANCE_FOREGROUND_SERVICE`) rather than
moving to a background tier, so the system doesn't deliver
`onTrimMemory(TRIM_MEMORY_UI_HIDDEN)` or background trim callbacks. In that
state, [`OnOverBudgetListener`](https://developer.android.com/topic/performance/memory/app-memory-budgets.md.txt#over-budget-listeners) (matched to your
`<application>` or `<process>` budget scope) and
[`ProcessLifecycleOwner`](https://developer.android.com/reference/androidx/lifecycle/ProcessLifecycleOwner.md.txt) remain the active signals for
releasing UI caches.

When a process enters a cached state (`IMPORTANCE_CACHED`) with no active
components, the platform continues to enforce its `background` memory budget
alongside cached-process freezing and reclamation, keeping the process bounded
even if freezing or compaction doesn't occur.

#### Inspect your app's process state and budget

One way to inspect your app's active process state and importance during
development is by querying Activity Manager using ADB:

```bash
adb shell dumpsys activity processes <package-name>
```

The following abbreviated example shows the process record and OOM control
entries for an app running a foreground service:

```text
ACTIVITY MANAGER RUNNING PROCESSES (dumpsys activity processes)
  All known processes:
  *APP* UID 10123 ProcessRecord{edf056c 3919:com.example.app/u0a123}
    pid=3919
    oom adj: max=1001 curRaw=200 setRaw=200 cur=200 set=200
    curProcState=4 mRepProcState=4 setProcState=4 lastStateTime=-42s360ms
    hasStartedServices=true
    mHasForegroundServices=true forcingToImportant=null
...
  Process OOM control (48 total):
    Proc #22: prcp  F/S/FGS  ---NFU-TI  t: 0 3919:com.example.app/u0a123 (fg-service)
        oom: max=1001 curRaw=200 setRaw=200 cur=200 set=200
        state: cur=FGS  set=FGS  lastRss=0.00 lastCachedRss=0.00
```

In this output:

- `curProcState=4` and `state: cur=FGS` reflect that the process is in the foreground service state. If your app is hosting an active visible activity, this appears as `TOP`. If it is running an important foreground component (such as a download or sync), it appears as `IMPF`.
- In the Process OOM control table, `prcp` indicates that the process is evaluated under the perceptible priority tier, which corresponds to the `perceptible` budget.

To inspect your app's current resident memory usage:

```bash
adb shell dumpsys meminfo <package-name>
```

### Multi-process apps

If your application divides its work across multiple processes, configure
dedicated process budgets using the `<process>` tag inside `<processes>`.

For example, consider a streaming music app (`com.example.radio`):

1. **Main process** : Hosts the visible UI and the audio playback engine ([`MediaSessionService`](https://developer.android.com/reference/androidx/media3/session/MediaSessionService.md.txt) with a `mediaPlayback` foreground service). When visible, the process operates under the 180 MB foreground budget. When the user leaves the app while music continues playing, the process enters the `perceptible` state, where a 64 MB budget is sufficient for the playback engine and audio buffer.
2. **Sync process (`:sync`)** : Dedicated process running background metadata synchronization and download indexing. Because this process is only ever active in the background, you don't need to explicitly declare `state="background"`; a single budget applies.

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.radio">

    <application
        android:label="@string/app_name">

        <!-- Package baseline: main process with UI and audio playback -->
        <memory-budget android:maxMb="180" />

        <!-- Tighter budget when audio plays in the background -->
        <memory-budget
            android:maxMb="64"
            android:state="perceptible" />

        <processes>
            <!-- Dedicated background sync process -->
            <process android:process=":sync">
                <memory-budget android:maxMb="32" />
            </process>
        </processes>

        <service
            android:name=".playback.AudioPlayerService"
            android:foregroundServiceType="mediaPlayback"
            android:exported="false" />

        <service
            android:name=".sync.PlaylistSyncService"
            android:process=":sync"
            android:exported="false" />

    </application>
</manifest>
```

When you declare a `<processes>` block in your manifest, list `<process>`
entries only for the processes that declare a `<memory-budget>`. If you want to
budget only specific subprocesses while leaving the rest of the app at the
system limit for the device, you can omit the `<memory-budget>` elements
directly under `<application>`.

> [!NOTE]
> **Note:** Declaring per-process memory budgets in `<processes>` requires Android Gradle Plugin 9.5.0 (or 9.6.0-alpha01) or higher.

Memory use in any subprocess counts against both its process budget and the
enclosing package budget. A process experiences memory pressure at run time if
it breaches either its process budget or the package budget, whichever threshold
is reached first.

> [!CAUTION]
> **Caution:** If an existing app declares [`android:sharedUserId`](https://developer.android.com/guide/topics/manifest/manifest-element.md.txt#uid), declare per-process budgets inside `<processes>` and omit `<memory-budget>` elements directly under `<application>` in every package that shares the UID. To budget a package's default process, use a `<process>` element without the `android:process` attribute. If `<application>` sets a custom `android:process` name, specify that name on the `<process>` element instead. Package-level `<application>` budgets cap the shared UID as a whole, so one package's ceiling affects every other package sharing that UID.

#### Isolate memory-intensive workflows

Many apps combine frequent lightweight tasks with an occasional
memory-intensive workflow, such as browsing a photo gallery and editing a
high-resolution photo, or reading text conversations and running a video call.
Keeping both in the main process forces a difficult trade-off: a tight
`foreground` budget throttles the editor or video call, whereas a generous
`foreground` budget leaves everyday browsing and messaging with unneeded memory
slack.

When a memory-intensive workflow runs in its own activity, assign that activity
to a dedicated process using `android:process`, configure per-process budgets
inside `<processes>`, and omit package-level `<memory-budget>` elements directly
under `<application>`:

- **Independent static budgets** : Your main process keeps a tight steady-state budget for everyday browsing or messaging, whereas the `:editor` or `:call` process declares a separate higher budget without raising the main process ceiling. Because `<application>` budgets cap the combined memory of all processes in the package, omit `<memory-budget>` directly under `<application>` whenever a subprocess requires a larger budget than the main process.
- **Full code and runtime cleanup** : Loaded code and runtime metadata stay in a process for its lifetime, as explained in [App code is memory](https://developer.android.com/topic/performance/memory/guide/app-code.md.txt). Native `.so` shared libraries for image filters or real-time audio and video codecs stay mapped after they load, and the Android Runtime retains loaded classes, initialized `static` fields, and JIT code caches. Running the editor or video call in a dedicated process lets the operating system terminate that process after it becomes cached when the user exits and reclaim its code mappings, runtime state, and native allocator arenas.
- **Bounded memory leaks**: Complex rendering, editing, and real-time media pipelines can introduce Java or native memory leaks over time. Isolating those workflows in a dedicated process bounds the lifetime of any leaked allocations to that session instead of carrying them into your long-lived main process.

Figure 1 contrasts a shared package ceiling with independent process budgets:
![Shared 180 MB application budget capping a 32 MB sync process versus
independent 160 MB default and 320 MB call process budgets.](https://developer.android.com/static/topic/performance/memory/images/memory-budget-scoping.svg) **Figure 1.** Shared application ceilings cap every subprocess, whereas independent process budgets isolate memory-intensive workflows.

The following example shows a messaging app (`com.example.messaging`) that
budgets its default process tightly for text conversations and isolates video
calls in `:call`:

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.messaging">

    <application
        android:name=".MessagingApplication"
        android:label="@string/app_name">

        <!-- Omit package-level <memory-budget> under <application> so the
             tighter main-process ceiling doesn't cap the :call process. -->
        <processes>
            <!-- Default process: everyday text messaging UI and sync -->
            <process>
                <memory-budget android:maxMb="160" />
                <memory-budget
                    android:maxMb="48"
                    android:state="background" />
            </process>

            <!-- Dedicated process for real-time video calls -->
            <process android:process=":call">
                <memory-budget android:maxMb="320" />
                <memory-budget
                    android:maxMb="48"
                    android:state="background" />
            </process>
        </processes>

        <activity
            android:name=".MainActivity"
            android:exported="true" />

        <activity
            android:name=".call.VideoCallActivity"
            android:process=":call"
            android:exported="false" />

    </application>
</manifest>
```

Android instantiates your `Application` class in every process spawned for your
package. In Android 9 (API level 28) and higher, check
[`Application.getProcessName`](https://developer.android.com/reference/android/app/Application.md.txt#getProcessName()) in `Application.onCreate`
so your everyday UI process doesn't initialize video or editing libraries, and
your `:call` or `:editor` process initializes only what that workflow requires.
For more information, see [Keep background work alive with a lean
process](https://developer.android.com/topic/performance/memory/guide/process-splitting).

### Scale budgets for high-density displays

For apps whose memory footprint scales significantly with how many pixels there
are to draw at a time, such as a photo gallery app caching bitmaps sized to the
window, Android provides two alternative mechanisms to scale budgets dynamically
with display specifications:

- **Scale by display density bucket (`android:additionalMbPerDensity`)** : Adds
  megabytes proportionally to the square of the display's
  [density ratio](https://developer.android.com/guide/practices/screens_support.md.txt#density-independence) relative to `mdpi` (1.0x, or 160 dpi),
  because 2D raster drawables and UI assets scale across both width and
  height:

  ```xml
  <!-- Baseline 180 MB + 16 MB multiplied by (density ratio)^2 -->
  <memory-budget
      android:maxMb="180"
      android:additionalMbPerDensity="16" />
  ```

  On an `mdpi` display (1.0x), the budget is
  180 + 16 × 1^2^ = 196 MB. On an `xxhdpi` display (3.0x),
  the budget scales to 180 + 16 × 3^2^ = 324 MB.
- **Scale by window pixel count**
  (`android:additionalBytesPerDisplayPixel`): Adds bytes per pixel in the
  active window bounds (`WindowMetrics.getBounds` width × height). This
  fits apps allocating full-window graphics surfaces, render buffers, or
  high-resolution photo caches where memory consumption scales directly with
  raw pixel count rather than UI density buckets:

  ```xml
  <!-- Baseline 128 MB + 16 bytes per window pixel -->
  <!-- For example, a 4-byte RGBA full-window buffer with double or quadruple
       buffering -->
  <memory-budget
      android:maxMb="128"
      android:additionalBytesPerDisplayPixel="16" />
  ```

  On a full-screen 1080p window (1080 × 2400 ≈ 2.59M pixels),
  this adds 41,472,000 bytes (≈ 39.6 MB, where 1 MB =
  1,048,576 bytes) to the baseline budget. On a 1440p window
  (1440 × 3120 ≈ 4.49M pixels), it adds 71,884,800 bytes
  (≈ 68.6 MB).

These two attributes are alternatives. Choose the attribute that matches your
app's primary scaling factor, and avoid combining both in the same clause.

### Specialize for device form factors

When shipping an APK across multiple device categories, use the
`android:feature` attribute to adjust budgets for different hardware targets:

- `watch`: Wear OS watches (`PackageManager.FEATURE_WATCH`).
- `automotive`: Android Automotive OS vehicles (`PackageManager.FEATURE_AUTOMOTIVE`).
- `leanback`: Android TV devices (`PackageManager.FEATURE_LEANBACK`).
- `pc`: Desktop (PC) devices, including laptops, convertibles, and ChromeOS (`PackageManager.FEATURE_PC`, available starting in Android 18).
- `xr`: Android XR headsets and wired XR glasses (`PackageManager.FEATURE_XR_API_SPATIAL` or `PackageManager.FEATURE_XR_API_OPENXR`, available starting in Android 18).

For example, you can declare a tighter budget on Wear OS watches where RAM is
constrained and the UI is simpler, while allowing a larger budget on desktop
(PC) and Android XR devices that run multi-window or spatial workloads:

```xml
<!-- General phone and tablet baseline -->
<memory-budget android:maxMb="180" />

<!-- Wear OS override: simpler UI and constrained hardware -->
<memory-budget
    android:maxMb="48"
    android:feature="watch" />

<!-- Desktop (PC) and Android XR overrides (Android 18+) -->
<memory-budget
    android:maxMb="320"
    android:feature="pc" />
<memory-budget
    android:maxMb="384"
    android:feature="xr" />
```

> [!NOTE]
> **Note:** The `pc` and `xr` feature values are supported starting in Android 18. On Android 17 QPR2, clauses with unrecognized `android:feature` values are ignored and evaluation falls back to the preceding general budget clause.

### Vary budgets by device RAM tier

In Android 18 and higher, you can use the `android:maxDeviceRamMb` attribute to
scale your app's memory budgets based on the device's total physical RAM. A
clause with `android:maxDeviceRamMb` applies only on devices whose total system
memory is less than or equal to the specified threshold in megabytes (MB).

Because the [last applicable clause takes effect](https://developer.android.com/topic/performance/memory/app-memory-budgets.md.txt#resolution-rule), always
declare your unconstrained baseline budget first, followed by RAM-tier overrides
in descending order of `android:maxDeviceRamMb`:

```xml
<!-- Default foreground budget for devices with > 8 GB RAM -->
<memory-budget android:maxMb="300" />

<!-- Tighter foreground budget for devices with <= 8 GB RAM -->
<memory-budget
    android:maxMb="220"
    android:maxDeviceRamMb="8192" />

<!-- Most constrained foreground budget for devices with <= 4 GB RAM -->
<memory-budget
    android:maxMb="150"
    android:maxDeviceRamMb="4096" />
```

On a 4 GB device, all three clauses are eligible because the device's total
memory is within both `8192` and `4096`, so the last clause (`150` MB)
takes effect. On an 8 GB device, the `4096` clause isn't eligible, so the
`8192` clause (`220` MB) takes effect. On a 12 GB device, neither
RAM-tier clause is eligible, so the unconstrained baseline (`300` MB)
applies. If all declared clauses specify `android:maxDeviceRamMb` and none
includes an unconstrained baseline, devices whose RAM exceeds every declared
threshold remain unconstrained by a manifest budget.

> [!NOTE]
> **Note:** On devices running Android 17 QPR2 (API level 37.2), the manifest parser ignores `<memory-budget>` clauses that declare `android:maxDeviceRamMb` and falls back to your unconstrained baseline clauses.

### Resolution rule: last applicable clause takes effect

When defining multiple `<memory-budget>` elements for an application or
process, a clause is eligible if its `android:state` is equal to or higher
priority than the process's current state, its `android:feature` (if specified)
matches the device, and its `android:maxDeviceRamMb` (if specified) is greater
than or equal to the device's total system RAM.

The system evaluates eligible clauses in the order they are declared in the
manifest, and the last applicable budget clause is the one that is enforced.
Because the last applicable budget wins, ordering matters:

- Place general baseline budgets before state-specific (`perceptible`, `background`) or form-factor (`android:feature`) overrides.
- Within a given state or form factor, order `android:maxDeviceRamMb` clauses from largest RAM threshold to smallest (for example, unconstrained default first, then `8192`, then `4096`).

Figure 2 shows how the platform evaluates ordered clauses from top to bottom
across device RAM tiers:
![Four ordered budget clauses evaluated top to bottom, resolving to
300 MB on a 12 GB device and 150 MB on a 4 GB device.](https://developer.android.com/static/topic/performance/memory/images/memory-budget-clause-resolution.svg) **Figure 2.** Ordered budget clauses evaluated top to bottom, where the last applicable clause takes effect.

The platform enforces only the last applicable clause for the process's state
and doesn't require `android:maxMb` values to decrease from `foreground` to
`perceptible` to `background`. When clauses appear in order from `foreground` to
`perceptible` to `background` so a later higher-priority clause doesn't shadow a
lower-priority state, each state can declare the budget its own active working
set requires. Build tools can fail the build with an unreachable-budget error
if a later clause completely shadows an earlier one across state, feature, and
`android:maxDeviceRamMb`, unless the later clause requires a higher API level.

### XML attribute reference

All megabyte (MB) attributes use binary units (1 MB = 1,048,576 bytes)
and map to the Linux cgroup `memory.current` charge (which excludes shared
memory from the Zygote).

| Attribute | Format | Default | Description |
|---|---|---|---|
| `android:maxMb` | Integer (\> 0) | **Required** | The baseline resident memory budget limit in MB. |
| `android:state` | Enum | `foreground` | The process state this budget applies to: `foreground`, `perceptible`, or `background`. If omitted, defaults to `foreground` and cascades to `perceptible` and `background` unless overridden by a later clause. |
| `android:additionalMbPerDensity` | Integer (≥ 0) | `0` | Additional megabytes multiplied by the square of the [display density ratio](https://developer.android.com/guide/practices/screens_support.md.txt#density-independence) relative to `mdpi` (1.0x). |
| `android:additionalBytesPerDisplayPixel` | Integer (≥ 0) | `0` | Additional bytes allocated per window pixel (`WindowMetrics.getBounds` width × height), useful for surface buffers and bitmaps. |
| `android:feature` | String | Any | Restricts the clause to devices declaring specific hardware features: `watch`, `automotive`, `leanback`, `pc` (Android 18+), or `xr` (Android 18+). |
| `android:maxDeviceRamMb` | Integer (≥ 0) | `0` (Any) | Restricts the clause to devices whose total system RAM is less than or equal to this value in MB. A value of `0` (or omitting the attribute) applies to any RAM capacity. Supported in Android 18 and higher. |

> [!CAUTION]
> **Caution:** Don't add unsupported `android:` attributes (such as `android:featureFlag`) to `<memory-budget>` elements. The manifest parser discards any `<memory-budget>` clause that contains an unknown `android:` attribute.

## Runtime APIs

Alongside declarative `<memory-budget>` manifest clauses, Android provides
runtime SDK and NDK APIs for the following tasks:

- Validate candidate budgets behind remote configuration before committing them to `AndroidManifest.xml`, as described in [Release budgets in
  stages](https://developer.android.com/topic/performance/memory/app-memory-budgets#staged-rollout).
- Query live cgroup memory usage and effective budgets in-process.
- Tighten a process or package budget dynamically during lightweight tasks.
- Listen for over-budget events to trim caches when the operating system reclaims memory.

### Android SDK API (`MemoryBudgetManager`)

The [`MemoryBudgetManager`](https://developer.android.com/reference/android/app/MemoryBudgetManager.md.txt) system service is available to apps written
in Kotlin and Java starting in Android 17 QPR2 (minor SDK release, API level
37.2, or `Build.VERSION_CODES_FULL.CINNAMON_BUN_2`).

#### Retrieve the service

Before you access `MemoryBudgetManager`, check that the device runs
Android 17 QPR2 or higher by checking [`SDK_INT_FULL`](https://developer.android.com/reference/android/os/Build.VERSION.md.txt#SDK_INT_FULL). If
your app's `minSdk` is lower than 36, check [`SDK_INT`](https://developer.android.com/reference/android/os/Build.VERSION.md.txt#SDK_INT) first so
devices running Android 15 (API level 35) or lower don't throw
`NoSuchFieldError` when reading `SDK_INT_FULL`:


```kotlin
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.BAKLAVA &&
    Build.VERSION.SDK_INT_FULL >= Build.VERSION_CODES_FULL.CINNAMON_BUN_2
) {
    val budgetManager = context.getSystemService(MemoryBudgetManager::class.java)
}
```

<br />

#### Query usage and budgets


```kotlin
// Query current memory charged to this process and the package UID
val processUsageBytes = budgetManager.processCurrentUsageBytes
val packageUsageBytes = budgetManager.packageCurrentUsageBytes

// Query process-scope and package-scope limits (LIMIT_IS_DISABLED if unset)
val processBudgetBytes = budgetManager.processBudgetBytes
val packageBudgetBytes = budgetManager.packageBudgetBytes
```

<br />

#### Dynamically set or clear budgets

Set a tighter budget at run time to constrain memory during lightweight tasks,
or clear it when the task finishes:

```kotlin
// Set a tighter dynamic budget on the current process (for example, 96 MB).
try {
    budgetManager.processBudgetBytes = 96L * 1024L * 1024L
} catch (e: IllegalArgumentException) {
    // Thrown if the budget is <= 0, or on Android 17 QPR2 (API level 37.2)
    // if the budget exceeds a manifest or system memory limit.
    Log.e(TAG, "Requested budget could not be applied", e)
}

// Clear the dynamic process budget to restore the manifest or system limit.
budgetManager.clearProcessBudget()
```

> [!NOTE]
> **Note:** Declaring your app's steady-state budgets in the manifest is the recommended approach, as described in [Release budgets in
> stages](https://developer.android.com/topic/performance/memory/app-memory-budgets#staged-rollout), though runtime budgets also work without a manifest budget. If `<memory-budget>` clauses are declared in `AndroidManifest.xml`, a runtime budget can only tighten memory limits within each state's manifest and system ceilings. In Android 18 (API level 38) and higher, setting a positive runtime budget higher than a state's manifest or system limit clamps to that state's ceiling, and setting a zero or negative budget throws `IllegalArgumentException`. In Android 17 QPR2 (API level 37.2), setting a runtime budget that exceeds an applicable manifest or system limit throws `IllegalArgumentException`, so catch `IllegalArgumentException` or gate calls on Android 18 and higher if your app supports Android 17 QPR2.

Unlike `<memory-budget>` manifest clauses, which specify separate limits for
`foreground`, `perceptible`, and `background` states and scale dynamically with
display attributes, a dynamic budget set through `MemoryBudgetManager` applies a
single fixed runtime ceiling until your code updates or clears it. While a
dynamic budget is active, automatic recalculation for
`android:additionalBytesPerDisplayPixel` and `android:additionalMbPerDensity` is
paused, so apps that override display-scaled manifests at run time must
recompute and update the ceiling when window bounds or display density change.
If you use the runtime API to run field experiments or manage state-specific
limits, update or clear the dynamic budget across lifecycle transitions, such as
through [`ProcessLifecycleOwner`](https://developer.android.com/reference/androidx/lifecycle/ProcessLifecycleOwner.md.txt) or activity lifecycle
callbacks, as shown in the [Adaptive image editor example](https://developer.android.com/topic/performance/memory/app-memory-budgets.md.txt#example-sdk).

#### Performance and idempotency

When working with `MemoryBudgetManager` at run time, keep the following
characteristics in mind:

- **Idempotency** : All budget mutation APIs are idempotent. Calling `clearProcessBudget()` or `clearPackageBudget()` repeatedly or when no dynamic budget is active is a safe no-op. Similarly, setting `setProcessBudgetBytes()` or `setPackageBudgetBytes()` to the same value consecutively doesn't trigger redundant system reconfigurations.
- **Calling frequency**: Setting, updating, or clearing a budget makes a cross-process call to the system service to update the operating system memory controller for the process. While lightweight, it isn't completely free. Call these APIs during discrete lifecycle transitions and task milestones (such as entering or leaving an activity, starting or completing background processing, or handling speech requests), and avoid calling them in tight loops, audio processing threads, or per-frame render routines.
- **Query frequency** : The query properties `processCurrentUsageBytes`, `packageCurrentUsageBytes`, `processBudgetBytes`, and `packageBudgetBytes` read live cgroup limits and usage in-process through local native calls rather than calling the system service. Although these queries are fast, invoke them on demand (such as during task transitions or inside `OnOverBudgetListener` callbacks) rather than polling in tight loops.

#### Listen for over-budget pressure callbacks

Apps can register a listener to be notified when memory usage exceeds the
budget threshold. The listener lets the app perform proactive cleanup, such as
clearing in-memory bitmap caches, when the budget constrains its active working
set while keeping hot caches intact during routine cold-page reclamation.

Match the listener registration to the scope of the budget you declare or set:

- **Package scope** : `<memory-budget>` elements directly under `<application>` and dynamic `setPackageBudgetBytes` calls set the UID-wide package budget. Register with `registerPackageOverBudgetListener` and `unregisterPackageOverBudgetListener` to receive callbacks for them.
- **Process scope** : `<memory-budget>` elements inside `<processes><process>` and dynamic `setProcessBudgetBytes` calls set a single-process budget. Register with `registerProcessOverBudgetListener` and `unregisterProcessOverBudgetListener` to receive callbacks for them.

Registering only a process listener doesn't deliver callbacks when an
`<application>` package budget is exceeded, and registering only a package
listener doesn't deliver callbacks for a tighter `<process>` budget.

If the callback acquires locks, performs I/O, or collects process memory
snapshots, don't register an over-budget listener on `Looper.getMainLooper` or
pass `null`. Passing `null` defaults to `Looper.getMainLooper`, and blocking
the UI thread can cause Application Not Responding (ANR) errors:

```kotlin
// Avoid: Passing null or Looper.getMainLooper() runs repeated callbacks on the
// UI thread. Background threads stalled in memory reclaim might hold locks in
// logging backends, dependency injection containers, or databases, causing UI
// freezes and ANR errors. Avoid capturing full-process /proc memory snapshots
// inside the callback when the process is already over budget.
budgetManager.registerPackageOverBudgetListener(Looper.getMainLooper()) { _ ->
    structuredLogger.logWarning("Over budget")
    telemetryRecorder.captureProcessMemorySnapshot()
}
```

Instead, dispatch over-budget callbacks on the `Looper` of a background
[`HandlerThread`](https://developer.android.com/reference/android/os/HandlerThread.md.txt). In Android 18 (API level 38) and higher,
override `OnOverBudgetListener.onOverBudget(OverBudgetEvent)` to receive an
[`OverBudgetEvent`](https://developer.android.com/reference/android/app/MemoryBudgetManager.OverBudgetEvent.md.txt) payload containing a graduated
pressure classification, current anonymous and file-backed residency, and
window deltas since the previous callback. Because `onOverBudget(long)` is the
interface's abstract method, implement it as a no-op when targeting only
Android 18 and higher, or use it for fallback cleanup on Android 17 QPR2:

```kotlin
val cleanupThread = HandlerThread("MemoryBudgetCleanup").apply { start() }

val listener = object : MemoryBudgetManager.OnOverBudgetListener {
    override fun onOverBudget(event: MemoryBudgetManager.OverBudgetEvent) {
        when (event.pressureLevel) {
            MemoryBudgetManager.PRESSURE_LOW -> {
                // Routine cold-page reclaim; keep hot caches intact
            }
            MemoryBudgetManager.PRESSURE_MODERATE -> {
                // Working set is starting to feel the budget; stop prefetching
                prefetchController.pauseLookahead()
            }
            MemoryBudgetManager.PRESSURE_HIGH -> {
                // Active working set exceeds the budget; trim the dominant pool
                if (event.refaultedAnonBytesDelta >= event.refaultedFileBytesDelta) {
                    imageTileCache.trimToSize(imageTileCache.maxSize() / 2)
                } else {
                    mappedAssetPool.closeIdleMappings()
                }
            }
            MemoryBudgetManager.PRESSURE_CRITICAL -> {
                // Severe working-set thrashing; shed all non-essential memory
                prefetchController.cancelAll()
                imageTileCache.evictAll()
                mappedAssetPool.closeAllNonVisible()
            }
        }
    }

    override fun onOverBudget(budgetBytes: Long) {
        // Fallback invoked only on Android 17 QPR2 (API level 37.2)
    }
}

// Register on a background Looper for an <application> manifest budget or
// setPackageBudgetBytes (use registerProcessOverBudgetListener for <process>
// budgets or setProcessBudgetBytes).
budgetManager.registerPackageOverBudgetListener(cleanupThread.looper, listener)

// Unregister the listener when done (such as in onStop).
budgetManager.unregisterPackageOverBudgetListener(listener)
```

> [!NOTE]
> **Note:** Over-budget callbacks fire only when an active budget matches the registered scope (`registerPackageOverBudgetListener` for `<application>` manifest budgets or `setPackageBudgetBytes`, and `registerProcessOverBudgetListener` for `<process>` manifest budgets or `setProcessBudgetBytes`). When an active foreground service suppresses `TRIM_MEMORY_UI_HIDDEN`, the matching over-budget listener and [`ProcessLifecycleOwner`](https://developer.android.com/reference/androidx/lifecycle/ProcessLifecycleOwner.md.txt) remain the active signals for releasing UI caches. If no matching manifest or runtime budget is active, `OnOverBudgetListener` isn't invoked.

##### Graduated pressure levels

`OverBudgetEvent.getPressureLevel` returns one of four monotonically ordered
severity constants (`PRESSURE_LOW < PRESSURE_MODERATE < PRESSURE_HIGH <
PRESSURE_CRITICAL`) based on reclaim and working-set refault dynamics:

| Pressure level | Meaning | Recommended action |
|---|---|---|
| `PRESSURE_LOW` (`0`) | Usage exceeded the budget and the OS reclaimed cold, unused pages while the active working set fits comfortably within the budget. Common after startup or after transitioning from a foreground budget to a tighter background budget. | Keep active in-memory caches and rendering quality intact. Flushing warm caches during `PRESSURE_LOW` lowers hit rates and creates unnecessary CPU, disk, or network work. |
| `PRESSURE_MODERATE` (`1`) | The budget is starting to constrain the active working set, and some recently reclaimed pages are being faulted back in. | Trim speculative and low-priority memory while keeping caches for the visible UI intact. Pause background prefetching, shrink off-screen lookahead buffers, and release idle object pools. |
| `PRESSURE_HIGH` (`2`) | The active working set exceeds the budget. Needed pages are repeatedly reclaimed and reloaded, increasing CPU and I/O overhead and risking UI jank. | Downsize or evict active in-memory caches (for example, halve decoded bitmap caches, release cached network responses, and unmap idle files). Use the anonymous and file refault deltas to target the memory category driving the pressure. |
| `PRESSURE_CRITICAL` (`3`) | Severe, sustained working-set thrashing. The active working set is substantially larger than the budget, risking visible stalls or hitting the hard system limit. | Immediately release all non-essential memory, cancel background work, and step down to lower-memory operating modes (such as lower-resolution assets or reduced concurrency). |

##### Memory breakdown and window deltas

Each `OverBudgetEvent` exposes both a point-in-time residency snapshot and
lossless deltas accumulated since the previous delivered callback for that
listener (or since listener registration for the first callback), including any
activity that occurred across suppressed debounce intervals:

- **Point-in-time residency** :
  - `getBudgetBytes`: Effective memory budget in bytes (`LIMIT_IS_DISABLED` if no budget is active).
  - `getTotalUsageBytes`: Current memory charged to the package or process in bytes.
  - `getAnonUsageBytes`: Current anonymous memory residency (heap and anonymous native allocations) in bytes.
  - `getFileUsageBytes`: Current file-backed page cache residency (mapped code, DEX, APK, and asset files) in bytes.
- **Telescoping window deltas** :
  - `getDurationMillis`: Elapsed monotonic time in milliseconds covered by the delta fields.
  - `getOverBudgetCountDelta`: Number of over-budget reclaim events recorded during `getDurationMillis`.
  - `getReclaimedBytesDelta`: Bytes reclaimed by the kernel from this scope during `getDurationMillis`.
  - `getRefaultedAnonBytesDelta`: Recently swapped-out anonymous bytes that were faulted back into RAM during `getDurationMillis`. High values indicate heap or native allocation thrashing against zRAM.
  - `getRefaultedFileBytesDelta`: Recently evicted file-backed bytes that were faulted back in from storage during `getDurationMillis`. High values indicate needed code or mapped asset pages are being evicted and immediately re-read.

##### Callback recommendations

Follow these recommendations for over-budget callbacks:

- **Use a background `Looper`** : Pass the `Looper` of a background `HandlerThread` to `registerProcessOverBudgetListener` and `registerPackageOverBudgetListener`. Don't pass `null`, which defaults to `Looper.getMainLooper`, or `Looper.getMainLooper` itself unless your callback updates only lock-free, main-thread UI state. When a process exceeds its budget, operating system memory reclaim can pause background threads that hold locks in logging frameworks, dependency injection containers, or databases. Acquiring locks or performing disk or Binder I/O on the main thread inside `onOverBudget` can then block the UI thread and cause ANR errors.
- **Expect repeated callbacks** : Over-budget callbacks aren't one-shot notifications. When usage exceeds the budget, the operating system reclaims cold pages first, and if pressure continues, the system keeps reclaiming memory and invoking your listener at most once every second. Make your callback idempotent. If your app only needs a single notification or wants a longer cooldown between cleanup passes, call `unregisterProcessOverBudgetListener` (or `unregisterPackageOverBudgetListener`) inside the callback, or guard your cleanup with a cooldown timestamp or [`AtomicBoolean`](https://developer.android.com/reference/java/util/concurrent/atomic/AtomicBoolean.md.txt).
- **Register before tightening a budget** : If current memory usage already exceeds a new budget when you call `setProcessBudgetBytes` or `setPackageBudgetBytes`, an over-budget event is triggered as soon as the new budget is applied. Register your listener before setting the budget so your app doesn't miss that initial over-budget notification.
- **Keep callbacks lock-free and lightweight** : Callbacks must provide immediate relief. Don't acquire contended locks, perform disk or Binder I/O, or capture full-process `/proc` memory snapshots inside `onOverBudget`, because repeated callbacks run when the process is already under memory pressure. Inspect `OverBudgetEvent`, `processCurrentUsageBytes`, or `packageCurrentUsageBytes` instead when checking memory usage.
- **Avoid allocations**: Don't allocate new objects or start new threads inside the callback, because doing so can trigger immediate operating system direct reclaim.
- **Focus on high-yield targets**: Evicting large Bitmaps, render buffers, or closing memory-mapped files is much more effective than releasing many small objects.

### Native NDK API (`<android/memory_budget_manager.h>`)

Native apps can use the C NDK API exposed by `libandroid.so`
(`__INTRODUCED_IN(38)`).

#### CMake configuration

```cmake
find_library(android-lib android)
target_link_libraries(my_native_engine PRIVATE ${android-lib})
```

#### Include header and query usage

```c
#include <android/memory_budget_manager.h>

// Query current memory usage
int64_t process_usage = AMemoryBudgetManager_getProcessCurrentUsageBytes();
int64_t package_usage = AMemoryBudgetManager_getPackageCurrentUsageBytes();

// Query current budget
uint64_t process_budget = 0;
AMemoryBudgetResult result = AMemoryBudgetManager_getProcessBudgetBytes(&process_budget);
if (result == AMEMORY_BUDGET_RESULT_SUCCESS) {
    // Current budget available in process_budget
} else if (result == AMEMORY_BUDGET_RESULT_LIMIT_IS_DISABLED) {
    // No budget is currently active
}
```

#### Dynamically configure native budget

```c
// Set a tighter process budget (for example, 160 MB).
// Positive values that exceed a manifest or system limit clamp to that
// state's ceiling.
AMemoryBudgetResult result =
    AMemoryBudgetManager_setProcessBudgetBytes(160ULL * 1024 * 1024);
if (result != AMEMORY_BUDGET_RESULT_SUCCESS) {
    const char* error_msg = AMemoryBudgetManager_resultToString(result);
    // Handle error (for example, AMEMORY_BUDGET_RESULT_ERROR_INVALID_ARGUMENT).
}

// Clear the dynamic budget to resume manifest or system limits.
AMemoryBudgetManager_clearProcessBudget();
```

> [!NOTE]
> **Note:** Like their SDK counterparts, native budget operations are idempotent and make a cross-process call to the system service. They are designed for discrete lifecycle milestones rather than high-frequency game engine render loops or audio thread callbacks.

#### Monitor memory pressure events

The NDK provides three ways to monitor over-budget events:

1. **Actionable Over-Budget Watcher
   (`AMemoryBudgetWatcher_createWithOverBudgetCallback`)** : Monitors over-budget events on an `ALooper` with automatic debouncing (minimum 1000 ms), delivering an opaque `AMemoryBudgetOverBudgetEvent` handle whose accessors classify pressure severity (`AMemoryBudgetOverBudgetEvent_getPressureLevel`: `AMEMORY_BUDGET_PRESSURE_LOW`, `AMEMORY_BUDGET_PRESSURE_MODERATE`, `AMEMORY_BUDGET_PRESSURE_HIGH`, `AMEMORY_BUDGET_PRESSURE_CRITICAL`) and report current residency (`AMemoryBudgetOverBudgetEvent_getBudgetBytes`, `AMemoryBudgetOverBudgetEvent_getTotalUsageBytes`, `AMemoryBudgetOverBudgetEvent_getAnonUsageBytes`, `AMemoryBudgetOverBudgetEvent_getFileUsageBytes`), telescoping window deltas (`AMemoryBudgetOverBudgetEvent_getOverBudgetCountDelta`, `AMemoryBudgetOverBudgetEvent_getReclaimedBytesDelta`, `AMemoryBudgetOverBudgetEvent_getRefaultedAnonBytesDelta`, `AMemoryBudgetOverBudgetEvent_getRefaultedFileBytesDelta`, `AMemoryBudgetOverBudgetEvent_getDurationMillis`), and cumulative cgroup counters (`AMemoryBudgetOverBudgetEvent_getCumulativeEvents`).
2. **Raw Counter Watcher (`AMemoryBudgetWatcher_create`)** : Monitors raw cumulative `AMemoryBudgetEvent` counters (`low`, `high`, `max`, `oom`, `oom_kill`, `oom_group_kill`) on an `ALooper`.
3. **Low-Level File Descriptor (`AMemoryBudgetManager_getProcessMemoryEventsFd`
   and `AMemoryBudgetManager_getPackageMemoryEventsFd`)** : Returns a native file descriptor that can be integrated directly into a custom `epoll` loop and parsed with `AMemoryBudgetEvent_parseEvents`.

Pass `AMEMORY_BUDGET_MANAGER_EVENT_PACKAGE` to monitor `<application>` manifest
budgets or `AMemoryBudgetManager_setPackageBudgetBytes`, and pass
`AMEMORY_BUDGET_MANAGER_EVENT_PROCESS` to monitor `<process>` manifest budgets
or `AMemoryBudgetManager_setProcessBudgetBytes` (or combine both flags with
bitwise OR).

Because `AMemoryBudgetWatcher_onEventsCallback` and
`AMemoryBudgetWatcher_onOverBudgetCallback` run synchronously on the supplied
`ALooper` thread, bind the watcher to a background worker thread's `ALooper`
rather than the main UI or render thread's `ALooper` unless your callback
updates only lock-free, thread-local state:

```c
void onOverBudgetWithIo(
    int32_t event_mask,
    const AMemoryBudgetOverBudgetEvent* event,
    void* userdata
) {
    log_warning_with_mutex("Over budget");
    capture_proc_memory_snapshot();
}

// Avoid: Binding the watcher to the main UI or render thread's ALooper runs
// callbacks synchronously on that thread. Background threads stalled in memory
// reclaim might hold mutexes in logging backends, allocators, or storage
// layers, causing priority inversion, dropped frames, and ANR errors. Avoid
// blocking I/O or full-process /proc snapshots inside the callback.
AMemoryBudgetWatcher* watcher =
    AMemoryBudgetWatcher_createWithOverBudgetCallback(
        ui_looper,
        AMEMORY_BUDGET_MANAGER_EVENT_PACKAGE,
        1000 /* debounce_millis */,
        &onOverBudgetWithIo,
        NULL /* userdata */
    );
```

Instead, dispatch watcher callbacks on a background worker thread's `ALooper`:

```c
void onOverBudget(
    int32_t event_mask,
    const AMemoryBudgetOverBudgetEvent* event,
    void* userdata
) {
    AMemoryBudgetPressureLevel level =
        AMemoryBudgetOverBudgetEvent_getPressureLevel(event);
    if (level == AMEMORY_BUDGET_PRESSURE_LOW) {
        // Routine cold-page reclaim, keep hot native caches intact
        return;
    }
    if (level == AMEMORY_BUDGET_PRESSURE_MODERATE) {
        pauseBackgroundAssetStreaming();
        return;
    }
    // HIGH or CRITICAL pressure: evict native texture or geometry caches
    purgeNativeTextureCaches(level == AMEMORY_BUDGET_PRESSURE_CRITICAL);
}

// Register watcher on a background worker ALooper for an <application> manifest
// budget or AMemoryBudgetManager_setPackageBudgetBytes (use
// AMEMORY_BUDGET_MANAGER_EVENT_PROCESS for <process> budgets or
// AMemoryBudgetManager_setProcessBudgetBytes).
AMemoryBudgetWatcher* watcher = AMemoryBudgetWatcher_createWithOverBudgetCallback(
    background_looper,
    AMEMORY_BUDGET_MANAGER_EVENT_PACKAGE,
    1000 /* debounce_millis */,
    &onOverBudget,
    NULL /* userdata */
);

// When done:
AMemoryBudgetWatcher_destroy(watcher);
```

Follow these recommendations for native memory pressure callbacks:

- **Use a background `ALooper`** : Bind the watcher to a background worker thread's `ALooper` rather than the main UI or render thread's `ALooper` unless the callback updates only lock-free, thread-local state. When a process exceeds its budget, operating system memory reclaim can pause background threads that hold mutexes in logging backends, allocators, or storage layers. Because `AMemoryBudgetWatcher_onEventsCallback` and `AMemoryBudgetWatcher_onOverBudgetCallback` run synchronously on the `ALooper` thread, acquiring contended mutexes or performing blocking disk or IPC I/O inside the callback on the UI or render thread can block behind stalled background threads and cause priority inversion, dropped frames, and ANR errors.
- **Keep callbacks fast, lock-free, and allocation-free** : Make your callback idempotent, avoid allocations or contended mutexes, and don't capture full-process `/proc` memory snapshots inside repeated callbacks. Read cgroup residency and reclaim or refault deltas from the `AMemoryBudgetOverBudgetEvent` accessors instead, or query usage with `AMemoryBudgetManager_getProcessCurrentUsageBytes` and `AMemoryBudgetManager_getPackageCurrentUsageBytes`.
- **Register before tightening a budget** : Create the watcher before tightening a budget with `AMemoryBudgetManager_setProcessBudgetBytes` or `AMemoryBudgetManager_setPackageBudgetBytes` so your app doesn't miss the initial over-budget event.
- **Expect repeated callbacks** : When the process or package remains over budget and the operating system continues reclaiming memory, the watcher invokes the callback repeatedly at most once per `debounce_millis` interval, clamped to a minimum of 1,000 ms for `AMemoryBudgetWatcher_createWithOverBudgetCallback`. Call `AMemoryBudgetWatcher_destroy`, which is safe to call from inside the callback, if your app needs only a single notification.

### Runtime API examples

The following examples demonstrate how to implement the runtime APIs using the
Android SDK API (written in Kotlin) and the Native NDK API (written in C++).

#### Android SDK example: Adaptive image editor

When a memory-intensive workflow such as a photo editor or video call runs in
its own activity, prefer isolating it in a dedicated process. That lets the
system enforce your smaller everyday `<process>` budget from startup without
runtime mode tracking and terminate the workflow process after it becomes
cached when the user exits, reclaiming its loaded code, runtime metadata, and
any leaked allocations. For more information, see [Isolate memory-intensive
workflows](https://developer.android.com/topic/performance/memory/app-memory-budgets#isolate-memory-intensive-workflows).

When a lightweight mode and a memory-intensive mode share a single process,
remember that `setProcessBudgetBytes` can only tighten limits under your
manifest ceiling and can't raise them. Declare the memory-intensive mode's
ceiling in `AndroidManifest.xml`, call `setProcessBudgetBytes` to enforce the
tighter everyday budget, and call `clearProcessBudget` when entering the
memory-intensive mode. The higher manifest ceiling applies until your code calls
`setProcessBudgetBytes` and is the static `<application>` value returned by
[`PackageManager.getMemoryBudgets`](https://developer.android.com/reference/android/content/pm/PackageManager.md.txt#getMemoryBudgets(android.content.pm.ApplicationInfo)). Your app is also
responsible for tracking mode and lifecycle transitions across back stacks,
picture-in-picture windows, and activity restarts so the tighter budget is
reapplied whenever the memory-intensive mode ends.

This example shows an image editing app (`com.example.imageeditor`) whose
manifest declares a 256 MB ceiling to accommodate its multi-layer canvas:

```xml
<manifest ... >
    <application ... >
        <!-- Manifest ceiling accommodates the heaviest editing workload -->
        <memory-budget android:maxMb="256" />
    </application>
</manifest>
```

When the user is browsing the lightweight thumbnail gallery, the app uses the
Android SDK API in Kotlin to dynamically tighten its process budget to
96 MB. When the user opens the multi-layer editing canvas, the app clears
the dynamic budget to restore the full 256 MB manifest ceiling. It also
registers an `OnOverBudgetListener` on a background
[`HandlerThread`](https://developer.android.com/reference/android/os/HandlerThread.md.txt) `Looper` before applying the gallery
budget to progressively trim or evict cached preview bitmaps based on
`OverBudgetEvent.getPressureLevel` without blocking the UI thread:

```kotlin
package com.example.imageeditor.ui

import android.app.Activity
import android.app.MemoryBudgetManager
import android.graphics.Bitmap
import android.os.Bundle
import android.os.HandlerThread
import android.util.Log
import android.util.LruCache

class ImageEditorActivity : Activity() {

    private lateinit var budgetManager: MemoryBudgetManager
    private lateinit var cleanupThread: HandlerThread

    // Thread-safe in-memory cache for rendered preview tiles (32 MB limit)
    private val previewCache = object : LruCache<String, Bitmap>(32 * 1024 * 1024) {
        override fun sizeOf(key: String, value: Bitmap): Int = value.byteCount
    }

    private val overBudgetListener = object : MemoryBudgetManager.OnOverBudgetListener {
        override fun onOverBudget(event: MemoryBudgetManager.OverBudgetEvent) {
            when (event.pressureLevel) {
                MemoryBudgetManager.PRESSURE_LOW -> {
                    // Cold pages reclaimed without working-set refaults; keep cache warm
                }
                MemoryBudgetManager.PRESSURE_MODERATE -> {
                    previewCache.trimToSize(16 * 1024 * 1024)
                }
                MemoryBudgetManager.PRESSURE_HIGH,
                MemoryBudgetManager.PRESSURE_CRITICAL -> {
                    Log.w(
                        TAG,
                        "High over-budget pressure (level=${event.pressureLevel}, " +
                            "usage=${event.totalUsageBytes / 1048576} MB, " +
                            "budget=${event.budgetBytes / 1048576} MB). Evicting preview cache."
                    )
                    previewCache.evictAll()
                }
            }
        }

        override fun onOverBudget(budgetBytes: Long) {
            // Fallback for Android 17 QPR2 (API level 37.2)
            previewCache.evictAll()
        }
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        budgetManager = getSystemService(MemoryBudgetManager::class.java)
        cleanupThread = HandlerThread("MemoryBudgetCleanup").apply { start() }
    }

    override fun onStart() {
        super.onStart()
        // Register process-scoped listener to match processBudgetBytes below
        // (use registerPackageOverBudgetListener for <application> budgets)
        budgetManager.registerProcessOverBudgetListener(cleanupThread.looper, overBudgetListener)
        // Constrain memory during lightweight gallery browsing
        applyGalleryBudget()
    }

    override fun onStop() {
        super.onStop()
        budgetManager.unregisterProcessOverBudgetListener(overBudgetListener)
        // Clear the activity-scoped gallery budget when leaving the activity.
        budgetManager.clearProcessBudget()
    }

    override fun onDestroy() {
        cleanupThread.quitSafely()
        super.onDestroy()
    }

    /**
     * Called when the user enters the high-resolution editing canvas.
     * Clears the dynamic budget, restoring the full 256 MB manifest ceiling.
     */
    fun enterEditingCanvas() {
        // Clear the tighter dynamic budget to restore the full manifest ceiling (256 MB)
        budgetManager.clearProcessBudget()
        Log.i(TAG, "Restored manifest budget ceiling (256 MB) for editing canvas")
    }

    /**
     * Called when the user exits the editor back to the thumbnail gallery.
     * Re-applies the tighter dynamic budget.
     */
    fun exitToGallery() {
        previewCache.trimToSize(8 * 1024 * 1024)
        applyGalleryBudget()
    }

    private fun applyGalleryBudget() {
        try {
            // Dynamically tighten budget to 96 MB for the lightweight gallery view
            budgetManager.processBudgetBytes = 96L * 1024L * 1024L
            Log.i(TAG, "Tighter dynamic budget applied for gallery: 96 MB")
        } catch (e: IllegalArgumentException) {
            Log.e(TAG, "Could not apply dynamic budget", e)
        }
    }

    companion object {
        private const val TAG = "ImageEditor"
    }
}
```

#### NDK C++ example: Native 3D engine

This example shows a native C++ game engine managing memory budgets based on the
active graphics quality level, assuming the app's manifest declares a
512 MB ceiling to accommodate high-quality graphics
(`android:maxMb="512"`). The engine starts
`AMemoryBudgetWatcher_createWithOverBudgetCallback` on a background worker
thread's `ALooper` before tightening the budget for lower quality presets, and
progressively unloads texture mipmaps when `AMemoryBudgetOverBudgetEvent`
reports elevated working-set pressure:

```c++
#include <android/memory_budget_manager.h>
#include <android/looper.h>
#include <android/log.h>

#define LOG_TAG "Native3DEngineMemory"
#define LOGI(...) __android_log_print(ANDROID_LOG_INFO, LOG_TAG, __VA_ARGS__)
#define LOGW(...) __android_log_print(ANDROID_LOG_WARN, LOG_TAG, __VA_ARGS__)

class MemoryGovernor {
public:
    MemoryGovernor() : mWatcher(nullptr) {}

    ~MemoryGovernor() {
        stopMonitoring();
    }

    // Configures process budget based on user graphics quality settings
    bool setQualityBudget(int qualityLevel) {
        uint64_t targetBytes = 0;
        switch (qualityLevel) {
            case 0: // Low (budget: 128 MB)
                targetBytes = 128ULL * 1024 * 1024;
                break;
            case 1: // Medium (budget: 256 MB)
                targetBytes = 256ULL * 1024 * 1024;
                break;
            case 2: // High (budget: 512 MB)
                targetBytes = 512ULL * 1024 * 1024;
                break;
            default:
                // Clear dynamic override and restore manifest limit
                AMemoryBudgetManager_clearProcessBudget();
                return true;
        }

        AMemoryBudgetResult result = AMemoryBudgetManager_setProcessBudgetBytes(targetBytes);
        if (result != AMEMORY_BUDGET_RESULT_SUCCESS) {
            LOGW("Could not set quality budget: %s", AMemoryBudgetManager_resultToString(result));
            return false;
        }
        return true;
    }

    // Call on a background worker ALooper before tightening the budget with setQualityBudget
    bool startMonitoring(ALooper* backgroundLooper) {
        if (!backgroundLooper) return false;

        // Monitor process over-budget events to match setProcessBudgetBytes
        // (use AMEMORY_BUDGET_MANAGER_EVENT_PACKAGE for <application> budgets)
        mWatcher = AMemoryBudgetWatcher_createWithOverBudgetCallback(
            backgroundLooper,
            AMEMORY_BUDGET_MANAGER_EVENT_PROCESS,
            1000,
            &MemoryGovernor::onOverBudgetEvent,
            this
        );
        return mWatcher != nullptr;
    }

    void stopMonitoring() {
        if (mWatcher) {
            AMemoryBudgetWatcher_destroy(mWatcher);
            mWatcher = nullptr;
        }
    }

    void handleOverBudget(const AMemoryBudgetOverBudgetEvent* event) {
        AMemoryBudgetPressureLevel level =
            AMemoryBudgetOverBudgetEvent_getPressureLevel(event);
        if (level == AMEMORY_BUDGET_PRESSURE_LOW) {
            // Cold pages reclaimed without working-set refaults, keep textures warm
            return;
        }
        LOGW(
            "Over-budget pressure (level=%d, usage=%lld MB, reclaimed=%lld KB, "
            "anon_refault=%lld KB, file_refault=%lld KB). Purging cached texture mipmaps...",
            static_cast<int>(level),
            static_cast<long long>(
                AMemoryBudgetOverBudgetEvent_getTotalUsageBytes(event) / (1024 * 1024)
            ),
            static_cast<long long>(
                AMemoryBudgetOverBudgetEvent_getReclaimedBytesDelta(event) / 1024
            ),
            static_cast<long long>(
                AMemoryBudgetOverBudgetEvent_getRefaultedAnonBytesDelta(event) / 1024
            ),
            static_cast<long long>(
                AMemoryBudgetOverBudgetEvent_getRefaultedFileBytesDelta(event) / 1024
            )
        );
        // Fast, idempotent, high-yield eviction without allocating memory
    }

private:
    static void onOverBudgetEvent(
        int32_t event_mask,
        const AMemoryBudgetOverBudgetEvent* event,
        void* userdata
    ) {
        auto* governor = static_cast<MemoryGovernor*>(userdata);
        governor->handleOverBudget(event);
    }

    AMemoryBudgetWatcher* mWatcher;
};
```

## Calibrate, test, and release budgets

Correctly implementing a memory budget takes three steps:

1. [Calibrate the budget](https://developer.android.com/topic/performance/memory/app-memory-budgets.md.txt#calibrate-budgets) for each process state.
2. [Test it thoroughly](https://developer.android.com/topic/performance/memory/app-memory-budgets.md.txt#test-budgets) before you release it.
3. [Release it in stages](https://developer.android.com/topic/performance/memory/app-memory-budgets.md.txt#staged-rollout): validate it behind remote configuration, graduate it to your manifest, and keep measuring.

### Calibrate your budgets

A good budget sits just above your app's working set for a given state, not at
its unconstrained peak. To find that point, run a realistic user flow, lower
the budget step by step, and watch for the moment your app starts paying for
it.

> [!NOTE]
> **Note:** If you're a device manufacturer or platform engineer calibrating preinstalled apps, see [Calibrate app memory budgets automatically](https://source.android.com/docs/core/perf/app-memory-budgets) to automate working-set sweeps and size `<memory-budget>` declarations across process states and display sizes.

#### Understand working set versus resident memory

Without a budget, your app's resident footprint (`memory.current`) holds two
kinds of memory:

- **The working set**: the Java, Kotlin, and native heap and the hot file-backed pages (DEX code, native libraries, assets, and active database or disk-cache pages) that the active user flow touches repeatedly
- **Cold slack**: bitmap caches from earlier screens, one-time startup buffers, heap slack left over after an allocation burst, and file pages that were read once and never touched again

The `memory.current` metric counts all resident file-backed pages charged to
your app, including unmapped page cache from SQLite queries and file reads that
doesn't appear in page-table metrics such as RSS or PSS, or in `App Summary`
from `dumpsys meminfo`. For more information, see [memcg: the kernel's own
accounting](https://developer.android.com/topic/performance/memory/guide/concepts#memcg).

A budget at your unconstrained peak never reclaims the cold slack. A budget
below your working set makes the kernel swap out heap pages and evict code
pages that your app immediately faults back in. These *working-set refaults*
cost CPU time and battery, and once they land on the UI thread, they cost
frames too.

What you're looking for is the *knee*: the lowest budget where reclaim removes
only cold slack, so refaults, CPU time, and frame times stay where they were
without a budget.

#### Prepare your test environment

Set up a repeatable test that behaves like production:

- Calibrate the same R8-optimized, non-debuggable release build that you ship. Debug builds use more memory, so a budget tuned on a debug build is too high for release.
- Test on a device or emulator running Android 17 QPR2 (API level 37.2) or higher. A `userdebug` build or an emulator image without Google Play is convenient when sampling cgroup files from `adb shell`, because reading an app's cgroup directory from the shell can require `adb root`. An app can read its own process cgroup usage in-process through `MemoryBudgetManager` even on production builds.
- Script a 30 to 60 second user flow with [Jetpack
  Macrobenchmark](https://developer.android.com/topic/performance/benchmarking/macrobenchmark-overview), UI Automator, or `adb shell input`, once for each state that you plan to budget. An idle app tells you nothing about its working set.
  - **`foreground`**: scroll dense lists and media grids, move between your main destinations, open menus and dialogs, and run animations
  - **`perceptible`**: leave the visible window while perceptible work continues (for example, audio playback or a download), let it run for 10 to 15 seconds, and then return to the app
  - **`background`** : trigger a sync, a `WorkManager` job (for example, with `adb shell cmd jobscheduler run -f <package-name> <job-id>`), a started service, or a broadcast receiver while the app has no visible UI

Measure a `background` budget while the background work is actively running,
rather than while the process is idle in a cached state (`IMPORTANCE_CACHED`).
Even though the `background` budget remains in effect while cached, an idle
cached process isn't executing background work and doesn't reflect the working
set of your background jobs or receivers.

#### Measure your baseline

Start with runs that have no budget at all, so you know what normal looks like.
Use a build without `<memory-budget>` declarations, and start each run from a
fresh process (`adb shell am force-stop <package-name>`).

Each app process has its own cgroup v2 memory controller. Look up its path from
the `0::` line of `/proc/<PID>/cgroup` instead of hardcoding the path. Pass each
device command to `adb shell` as a single quoted string so that the device
shell sees the quotes:

```bash
PID=$(adb shell pidof -s <package-name>)
CG=/sys/fs/cgroup$(adb shell "sed -n 's/^0:://p' /proc/$PID/cgroup")
adb shell "cat $CG/memory.current $CG/memory.swap.current"
adb shell \
  "grep -E '^(anon|file|file_mapped|workingset_refault_.*) ' $CG/memory.stat"
```

Reading these files is cheap and doesn't disturb your app, so you can sample
them every second during a run:

- **`memory.current`** : resident memory charged to the process, in bytes. This is the number that `<memory-budget>` limits.
- **`memory.swap.current`**: memory compressed into zRAM swap, in bytes
- **`anon` in `memory.stat`**: resident anonymous memory, such as Java, Kotlin, and native heaps, in bytes.
- **`file` and `file_mapped` in `memory.stat`** : total resident file-backed page cache in `file` and the portion memory-mapped into page tables such as code and mapped assets in `file_mapped`, in bytes. Both counters include mapped shared memory, so subtracting `file_mapped` from `file` shows unmapped page cache from file I/O such as SQLite `read` or `pread` operations, write-ahead logs, and disk caches.
- **`workingset_refault_anon` and `workingset_refault_file` in
  `memory.stat`**: running counts of swapped-out or evicted pages that your app needed again. These counters are your main sign that a budget is too tight.

If you get a permission error when reading an app's cgroup files from `adb
shell`, run `adb root` on a `userdebug` build or an emulator image without
Google Play, and then try again. On production `user` builds where `adb root`
isn't available, query `MemoryBudgetManager.processCurrentUsageBytes` from
inside your app, or use `adb shell dumpsys meminfo <package-name>` for a
coarser view.

In `App Summary`, `Java Heap`, `Native Heap`, and `Stack` are mostly anonymous
memory, and `Code` is file-backed. Software bitmaps count toward `Native Heap`
and your budget, while [hardware bitmaps](https://developer.android.com/topic/performance/memory/guide/bitmaps.md.txt#hardware-bitmaps) and `Graphics`
don't. `App Summary` and `/proc` RSS or PSS telemetry don't match
`memory.current`. Because `App Summary` derives its mapped categories from
`/proc/<PID>/smaps` page-table mappings, it misses unmapped file cache and can
understate `memory.current` for database- or I/O-intensive apps, whereas
`TOTAL PSS` includes shared Zygote pages, `Graphics`, and swapped-out pages
that `memory.current` excludes. Don't run `dumpsys meminfo` in a loop while you
measure frame timing. It forces a garbage collection in your app and walks all
of its memory mappings, which changes what you're trying to measure.

#### Sweep candidate budgets

You can try candidate budgets without rebuilding your app. Use
[`am memory-limiter manual`](https://source.android.com/docs/core/perf/memory-limiter#manual) to set a budget for a
running process, and `none` to remove it:

```bash
adb shell am memory-limiter manual <PID> 120MB
adb shell am memory-limiter manual <PID> none
```

A manual override lasts for the lifetime of that process instance, across
process state changes, so clear it or restart the process before you move on.
It also sets the process's hard limit (`memory.max`) to the same value, so a
candidate budget below your app's working set can get the process killed
instead of just slowing it down. Treat that as a failed budget.

You can also sweep from a benchmark build by reading a candidate value from an
instrumentation argument and setting
[`MemoryBudgetManager.processBudgetBytes`](https://developer.android.com/topic/performance/memory/app-memory-budgets.md.txt#set-clear-budget). A runtime budget
can only tighten a manifest budget, so sweep on a build without
`<memory-budget>` declarations. It also stays in force across process state
changes until you call `clearProcessBudget`.

Start at the highest `memory.current` from your baseline and step down 10 to
15 MB at a time. For each candidate budget:

1. Start a fresh process, drive it into the target state, and apply the budget.
2. Run the user flow once as a warm-up. Applying a budget evicts cold startup pages once, and you want to measure steady state rather than that transition.
3. Reset frame stats, and record the starting refault counters and the
   process CPU time (`utime` and `stime`, in clock ticks):

   ```bash
   adb shell dumpsys gfxinfo <package-name> reset
   adb shell "grep -E '^workingset_refault_(anon|file) ' $CG/memory.stat"
   adb shell "cut -d ' ' -f 14,15 /proc/$PID/stat"
   ```
4. Run the measured pass of your user flow.

5. Record `memory.current`, `anon`, `file`, the refault counters, and CPU time
   again, and collect frame stats. `dumpsys gfxinfo` can print the same stats
   more than once, so take the first match, which covers the whole app:

   ```bash
   adb shell "dumpsys gfxinfo <package-name>" | grep -m 1 'Janky frames:'
   adb shell "dumpsys gfxinfo <package-name>" | grep -m 1 '95th percentile'
   ```

Repeat each candidate at least three times, and interleave candidates rather
than running all repetitions of one candidate back to back. Compare each
result with the spread of your baseline runs, not with a single run.

#### Read the results

As the budget drops, your app goes through three regimes:

- **Above the knee** : `memory.current` follows the budget down by shedding cold `file` pages and idle heap. `anon` stays flat, refaults stay near baseline, and CPU time and frame times don't move. This is where you want to be.
- **Below the knee** : The cold pages are gone, so the kernel starts evicting hot mapped code or unmapped database and disk-cache pages, as well as swapping active heap pages. Because file-backed cache is reclaimed first, `workingset_refault_file` can climb sharply before `anon` drops at all, driving refaults up by hundreds or thousands of pages per run along with CPU time. Frame times might barely move on an otherwise idle test device, but your app now spends CPU time and battery reading pages back from storage or compressing and decompressing its working set.
- **Well below the knee** : Reclaim and swap-in faults land on the UI thread and `RenderThread`, and jank, frame times, and warm resume times all go up.

Compared with your unconstrained baseline, a candidate budget passes if it
meets all of the following, which are a reasonable starting point:

- The process survives the run
- Refault deltas stay close to baseline
- Process CPU time rises by no more than 5%
- Janky frames rise by no more than 1 percentage point
- P95 frame time rises by no more than 3 ms
- Warm resume time (`TotalTime` from `adb shell am start -W`) rises by no more than 15%, for `perceptible` and `background` budgets

The knee is the lowest candidate budget that passes. For example, here's a
foreground sweep for a hypothetical app with a 138 MB unconstrained peak:

| Candidate budget | `memory.current` | `anon` | `file` | Refaults (pages) | P95 frame time | Regime |
|---|---|---|---|---|---|---|
| None | 138 MB | 75 MB | 63 MB | 0 | 10.5 ms | Baseline |
| 125 MB | 121 MB | 74 MB | 47 MB | 10 | 10.5 ms | Above the knee |
| 110 MB | 110 MB | 75 MB | 35 MB | 15 | 10.8 ms | Knee |
| 95 MB | 95 MB | 74 MB | 21 MB | 176 | 11.2 ms | Below the knee |
| 85 MB | 85 MB | 68 MB | 17 MB | 2,050 | 12.8 ms | Below the knee |
| 70 MB | 70 MB | 54 MB | 16 MB | 8,771 | 16.5 ms | Well below the knee |

Figure 3 plots how resident memory and working-set refaults diverge as the
candidate budget drops below the knee:
![Calibration curve from 138 MB to 70 MB showing refaults rising
sharply below the 110 MB knee and the target budget at 125 MB.](https://developer.android.com/static/topic/performance/memory/images/memory-budget-knee.svg) **Figure 3.** Resident memory and working-set refaults across the three calibration regimes.

When a candidate budget fails because `workingset_refault_file` climbs sharply,
subtract `file_mapped` from `file` to measure unmapped page cache. If unmapped
page cache makes up a large share of `memory.current`, reduce avoidable
page-cache churn before raising the budget:

- **Evict one-time file reads** : For streamed archives, copied media, or temporary files that aren't read again, advise the kernel with `posix_fadvise` using `POSIX_FADV_DONTNEED`. For more information, see [Evict file cache pages](https://developer.android.com/topic/performance/memory/guide/page-advice.md.txt#evict-file-cache-pages).
- **Reduce database I/O and cache churn** : Share a single `RoomDatabase` or `SQLiteOpenHelper` instance per database file, fetch only needed rows and columns with `LIMIT` and column projections, and index frequent queries so they don't scan large tables into the page cache. For more information, see [Best practices for SQLite performance](https://developer.android.com/topic/performance/sqlite-performance-best-practices.md.txt).
- **Release idle caches across states**: Clear in-memory UI and image caches when leaving the foreground or switching tasks so retained heap allocations don't crowd active file-backed pages out of the budget.

#### Pick your budget

Set `android:maxMb` 10% to 20% above the knee, so that differences in user
data, locales, and allocation bursts don't push your app below it. In the
preceding example, the knee is at 110 MB, so 125 MB is a good choice.

Then install a release build with the new `<memory-budget>` declarations, run
your user flow again, and check that the pass criteria still hold. To confirm
the active budget at run time, query `MemoryBudgetManager.processBudgetBytes` or
`MemoryBudgetManager.packageBudgetBytes`.

#### Validate non-foreground budgets with a warm return

A tight `perceptible` or `background` budget can look fine while your app is in
that state and then cost you when the user comes back. Test the return trip
too:

1. Run the foreground flow, move the app into the target state, and apply the candidate budget with `am memory-limiter manual`.
2. Let the perceptible or background work run for 10 to 15 seconds.
3. Clear the override (`adb shell am memory-limiter manual <PID> none`), then immediately bring the app back with `adb shell am start -W` and record `TotalTime`. If you set the candidate through `MemoryBudgetManager` instead, call `clearProcessBudget` before the app returns.
4. Run a short foreground interaction and check refaults and frame stats against the pass criteria.

Pick the lowest budget that passes both while the app is in that state and on
the warm return, and add the same 10% to 20% headroom.

#### Calibrate display scaling

If you use `android:additionalBytesPerDisplayPixel`, find the foreground knee on
two displays with different resolutions, such as 1080 × 2400
(≈ 2.59M pixels) and 1440 × 3120 (≈ 4.49M pixels).
Divide the difference between the two knees, in bytes, by the difference in
pixel count to get `android:additionalBytesPerDisplayPixel`. Subtract that
per-pixel amount for the smaller display from its knee to get the
resolution-independent base, and add headroom to get `android:maxMb`.

### Test your budgets

Before you release a new or tighter budget, check the following:

- **Release builds** : Test the build you ship, as described in [Prepare your test environment](https://developer.android.com/topic/performance/memory/app-memory-budgets.md.txt#prepare-calibration).
- **Every budgeted state** : Run your foreground, perceptible, and background flows, and [validate the warm return](https://developer.android.com/topic/performance/memory/app-memory-budgets.md.txt#validate-warm-return) for each non-foreground budget.
- **Low-RAM devices**: Include at least one device from your lowest supported RAM tier.
- **Window sizes** : If you use `android:additionalBytesPerDisplayPixel`, test split-screen and resizable windows as well as full screen, because the scaled budget is computed from the app's window size.
- **Realistic data and aged sessions**: Test with populated on-disk SQLite databases, large accounts, long lists, many media items, and the locales you ship in because both anonymous heaps and unmapped file cache grow with on-disk user data. Run repeated navigation or multi-pass scrolling so long-lived caches populate before you measure. If one flow spikes alone whereas other flows stay flat, check that flow for a memory leak before raising the budget.
- **Large downloads and restores** : Exercise one-time asset downloads, media imports, and backup or restore streams. Buffered file I/O charges unmapped page cache to your budget, so evict read-once streams with `posix_fadvise` and `POSIX_FADV_DONTNEED` before loosening `android:maxMb`. For write-once streams, flush dirty pages to storage with `fdatasync` before calling `posix_fadvise` with `POSIX_FADV_DONTNEED` because `POSIX_FADV_DONTNEED` evicts only clean pages. For more information, see [Evict file cache pages](https://developer.android.com/topic/performance/memory/guide/page-advice.md.txt#evict-file-cache-pages) and [Follow page advice guidelines](https://developer.android.com/topic/performance/memory/guide/page-advice.md.txt#follow-page-advice-guidelines).
- **Work profiles and Private Space**: Test with secondary users, work profiles, and Private Space if your app syncs enterprise or per-profile data because populated profile databases can require a larger working set than a lightly used primary profile.
- **Multi-process apps** : Exercise each process that has its own `<memory-budget>` clause.
- **Regression gates** : Run your existing [Macrobenchmark](https://developer.android.com/topic/performance/benchmarking/macrobenchmark-overview.md.txt) startup and jank tests with and without the budget, and fail the test if the budgeted run regresses beyond the [pass criteria](https://developer.android.com/topic/performance/memory/app-memory-budgets.md.txt#three-regimes).

### Release budgets in stages

A runtime budget set through `MemoryBudgetManager` can only tighten limits
within your declared `<memory-budget>` manifest ceilings. It can't raise a
manifest budget at run time. Don't ship aggressive `<memory-budget>` values in
`AndroidManifest.xml` and plan to relax them from a server flag. Instead,
release new budgets in two phases:

1. **Validate behind remote configuration** : Ship your APK with a single
   generous `<memory-budget>` safety ceiling and no `perceptible` or
   `background` clauses (recommended), or without `<memory-budget>`. Gate
   candidate budgets behind your server-side experiment or remote
   configuration flag, and apply the target state's budget across lifecycle
   transitions, such as through
   [`ProcessLifecycleOwner`](https://developer.android.com/reference/androidx/lifecycle/ProcessLifecycleOwner.md.txt). In Android 18 (API
   level 38) and higher, a positive runtime budget that exceeds a manifest
   ceiling or the system memory limit clamps to that state's ceiling. If your
   app also supports Android 17 QPR2 (API level 37.2), where exceeding a
   manifest or system limit throws `IllegalArgumentException`, catch
   `IllegalArgumentException` and call `clearProcessBudget` or
   `clearPackageBudget` in the `catch` block so a tighter runtime budget from
   a previous state doesn't stay active.

   Compare experiment arms by device RAM tier on the metrics that budgets can
   move: frame timing, ANR rate, startup and warm resume time, CPU time, and
   battery. Measure each candidate against a randomized control arm in the same
   release channel instead of comparing beta or closed-test cohorts against
   production, because early-access cohorts skew toward higher-RAM devices
   and larger user data. Test independent processes in separate experiment
   arms so a regression in a main UI process doesn't block shipping a clean
   budget for a dedicated background process, and update or clear runtime
   limits when process state changes instead of leaving one flat limit
   active everywhere.
2. **Graduate proven budgets to the manifest** : After field data shows that
   the candidate budgets meet your pass criteria across device RAM tiers,
   move your steady-state `foreground`, `perceptible`, and `background`
   budgets into `<memory-budget>` clauses. Release that version in stages
   and watch the same metrics.

Figure 4 summarizes the two-phase rollout flow:
![Two-phase rollout from Phase 1 runtime tightening under a manifest
safety ceiling to Phase 2 static manifest declarations.](https://developer.android.com/static/topic/performance/memory/images/memory-budget-rollout.svg) **Figure 4.** Two-phase rollout from remote validation to static manifest declarations.

During runtime validation, your remote configuration flag is your kill switch.
When you turn the flag off, newly started processes skip setting runtime
budgets, and calling `clearProcessBudget` or `clearPackageBudget` clears any
active runtime budget in a running process. Your app returns to its manifest
safety ceiling, or to no app budget if you declared none, with no app update.
Keep this flag in your own app and server configuration rather than relying on
the device or OS to turn budgets off.

Treat budgets set only at run time as a temporary rollout step. Manifest
budgets ship inside your signed APK and apply from process startup without app
code. You can also inspect them without running your app by calling
[`PackageManager.getMemoryBudgets`](https://developer.android.com/reference/android/content/pm/PackageManager.md.txt#getMemoryBudgets(android.content.pm.ApplicationInfo)), which reads only static
`<application>` declarations. Loosening a manifest budget later requires an app
update, but you can still run experiments that tighten budgets at run time
below the manifest ceiling.

### Monitor and troubleshoot budgets

If you ship static `<memory-budget>` declarations without server-side remote
configuration or fleet-wide cgroup telemetry, adjust your safety margin and use
built-in diagnostics to catch regressions early:

- **Add wider headroom without remote rollback** : The 10% to 20% headroom in [Pick your budget](https://developer.android.com/topic/performance/memory/app-memory-budgets.md.txt#add-headroom-per-state) assumes phased validation with a remote rollback switch. Without server-side rollback or fleet cgroup metrics, start 25% to 40% above your aged, populated lab knee and validate across multi-day internal or beta testing before tightening `perceptible` or `background` clauses.
- **Inspect budget state in test and bug reports** : Monitor Android vitals ANRs and `ApplicationExitInfo` across releases. On Android 18 (API level 38) and higher, review the [Memory budget section](https://developer.android.com/topic/performance/memory/guide/tools-overview.md.txt#memory-budget) of `adb shell dumpsys meminfo --package <package-name>` to verify the active limit, limit source, throttle events, and refaults, and log `PRESSURE_HIGH` or `PRESSURE_CRITICAL` occurrences in `OnOverBudgetListener` during beta testing to spot unexpected field pressure. Don't log routine `PRESSURE_LOW` events. On Android 17 QPR2 (API level 37.2), inspect the [memcg statistics](https://developer.android.com/topic/performance/memory/guide/tools-overview.md.txt#memcg) directly as described in [Quick assessment tools](https://developer.android.com/topic/performance/memory/guide/tools-overview.md.txt).
- **Verify causality with a limit-off baseline** : When triaging jank or an ANR on a test device, pause limiting for your app's UID, reproduce on a fresh process, and then restore normal limiting, as described after this list. If the regression persists without the budget, investigate the app rather than raising `android:maxMb`.
- **Trace reclaim stalls, zRAM pressure, and trim loops** : Capture a 30-second Perfetto trace to separate direct-reclaim stalls, zRAM exhaustion, and `onTrimMemory` or `OnOverBudgetListener` handlers that evict caches only to re-decode them immediately. Check `SwapFree` in `/proc/meminfo` or Perfetto `meminfo` counters, because `SwapFree` near 0 causes reclaim sleeps even when swap refaults look flat. Remember that `WorkManager` and `JobService` tasks run under your `background` budget, and that lowering your budget sharply when leaving `foreground` can trigger synchronous reclaim during UI transitions.

On Android 17 QPR2, `am memory-limiter ignore <UID>` doesn't remove limits
already applied to running processes. To start from a clean, unconstrained
baseline on any release, pause limiting for your app's UID and force-stop the
app:

```bash
adb shell am memory-limiter ignore <UID>
adb shell am force-stop <package-name>
```

Relaunch the app and confirm that no limit is active before reproducing the
baseline. On Android 18 and higher, check that the `Memory Budget` section of
`adb shell dumpsys meminfo --package <package-name>` reports `Limit: none` for
both the process and the package. On Android 17 QPR2, checking or resetting
`memory.high` in the process and parent UID cgroup directories requires
`adb root` on a `userdebug` build or an emulator image without Google Play. On a
rooted device, verify that `memory.high` is `max` and write `max` if a
previously written UID ceiling persists. On an unrooted `user` build running
Android 17 QPR2, run `adb shell am memory-limiter ignore <UID>` after rebooting
the device and before launching your app, or test a build without
`<memory-budget>` declarations.

Restore normal limiting and force-stop the app after the baseline run so
subsequent launches pick up your configured budgets again:

```bash
adb shell am memory-limiter ignore none
adb shell am force-stop <package-name>
```

The following 30-second Perfetto configuration captures frame timelines,
per-process RSS, `/proc/meminfo` counters (including `SwapFree`), and reclaim
events:

```protobuf
buffers {
  size_kb: 65536
  fill_policy: RING_BUFFER
}
duration_ms: 30000

data_sources {
  config {
    name: "linux.process_stats"
    process_stats_config {
      scan_all_processes_on_start: true
      proc_stats_poll_ms: 1000
      record_process_dmabuf_rss: true
    }
  }
}

data_sources {
  config {
    name: "linux.sys_stats"
    sys_stats_config {
      meminfo_period_ms: 1000
      vmstat_period_ms: 1000
      psi_period_ms: 1000
    }
  }
}

data_sources {
  config {
    name: "android.surfaceflinger.frametimeline"
  }
}

data_sources {
  config {
    name: "linux.ftrace"
    ftrace_config {
      ftrace_events: "sched/sched_switch"
      ftrace_events: "sched/sched_wakeup"
      ftrace_events: "sched/sched_blocked_reason"
      ftrace_events: "kmem/rss_stat"
      ftrace_events: "oom/oom_score_adj_update"
      ftrace_events: "vmscan/mm_vmscan_memcg_reclaim_begin"
      ftrace_events: "vmscan/mm_vmscan_memcg_reclaim_end"
      ftrace_events: "vmscan/mm_vmscan_direct_reclaim_begin"
      ftrace_events: "vmscan/mm_vmscan_direct_reclaim_end"
      ftrace_events: "lowmemorykiller/lowmemory_kill"
      symbolize_ksyms: true
      throttle_rss_stat: true
      atrace_categories: "am"
      atrace_categories: "gfx"
      atrace_categories: "view"
      atrace_categories: "wm"
      atrace_apps: "<package-name>"
    }
  }
}
```

> [!NOTE]
> **Note:** Recording the `vmscan/mm_vmscan_memcg_reclaim_begin` and `vmscan/mm_vmscan_memcg_reclaim_end` events requires a `userdebug` or `eng` build. On `user` builds, Perfetto skips those two events and still records the rest of the trace, including `vmscan/mm_vmscan_direct_reclaim_begin`, `vmscan/mm_vmscan_direct_reclaim_end`, and `SwapFree`.