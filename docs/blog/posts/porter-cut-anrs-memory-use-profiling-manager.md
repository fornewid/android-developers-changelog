---
title: https://developer.android.com/blog/posts/porter-cut-anrs-memory-use-profiling-manager
url: https://developer.android.com/blog/posts/porter-cut-anrs-memory-use-profiling-manager
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[Case Studies](https://developer.android.com/blog/categories/case-studies.md.txt)

# How Porter cut user-perceived ANRs by 56% and memory use by 35% with ProfilingManager

7 min read ![](https://developer.android.com/static/blog/assets/ABL_159_Case_Study_Porter_uses_Profiling_Manager_Cover_01_9f0bb59a7b_1WLhDU.webp) 07 Dec 2026 3 Authors [Alice Yuan,](https://developer.android.com/blog/authors/alice-yuan.md.txt) [Todd Burner,](https://developer.android.com/blog/authors/todd-burner.md.txt) [Shaique Khan](https://developer.android.com/blog/authors/shaique-khan.md.txt) Before [ProfilingManager](https://developer.android.com/reference/android/os/ProfilingManager.md.txt), identifying subtle memory leaks caused by third-party frameworks or edge-case lifecycle behaviors often required weeks of manual trial and error. ProfilingManager changes this by letting apps collect heap dumps and system traces from devices in the field, with built-in rate limiting, so developers can debug with real-world data instead of guesswork.

A prime example of this impact is [Porter](https://play.google.com/store/apps/details?id=com.theporter.android.driverapp), one of India's largest digital goods transport agencies serving over a million driver-partners every month across 50+ cities as of November 2026. Android powers 100% of Porter's driver-partner operations and 75% of customer bookings. With the majority of driver-partners relying on low-end devices for long, continuous shifts, maintaining peak memory performance is essential to a reliable driver-partner experience.

We recently spoke with the Porter developer team to learn how integrating ProfilingManager streamlined their diagnostic workflows and helped them reduce ANRs, Out of Memory (OOM) crashes, and 99th percentile memory usage.
![](https://developer.android.com/static/blog/assets/ABL_159_Case_Study_Porter_uses_Profiling_Manager_Quote_01_d0ab2c2520_ZLI7Ky.webp)

For Porter, **improving memory health also improved overall application stability and responsiveness**. By leveraging ProfilingManager, they uncovered and resolved critical performance bottlenecks, leading to significant reductions in ANRs, Out of Memory (OOM) crashes, 99th percentile memory usage, frozen frames, and cold launch times.

|---|---|
| **Metric** | **% Reduction after Optimizations** |
| **P99 Memory Footprint** **(Anon RSS + Swap)** | **-35.5%** |
| **User-Perceived ANR Rate** | **-56.0%** |
| **Overall ANR Rate** | **-28.4%** |
| **Fatal OOM Crashes / Week** | **-71.5%** |
| **Excessive Frozen Frames** | **-37.3%** |
| **Slow Cold Starts** | **-36.0%** |

Source: Porter, Android vitals captured data at the end of June vs beginning of September.
![](https://developer.android.com/static/blog/assets/porter_memory_usage_03c378e257_Z2tv3Xr.webp) Source: Porter, Android vitals memory usage dashboard before and after the optimizations.

## **Why Porter considered ProfilingManager**

### **Motivation for ProfilingManager adoption**

Porter's motivation to adopt ProfilingManager arose from the demands of its driver-partner app, where driver-partners stay online for long, continuous shifts.

Over these extended sessions, gradual memory creep and severe Garbage Collection pressure accumulated into memory-driven ANRs and fatal OutOfMemoryError (OOM) crashes. Standard event logs, crash reports, and performance dashboards yielded no identifiable patterns, making these long-session leaks extremely difficult to reproduce locally or trace to specific release diffs. In one case, diagnosing a single third-party library memory leak took weeks of manual trial-and-error investigation.

After discovering [ProfilingManager](https://goo.gle/profilingmanager-overview) and learning about its capabilities to help developers diagnose hard-to-reproduce issues, Porter was excited to evaluate ProfilingManager's potential for their own workflow.

### **Validating Performance Impact**

When evaluating ProfilingManager, Porter's engineering leadership raised initial concerns regarding potential CPU overhead, battery drain, and excessive cellular data consumption on metered networks. ProfilingManager already provides built-in protections such as system-level rate limiting and platform management of capture overhead.
![](https://developer.android.com/static/blog/assets/ABL_159_Case_Study_Porter_uses_Profiling_Manager_Quote_02_8777736bbf_ZJG86J.webp)

To address these concerns and build team confidence, Porter engineered a multi-layered safeguard pipeline prior to full deployment:

1. **Pre-upload validation:**Every new capture configuration was first deployed in a 'shadow mode' that analyzed file size and capture frequency to validate data volume before deciding to upload the artifacts.
2. **Gzip Compression:**All captured trace and heap artifacts were compressed with gzip directly on the client device prior to upload, achieving a 3.5x to 4x reduction in payload size.
3. **Restricted Upload Constraints:** Artifact uploads were scheduled via [WorkManager](https://developer.android.com/topic/performance/tracing/profiling-manager/upload-worker.md.txt) to execute strictly when the device was connected to an unmetered Wi-Fi network, with optional constraints for charging and idle states.
4. **Server-Configurable Safeguards:**The server configuration implementation included a remote kill switch, minimum storage and battery thresholds, daily capture caps per user cohort, and cooldown periods between captures.
5. **Validate on Background Flows First:**To protect the user experience during initial testing, capture windows were restricted to background execution. Once testing showed no measurable performance impact, they expanded capture to active foreground usage, which also showed no regressions.

## **End-to-end ProfilingManager Implementation**

Porter's client-side telemetry pipeline combines built-in system triggers with customized, app-driven capture mechanisms to achieve maximum diagnostic coverage.
![](https://developer.android.com/static/blog/assets/porter_profiling_pipeline_0f57a25db3_NUfUX.webp) Porter's profiling pipeline: From trigger to alert.

### **System Triggers**

Porter registered the `TRIGGER_TYPE_APP_FULLY_DRAWN` system trigger to sample slow cold starts. Those startup traces revealed that synchronous `WorkManager.initialize()` execution was blocking the main thread during `Application.onCreate()`.

Porter also enabled the ANR system trigger, `TRIGGER_TYPE_ANR`. Because many of their ANRs came from device-level CPU starvation on low-end hardware, they found the most value in complementing system triggers with targeted, app-driven captures.

### **App-Driven Triggers**

**High memory heap dump collection:**

To catch memory leaks before they result in OOMs, Porter implemented an internal JVM memory monitor polling Java heap usage using the APIs `Runtime.totalMemory`, `Runtime.freeMemory`, and `Runtime.maxMemory` every 10--15 seconds. When Java heap usage continuously exceeds a configurable threshold, the application programmatically requests an app-driven heap dump.

Although this monitoring focuses on the managed Java heap, typically limited to 256 MB unless explicitly configured, resolving the memory leaks it caught contributed towards the 220 MB drop in Porter's Android Vitals P99 Memory Usage. Because leaked `Activity`, `MapView`, and `WebView` instances on the Java heap act as roots that pin large native allocations such as Google Maps OpenGL textures, `HardwareRenderer` surfaces, and Chromium memory, freeing those Java wrappers reclaimed both Java heap headroom and hundreds of megabytes retained in native memory.

**UI journey-scoped system traces:**

Porter leveraged [AndroidX Tracing](https://developer.android.com/topic/performance/tracing/in-process-tracing.md.txt#basic-usage) to emit custom slice markers inside the trace, and used the AndroidX Core Profiling APIs `Profiling.requestProfiling` and `SystemTraceRequestBuilder` along with [CancellationSignal](https://developer.android.com/reference/android/os/CancellationSignal.md.txt) to trace specific high CPU load UI journeys.

Traces start at screen attachment and stop at exit anchors such as screen detachment or after a set duration. They leveraged the CancellationSignal associated with the profiling request to stop the trace, which was then delivered to the result callback.

### **Server Configuration Controls**

All collection parameters are driven remotely via server configuration, including daily capture caps per cohort, cooldown periods, and per-flow sampling percentages using stable per-device bucket hashes. Uploaded artifacts land in Google Cloud Storage structured as:
> **// GCS Object Storage Naming Convention**
>
> v1/\<app_version\>/\<artifact_type\>/\[\<flow_id\>/\]\<uuid\>.pftrace.gz

Custom Google Cloud Storage object metadata stores device RAM, battery state, OS version, and diagnostic information---allowing engineers to search and filter traces via simple cloud metadata queries rather than downloading and parsing multi-megabyte traces. To protect user privacy, the custom metadata and captured identifiers contain strictly device and build context without any personally identifiable information (PII). On-device artifacts are deleted immediately upon successful upload, while any failed uploads are subject to a 3-day retention window in app-private storage.

Furthermore, each capture's unique artifact ID is attached as a custom key to Crashlytics events and persisted locally in Jetpack DataStore so it can be joined with [`ApplicationExitInfo`](https://developer.android.com/reference/android/app/ApplicationExitInfo.md.txt) records on the next app launch, enabling direct joins between exit clusters in BigQuery and captured profiles.

## **Bulk Analysis Workflows**

To process incoming profiles efficiently without manual overhead, Porter established automated server-side pipelines for heap dumps and batch workflows for system traces.

### **Automated Daily Heap Analysis**

Porter wrote a daily automated job that pulls the previous day's dumps, then [deobfuscates](https://perfetto.dev/docs/learning-more/symbolization) class and field names using `trace_processor bundle` and the release's R8 mapping files.

The job then creates a digest from the deobfuscated heap dumps and posts it to Slack. The digest highlights top classes by retained MB, shallow MB, total instance count, top suspect objects, and LeakCanary-style retention chains extracted using Perfetto SQL queries. The engineers then analyzed the heap dumps using AI agents powered by the [Perfetto AI skill](https://perfetto.dev/docs/getting-started/using-ai) and manually verified their findings using the [Heap Dump Explorer](https://perfetto.dev/docs/visualization/heap-dump-explorer) in the Perfetto UI.

### **Batch System Trace Processing**

For system traces, Porter utilized [Batch Trace Processor](https://developer.android.com/topic/performance/tracing/profiling-manager/bulk-trace-analysis.md.txt) alongside Python scripts and [Pandas](https://pandas.pydata.org/) to process hundreds of traces simultaneously. By graphing jank percentages against device hardware tiers, they isolated a single WebView flow exhibiting over 80% janky frames.

## **Critical Memory Leaks \& Performance Issues Discovered**

### **Issue 1: Uncancelled location request retained 25 MainActivity instances**

Porter used manual heap dump analysis which revealed that 25 instances of MainActivity were alive simultaneously.

Here's an example of what the heap dump flamegraph looks like in the Perfetto UI. We can see a large chunk of the dominator tree is taken up by the `CancellableContinuationImpl`.
![](https://developer.android.com/static/blog/assets/perfetto_heap_graph_1_ea421de2fe_40sHC.webp) Example heap dump showing significant dominator size taken up by the CancellableContinuationImpl.

An agent is also able to identify this bottleneck when using the [Perfetto AI skill](https://perfetto.dev/docs/getting-started/using-ai) to conduct the analysis. Below is an example snippet of generated analysis, which was verified by Porter engineers:
> Because these GMS Location `Tasks` never execute or complete, the suspended Kotlin Coroutines awaiting them never resume or release their captured references.
>
> This starved callback chain---combined with strong `MainActivity` references held by DI containers and helper classes---prevents garbage collection of **25 destroyed** `MainActivity`**instances**.

Leveraging this data, Porter identified that a one-shot location request wrapped within `suspendCancellableCoroutine` relied on a non-cancelable CancellationToken implementation. Additionally, it failed to bridge coroutine cancellation with the underlying GMS Task. As a result, when coroutines were cancelled or hit a timeout, the GMS Task remained active and retained its callback listener, which in turn kept the MainActivity instance pinned in memory.

```kotlin
// Fix for GMS Location Client Memory Leak


// BEFORE: Custom token that never requests cancellation, leaking Task listener
suspendCancellableCoroutine { continuation ->
    val cancellationToken = object : CancellationToken() {
        override fun onCanceledRequested(l: OnTokenCanceledListener) = this
        override fun isCancellationRequested() = false
    }
    fusedLocationProviderClient.getCurrentLocation(Priority.PRIORITY_HIGH_ACCURACY, cancellationToken)
}

// AFTER: A valid CancellationTokenSource, properly cancelled when coroutine dies
suspendCancellableCoroutine<Location?> { continuation ->
    val tokenSource = CancellationTokenSource()
    continuation.invokeOnCancellation { tokenSource.cancel() }
    fusedLocationProviderClient
        .getCurrentLocation(Priority.PRIORITY_HIGH_ACCURACY, tokenSource.token)
        .addOnSuccessListener { location ->
            if (continuation.isActive) continuation.resume(location)
        }
        .addOnFailureListener { error ->
            if (continuation.isActive) continuation.resumeWithException(error)
        }
}
```

### **Issue 2: Third-Party SDK re-enqueue loop exhausts the Java heap**

Porter engineers identified a third-party SDK worker that occasionally failed to initialize on startup using the collected heap dumps. Its fallback logic re-enqueued the worker using WorkManager's `ExistingWorkPolicy.REPLACE` with a 0-second delay in an infinite loop. Over 10--12 hours, in some scenarios this generated millions of internal WorkManager objects, eventually causing fatal OOM crashes. The fix corrected initialization checks and explicitly cancelled failing workers.

Bulk heap analysis revealed that some heap dumps contained over 625,000 objects created by two WorkManager workers, consuming nearly 65% of the Java heap.
![](https://developer.android.com/static/blog/assets/perfetto_heap_graph_2_b8d00020ba_Z1Sro1x.webp) Heap dump showing large dominated object size for 2 WorkManager workers, consuming nearly 65% of the entire Java heap.

### **Issue 3: Unoptimized 4.5 MB Looping GIF Asset in WebView**

Using the[Batch Trace Processor](https://developer.android.com/topic/performance/tracing/profiling-manager/bulk-trace-analysis.md.txt) to run bulk trace analysis across their fleet, Porter identified a high-traffic campaign flow generating a median of \~80% janky frames. When investigating a severe \~850 ms `Choreographer#doFrame` stall on the UI thread, tracing Binder transactions showed that the UI thread was sleeping in a synchronous cross-process call to the `webview_service` while the underlying WebView GPU thread was blocked.

They traced the root cause back to an unoptimized, continuously looping 4.5 MB GIF asset displayed inside the WebView, which completely saturated CPU rendering on low-tier hardware. Replacing the looping GIF with optimized web graphics successfully reduced the jank across the entire flow.

## **Key Lessons**

For engineering teams considering adopting Android's ProfilingManager API, Porter shares four foundational lessons:

### **Know Your Target Problem Before Instrumenting**

Do not enable broad, indiscriminate profiling across your entire app hoping the data will reveal insights. Platform captures are rate-limited and hardware-constrained. Analyze existing Android vitals or crash trends first to establish clear hypotheses of critical user journeys that contribute towards high memory usage, then target artifact captures specifically at high-risk flows or Java heap usage triggers.

### **Leverage App-Driven Telemetry**

Complement system triggers with app-driven capture. Custom monitoring lets you target the flows that matter most to your app, which reduces noise and unnecessary uploads.

### **Embed Context into Object Metadata**

Storing device hardware specs, OS versions, and flow IDs in the cloud object metadata allows engineering teams to slice and query issue distribution across thousands of profiles instantly without downloading large artifacts.

### **Deploy Artifact Upload Safeguards**

Protect end-user experience by implementing server-side upload configuration, gzip compression, and uploading only on unmetered network, and charging constraints from day one.

## **Conclusion**

With ProfilingManager, Porter moved from weeks of trial and error to data-driven fixes, cutting user-perceived ANRs by 56%, OOM crashes by 72%, and P99 memory footprint by 35%.

To begin integrating ProfilingManager into your workflow, explore [the ProfilingManager documentation](https://developer.android.com/topic/performance/tracing/profiling-manager/overview.md.txt).

Prefer not to build your own pipeline? Several performance monitoring SDKs now support ProfilingManager, including[Datadog](https://www.datadoghq.com/dg/real-user-monitoring/android-profiling), [Firebase Crashlytics](https://firebase.google.com/docs/crashlytics/debug-oom-and-memory-limiter-errors#android-heap-dumps), [Measure.sh](https://measure.sh/docs/performance-tracing/profiling) and [Sentry](https://docs.sentry.io/platforms/android/profiling/).

*** ** * ** ***

*Disclaimer: Performance results and metrics are based on internal benchmarks conducted by Porter. Actual results may vary depending on device hardware, app architecture, profiling settings, and operating conditions. *  

*Datadog, Measure.sh, and Sentry are trademarks of their respective owners.*
- [#Performance](https://developer.android.com/blog/topics/performance.md.txt)
- [#Memory](https://developer.android.com/blog/topics/memory.md.txt)
Written by:

-

  ## [Alice Yuan](https://developer.android.com/blog/authors/alice-yuan.md.txt)

  ###### Developer Relations Engineer

  [read_more
  View profile](https://developer.android.com/blog/authors/alice-yuan) ![View Alice Yuan's profile](https://developer.android.com/static/blog/assets/Alice_Yuan_552a4dd4ee_Z1cHgMW.webp) ![View Alice Yuan's profile](https://developer.android.com/static/blog/assets/Alice_Yuan_552a4dd4ee_Z1cHgMW.webp)
-

  ## [Todd Burner](https://developer.android.com/blog/authors/todd-burner.md.txt)

  ###### Senior Developer Relations Engineer

  [read_more
  View profile](https://developer.android.com/blog/authors/todd-burner) ![View Todd Burner's profile](https://developer.android.com/static/blog/assets/unnamed_33_b9a3b4bb69_Z2jRgu1.webp) ![View Todd Burner's profile](https://developer.android.com/static/blog/assets/unnamed_33_b9a3b4bb69_Z2jRgu1.webp)
-

  ## [Shaique Khan](https://developer.android.com/blog/authors/shaique-khan.md.txt)

  ###### Mobile Engineer

  [read_more
  View profile](https://developer.android.com/blog/authors/shaique-khan) ![View Shaique Khan's profile](https://developer.android.com/static/blog/assets/dsc0_d020d7ac4e_Z24Wunu.webp) ![View Shaique Khan's profile](https://developer.android.com/static/blog/assets/dsc0_d020d7ac4e_Z24Wunu.webp)
Continue reading
- ![](https://developer.android.com/static/blog/assets/ANDDM_TITLE_Strapi_b83ae0beee_prXkK.webp) [![View Alice Yuan's profile](https://developer.android.com/static/blog/assets/Alice_Yuan_552a4dd4ee_Z1cHgMW.webp)](https://developer.android.com/blog/authors/alice-yuan.md.txt)[![View Arti Arutiunov's profile](https://developer.android.com/static/blog/assets/arti_a_profile_blog_bbf00f0087_Z1kVIJ2.webp)](https://developer.android.com/blog/authors/arti-arutiunov.md.txt)[![View Nikita Ogorodnikov's profile](https://developer.android.com/static/blog/assets/nickolay_profile_blog_4e456d6b31_1rbt1v.webp)](https://developer.android.com/blog/authors/nikita-ogorodnikov.md.txt) [Case Studies](https://developer.android.com/blog/categories/case-studies.md.txt)

  ## [Datadog delivers millions of in-depth performance insights with ProfilingManager](https://developer.android.com/blog/posts/datadog-delivers-millions-of-in-depth-performance-insights-with-profiling-manager.md.txt)

  [Alice Yuan](https://developer.android.com/blog/authors/alice-yuan.md.txt), [Arti Arutiunov](https://developer.android.com/blog/authors/arti-arutiunov.md.txt), [Nikita Ogorodnikov](https://developer.android.com/blog/authors/nikita-ogorodnikov.md.txt)


  Performance regressions are notoriously hard to reproduce, making regressions a massive bottleneck for mobile developers.
  June 8, 2026 4 min read
  - [#Profiling Manager](https://developer.android.com/blog/topics/profiling-manager.md.txt)
  - [#Android](https://developer.android.com/blog/topics/android.md.txt)
  - [#Performance](https://developer.android.com/blog/topics/performance.md.txt)
  - +1 ↩
- ![](https://developer.android.com/static/blog/assets/1007_ABL_134_How_Smile_ID_Scaled_Identity_Verification_with_Camera_X_Strapi_788bf73f23_1N5Hb5.webp) [![View Donovan McMurray's profile](https://developer.android.com/static/blog/assets/Donovan_Mc_Murray_9413499dd8_1V0INl.webp)](https://developer.android.com/blog/authors/donovan-mcmurray.md.txt) [Case Studies](https://developer.android.com/blog/categories/case-studies.md.txt)

  ## [How SmileID Scaled Identity Verification to 18,000+ Android Device Types with CameraX](https://developer.android.com/blog/posts/smileid-camerax-android-identity-verification.md.txt)

  [Donovan McMurray](https://developer.android.com/blog/authors/donovan-mcmurray.md.txt)


  Identity verification apps for banking and SIM registration require clear, high-resolution face captures to detect spoofing and deepfakes. Capturing frames sharp enough for liveness and anti-spoofing checks, without crashing low-memory devices, is a common challenge for Android camera develope
  November 11, 2026 4 min read
  - [#Camera X](https://developer.android.com/blog/topics/camera-x.md.txt)
- ![](https://developer.android.com/static/blog/assets/ANDDM_Grab_Strapi_2000x1000_STATIC_1_dbb884ce74_22df0m.webp) [![View Ajesh Pai's profile](https://developer.android.com/static/blog/assets/Ajesh_R_Pai_fc75c62777_1XcV4X.webp)](https://developer.android.com/blog/authors/ajesh-pai.md.txt)[![View Nguyen Van Minh's profile](https://developer.android.com/static/blog/assets/IMG_3245_8f08f1277f_ZMBB6P.webp)](https://developer.android.com/blog/authors/nguyen-van-minh.md.txt)[![View Tracy Agyemang's profile](https://developer.android.com/static/blog/assets/Tracy_Agyemang_Headshot_9a0c523435_Z2epjbl.webp)](https://developer.android.com/blog/authors/tracy-agyemang.md.txt) [Case Studies](https://developer.android.com/blog/categories/case-studies.md.txt)

  ## [Grab Reduces ANRs by 32% and improves startup time by 35% with R8 and Profile guided optimization](https://developer.android.com/blog/posts/grab-r8-profile-guided-optimization-anr-startup-time.md.txt)

  [Ajesh Pai](https://developer.android.com/blog/authors/ajesh-pai.md.txt), [Nguyen Van Minh](https://developer.android.com/blog/authors/nguyen-van-minh.md.txt), [Tracy Agyemang](https://developer.android.com/blog/authors/tracy-agyemang.md.txt)


  Grab is Southeast Asia's leading superapp, offering deliveries, mobility, and financial services to millions of users across eight countries through a single app.
  October 19, 2026 5 min read
  - [#Adaptive \& Differentiated](https://developer.android.com/blog/topics/adaptive-and-differentiated.md.txt)
- ![](https://developer.android.com/static/blog/assets/Compose_Carousel_Strapi_3_ca1ff69fce_Z1u412n.webp) [![View Pavlo Stavytskyi's profile](https://developer.android.com/static/blog/assets/pavlo_a4e2ec12e9_v4xs2.webp)](https://developer.android.com/blog/authors/pavlo-stavytskyi.md.txt)[![View Rebecca Franks's profile](https://developer.android.com/static/blog/assets/unnamed_12_b05cc1bf55_Z1XnKqa.webp)](https://developer.android.com/blog/authors/rebecca-franks.md.txt) [Case Studies](https://developer.android.com/blog/categories/case-studies.md.txt)

  ## [How Instagram Direct engineers built AI-native UI architecture with Jetpack Compose and reduced token cost per agent session by 33%](https://developer.android.com/blog/posts/jetpack-compose-ai-native-ui-instagram-direct.md.txt)

  [Pavlo Stavytskyi](https://developer.android.com/blog/authors/pavlo-stavytskyi.md.txt), [Rebecca Franks](https://developer.android.com/blog/authors/rebecca-franks.md.txt)


  The team built an AI-native UI codebase that is 50% smaller than the original implementation, while achieving a 35% reduction in AI agent execution time, 32% fewer engineer-agent exchanges, and a 33% reduction in token cost.
  September 30, 2026 11 min read
  - [#Compose-first](https://developer.android.com/blog/topics/compose-first.md.txt)
  - [#Jetpack Compose](https://developer.android.com/blog/topics/jetpack-compose.md.txt)
Stay in the loop


Get the latest Android development insights delivered to your inbox
weekly.
[mail
Subscribe](https://developer.android.com/subscribe) ![A 3D illustration of the Android mascot, wearing a jetpack that's emitting a large cloud of bubbles](https://developer.android.com/static/blog/assets/rocket-android.CVJQZOf1_1zVtXW.webp)