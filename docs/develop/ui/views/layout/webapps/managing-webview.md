---
title: https://developer.android.com/develop/ui/views/layout/webapps/managing-webview
url: https://developer.android.com/develop/ui/views/layout/webapps/managing-webview
source: md.txt
---

> Documentation index: https://developer.android.com/develop/ui/views/layout/webapps/llms.txt

If your app displays web content in a
`WebView`
object, use the APIs on this page to make your app more stable and to protect
your users. You can check which version of WebView is installed, respond to
Google Safe Browsing warnings, recover when the renderer process goes away, and
preserve the navigation history.

This page is for developers whose app already loads content in a
`WebView` object. To add a `WebView` object to your app,
see [Build web apps in
WebView](https://developer.android.com/develop/ui/views/layout/webapps/webview).

## Before you begin

Several samples on this page use the
[Jetpack Webkit](https://developer.android.com/reference/androidx/webkit/package-summary.md.txt)
library. To add the library to your app, see
[Implement
Jetpack Webkit](https://developer.android.com/develop/ui/views/layout/webapps/jetpack-webkit-overview#implement-jetpack-webkit).

The WebView package that is installed on the device determines which Jetpack
Webkit features are available. The Android version alone doesn't determine
feature support. Before you call a Jetpack Webkit API that requires a feature,
call
`WebViewFeature.isFeatureSupported()`,
as the samples on this page show.

## Check the WebView version

On Android 7.0 (API level 24) and higher, users can choose among several
different packages for displaying web content in a `WebView` object.
To get information about the package that displays web content in your app,
call the Jetpack Webkit method
`getCurrentWebViewPackage()`.
This method is useful when you analyze errors that occur only when your app
displays web content using a particular package's implementation of
`WebView`.

The `getCurrentWebViewPackage()` method can return
`null` if the device is set up incorrectly or doesn't support using
`WebView`, such as a Wear OS device.

The following code snippet logs the WebView version and handles the case
where no WebView package is available:

### Kotlin

```kotlin
val webViewPackageInfo = WebViewCompat.getCurrentWebViewPackage(appContext)
if (webViewPackageInfo != null) {
    Log.d("MY_APP_TAG", "WebView version: ${webViewPackageInfo.versionName}")
} else {
    Log.w("MY_APP_TAG", "No WebView package is available on this device.")
}
```

### Java

```java
PackageInfo webViewPackageInfo = WebViewCompat.getCurrentWebViewPackage(appContext);
if (webViewPackageInfo != null) {
    Log.d("MY_APP_TAG", "WebView version: " + webViewPackageInfo.versionName);
} else {
    Log.w("MY_APP_TAG", "No WebView package is available on this device.");
}
```

## Protect users with Google Safe Browsing

> [!CAUTION]
> **Caution:** We recommend keeping Google Safe Browsing enabled at all times and designing your app around any constraints this causes.

To provide your users with a safer browsing experience, `WebView`
objects verify URLs using
[Google Safe Browsing](https://developers.google.com/safe-browsing/),
which lets your app show users a warning when they try to navigate to a
potentially unsafe website. Safe Browsing is enabled by default on devices that
support it.

### Change the Safe Browsing setting

Although the default value of `EnableSafeBrowsing` is true, there
are cases when you might want to only enable Safe Browsing conditionally or
disable it.

To turn Safe Browsing on or off for an individual `WebView`
object, call
[`WebSettingsCompat.setSafeBrowsingEnabled()`](https://developer.android.com/reference/androidx/webkit/WebSettingsCompat.md.txt#setSafeBrowsingEnabled(android.webkit.WebSettings,boolean)).
Before you call this method, check that the
`WebViewFeature.SAFE_BROWSING_ENABLE` feature is supported. This
setting takes precedence over the manifest setting.

If you want all `WebView` objects to opt out of Safe Browsing
checks, add the following `<meta-data>` element to your app's
manifest file:

```xml
<manifest>
    <application>
        <meta-data android:name="android.webkit.WebView.EnableSafeBrowsing"
                   android:value="false" />
        ...
    </application>
</manifest>
```

### Respond to Safe Browsing warnings

When an instance of `WebView` attempts to load a page that is
classified by Google as a known threat, the `WebView` by default
shows an interstitial that warns users of the known threat. This screen gives
users the option to load the URL anyway or return to a previous page that's
safe.

To define programmatically how your app responds to a known threat, extend
`WebViewClientCompat` and override
`onSafeBrowsingHit()`.
`WebView` calls this method on devices where the
`WebViewFeature.SAFE_BROWSING_HIT` feature is supported. In this
method, you can respond in the following ways:

- You can control whether your app reports known threats to Safe Browsing.
- You can make your app automatically perform a particular action---such as going back to safety---each time it encounters a URL that's classified as a known threat.
- You can show your own blocking page, built with your app's UI such as Views or Jetpack Compose, and then invoke the callback asynchronously with the user's choice.

The following code snippet shows how to instruct your app's instances of
`WebView` to always go back to safety after encountering a known
threat:

### Kotlin

```kotlin
class MyWebViewClient : WebViewClientCompat() {
    override fun onSafeBrowsingHit(
            view: WebView,
            request: WebResourceRequest,
            threatType: Int,
            callback: SafeBrowsingResponseCompat
    ) {
        if (WebViewFeature.isFeatureSupported(
                WebViewFeature.SAFE_BROWSING_RESPONSE_BACK_TO_SAFETY)) {
            // Pass true to enable Safe Browsing reporting.
            callback.backToSafety(true)
            Toast.makeText(view.context, "Unsafe web page blocked.", Toast.LENGTH_LONG).show()
        } else {
            // The callback must always receive a response, so fall back to
            // the default interstitial.
            super.onSafeBrowsingHit(view, request, threatType, callback)
        }
    }
}
```

### Java

```java
public class MyWebViewClient extends WebViewClientCompat {
    @Override
    public void onSafeBrowsingHit(WebView view, WebResourceRequest request,
            int threatType, SafeBrowsingResponseCompat callback) {
        if (WebViewFeature.isFeatureSupported(
                WebViewFeature.SAFE_BROWSING_RESPONSE_BACK_TO_SAFETY)) {
            // Pass true to enable Safe Browsing reporting.
            callback.backToSafety(true);
            Toast.makeText(view.getContext(), "Unsafe web page blocked.",
                    Toast.LENGTH_LONG).show();
        } else {
            // The callback must always receive a response, so fall back to
            // the default interstitial.
            super.onSafeBrowsingHit(view, request, threatType, callback);
        }
    }
}
```

Key points about the code:

- Your app must invoke one of the methods of the `callback` object to indicate the response.
- If the `SAFE_BROWSING_RESPONSE_BACK_TO_SAFETY` feature isn't supported, the code calls the default implementation, which shows the interstitial.
- To use the client, set it on each `WebView` object with `setWebViewClient()`.

### Safe Browsing initialization

In WebView version 122.0.6174.0 and higher, `WebView` initializes
Safe Browsing automatically, so your app doesn't need to initialize Safe
Browsing before it loads URLs. The
`WebViewCompat.startSafeBrowsing()`
method is deprecated in Jetpack Webkit 1.13.0.

On lower versions of WebView, URL loads aren't guaranteed to be protected
by Safe Browsing until the `startSafeBrowsing()` callback is invoked
with `true`.

## Use the Geolocation API from secure origins

For apps that target Android 7.0 (API level 24) or higher, the Geolocation
API is only supported on secure origins such as HTTPS. Any request to the
Geolocation API on non-secure origins is automatically denied without invoking
the corresponding
`onGeolocationPermissionsShowPrompt()`
method. To let web content request the device location, serve the content from
a secure origin.

> [!NOTE]
> **Important:** Your app must also have permission to access the device location and must implement `onGeolocationPermissionsShowPrompt()`. For details, see `WebSettings.setGeolocationEnabled()`.

## Opt out of metrics collection

`WebView` has the ability to upload anonymous diagnostic data to
Google when the user gives their consent. Data is collected on a per-app basis
for each app that instantiates a `WebView`. You can opt out of this
feature by creating the following tag in the manifest's
`<application>` element:

```xml
<manifest>
    <application>
    ...
    <meta-data android:name="android.webkit.WebView.MetricsOptOut"
               android:value="true" />
    </application>
</manifest>
```

Data is only uploaded from an app if the user consents and the app doesn't
opt out. For more information about opting out of diagnostic data reporting,
see
[User privacy in
WebView reporting](https://developer.android.com/develop/ui/views/layout/webapps/webview-privacy).

## Handle renderer process termination

The renderer process for a `WebView` object can go away, either
because the system stops the renderer to reclaim necessary memory or because
the renderer process crashes. To let your app continue executing when the
renderer process goes away, override
`onRenderProcessGone()`
in your `WebViewClient`. This method is available on Android 8.0
(API level 26) and higher.

In your implementation, do the following:

- Remove the affected `WebView` instance from the view hierarchy, destroy the instance, and clear all references to it. The instance can't be reused after its renderer process goes away.
- Create a new instance of `WebView` to continue rendering web pages.
- Return `true`. If the method returns `false`, the app crashes if the renderer process crashed, or the system stops the app if the system stopped the renderer process.

If a renderer crashes while loading a particular web page, attempting to
load that same page again can cause a new `WebView` object to
exhibit the same rendering crash behavior.

To test your implementation, crash the renderer process by calling
`loadUrl("chrome://crash")` on the `WebView` object.

For a complete implementation example, see
[Handle WebView
termination](https://developer.android.com/develop/ui/views/layout/webapps/handle-termination).

## Set the renderer priority

When `WebView` objects
[operate in
multiprocess mode](https://developer.android.com/about/versions/oreo/android-8.0-changes#security-all), you have some flexibility in how your app handles
out-of-memory situations. On Android 8.0 (API level 26) and higher, you can
call
`setRendererPriorityPolicy()`
to set a priority policy for the renderer assigned to a particular
`WebView` object. The system uses the policy to determine whether the
renderer is a target when the system stops processes to reclaim memory.

By default, the renderer has the priority
`RENDERER_PRIORITY_IMPORTANT`
regardless of whether the `WebView` object is visible. At this
priority, the renderer has the same priority as your app's main process. You
might lower the priority if you expect to not show the `WebView`
object for a long time, so that the system can reclaim memory that the renderer
was using while the main part of your app continues executing.

The following code snippet shows how to assign a priority to the renderer
process associated with a `WebView` object named
`webView`:

### Kotlin

```kotlin
webView.setRendererPriorityPolicy(WebView.RENDERER_PRIORITY_BOUND, true)
```

### Java

```java
webView.setRendererPriorityPolicy(WebView.RENDERER_PRIORITY_BOUND, true);
```

In this particular snippet, the
`RENDERER_PRIORITY_BOUND`
argument sets a medium priority, which makes the renderer slightly more likely
to be stopped when the system is running low on memory. The `true`
argument decreases the renderer's priority to
`RENDERER_PRIORITY_WAIVED`
when the associated `WebView` object is no longer visible. In other
words, a `true` argument indicates that your app doesn't care whether
the system keeps the renderer process alive. This lower priority level makes it
likely that the renderer process is stopped in out-of-memory situations.

> [!WARNING]
> **Warning:** To maintain app stability, don't change the renderer priority policy for a `WebView` object unless you also [handle renderer process termination](https://developer.android.com/develop/ui/views/layout/webapps/managing-webview.md.txt#termination-handle) to specify how your app reacts when the associated renderer goes away.

To learn more about diagnosing and optimizing your app's memory footprint
when using web content, see
[Manage and
diagnose WebView memory](https://developer.android.com/develop/ui/views/layout/webapps/manage-webview-memory). To learn more about how the system handles
low-memory situations across processes, see
[Processes and app
lifecycle](https://developer.android.com/guide/components/activities/process-lifecycle).

## Preserve state and navigation history

When the system reclaims background resources or the device undergoes a
configuration change, an app's activity and its `WebView` objects
might be destroyed. To preserve the user's navigation context, use the
`saveState(Bundle)`
method within `onSaveInstanceState()` to serialize the navigation
history into a `Bundle`, and then restore it using
`restoreState(Bundle)`.

Because Android enforces a strict 1 MB limit across the entire process for
`savedInstanceState`, serializing large browsing sessions with the
standard framework API can result in a
`TransactionTooLargeException`. To enforce size limits or drop
forward history entries safely, use the Jetpack Webkit method
`WebViewCompat.saveState()`,
which is available in Jetpack Webkit 1.14.0 and higher. Before you call this
method, check that the `WebViewFeature.SAVE_STATE` feature is
supported. If the feature isn't supported, use the framework
`saveState(Bundle)` method.

For detailed strategies and best practices on managing state efficiently, see
[Manage WebView state
efficiently](https://developer.android.com/develop/ui/views/layout/webapps/manage-state).