---
title: https://developer.android.com/google/play/vitals/lmk
url: https://developer.android.com/google/play/vitals/lmk
source: md.txt
---

> Documentation index: https://developer.android.com/google/play/vitals/llms.txt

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