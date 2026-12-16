---
title: https://developer.android.com/develop/ui/compose/glance/error-handling
url: https://developer.android.com/develop/ui/compose/glance/error-handling
source: md.txt
---

> Documentation index: https://developer.android.com/develop/ui/compose/glance/llms.txt

Jetpack Glance provides APIs for custom error handling in app widgets, such as
custom fallback layouts and action callbacks available in Glance 1.1.0 and
higher, including Glance 1.2.0. This page provides best
practices for using these APIs.

## Use a try-catch block around non-composable components

Compose doesn't allow try-catch blocks around composables, but lets you wrap
your app's other logic in these blocks. This lets you use Compose for your
error view, as shown in the following example:


```kotlin
provideContent {
    var isError = false
    var data = listOf<String>()
    try {
        val repository = (context.applicationContext as MyApplication).myRepository
        data = repository.loadData()
    } catch (e: Exception) {
        isError = true
        // TODO: handle error
    }

    if (isError) {
        ErrorView()
    } else {
        Content(data)
    }
}
```

<br />

## Default error layout

If there is an uncaught exception or a Compose error, Glance displays a
default error layout:
![An error message showing the type of error and a suggestion for where
to look for it](https://developer.android.com/static/develop/ui/compose/images/default_error_layout.png) **Figure 1.**Glance 1.0 default error layout ![A box with the text 'Can't show content'](https://developer.android.com/static/develop/ui/compose/images/new_error_layout.png) **Figure 2.**Glance 1.1.0 default error layout

Glance lets developers provide an XML layout as a fallback if composition
fails. This means that there was an error in the Compose code. This error UI
also appears if you have an uncaught error in your app's code.


```kotlin
class UpgradeWidget : GlanceAppWidget(errorUiLayout = R.layout.error_layout) {
    // ...
}
```
This layout is a static layout that your user can't interact with, but is good in emergency cases.

<br />

![Contains a heading and a text field to display an error message](https://developer.android.com/static/develop/ui/compose/images/custom_error_layout.png) **Figure 3.**Example custom error layout

## Add actions to the default error UI

As of Glance 1.1.0, Glance lets you override the default error handling code.
This way, you can add action callbacks in the event of an uncaught exception or
error in composition.

To use this feature, override the
[`onCompositionError()`](https://developer.android.com/reference/kotlin/androidx/glance/appwidget/GlanceAppWidget.md.txt#onCompositionError(android.content.Context,androidx.glance.GlanceId,kotlin.Int,kotlin.Throwable)) function:

```kotlin
GlanceAppWidget.onCompositionError(
    context: Context,
    glanceId: GlanceId,
    appWidgetId: Int,
    throwable: Throwable
)
```

In this function, Glance falls back to the `RemoteViews` API for error handling.
This lets you specify layouts and action handlers using XML.

The following examples show you, step-by-step, how to create an error UI that
includes a button to send feedback:

1. Write the `error_layout.xml` file:

   <br />

   ```xml
   <LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
      style="@style/Widget.MyApplication.AppWidget.Error"
      android:id="@android:id/background"
      android:layout_width="match_parent"
      android:textSize="24sp"
      android:layout_height="match_parent"
      android:orientation="vertical">

      <TextView
          android:id="@+id/error_title_view"
          android:layout_width="match_parent"
          android:textColor="@color/white"
          android:textFontWeight="800"
          android:layout_height="wrap_content"
          android:text="Example Widget Error" />

      <LinearLayout
          android:layout_width="match_parent"
          android:orientation="horizontal"
          android:paddingTop="4dp"
          android:layout_height="match_parent">

          <ImageButton
           android:layout_width="64dp"
           android:layout_height="64dp"
           android:layout_gravity="center"
           android:tint="@color/white"
           android:id="@+id/error_icon"
           android:src="@drawable/heart_broken_fill0_wght400_grad0_opsz24"
          />
          <TextView
              android:id="@+id/error_text_view"
              android:layout_width="wrap_content"
              android:textColor="@color/white"
              android:layout_height="wrap_content"
              android:layout_gravity="center"
              android:padding="8dp"
              android:textSize="16sp"
              android:layout_weight="1"
              android:text="Useful Error Message!" />
      </LinearLayout>

   </LinearLayout>
   ```

   <br />

2. Override the `onCompositionError` function:


   ```kotlin
   override fun onCompositionError(
       context: Context, glanceId: GlanceId, appWidgetId: Int, throwable: Throwable
   ) {
       val rv = RemoteViews(context.packageName, R.layout.error_layout)
       rv.setTextViewText(
           R.id.error_text_view,
           "Error was thrown. \nThis is a custom view \nError Message: `${throwable.message}`"
       )
       rv.setOnClickPendingIntent(R.id.error_icon, getErrorIntent(context, throwable))
       AppWidgetManager.getInstance(context).updateAppWidget(appWidgetId, rv)
   }
   ```

   <br />

   > [!NOTE]
   > **Note:** On Android 17 (API level 37) and higher, `AppWidgetManager.updateAppWidget` throws an `IllegalArgumentException` if a widget's total serialized bitmap memory exceeds the [system bitmap memory limit](https://developer.android.com/about/versions/17/behavior-changes-17.md.txt#memory-limit-widget). When you override `onCompositionError`, Glance catches exceptions thrown during widget update execution and invokes your callback. Always construct a lightweight, text-only `RemoteViews` fallback layout (with zero bitmaps) inside `onCompositionError` and push it with `AppWidgetManager.updateAppWidget(appWidgetId, fallbackViews)` so the user sees a recoverable state rather than the default error UI.

3. Create a pending intent that references your `GlanceAppWidgetReceiver`:


   ```kotlin
   private fun getErrorIntent(context: Context, throwable: Throwable): PendingIntent {
       val intent = Intent(context, UpgradeToHelloWorldPro::class.java)
       intent.action = "widgetError"
       return PendingIntent.getBroadcast(context, 0, intent, PendingIntent.FLAG_IMMUTABLE)
   }
   ```

   <br />

4. Handle the intent in your `GlanceAppWidgetReceiver`:


   ```kotlin
   override fun onReceive(context: Context, intent: Intent) {
       super.onReceive(context, intent)
       Log.e("ErrorOnClick", "Button was clicked.")
   }
   ```

   <br />