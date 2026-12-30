---
title: https://developer.android.com/blog/posts/time-based-garbage-collection-triggering
url: https://developer.android.com/blog/posts/time-based-garbage-collection-triggering
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[Product News](https://developer.android.com/blog/categories/product-news.md.txt)

# How it works: time-based garbage collection triggering

19 min read ![](https://developer.android.com/static/blog/assets/Timed_Garbage_strapi_83efb00db9_19jIPH.webp) 17 Dec 2026 [![View Richard Uhler's profile](https://developer.android.com/static/blog/assets/Code_Generated_Image_ca4815efd8_1BGS8B.webp)](https://developer.android.com/blog/authors/richard-uhler.md.txt) [Richard Uhler](https://developer.android.com/blog/authors/richard-uhler.md.txt) Staff Software Engineer, Android Platform Performance Android is fundamentally changing the way garbage collection is triggered in apps managed by the Android Runtime (ART). Time-based garbage collection triggering replaces complex target-utilization-based tuning knobs and the limitations that come with them in favor of automatically balancing between garbage collection effort and memory savings. Time-based triggering is planned to be enabled by default on devices running Android 18 and higher, applying uniformly to all apps regardless of target SDK.

Time-based triggering helps address many challenges associated with ART's longstanding utilization-based approach to triggering collections by taking into account how much time has passed since the previous collection.

Time-based triggering was first added to ART in Android 17 as an optional feature for device manufacturers. The planned Android 18 change doesn't affect devices running Android 17 or lower. Pixel devices running Android 17 have it enabled, so app developers can test their app with time-based triggering today on a physical Pixel device running Android 17 (not the Android 17 emulator), or on a device or emulator running Android 18 Beta.

In testing on Pixel devices enrolled in the Android 17 Beta, the initial implementation of time-based garbage collection triggering helped reduce the CPU time the system spent compressing inactive memory to free up RAM across tested RAM sizes. Devices with less RAM also saw fewer low-memory app kills and fewer cold app startups. The most memory-constrained devices saw smoother UI performance in addition to those improvements. Results vary by device, hardware configuration, and app workload. Time-based triggering helps achieve these benefits across the system by increasing the heap size of an app during periods of heavy allocation activity and reducing the heap size when the app is idle or allocating at a lower rate.

## Key takeaways for developers

Before exploring the technical motivations and principles behind time-based garbage collection triggering, here are three practical takeaways for app developers.

#### Reduce allocation churn

Garbage collection activity in an app scales with the number of bytes allocated. Reducing allocation churn is one of the most effective ways app developers can reduce collections in their apps, regardless of the switch to time-based triggering. Take advantage of Perfetto's support for [ART Allocation Profiling](https://perfetto.dev/docs/data-sources/native-heap-profiler#art-allocation-profiling) to identify high-impact opportunities for reducing allocation churn and garbage collection activity in your app.

Time-based triggering changes how the benefits of reduced allocation churn show up. Without time-based triggering, reducing allocation churn leads to fewer collections with no impact on heap utilization or total heap size. With time-based triggering, reducing allocation churn also increases heap utilization and decreases total heap size. Conversely, with time-based triggering, you see lower heap utilization and larger total heap sizes during periods of heavy allocation in your app. This is because time-based triggering uses additional heap space for potentially unreachable objects to reduce the number of collections while the allocation rate is high. The heap size shrinks automatically once the allocation rate drops back down.

#### Avoid calling System.gc() or Runtime.gc() to explicitly trigger collection

[`System.gc()`](https://developer.android.com/reference/java/lang/System.md.txt#gc()) and [`Runtime.gc()`](https://developer.android.com/reference/java/lang/Runtime.md.txt#gc()) are intended primarily for testing and calling either of them indiscriminately is likely to severely degrade performance. This is because explicitly triggered collections are expensive, full, compacting collections, unlike the normal concurrent collections that ART automatically triggers. The introduction of time-based triggering provides additional motivation to avoid explicitly triggering collections. Explicitly triggered collections circumvent the device-wide efficiency improvements that time-based triggering aims to achieve.

#### Don't use Runtime.totalMemory() or Runtime.freeMemory() to predict garbage collection behavior

Under time-based triggering, [`Runtime.totalMemory()`](https://developer.android.com/reference/java/lang/Runtime.md.txt#totalMemory()) refers to the growth limit for the heap rather than the target footprint, though this behavior might change in future updates. It can't be used as a reliable predictor for when the next garbage collection will be triggered because the garbage collection trigger depends in a more complicated way on both bytes allocated and time passed since the previous collection. [`Runtime.freeMemory()`](https://developer.android.com/reference/java/lang/Runtime.md.txt#freeMemory()) is similarly impacted. You can continue to use the difference between `Runtime.totalMemory()` and `Runtime.freeMemory()` as the amount of memory used for currently allocated objects.

The `Heap Size` and `Heap Free` fields for the Dalvik Heap in [`dumpsys meminfo`](https://developer.android.com/tools/dumpsys.md.txt#meminfo) show `Runtime.totalMemory()` and `Runtime.freeMemory()` respectively, so they are similarly impacted by the switch to time-based garbage collection triggering. The `Heap Alloc`* *field shows memory used for allocated objects as it did before. See [Overview of memory management](https://developer.android.com/topic/performance/memory.md.txt) for more appropriate memory metrics to use for understanding and improving total memory use than the Dalvik Heap stats in `dumpsys meminfo`.

That covers the key takeaways for app developers. If you're interested in the details, the rest of this post is a deep dive into the motivations behind time-based triggering and how it works.

## Utilization-based garbage collection triggering

To understand the motivations behind time-based triggering, you first need to look at the internals of ART's longstanding utilization-based strategy and its challenges.

With utilization-based garbage collection triggering, ART tries to limit the total size of unreachable objects on the heap to a fixed fraction of the total size of live objects on the heap, subject to some additional limits. There are seven garbage collection tuning knobs to control this behavior. Here's a summary of those seven tuning knobs, [sample values for a 6 GB phone](https://android.googlesource.com/platform/frameworks/native/+/fad6ef537b/build/phone-xhdpi-6144-dalvik-heap.mk), and pseudocode showing how the knobs are used to determine the *target footprint*, which is how large ART lets the heap grow before triggering the next collection.

- `heapsize` (for example, 512m): Largest heap size allowed for large-heap apps.
- `heapgrowthlimit`* *(for example, 256m): Largest heap size allowed for normal (non-large-heap) apps.
- `heapstartsize`* *(for example, 16m): Target footprint to use when the app first starts.
- `heaptargetutilization`* *(for example, 0.5): Minimum fraction of the total heap size that live objects should make up.
- `heapminfree`* *(for example, 8m): Minimum amount by which the target footprint exceeds the live heap size.
- `heapmaxfree`* *(for example, 32m): Maximum amount by which the target footprint exceeds the live heap size.
- `foreground-heap-growth-multiplier` (for example, 2): Multiplier that increases the target footprint for foreground apps.

When the app starts:

```
growth_limit = heapgrowthlimit
if is_large_heap_app:
  growth_limit = heapsize
target_footprint = heapstartsize
```

When a collection completes:

```
delta = bytes_allocated × (1.0 / heaptargetutilization − 1.0)
delta = min(delta, heapmaxfree)
delta = max(delta, heapminfree)
if foreground:
  delta = delta × (1 + foreground-heap-growth-multiplier)
target_footprint = bytes_allocated + delta
if target_footprint > growth_limit:
  target_footprint = growth_limit
```

To get a better sense for how garbage collection triggering relates to live heap size, here is a [system trace](https://developer.android.com/topic/performance/tracing.md.txt) showing the heap size over time for an app that allocates at a constant high rate with the live heap size increasing to start, then decreasing:
![Perfetto system trace of a foreground demo app over 1 minute 23 seconds showing HeapTaskDaemon collection slices, Heap size (KB) growing toward 256 MB and dropping back down, and Reclaimed (MB) annotated with markers A, B, C, and D illustrating the heapminfree, heaptargetutilization, heapmaxfree, and heapgrowthlimit regimes.](https://developer.android.com/static/blog/assets/01_Foreground_Utilization_fefd6f5b2e_Z1HgexX.webp)

The garbage collector runs collection concurrently on the `HeapTaskDaemon`* *thread. The `HeapTaskDaemon`* *track shows CPU time spent doing collection, the `Heap size (KB)` track shows the heap size, and the `Reclaimed (MB)`* *track shows how much memory was reclaimed by each collection. The pseudocode's `target_footprint` shows up as the heap size when a collection starts to run and `delta` shows up as the bytes reclaimed by the collection.

In this case the app is in the foreground, so the heap growth multiplier applies. The impact of many of the tuning knobs can be seen in this trace:

1. `heapminfree`:* *Very briefly at the start of the trace (A), `Reclaimed (MB)` stays constant at around 24 MB. That comes from `heapminfree`* *of 8 MB × 3 for the foreground heap multiplier. Notice the heavier collection effort during this phase. Without `heapminfree`, collections would end up running even more often. `heapminfree`* *helps to avoid excessive collections for apps with small heaps.
2. `heaptargetutilization`:* *For a short period (B), there is steady growth in `Reclaimed (MB)`. This is when `heaptargetutilization` of 0.5 takes effect.* *`Reclaimed (MB)` is around 2 to 3 times the live heap size. In theory it should be exactly 3 times: (1/0.5 − 1) × 3. And in theory during this phase the target objective for the utilization-based triggering strategy is achieved: constant collection cost per byte allocated.
3. `heapmaxfree`:* *The bulk of the first half of the trace (C) has `Reclaimed (MB)` steady around 96 MB. That comes from `heapmaxfree`* *of 32 MB × 3 for the foreground heap multiplier. The main purpose of `heapmaxfree` is to limit how much space unreachable objects take up on the heap, in this case to 96 MB.
4. `heapgrowthlimit`: In the middle of the trace (D), the 256 MB heap growth limit takes effect. A collection happens any time the heap size reaches that limit and allocations block until the collection finishes. If this had been a large-heap app, it would have grown all the way to 512 MB `heapsize` before being capped. The `heapgrowthlimit` and `heapsize` knobs are particularly useful for limiting potential damage to the system from memory leaks. If an app is unable to keep live heap size under the limit after performing the collection, the app crashes with an `OutOfMemoryError`.

Here's the same scenario, except run in a background process, where `foreground-heap-growth-multiplier` doesn't apply:
![Perfetto system trace of the same demo app running in the background over 1 minute 4 seconds, showing much denser HeapTaskDaemon collection slices, a tighter Heap size (KB) sawtooth, and Reclaimed (MB) remaining flat near the 32 MB heapmaxfree limit after the initial collection.](https://developer.android.com/static/blog/assets/02_Background_Utilization_1ff8e7bfde_GMkIJ.webp)

The app quickly reaches the 32 MB `heapmaxfree` limit and ends up triggering collections every 32 MB allocated.

Notice that at the start of the trace the target footprint is much higher. This is related to using a different triggering mechanism when the app first starts based on `heapstartsize`. In this case the first collection happens at around 192 MB allocated. The "Special-case handling of the first collection" section later in this post explains why this doesn't match the `heapstartsize` setting of 16 MB.

#### Consequences of poor garbage collection tuning

It's important to have reasonable values set for the utilization-based triggering tuning knobs. Otherwise the user experience can be severely impacted on the device.

If garbage collection is too aggressive, collections can overwhelm available CPU resources and slow down the system. The following side-by-side comparison shows what happens to a notification jank test when garbage collection tuning knobs are set reasonably (left) compared to when garbage collection is tuned to be overly aggressive (right). You can see how much slower the scrolling is and how much longer it takes for the test to finish when garbage collection is too aggressive.
Left: well-tuned. Right: excessive garbage collection.

If garbage collection isn't aggressive enough, unreachable objects build up, causing memory pressure that leads to page faults and stalls. The following side-by-side video shows the impacts of overly relaxed garbage collection on a device under memory pressure as the user transitions between apps. The video on the left uses reasonable tuning values. The video on the right tunes garbage collection effort to the bare minimum. The increased memory pressure from running fewer collections causes the apps to take noticeably longer to load.
Left: well-tuned. Right: insufficient garbage collection.

#### The tuning challenge

The garbage collection tuning knobs for utilization-based triggering aren't intuitive for device manufacturers to use. For example:

- Should `heaptargetutilization`* *be set to something like 0.5, 0.75, or 0.9? Which of these values corresponds to increased garbage collection effort and which corresponds to increased memory use? Is going from 0.5 to 0.75 a bigger difference or a smaller difference than going from 0.75 to 0.9?
- `heaptargetutilization`* *doesn't take effect outside of the `heapminfree`, `heapmaxfree`* *range. How big does `heapmaxfree`* *need to be before `heaptargetutilization`* *of 0.5 has any effect?
- The default foreground heap growth multiplier setting of 2 corresponds to a 3 times multiplication. Setting `heapmaxfree`* *to 32 MB in this case results in a `heapmaxfree` of 96 MB rather than 32 MB for foreground apps. Setting `heaptargetutilization`* *to 0.5 in this case results in closer to 30% utilization for foreground apps than 50%.
- If a device manufacturer wants to make garbage collection more aggressive to save memory, should they do it by reducing `heapsize`, reducing `heapgrowthlimit`, reducing `heapstartsize`, reducing `heapminfree`, reducing `heapmaxfree`, increasing `heaptargetutilization`, or some combination of those?
- If `heapminfree`* *of 8 MB and `heapmaxfree`* *of 32 MB are appropriate values for today's devices, are those also appropriate values for 10-year-old devices, or devices 10 years from now? If not, how often should the tuning knob settings be updated?

Documentation on tuning the garbage collector in [`art/runtime/gc_configuration.md`](https://android.googlesource.com/platform/art/+/refs/tags/android-17.0.0_r1/runtime/gc_configuration.md) recognizes the limitations of some of the tuning knobs. The high-level guidance doesn't clearly explain how [the default values](https://android.googlesource.com/platform/frameworks/native/+/fad6ef537b/build/) were chosen. For example:

- `heaptargetutilization`: The documentation explains that it's the primary knob. With the default settings for 2 GB and 6 GB devices, however, `heaptargetutilization` only covers about 10% of the live heap size range before `heapminfree` and `heapmaxfree` dominate the tuning.
- `heapminfree`: The documentation says it would be better to have the garbage collector compute this based on actual data, like the number of threads and the current size of the remaining root set. The default settings for 2 GB and 6 GB devices are 512 KB and 8 MB respectively.
- `heapmaxfree`: The documentation says it's unclear this still has a purpose at all and recommends it be set to something like the maximum heap size. The default setting for 2 GB and 6 GB devices is 8 MB and 32 MB respectively, which is far from the maximum heap size of 512 MB.

One of the challenges in tuning the garbage collector is that it depends on the live heap size of the apps in use. The `heapminfree` knob only impacts apps with small live heap sizes, the `heapmaxfree` knob only impacts apps with larger live heap sizes, and the `heaptargetutilization` knob impacts apps somewhere in between. Different users see different results from the tuning because they're running different apps with different live heap sizes. Different use cases for the same user see different results from tuning for the same reason. Which specific user behavior and use cases should device manufacturers tune the garbage collector for?

Garbage collection tuning is also impacted by the allocation rates of apps. If an app allocates at twice the rate, it performs twice as many collections. If there's a shift in app allocation behavior over time, that can interfere with the garbage collection tuning for a device.

Another challenge in tuning the garbage collector is that garbage collection effort depends on how well optimized the collector implementation is in ART. If a device is tuned for the [Concurrent Copying (CC) collector](https://source.android.com/docs/core/runtime/gc-debug#art_gc_overview), and then ART [releases the optimized Concurrent Mark-Compact (CMC) collector](https://developer.android.com/blog/posts/android-16-qpr-2-is-released.md.txt), the tuning knob settings should be reconsidered. Even bug fixes released as part of Mainline updates can interfere with carefully tuned knobs. For example, [a fix to `concurrent_start_bytes` handling](https://android.googlesource.com/platform/art/+/e9feb3acb53422c82e27dc69c047df21a4957f12) in ART had the side effect of making garbage collection relatively more aggressive. To achieve the best possible tuning, the tuning knobs chosen for devices should be updated to account for those effects.

The Android platform provides default tuning knob settings by device class. For example, [`frameworks/native/build/phone-xhdpi-2048-dalvik-heap.mk`](https://android.googlesource.com/platform/frameworks/native/+/fad6ef537b/build/phone-xhdpi-2048-dalvik-heap.mk) was added in 2012 when 2 GB devices were first released. The 4 GB and 6 GB settings weren't added until 2019, years after 4 GB, 6 GB, and 8 GB devices were available in the market. In the seven years since then, there haven't been updates for 12 GB or 16 GB devices. It's unlikely that the reference settings have kept up with the changes to app behavior, the Android platform implementation, and device capabilities that have taken place in the meantime.

Over time, as apps grow in size and ART's garbage collector is optimized more and more, utilization-based triggering biases toward less aggressive garbage collection. The target footprint derived from the live heap size of apps goes up and the CPU required per collection goes down. This means the same tuning knob settings are less aggressive today than they were 10 years ago. Device manufacturers could choose to tune garbage collection more aggressively to take advantage of these optimizations and improve CPU and RAM usage---which is particularly appealing given the high cost of RAM---but utilization-based triggering requires extra manual effort to do so.

In reality, it's impractical to define a single static set of tuning values that is robust to multiple real-world app workloads. It depends too much on how much memory the device has, how efficient the collector is, how the user is using their device, what apps are running on the device, how much live heap size the apps use, and what the allocation rate of the apps is. Most of these things change more often than the tuning knob settings could feasibly be updated. This limitation of utilization-based garbage collection triggering is a major motivation for the introduction of the new time-based garbage collection triggering strategy.

#### Inconsistent return on investment across processes

In [*Optimal heap limits for reducing browser memory use*](https://dl.acm.org/doi/10.1145/3563323), Marisa Kirisame et al. recognized the suboptimal behavior that can come from setting heap limits independently for multiple heaps at once. The same applies to utilization-based garbage collection triggering when setting heap sizes for multiple apps at once in Android.

The following graphic shows a model of heap size for four different apps running at the same time under utilization-based triggering.
![Line chart of heap usage over 60 seconds for four simulated apps under utilization-based triggering (average unreclaimed memory 58.00 MB, average garbage collection CPU 0.0779 cores). The solid blue line (small heap, high allocation rate) collects frequently with little unreclaimed memory, while the dashed pink line (large heap, low allocation rate) accumulates substantial unreclaimed memory without collecting.](https://developer.android.com/static/blog/assets/05_Suboptimal_Gc_Game_120d17bf56_Z1bzFb.webp)

The four apps being modeled have either small or large steady-state live heap sizes and low or high steady-state allocation rates. The solid blue line shows that the app with a small live heap and high allocation rate spends a lot of time collecting while keeping the unreclaimed memory on the heap quite small. The dashed pink line shows that the app with a large live heap and low allocation rate spends very little time collecting and keeps a large amount of unreclaimed memory on the heap. The return on investment from the garbage collector is very different in those two processes.

Why spend so much effort collecting to keep a tight heap for one process but not the other? This inconsistency in return on investment is inefficient: shifting some of the garbage collection effort from the small, fast-allocating process to the large, slow-allocating process saves memory while doing less work overall.

Here are the same apps running the same allocation pattern, but with garbage collection effort rebalanced across the apps:
![Line chart of the same four simulated apps over 60 seconds with rebalanced collection effort (average unreclaimed memory 50.98 MB, average garbage collection CPU 0.0332 cores). In this model, shifting collection frequency from the solid blue line to the dashed pink line reduces both average unreclaimed memory and collection CPU usage.](https://developer.android.com/static/blog/assets/06_Optimal_Gc_Game_971291a991_QJVCV.webp)

In this scenario, effort shifts away from apps that have a low return on investment for their collections and toward apps with a higher return on investment for their collections. In this hypothetical model, rebalancing reduces the total modeled unreclaimed memory across the four apps by about 12% (from 58.00 to 50.98) while spending less than half as much modeled time collecting garbage (from 0.0779 to 0.0332).

Utilization-based triggering is stuck with this inefficiency because there is no mechanism to take into account the allocation rate of apps. On a platform like Android where multiple garbage-collected processes contend for the same CPU and memory resources, it makes sense to change the garbage collection objective from constant cost per byte allocated to device-wide resource efficiency.

#### Garbage collection in idle apps

If an app has a burst of allocations and then stops allocating just below the target footprint, it can hold on to unreachable objects for a long time. This isn't uncommon behavior for background services that handle an occasional request and then go back to being idle. The garbage collector might not reclaim temporary memory allocated for the previous request until a future request allocates enough to bring the app over the target footprint.

Some apps have tried to work around this by periodically triggering explicit collections. Unfortunately, unlike the normal concurrent collections that ART runs, explicit collections are expensive, full, compacting collections that can severely degrade performance.

#### Special-case handling of the first collection

Utilization-based triggering has a special tuning knob, `heapstartsize`, to specify the target footprint to use for the first collection when an app starts. If you try picking a reasonable value for `heapstartsize`, you'll quickly run into a challenge:

- If you set `heapstartsize`* *too small, a collection is likely to be triggered during app startup, which isn't ideal.
- If you set `heapstartsize` too big, any apps that allocate less than `heapstartsize`* *at startup and then go idle can end up with many unreachable objects stuck on the heap.

In practice, any value you pick for `heapstartsize` is likely smaller than you want for avoiding collection during startup and larger than you want for apps that start and then go idle.

ART has introduced special handling for triggering the initial collection in an app to work around this. The rules are as follows:

- The initial collection is triggered when the heap size reaches 75% of the target footprint to start.
- The target footprint is set to the full growth limit for the first 2 seconds of app startup.
- The target footprint is reduced to 25% of the growth limit for the next 8 seconds.
- The target footprint is reduced to `heapstartsize`* *after that.
- Sometime between 8 and 28 seconds later, a collection is triggered in the app even if it has stopped allocating.

![Stepped line graph of target footprint over time at app startup, starting at growth_limit, dropping to growth_limit / 4 at 2 seconds, and dropping to heapstartsize at 10 seconds.](https://developer.android.com/static/blog/assets/07_Initial_Gc_Case_370065f1d1_Z2sR1Um.webp)

This approach provides both advantages at app startup: enough headroom for apps to allocate without triggering collection when they first start up, while still triggering collection if the app goes idle.

The approach to triggering the initial collection depends much more on time than on target utilization, with clear benefits. In fact, shrinking the target footprint over time is useful beyond the initial collection, which brings us to the time-based approach to garbage collection triggering.

## Time-based garbage collection triggering

The driving principle behind time-based garbage collection triggering is to balance the fraction of CPU time that garbage collection is running with the fraction of device memory that unreachable objects take up. The fraction of CPU time that garbage collection is running depends both on how much CPU time an individual collection takes to complete and how much time has passed since the previous collection.

The more time that has passed since the previous collection, the smaller the fraction of CPU time that garbage collection is running, and the smaller the fraction of device memory that the app is allowed to use for unreachable objects before the next collection is triggered. This corresponds to a decay in the target footprint over time since the last collection. The following illustration compares how the target footprint behaves between the two different garbage collection triggering strategies.
![Graph comparing a flat dashed gray target footprint for utilization-based triggering with a decaying dashed blue target footprint for time-based triggering alongside a solid green heap size line across a collection window.](https://developer.android.com/static/blog/assets/08_Target_Footprint_Comparison_87b1edd9cb_YPlmn.webp)

As a result:

- There are no tuning knobs for time-based triggering aside from `heapsize`* *and `heapgrowthlimit`. It automatically balances the fraction of CPU time that garbage collection is running with the fraction of device memory that unreachable objects take up.
- Bug fixes and other optimizations to garbage collection impact how long collections take to run, which time-based triggering then adjusts for when balancing garbage collection time with memory.
- Tuning values don't need to be adjusted as new devices come out because time-based triggering automatically adapts to changes in CPU performance that result in faster collection times and to changes in total device memory.
- Optimizations that improve collection performance in ART or reduce allocation churn in apps result in improvements to both garbage collection CPU effort and memory in a balanced way.
- The balance between garbage collection effort and memory use is consistent across apps, taking advantage of the square-root heap limit rule derived in [*Optimal heap limits for reducing browser memory use*](https://dl.acm.org/doi/10.1145/3563323).
- Apps that allocate in bursts and then go idle eventually trigger a collection when the target footprint has decayed enough to reach the current heap size.
- No special-case handling is required for the first collection to limit excessive garbage collection on app startup.

#### The balancing act

Consider the following graph of heap over time for an app that has a fixed live heap size and is allocating at a steady rate.
![Sawtooth graph of heap size cycling between live and max across four collections under steady allocation, highlighting one shaded blue triangular region of potentially unreachable objects, the collection CPU time fraction X% along the time axis, and the unreachable memory fraction Y% of 8 GB device memory.](https://developer.android.com/static/blog/assets/09_Balancing_Act_c88f708dab_jNHLB.webp)

The fraction of CPU time when garbage collection is running is how long a single collection takes divided by the time between collections. For example, if a collection takes around 200 ms of CPU time and runs every 30 seconds, that corresponds to about 6.7 ms of garbage collection CPU per second, which is *X* = 0.67% of a single CPU's time.

Memory use associated with potentially unreachable objects is the difference between the max and live heap sizes shown in the graph. The fraction of device memory used is that amount divided by the total device memory. For example, if the maximum heap size is 160 MB and the live heap size is 100 MB, then there are 60 MB of potentially unreachable objects. The fraction of total device memory use, say for an 8 GB device, is 60 MB / 8 GB, or *Y* = 0.73% of device memory.

Time-based triggering balances CPU and memory by choosing to collect when the garbage collection CPU per second cost as a fraction of a single CPU equals the potentially unreachable memory cost as a fraction of total device memory. In the preceding example, 0.67% CPU time is slightly less than 0.73% of device memory. Time-based triggering would collect slightly sooner to use a little less memory at a slightly higher CPU cost until they balance out around 0.7% CPU and 0.7% device memory use.

Time-based triggering is implemented in practice by setting a fixed threshold on how large the area over time of potentially unreachable objects can grow before triggering a collection. This triangular region has been highlighted blue in the preceding graph for one of the periods between collections.

The area of the triangle is half the width and the height:

```
threshold = 0.5 × time_since_gc × bytes_allocated_since_gc
```

The conditions for balancing garbage collection CPU and memory are:

```
cpu_cost_of_gc / time_since_gc = bytes_allocated_since_gc / total_device_memory
```

You can solve for the required threshold by rearranging the equations:

```
threshold = 0.5 × cpu_cost_of_gc × total_device_memory
```

The next collection is triggered as soon as the area under the curve (the threshold progress) reaches the calculated threshold.

The shape of the triangle depends on the allocation rate of the app. Plotting multiple triangles whose areas each match the calculated threshold shows the decaying target footprint of time-based garbage collection triggering.
![Graph plotting three equal-area dashed right triangles for different allocation rates after a collection, whose peaks trace the decaying solid blue target footprint curve.](https://developer.android.com/static/blog/assets/10_Target_Footprint_Decay_4fb5773bb2_ZVOA72.webp)

#### Pure time triggering and threshold check tasks

With utilization-based triggering, the target footprint is only breached on allocation, which means the check for when to trigger collection can be part of the allocation path.

Time-based triggering can trigger on allocations, but it can also trigger solely based on the passage of time. To support the scenario of *pure time triggering*, ART uses its existing infrastructure for scheduling heap tasks, scheduling a task to run at the time when collection should be triggered assuming the app stops allocating.

The trouble is, the task needs to be rescheduled to a slightly earlier time any time there's a new allocation. That would be expensive because rescheduling the task involves taking a lock. Fortunately, this overhead can be avoided by scheduling the task sooner than required. As long as there aren't too many allocations before the task runs, it doesn't need to be rescheduled. When the task does run, if it sees there have been no allocations, it can reschedule itself for the exact time collection should trigger based on the passage of time. Otherwise it can schedule itself a little closer to when the next collection should trigger.

This task is called the *threshold check task*. It can be seen in the `HeapTaskDaemon` thread from Perfetto traces with the `dalvik` tag enabled. For example:
![Perfetto trace of system_server over 26.9 seconds highlighting six TimebasedGcThresholdCheck slices on the HeapTaskDaemon thread scheduled at progressively shorter intervals until a collection runs and lowers Heap size (KB).](https://developer.android.com/static/blog/assets/11_Threshold_Tasks_4b407db491_Z2oHPGw.webp)

#### Generational garbage collection

ART has support for generational garbage collection. It can choose to do a full collection, which scans the entire heap, or a young collection, which scans a subset of the heap based on the assumption that anything that survived the previous collection is still reachable when the next collection runs. A young collection can be much faster than a full collection, but it might not reclaim as much memory as a full collection would.

The heuristics for choosing whether the next collection should be a full collection or a young collection depend on the garbage collection triggering strategy. The following high-level approach is used for deciding between a young and a full collection with time-based triggering:

- The next collection after a full collection is a young collection by default.
- Otherwise, the next collection is whatever type of collection is expected to have higher collection throughput.
- ART waits to trigger the next collection until the area associated with the chosen collection type reaches the threshold.

A full collection is expected to reclaim as many bytes as have been allocated since the previous full collection and take longer. A young collection is expected to reclaim as many bytes as have been allocated since the previous collection and take less time. Collection throughput is the ratio of bytes reclaimed to time taken for the collection. Plotting the expected collection throughput as a function of bytes allocated since the previous collection shows that a full collection should be preferred when fewer bytes have been allocated since the previous collection, and a young collection should be preferred when more bytes have been allocated since the previous collection.
![Line graph plotting predicted collection throughput (MB/s) against bytes allocated since the previous collection (MB) for solid blue young collections versus dashed pink full collections, with a vertical dotted intersection line separating the Prefer full region from Prefer young.](https://developer.android.com/static/blog/assets/12_Generational_Collection_Throughput_ace41f3733_1qMSnt.webp)

The following diagram shows the relevant areas for the threshold comparison for deciding when to trigger a young or full collection:
![Sawtooth heap size graph showing the last full collection and last collection, followed by a dashed blue triangle representing young threshold progress nested inside a solid pink trapezoid representing full threshold progress.](https://developer.android.com/static/blog/assets/13_Generational_Threshold_Progress_57d0782ae6_ZuFXLE.webp)

The dashed blue triangle is the relevant area for a young collection. The solid pink trapezoid is the relevant area for a full collection. The area for a full collection is always larger than for a young collection, but that doesn't mean all collections are full collections. At the point where enough bytes have been allocated since the previous collection to prefer a young collection over a full collection, the runtime switches to using the area associated with the young threshold progress instead of the full threshold progress to decide the best time to trigger a collection. This means the runtime might prefer to wait to do a more efficient young collection later than do a less efficient full collection now, even if the threshold progress for the full collection has already surpassed the threshold.

In practice these heuristics tend to trigger young collections as long as they are fast and reclaim most of the unreachable objects on the heap. They switch to full collections if young collections aren't able to keep the heap size down.

#### Collection for native allocations

It's not uncommon for an object on the heap to effectively take ownership of a native allocation such that collection of the object is required to free the associated native allocation. ART has a mechanism described in [`art/runtime/native_gc_triggering.md`](https://android.googlesource.com/platform/art/+/refs/tags/android-17.0.0_r1/runtime/native_gc_triggering.md) for triggering collection in a way that takes into account the memory costs of these object-owned native allocations and ensures they are collected in a timely manner.

The heuristics for triggering a collection for native allocations were based on the utilization-based target footprint calculation and tuning knobs. When time-based garbage collection triggering is enabled, ART uses a new set of heuristics that align the behavior for triggering a collection for native allocations with the approach used for triggering a collection for heap objects under time-based garbage collection triggering.

Under time-based triggering, ART monitors threshold progress separately for managed and native heaps. When ART is notified of a relevant native allocation it decides to trigger a collection if the sum of the threshold progress for both managed and native heaps exceeds the computed threshold for triggering a collection. Native threshold progress is only taken into account when ART is explicitly notified of relevant native allocations. Native threshold progress doesn't count toward triggering a collection in cases where the collection is triggered due to allocation of normal heap objects or pure passage of time.

Aligning the heuristics for triggering a collection for both managed and native allocations this way has another important benefit: generational garbage collection for native allocations. Previously, ART used a full collection when triggering a collection for native allocations. With time-based triggering, ART can choose to run a young collection when appropriate, using the same approach for generational garbage collection described in the previous section. This can help meaningfully reduce overall garbage collection effort without a major tradeoff in memory use for processes that trigger collections often for native allocations.

## Conclusion

Time-based garbage collection triggering helps address the longstanding challenges of the utilization-based triggering approach by taking time into account in the decision of when to trigger the next collection in an app. The switch to time-based triggering simplifies garbage collection tuning for device manufacturers, sets the Android ecosystem on a path toward more consistent garbage collection behavior across devices, and can help keep devices performing consistently over time by reducing reliance on tuning knobs whose values tend to grow stale.

Now that you know how time-based triggering works, consider taking the next steps for your app: use [Perfetto](https://perfetto.dev/docs/data-sources/native-heap-profiler#art-allocation-profiling) to identify and reduce allocation churn, audit your code for explicit calls to `System.gc()` or `Runtime.gc()`, and verify you aren't relying on `Runtime.totalMemory()` or `Runtime.freeMemory()` to predict garbage collection behavior. Together, these steps help your app work with ART rather than against it, supporting efficient CPU and memory use across the device with and without time-based triggering.
- [#Performance](https://developer.android.com/blog/topics/performance.md.txt)
- [#Memory](https://developer.android.com/blog/topics/memory.md.txt)
Written by:

-

  ## [Richard Uhler](https://developer.android.com/blog/authors/richard-uhler.md.txt)

  ###### Staff Software Engineer

  [read_more
  View profile](https://developer.android.com/blog/authors/richard-uhler) ![View Richard Uhler's profile](https://developer.android.com/static/blog/assets/Code_Generated_Image_ca4815efd8_1BGS8B.webp) ![View Richard Uhler's profile](https://developer.android.com/static/blog/assets/Code_Generated_Image_ca4815efd8_1BGS8B.webp)
Continue reading
- ![](https://developer.android.com/static/blog/assets/MM_Differentiated_Experiences_Strapi_bbe8e7618b_Z2f8lth.webp) [![View Ataul Munim's profile](https://developer.android.com/static/blog/assets/Ataul_Munim_cf0796f68c_ZXRdHk.webp)](https://developer.android.com/blog/authors/ataul-munim.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Building Premium Android Experiences at Google I/O '26](https://developer.android.com/blog/posts/building-premium-android-experiences-at-google-i-o-26.md.txt)

  [Ataul Munim](https://developer.android.com/blog/authors/ataul-munim.md.txt)


  At Google I/O '26, we showcased how the latest advancements in the Android ecosystem can help you elevate your app's quality while maximizing development efficiency.
  June 2, 2026 3 min read
  - [#Performance](https://developer.android.com/blog/topics/performance.md.txt)
  - [#Memory](https://developer.android.com/blog/topics/memory.md.txt)
  - [#Widgets](https://developer.android.com/blog/topics/widgets.md.txt)
  - [#R8](https://developer.android.com/blog/topics/r8.md.txt)
  - [#Wear OS](https://developer.android.com/blog/topics/wear-os.md.txt)
  - [#Automotive OS](https://developer.android.com/blog/topics/automotive-os.md.txt)
  - +4 ↩
- ![](https://developer.android.com/static/blog/assets/ABL_116_Preparing_your_app_for_expanded_memory_limits_strapi_0aac62fa12_1o8xIO.webp) [![View Blair Harmon's profile](https://developer.android.com/static/blog/assets/unnamed_16_ca18834db7_27tpBh.webp)](https://developer.android.com/blog/authors/blair-harmon.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Preparing your app for broader memory limits](https://developer.android.com/blog/posts/preparing-your-app-for-broader-memory-limits.md.txt)

  [Blair Harmon](https://developer.android.com/blog/authors/blair-harmon.md.txt)


  A great user experience is central to Android's mission, and delivering on that promise requires keeping devices fast, responsive, and reliable.
  August 19, 2026 2 min read
  - [#App Memory Limits](https://developer.android.com/blog/topics/app-memory-limits.md.txt)
  - [#Android Vitals](https://developer.android.com/blog/topics/android-vitals.md.txt)
  - [#Multi-Process Architecture](https://developer.android.com/blog/topics/multi-process-architecture.md.txt)
  - [#Android 17](https://developer.android.com/blog/topics/android-17.md.txt)
  - [#Performance](https://developer.android.com/blog/topics/performance.md.txt)
  - +3 ↩
- ![](https://developer.android.com/static/blog/assets/Strapi_12_28_26_1_c4a6059682_QHttS.webp) [![View Bram Bonné's profile](https://developer.android.com/static/blog/assets/unnamed_36_9de586e13b_Z2f8V4J.webp)](https://developer.android.com/blog/authors/bram-bonne.md.txt)[![View Sebastian Poreba's profile](https://developer.android.com/static/blog/assets/IMG_20260405_130722_dccd84bda6_Z2drvae.webp)](https://developer.android.com/blog/authors/sebastian-poreba.md.txt)[![View Shuaibo Huang's profile](https://developer.android.com/static/blog/assets/unnamed_38_f089ad0c15_2gy4WN.webp)](https://developer.android.com/blog/authors/shuaibo-huang.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Securing Android's network connections for the quantum era](https://developer.android.com/blog/posts/securing-androids-network-connections-for-the-quantum-era.md.txt)

  [Bram Bonné](https://developer.android.com/blog/authors/bram-bonne.md.txt), [Sebastian Poreba](https://developer.android.com/blog/authors/sebastian-poreba.md.txt), [Shuaibo Huang](https://developer.android.com/blog/authors/shuaibo-huang.md.txt)


  We are upgrading Android's network stack to be quantum-resistant to help protect users against future quantum computing threats.
  December 29, 2026 3 min read
  - [#Android Security](https://developer.android.com/blog/topics/android-security.md.txt)
- ![](https://developer.android.com/static/blog/assets/04_Blog_Strapi_Banner_V6_cb105d2df4_1qAgX9.webp) [![View Sam Bright's profile](https://developer.android.com/static/blog/assets/Sam_Bright_Headshot_2023_ca4877d69c_Gv1hT.webp)](https://developer.android.com/blog/authors/sam-bright.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Notes from Google Play 2026: Broader reach, smarter tools, lasting growth](https://developer.android.com/blog/posts/notes-from-google-play-2026.md.txt)

  [Sam Bright](https://developer.android.com/blog/authors/sam-bright.md.txt)


  Thank you for making 2026 our best year yet. Together, we continued to deliver delightful experiences to over 3 billion users and make Google Play so much more than a store.
  December 16, 2026 7 min read
  - [#Google Play](https://developer.android.com/blog/topics/google-play.md.txt)
Stay in the loop


Get the latest Android development insights delivered to your inbox
weekly.
[mail
Subscribe](https://developer.android.com/subscribe) ![A 3D illustration of the Android mascot, wearing a jetpack that's emitting a large cloud of bubbles](https://developer.android.com/static/blog/assets/rocket-android.CVJQZOf1_1zVtXW.webp)