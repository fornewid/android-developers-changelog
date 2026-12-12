---
title: https://developer.android.com/develop/ui/views/notifications/metric-style
url: https://developer.android.com/develop/ui/views/notifications/metric-style
source: md.txt
---

> Documentation index: https://developer.android.com/develop/ui/views/notifications/llms.txt

Android 17 introduces the `MetricStyle` notifications template to support
health and fitness apps, timers, and travel app use cases.
![Timer example using MetricStyle](https://developer.android.com/static/images/ui/notifications/timer.png) **Figure 1:** A `MetricStyle` notification template and Live Update for a clock app

## Capabilities

Metric style notifications have the following capabilities:

- Supports using the [`setContentTitle`](https://developer.android.com/reference/androidx/core/app/NotificationCompat.Builder.md.txt#setContentTitle(java.lang.CharSequence)) method.
- Doesn't show the context text.
- Supports up to 3 [action](https://developer.android.com/reference/android/app/Notification.Action.md.txt) buttons.
- Supports measurement of up to 3 metrics.
  - Each `Notification.Metric` requires a label, value, and an optional unit.
  - Expanded layout appearance varies depending on the number of metrics taken.

![The MetricStyle template in various states](https://developer.android.com/static/images/ui/notifications/metric-style.png) **Figure 2:** Examples of the `MetricStyle` template in various states. From left to right, always-on-display (AOD), promoted as a Live Update, default/expanded, and default/collapsed.

## Behavior

The metric style notification changes behaviors based on its state:

- Metric units are appended to the label in the expanded state.
- The collapsed state's second line shows the metrics contents concatenated into a single line. The second and third metric appear only if they fit completely when concatenated.
- The unit is omitted in the collapsed state.
- Each metric receives equal horizontal space, regardless of its content.

## Define metrics

Each [`Notification.Metric`](https://developer.android.com/reference/android/app/Notification.Metric.md.txt) pairs a
[`Notification.Metric.MetricValue`](https://developer.android.com/reference/android/app/Notification.Metric.MetricValue.md.txt) with a short label (10 characters or
fewer). To be valid, a [`Notification.MetricStyle`](https://developer.android.com/reference/android/app/Notification.MetricStyle.md.txt) must include at least
one `Metric`.

Choose the `MetricValue` subclass that matches your data so the system can
format and localize values automatically:

- Use [`FixedInt`](https://developer.android.com/reference/android/app/Notification.Metric.FixedInt.md.txt) or [`FixedFloat`](https://developer.android.com/reference/android/app/Notification.Metric.FixedFloat.md.txt) for numeric measurements, such as step counts or distance.
- Use [`FixedDate`](https://developer.android.com/reference/android/app/Notification.Metric.FixedDate.md.txt), [`FixedTime`](https://developer.android.com/reference/android/app/Notification.Metric.FixedTime.md.txt), or [`TimeDifference`](https://developer.android.com/reference/android/app/Notification.Metric.TimeDifference.md.txt) for dates, clock times, timers, and stopwatches.
- Use [`FixedText`](https://developer.android.com/reference/android/app/Notification.Metric.FixedText.md.txt) for non-numeric or pre-formatted text values that don't fit a numeric or time type, such as a flight gate (`B14`), an activity status (`Paused`), or a compound value (`120/80`).

### Display text metrics with FixedText

Keep the following behavior in mind when you use `FixedText`:

- Keep both the value and the unit brief, ideally just a few characters for the unit
- The system displays your text as plain text and strips span styling.
- The system doesn't localize `FixedText` values
- The system doesn't reformat `FixedText` values to fit tighter spaces. Prefer typed subclasses such as `FixedInt`, `FixedFloat`, or `TimeDifference` whenever your data is numeric or time-based.

> [!NOTE]
> **Note:** To support devices running Android versions lower than Android 17 (API level 37), use [`NotificationCompat.MetricStyle`](https://developer.android.com/reference/androidx/core/app/NotificationCompat.MetricStyle.md.txt) from `androidx.core:core` 1.19.0 or higher. On lower versions, the notification falls back to the standard notification layout without metrics.

## As a Live Update

When a metric style notification is promoted to a Live Update, keep in mind the
following considerations:

- No need to provide [`Notification.Builder#setContentTitle`](https://developer.android.com/reference/android/app/Notification.Builder.md.txt#setContentTitle(java.lang.CharSequence)) because the metric value is used instead. If no title is provided, the app name is shown.
- If [`Notification.Builder#setSubtext`](https://developer.android.com/reference/androidx/core/app/NotificationCompat.Builder.md.txt#setSubText(java.lang.CharSequence)) is provided, it is shown in the header line, rather than moved to a new line as for other promoted styles.
- Action buttons have the same pill visual treatment.

### Choose a critical metric for status bar chips

When a `MetricStyle` notification is promoted as a Live Update, the system can
display one of its metrics in compact surfaces such as the status bar chip.

By default, the system treats the first metric you add as the
critical metric. To highlight a different metric, call
[`setCriticalMetric`](https://developer.android.com/reference/android/app/Notification.MetricStyle.md.txt#setCriticalMetric(int)) with its 0-based index in the metrics list.

If you don't want any metric to appear in the status bar chip, pass
[`METRIC_INDEX_NONE`](https://developer.android.com/reference/android/app/Notification.MetricStyle.md.txt#METRIC_INDEX_NONE) to `setCriticalMetric`.

For promoted notifications, the system chooses status bar chip text in the
following order of precedence:

1. Text set with [`setShortCriticalText`](https://developer.android.com/reference/android/app/Notification.Builder.md.txt#setShortCriticalText(java.lang.String)). Setting this to an empty string forces an icon-only chip and leaving it `null` falls through to the next option.
2. The `MetricStyle` critical metric, unless `METRIC_INDEX_NONE` is set.
3. The notification's `when` timestamp or chronometer, if enabled.

If you need to inspect a `MetricStyle` instance you can call
[`getCriticalMetric`](https://developer.android.com/reference/android/app/Notification.MetricStyle.md.txt#getCriticalMetric()). This returns the designated `Notification.Metric`
object, or `null` if `METRIC_INDEX_NONE` is set.

## Key points about the code

- The following is a list of relevant classes and reference documentation:
  - [`Notification.MetricStyle`](https://developer.android.com/reference/android/app/Notification.MetricStyle.md.txt)
  - [`Notification.MetricStyle.METRIC_INDEX_NONE`](https://developer.android.com/reference/android/app/Notification.MetricStyle.md.txt#METRIC_INDEX_NONE)
  - [`Notification.MetricStyle.getCriticalMetric()`](https://developer.android.com/reference/android/app/Notification.MetricStyle.md.txt#getCriticalMetric())
  - [`Notification.MetricStyle.setCriticalMetric(int)`](https://developer.android.com/reference/android/app/Notification.MetricStyle.md.txt#setCriticalMetric(int))
  - [`Notification.Metric`](https://developer.android.com/reference/android/app/Notification.Metric.md.txt)
  - [`Notification.Metric.FixedDate`](https://developer.android.com/reference/android/app/Notification.Metric.FixedDate.md.txt)
  - [`Notification.Metric.FixedFloat`](https://developer.android.com/reference/android/app/Notification.Metric.FixedFloat.md.txt)
  - [`Notification.Metric.FixedInt`](https://developer.android.com/reference/android/app/Notification.Metric.FixedInt.md.txt)
  - [`Notification.Metric.FixedText`](https://developer.android.com/reference/android/app/Notification.Metric.FixedText.md.txt)
  - [`Notification.Metric.FixedTime`](https://developer.android.com/reference/android/app/Notification.Metric.FixedTime.md.txt)
  - [`Notification.Metric.MetricValue`](https://developer.android.com/reference/android/app/Notification.Metric.MetricValue.md.txt)
  - [`Notification.Metric.TimeDifference`](https://developer.android.com/reference/android/app/Notification.Metric.TimeDifference.md.txt)

## See also

- [Notification.MetricStyle API reference](https://developer.android.com/reference/android/app/Notification.MetricStyle.md.txt)
- [Notification.Metric API reference](https://developer.android.com/reference/android/app/Notification.Metric.md.txt)
- [Notification.Action API reference](https://developer.android.com/reference/android/app/Notification.Action.md.txt)