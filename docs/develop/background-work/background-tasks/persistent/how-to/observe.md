---
title: https://developer.android.com/develop/background-work/background-tasks/persistent/how-to/observe
url: https://developer.android.com/develop/background-work/background-tasks/persistent/how-to/observe
source: md.txt
---

> Documentation index: https://developer.android.com/develop/background-work/background-tasks/persistent/llms.txt

WorkManager has built-in support for setting and observing intermediate
progress for workers. If the worker was running while the app was in the
foreground, this information can also be shown to the user using APIs which
return a [`Flow`](https://developer.android.com/kotlin/flow.md.txt) of [`WorkInfo`](https://developer.android.com/reference/androidx/work/WorkInfo.md.txt).

[`CoroutineWorker`](https://developer.android.com/reference/kotlin/androidx/work/CoroutineWorker.md.txt) supports the
[`setProgress()`](https://developer.android.com/reference/kotlin/androidx/work/CoroutineWorker.md.txt#setProgress(androidx.work.Data))
API, which allows it to persist intermediate progress. This API allows
developers to set intermediate progress that can be observed by the UI.
Progress is represented by the [`Data`](https://developer.android.com/reference/androidx/work/Data.md.txt) type,
which is a serializable container of properties (similar to [`input` and
`output`](https://developer.android.com/develop/background-work/background-tasks/persistent/getting-started/define-work#input_output),
and subject to the same restrictions).

Progress information can only be observed and updated while the
`CoroutineWorker` is running. Attempts to set progress on a `CoroutineWorker`
after it has completed its execution are ignored.

You can also observe progress
information by using one of the [`getWorkInfoBy...()` or
`getWorkInfoBy...Flow()`](https://developer.android.com/reference/androidx/work/WorkManager#getWorkInfoById(java.util.UUID))
methods. These methods return instances of
[`WorkInfo`](https://developer.android.com/reference/androidx/work/WorkInfo.md.txt), which has a
[`progress`](https://developer.android.com/reference/kotlin/androidx/work/WorkInfo.md.txt#progress()) property
that returns [`Data`](https://developer.android.com/reference/androidx/work/Data.md.txt).

## Update progress

Use the [`CoroutineWorker`](https://developer.android.com/reference/kotlin/androidx/work/CoroutineWorker.md.txt)
object's [`setProgress()`](https://developer.android.com/reference/kotlin/androidx/work/CoroutineWorker.md.txt#setProgress(androidx.work.Data))
extension function to update progress information.

This example shows a `ProgressWorker`. The `Worker` sets its progress to
0 when it starts, and upon completion updates the progress value to 100.


```kotlin
// import android.content.Context
// import androidx.work.CoroutineWorker
// import androidx.work.WorkerParameters
// import kotlinx.coroutines.delay

class ProgressWorker(context: Context, parameters: WorkerParameters) :
    CoroutineWorker(context, parameters) {

    companion object {
        const val Progress = "Progress"
        private const val delayDuration = 1L
    }

    override suspend fun doWork(): Result {
        val firstUpdate = workDataOf(Progress to 0)
        val lastUpdate = workDataOf(Progress to 100)
        setProgress(firstUpdate)
        delay(delayDuration)
        setProgress(lastUpdate)
        return Result.success()
    }
}
```

<br />

## Observe progress

To observe progress information, use the [`getWorkInfoById`](https://developer.android.com/reference/androidx/work/WorkManager.md.txt#getWorkInfoById(java.util.UUID)) methods, and get a reference to
[`WorkInfo`](https://developer.android.com/reference/androidx/work/WorkInfo.md.txt).

Here is an example that uses `getWorkInfoByIdFlow()`:


```kotlin
WorkManager.getInstance(applicationContext)
    // requestId is the WorkRequest id.
    .getWorkInfoByIdFlow(requestId)
    .collect { workInfo: WorkInfo? ->
        if (workInfo != null) {
            val progress = workInfo.progress
            val value = progress.getInt("Progress", 0)
            // Do something with progress information.
        }
    }
```

<br />

## Observe stop reason state

To debug why a `Worker` was stopped, you can log the stop reason using
[`WorkInfo.stopReason`](https://developer.android.com/reference/kotlin/androidx/work/WorkInfo.md.txt#stopReason()):


```kotlin
workManager.getWorkInfoByIdFlow(syncWorker.id)
    .collect { workInfo ->
        if (workInfo != null) {
            val stopReason = workInfo.stopReason
            logStopReason(syncWorker.id, stopReason)
        }
    }
```

<br />

For more documentation the lifecycle and states of `Worker` objects, read
[Work states](https://developer.android.com/develop/background-work/background-tasks/persistent/how-to/states.md.txt).