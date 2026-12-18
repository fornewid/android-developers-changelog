---
title: https://developer.android.com/google/play/vitals/memory-usage
url: https://developer.android.com/google/play/vitals/memory-usage
source: md.txt
---

> Documentation index: https://developer.android.com/google/play/vitals/llms.txt

Memory usage (anonymous RSS + swap) is a metric in Android vitals that reflects
your app's memory usage.

[Anonymous memory](https://developer.android.com/topic/performance/memory-management.md.txt#memory-pages) is memory not backed by a file on storage, such as
heap allocations and mmap-allocated memory. [Resident Set Size](https://developer.android.com/topic/performance/memory-management.md.txt#calculate-memory) (RSS) is the
total number of memory pages (both shared and non-shared) used by a process that
are held in physical RAM. For anonymous memory, the system can write pages to
[swap space (or zRAM on Android)](https://developer.android.com/topic/performance/memory-management.md.txt#types-memory) when memory is under pressure.

Altogether, memory usage (anonymous RSS + swap) is a measure of your app's
total number of memory pages not backed by a file on storage, inclusive of any
memory that's also being preserved by the system in swap. Tracking anonymous
RSS + swap ensures you see your app's true, unevictable memory footprint.

> [!NOTE]
> **Note:** For information on how to diagnose and resolve this issue, see [Memory usage (anonymous RSS + swap)](https://developer.android.com/topic/performance/issues/memory-usage.md.txt#diagnose-excessive).

## Identify high memory usage

### Android vitals

Android vitals shares your app's memory usage broken down by the following
[process states](https://developer.android.com/guide/components/activities/process-lifecycle.md.txt):

- **Foreground**: The app's process is visible. High P99 here often affects user-perceived performance (jank or OOM crashes) and is heavily driven by retaining UI components or activities that are no longer needed.
- **User-perceived services** : The app's process is running in a [perceptible](https://developer.android.com/reference/android/app/ActivityManager.RunningAppProcessInfo.md.txt#IMPORTANCE_PERCEPTIBLE) state. This includes [foreground services](https://developer.android.com/develop/background-work/services/fgs.md.txt), expedited jobs, and [user-initiated data](https://developer.android.com/develop/background-work/background-tasks/uidt.md.txt) transfer jobs. It can also extend to system-bound services or services bound by other apps. Because these services are designed for long-running tasks, holding onto memory due to leaks or failing to release resources can inflate the P99 tail over time.
- **Background**: The app is running a background service or doing other non-perceptible background work (a recently backgrounded app with no active service transitions into the cached state). This is where background processing leaks and unreleased resources can compound. Because this process state is less important than foreground or perceptible processes, try to avoid retaining large amounts of memory in this state.
- **Cached**: The app is in a cached state. This state is highly sensitive to system memory pressure such as LMKs. Because the OS can evict this process state at will, this state is provided only for debug purposes.

To understand how these process states correlate with `onTrimMemory` callbacks,
consult the guidance on [releasing memory in response to events](https://developer.android.com/topic/performance/memory/manage-app-memory.md.txt#release).

Android vitals evaluates memory usage on devices running Android 13 (API level
33) and higher. It breaks down your app's memory usage by device RAM buckets,
Android version, and artifact. By default, the details page of the Android
vitals metric provides a 28-day rolling summary and also offers a 7-day rolling
view. It pairs that summary with a daily percentile timeline showing the 50th
(P50), 75th (P75), 90th (P90), 95th (P95), and 99th (P99) percentiles.

While the summary and RAM-tier breakdown table reflect the selected 28-day or
7-day rolling view, Play Console evaluates your app against
[bad behavior thresholds](https://developer.android.com/google/play/vitals.md.txt#core-vitals) using daily 90th-percentile (P90) values
over a rolling 7-day period. Google Play checks each process-state and RAM-tier
combination that has a threshold independently. For full evaluation details, see
[Memory usage optimization](https://support.google.com/googleplay/android-developer/answer/18852573#Memory) in Google Play Product
Requirements.

> [!NOTE]
> **Note:** The anonymous RSS + swap metric includes a process name breakdown for processes attributed to your app's UID. You might see subprocess names you didn't define directly, such as isolated `WebView` sandboxes or subprocesses declared in embedded SDK manifests. Work with the SDK maintainer or isolate heavy components when addressing high memory usage in those subprocesses.

#### Identify memory leaks using tail skew

To help identify memory leaks, look for a divergence between your typical (P50)
and tail-end (P99) users in Android vitals. While general asset bloat inflates
memory uniformly across all percentiles, memory leaks compound over time,
heavily skewing the tail-end data (P99).

Compare your P90 and P99 metrics against your P50 baseline by process
name. If your P99 to P50 ratio is 3.5 times or higher, it indicates a likely
memory leak during extended sessions. For certain use cases, an elevated ratio
doesn't always indicate a leak, so evaluate the specific workflow to
determine whether the elevated memory usage is expected behavior.
![Three-panel percentile comparison of P50, P90, and P99 anonymous
RSS plus swap across baseline, uniform asset bloat, and a compounding
memory leak where P99 reaches 3.5 times P50 or higher.](https://developer.android.com/static/google/play/vitals/images/vitals-tail-skew.svg) **Figure 1.** Uniform asset bloat shifts all percentiles, whereas compounding memory leaks skew the P99 tail.

## Verify UID state and OOM adjustments

Android manages process priority and memory reclamation based on the
[Processes and app lifecycle](https://developer.android.com/guide/components/activities/process-lifecycle.md.txt) hierarchy, [Service bindings and process
states](https://developer.android.com/topic/performance/memory/guide/service-bindings), and the [`RunningAppProcessInfo`](https://developer.android.com/reference/android/app/ActivityManager.RunningAppProcessInfo.md.txt) API. When diagnosing background
memory usage with `adb` or checking why Android vitals assigns samples to a
state bucket, distinguish between two layers:

- **Process state (`procState`) and `oom_score_adj`** : `procState` is the Activity Manager lifecycle state reported for an individual process by `adb` (`cmd activity` and `dumpsys activity`), such as `2 (TOP)` when an activity is visible, `4 (FOREGROUND_SERVICE)` while running a foreground service, or `15 (LAST_ACTIVITY)` immediately after the user leaves an activity. Android's `OomAdjuster` assigns each process an `oom_score_adj` priority score. The four top-level Android vitals buckets are keyed off per-process `oom_score_adj` (`0` to `199` for **Foreground** , `200` to `249` for **User-perceived
  services** , `250` to `699` and `800` to `899` for **Background** , and `700` to `799` and `900` to `999` for **Cached**) rather than UID state.
- **UID state** : The aggregate process state reported by `adb` for your app's Linux user ID (UID), reflecting the highest-priority (lowest numeric) state among all active processes sharing that UID.

> [!NOTE]
> **Note:** The process state numbers on this page, such as `15` for `LAST_ACTIVITY`, are the values on Android 11 and higher. These are internal values that can differ on Android 10 and lower, so match the state name rather than the number.

### Why `RunningAppProcessInfo` and `oom_score_adj` differ

In your app's runtime code, [`RunningAppProcessInfo.importance`](https://developer.android.com/reference/android/app/ActivityManager.RunningAppProcessInfo.md.txt#importance) collapses
post-foreground and cached states, including what `adb` reports as
`15 (LAST_ACTIVITY)`, into [`IMPORTANCE_CACHED`](https://developer.android.com/reference/android/app/ActivityManager.RunningAppProcessInfo.md.txt#IMPORTANCE_CACHED) (`400`), so it cannot
distinguish `LAST_ACTIVITY` from cached activity states.

Separately, when a user leaves your app, `OomAdjuster` briefly holds the
stopping activity process at `oom_score_adj = 200` (`PERCEPTIBLE_APP_ADJ`) under
the `pause-activity` and `stop-activity` adjustment reasons until `onPause()`
and `onStop()` complete, before raising `oom_score_adj` from `200` to `700`
(`PREVIOUS_APP_ADJ`). Because the top-level buckets are keyed off
`oom_score_adj`, a single-process app sampled during `pause-activity` or
`stop-activity` lands in **User-perceived services** . During `stop-activity`,
this happens even when `adb` already reports `15 (LAST_ACTIVITY)`. Raw
`oom_score_adj = 200` also overlaps between those activity transitions and
active foreground services (which map to
[`IMPORTANCE_FOREGROUND_SERVICE`](https://developer.android.com/reference/android/app/ActivityManager.RunningAppProcessInfo.md.txt#IMPORTANCE_FOREGROUND_SERVICE) (`125`) in `RunningAppProcessInfo`), so
use `adb` to tell them apart.
![Lifecycle timeline when leaving an activity without a foreground
service, showing why adb procState reports LAST_ACTIVITY and
RunningAppProcessInfo reports IMPORTANCE_CACHED while oom_score_adj
temporarily remains at 200 in User-perceived services.](https://developer.android.com/static/google/play/vitals/images/vitals-oom-procstate-divergence.svg) **Figure 2.** Process state, OOM score adjustment, and importance API divergence during activity transitions.

### Inspect live UID state and OOM adjustments with `adb`

In the following commands, replace `<PACKAGE_NAME>` with your app's application
ID (such as `com.example.app`) and `<UID>` with the numeric user ID from step 1:

1. **Find your app's numeric UID**:

   ```bash
   adb shell pm list packages -U <PACKAGE_NAME>
   ```
2. **Query the current UID state** : Pass the numeric `<UID>` returned in the
   previous step (passing `<PACKAGE_NAME>` throws `NumberFormatException`).
   During a normal activity stop transition with no active foreground service,
   this outputs `15 (LAST_ACTIVITY)`:

   ```bash
   adb shell cmd activity get-uid-state <UID>
   ```
3. **Compare raw process state with the public API bucket** : Pair
   `get-uid-state` with `package-importance` to compare `15 (LAST_ACTIVITY)`
   against `RunningAppProcessInfo.importance` (`400` `IMPORTANCE_CACHED`):

   ```bash
   adb shell cmd activity package-importance <PACKAGE_NAME>
   ```
4. **Stream live UID state and `oom_score_adj` changes** : Use the `watch-uids`
   sub-command with `--oom <UID>` to stream UID state transitions alongside
   `# OomAdjuster` updates while backgrounding and resuming your app:

   ```bash
   adb shell cmd activity watch-uids --oom <UID>
   ```
5. **Inspect full `OomAdjuster` state** : Dump the OOM adjustment table to
   confirm whether a `cur=200` entry comes from `pause-activity` or
   `stop-activity` rather than `fg-service`:

   ```bash
   adb shell dumpsys activity oom
   ```

> [!NOTE]
> **Note:** If your app runs a foreground service in a companion process sharing the same UID, `get-uid-state` and `watch-uids` continue reporting `FOREGROUND_SERVICE` while that service runs even after your main UI activity stops. Use `adb shell dumpsys activity oom` to inspect per-process states and verify that your main UI process drops to cached as described in [Service bindings and process states](https://developer.android.com/topic/performance/memory/guide/service-bindings.md.txt#colocated-service-ui).

For remediation steps, see
[Memory usage (anonymous RSS + swap)](https://developer.android.com/topic/performance/issues/memory-usage.md.txt#diagnose-excessive), or see
[Monitor memory usage](https://developer.android.com/games/optimize/memory-monitoring.md.txt) for game engine guidance.