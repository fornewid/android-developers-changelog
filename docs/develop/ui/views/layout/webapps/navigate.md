---
title: https://developer.android.com/develop/ui/views/layout/webapps/navigate
url: https://developer.android.com/develop/ui/views/layout/webapps/navigate
source: md.txt
---

> Documentation index: https://developer.android.com/develop/ui/views/layout/webapps/llms.txt

[`WebViewCompat.navigate`](https://developer.android.com/reference/androidx/webkit/WebViewCompat.md.txt#navigate(android.webkit.WebView,java.lang.String,androidx.webkit.NavigationParameters)) is an enhanced alternative to
[`WebView.loadUrl`](https://developer.android.com/reference/android/webkit/WebView.md.txt#loadUrl(java.lang.String)) that provides fine-grained control over web page loading,
history management, and navigation lifecycle tracking in `WebView`.

Previously, initiating page navigations using `loadUrl` had notable limitations:

- **No history entry replacement:** You couldn't replace the current history entry, making it impossible to navigate to a new page without adding an entry to the back stack.
- **Decoupled callbacks:** There was no direct mechanism to correlate a specific `loadUrl` call with subsequent callback events in `WebViewClient`.
- **Extra headers not saved:** Custom headers passed to `loadUrl` were not saved as part of the `WebView` state, so they were lost when restoring state.

The `WebViewCompat.navigate` API resolves these issues by introducing the
following features:

- **Navigation history entry replacement:** Lets you replace the current page in the `WebView` history stack.
- **Correlated callback tracking:** Returns a [`Navigation`](https://developer.android.com/reference/androidx/webkit/Navigation.md.txt) object that serves as a unique identifier across all stages of a navigation lifecycle.
- **Saved state header support:** Extra headers are reliably saved in the `WebView` state bundle so that they can be reused upon state restore.

## Key capabilities and limitations

Before adopting `WebViewCompat.navigate`, consider the following operational
rules and constraints:

- **Thread safety:** You must invoke `WebViewCompat.navigate` on the UI
  (main) thread.

- **Cancellation and precedence:** In-flight navigations cannot be explicitly
  cancelled. However, initiating a new `navigate` call on the same `WebView`
  supersedes any active navigation.

- **URI scheme support:** Standard (such as `https:` and `http:`) and custom
  URI schemes are supported. The `javascript:` scheme isn't supported.

- **URL size limit:** The maximum supported URL string length is 2 MB.

- **Feature check:** Always check feature availability using
  [`WebViewFeature.isFeatureSupported`](https://developer.android.com/reference/androidx/webkit/WebViewFeature.md.txt#isFeatureSupported(java.lang.String)) before invoking the API to
  maintain compatibility across different WebView APK versions.

## Initiate navigation and track lifecycle

To configure navigation and track its lifecycle, do the following:

1. Register a [`NavigationListener`](https://developer.android.com/reference/androidx/webkit/NavigationListener.md.txt) implementation using [`WebViewCompat.addNavigationListener`](https://developer.android.com/reference/androidx/webkit/WebViewCompat.md.txt#addNavigationListener(android.webkit.WebView,androidx.webkit.NavigationListener)) during `WebView` setup to receive structured lifecycle callbacks. Register the listener once (rather than on every navigation call) to prevent memory leaks and duplicate callback executions.
2. Construct a [`NavigationParameters`](https://developer.android.com/reference/androidx/webkit/NavigationParameters.md.txt) instance using [`NavigationParameters.Builder`](https://developer.android.com/reference/androidx/webkit/NavigationParameters.Builder.md.txt) to specify optional behaviors, such as history replacement or custom HTTP headers.
3. Call [`WebViewCompat.navigate`](https://developer.android.com/reference/androidx/webkit/WebViewCompat.md.txt#navigate(android.webkit.WebView,java.lang.String,androidx.webkit.NavigationParameters)), passing your `WebView` instance, the destination URL, and the parameters.

`WebViewCompat.navigate` returns a [`Navigation`](https://developer.android.com/reference/androidx/webkit/Navigation.md.txt) object that uniquely
identifies the request. In your [`NavigationListener`](https://developer.android.com/reference/androidx/webkit/NavigationListener.md.txt) callbacks, compare
this object with the incoming `Navigation` parameter to track that specific
navigation.

### Implementation example

The following example demonstrates how to configure navigation parameters,
invoke `WebViewCompat.navigate`, and listen for navigation lifecycle events:

### Kotlin

```kotlin
class WebNavigationManager(private val webView: WebView) {
    // Track the navigation instance returned by the API
    private var currentNavigation: Navigation? = null

    init {
        // 1. Define listener to observe navigation lifecycle events
        val listener = object : NavigationListener {
            override fun onNavigationStarted(navigation: Navigation) {
                if (navigation == currentNavigation) {
                    // Navigation started
                }
            }

            override fun onNavigationRedirected(navigation: Navigation) {
                if (navigation == currentNavigation) {
                    // Navigation encountered a redirect
                }
            }

            override fun onNavigationCompleted(navigation: Navigation) {
                if (navigation == currentNavigation) {
                    if (navigation.didCommit()) {
                        // Navigation committed successfully
                    } else if (navigation.didCommitErrorPage()) {
                        // Navigation committed an error page
                        val statusCode = navigation.statusCode
                        val error = navigation.webResourceError
                    }
                }
            }

            override fun onFirstContentfulPaintMillis(page: Page, durationMillis: Long) {
                // Match page with current navigation
                if (page == currentNavigation?.page) {
                    // Page rendering started (First Contentful Paint achieved)
                }
            }
        }

        // 2. Register listener on the main thread
        WebViewCompat.addNavigationListener(webView, listener)
    }

    @UiThread
    fun navigateToPage(url: String) {
        // Check feature availability
        if (!WebViewFeature.isFeatureSupported(WebViewFeature.WEBVIEW_NAVIGATE_EXPERIMENTAL_V1)) {
            // Fall back to standard loadUrl if navigate API is unavailable
            webView.loadUrl(url)
            return
        }

        // 3. Configure navigation parameters
        val params = NavigationParameters.Builder()
            .setShouldReplaceCurrentEntry(true)
            .addAdditionalHeaders(
                mapOf("X-Test-Navigate-Header" to "TestValue")
            )
            .build()

        // 4. Initiate navigation on the UI thread
        currentNavigation = WebViewCompat.navigate(webView, url, params)
    }
}
```

### Java

```java
public class WebNavigationManager {

    private Navigation mCurrentNavigation;
    private final WebView mWebView;

    public WebNavigationManager(@NonNull WebView webView) {
        mWebView = webView;
        setupListener();
    }

    private void setupListener() {
        // 1. Define listener to observe navigation lifecycle events
        NavigationListener listener = new NavigationListener() {
            @Override
            public void onNavigationStarted(@NonNull Navigation navigation) {
                if (navigation.equals(mCurrentNavigation)) {
                    // Navigation started
                }
            }

            @Override
            public void onNavigationRedirected(@NonNull Navigation navigation) {
                if (navigation.equals(mCurrentNavigation)) {
                    // Navigation encountered a redirect
                }
            }

            @Override
            public void onNavigationCompleted(@NonNull Navigation navigation) {
                if (navigation.equals(mCurrentNavigation)) {
                    if (navigation.didCommit()) {
                        // Navigation committed successfully
                    } else if (navigation.didCommitErrorPage()) {
                        // Navigation committed an error page
                        int statusCode = navigation.getStatusCode();
                        WebResourceErrorCompat error = navigation.getWebResourceError();
                    }
                }
            }

            @Override
            public void onFirstContentfulPaintMillis(@NonNull Page page, long durationMillis) {
                if (mCurrentNavigation != null && page.equals(mCurrentNavigation.getPage())) {
                    // Page rendering started (First Contentful Paint achieved)
                }
            }
        };

        // 2. Register listener on the main thread
        WebViewCompat.addNavigationListener(mWebView, listener);
    }

    @UiThread
    public void navigateToPage(@NonNull String url) {
        // Check feature availability
        if (!WebViewFeature.isFeatureSupported(WebViewFeature.WEBVIEW_NAVIGATE_EXPERIMENTAL_V1)) {
            // Fall back to standard loadUrl if navigate API is unavailable
            mWebView.loadUrl(url);
            return;
        }

        // 3. Configure navigation parameters
        NavigationParameters params = new NavigationParameters.Builder()
            .setShouldReplaceCurrentEntry(true)
            .addAdditionalHeaders(Collections.singletonMap(
                "X-Test-Navigate-Header", "TestValue"
            ))
            .build();

        // 4. Initiate navigation on the UI thread
        mCurrentNavigation = WebViewCompat.navigate(mWebView, url, params);
    }
}
```

## Propagate app state using HTTP headers

Web apps often require context from the host Android app to coordinate backend
logic or customize web content. Appending query parameters to the URL to pass
this information can clutter URLs, interfere with caching, and expose internal
app state.

Instead, we recommend passing app context using custom HTTP headers. By using
`WebViewCompat.navigate` and `NavigationParameters`, you can securely send this
data to your server. Additionally, WebView preserves these headers during state
restoration, which ensures that the web content remains consistent across
configuration changes. Note that this persistence applies only when using
`WebViewCompat.navigate`. If you use `WebView.loadUrl`, custom headers aren't
saved in the `WebView` state bundle and are lost upon restoration.

> [!CAUTION]
> **Caution:** `WebViewCompat.navigate` ignores a `Referer` header passed to `addAdditionalHeaders`, unlike `WebView.loadUrl`, which uses a `Referer` entry in `additionalHttpHeaders` as the navigation's referrer. To set the referrer of a navigation, see [Set the referrer](https://developer.android.com/develop/ui/views/layout/webapps/navigate.md.txt#set-the-referrer).

### Common use cases

Common use cases for passing host app context include the following:

- **App version (`X-App-Version`):** Passing the host app's release version (such as `BuildConfig.VERSION_NAME`) helps your backend server verify native JavaScript bridge compatibility, gate features, or prompt users to update older apps.
- **Client platform (`X-Client-Platform`):** Explicitly identifying the host environment as Android enables the server to deliver platform-tailored UI or route store links without relying on `User-Agent` string parsing.

### Implementation example

The following example demonstrates how to pass the application version and
client platform to a web server:

### Kotlin

```kotlin
// Attach host app metadata so the server can verify compatibility and tailor content
val params = NavigationParameters.Builder()
    .addAdditionalHeaders(
        mapOf(
            "X-App-Version" to BuildConfig.VERSION_NAME,
            "X-Client-Platform" to "Android"
        )
    )
    .build()

// Use navigate instead of loadUrl to retain custom headers across state restoration
WebViewCompat.navigate(webView, "https://www.example.com", params)
```

### Java

```java
// Attach host app metadata so the server can verify compatibility and tailor content
Map<String, String> headers = new HashMap<>();
headers.put("X-App-Version", BuildConfig.VERSION_NAME);
headers.put("X-Client-Platform", "Android");

NavigationParameters params = new NavigationParameters.Builder()
    .addAdditionalHeaders(headers)
    .build();

// Use navigate instead of loadUrl to retain custom headers across state restoration
WebViewCompat.navigate(webView, "https://www.example.com", params);
```

## Set the referrer

Use the experimental [`NavigationParameters.Builder.setReferrer`](https://developer.android.com/reference/androidx/webkit/NavigationParameters.Builder.md.txt#setReferrer(java.lang.String)) method,
available in `androidx.webkit` 1.19.0-alpha03 and higher, to set the HTTP
referrer of a `WebViewCompat.navigate` navigation. `WebView` sends the referrer
to the server in the `Referer` request header and exposes it to the page as
`document.referrer`. This behavior matches `WebView.loadUrl` when you pass a
`Referer` entry in `additionalHttpHeaders`.

For example, suppose your shopping app displays a promotional banner and opens
a checkout page on your site in `WebView` when a user taps the banner. Without
a referrer, the page receives an empty `document.referrer`, so your site's
analytics record the visit as direct traffic. Passing a same-origin URL such as
`https://www.example.com/promo` to `setReferrer` lets your analytics and server
logs attribute the visit to that campaign.

By default, the referrer is `null`, so `WebView` doesn't send a `Referer`
header and `document.referrer` is empty. Setting a referrer doesn't change any
other `WebViewCompat.navigate` behavior.

When you use `setReferrer`, keep the following in mind:

- **Feature check:** Setting the referrer requires
  `WebViewFeature.WEBVIEW_NAVIGATE_REFERRER`, in addition to
  `WebViewFeature.WEBVIEW_NAVIGATE_EXPERIMENTAL_V1`, which is required for
  `WebViewCompat.navigate` itself. If `WEBVIEW_NAVIGATE_REFERRER` isn't
  supported, `setReferrer` has no effect and doesn't throw an exception, so
  the navigation proceeds without a referrer. If your app requires the
  referrer, fall back to `WebView.loadUrl` with a `Referer` header, which
  `WebView` honors on versions that don't support `WEBVIEW_NAVIGATE_REFERRER`.

- **Valid URL required:** A non-null referrer must be a valid `http` or
  `https` URL. Passing `null` sends no referrer. Any other value, such as an
  `android-app://` URL, causes `WebViewCompat.navigate` to throw an
  `IllegalArgumentException`, and no navigation starts.

- **Referrer policy:** `WebView` applies the default
  `strict-origin-when-cross-origin` referrer policy. The destination receives
  the full URL only for same-origin navigations. For cross-origin
  navigations, the destination receives only the origin, such as
  `https://www.example.com/`. For an `https` to `http` downgrade, the
  destination receives no referrer. There is no API to choose a different
  referrer policy.

- **Precedence over headers:** `WebViewCompat.navigate` ignores a `Referer`
  header passed through `addAdditionalHeaders`. If you supply both a
  `Referer` header and `setReferrer`, `WebView` uses the value from
  `setReferrer`.

- **Per-navigation scope:** Like all `NavigationParameters`, the referrer
  applies only to this navigation, not to subsequent user-initiated
  navigations.

- **Saved state:** `WebView` saves and restores the referrer as part of its
  saved state, as it does for `WebView.loadUrl`. The referrer is saved as a
  separate field, not as part of the additional headers.

### Implementation example

The following example checks for both required features,
`WebViewFeature.WEBVIEW_NAVIGATE_EXPERIMENTAL_V1` and
`WebViewFeature.WEBVIEW_NAVIGATE_REFERRER`, falls back to `WebView.loadUrl`
with a `Referer` header when the referrer isn't supported, and otherwise
navigates with a referrer:

### Kotlin

```kotlin
@OptIn(WebViewCompat.ExperimentalNavigate::class)
fun navigateWithReferrer(webView: WebView, url: String, referrer: String) {
    if (!WebViewFeature.isFeatureSupported(WebViewFeature.WEBVIEW_NAVIGATE_EXPERIMENTAL_V1) ||
        !WebViewFeature.isFeatureSupported(WebViewFeature.WEBVIEW_NAVIGATE_REFERRER)) {
        // Fallback: loadUrl() honors a Referer extra header on all WebView versions.
        webView.loadUrl(url, mapOf("Referer" to referrer))
        return
    }
    val params = NavigationParameters.Builder()
        .setReferrer(referrer) // must be a valid http(s) URL
        .build()
    WebViewCompat.navigate(webView, url, params)
}
```

### Java

```java
@OptIn(markerClass = WebViewCompat.ExperimentalNavigate.class)
void navigateWithReferrer(WebView webView, String url, String referrer) {
    if (!WebViewFeature.isFeatureSupported(WebViewFeature.WEBVIEW_NAVIGATE_EXPERIMENTAL_V1)
            || !WebViewFeature.isFeatureSupported(WebViewFeature.WEBVIEW_NAVIGATE_REFERRER)) {
        // Fallback: loadUrl() honors a Referer extra header on all WebView versions.
        webView.loadUrl(url, Collections.singletonMap("Referer", referrer));
        return;
    }
    NavigationParameters params = new NavigationParameters.Builder()
            .setReferrer(referrer) // must be a valid http(s) URL
            .build();
    WebViewCompat.navigate(webView, url, params);
}
```

No changes to your web content are required. The destination page reads the
referrer the same way as for any other navigation:

```javascript
// In the page's JavaScript, read the referrer that the WebView navigation supplied.
console.log(document.referrer); // e.g. "https://www.example.com/" (origin only if cross-origin)
```

## Failure modes and error handling

The `WebViewCompat.navigate` API provides distinct mechanisms for handling
configuration errors and runtime navigation failures:

### Invalid argument exceptions

Passing invalid arguments triggers a synchronous `IllegalArgumentException`.

Common causes include the following:

- Passing `null` for required non-null parameters (`webView`, `url`, or `params`).
- Supplying an unsupported URL scheme, such as `javascript:`.
- Passing malformed HTTP header keys or values that don't conform to RFC 2616 specifications.
- Supplying a non-null referrer with `setReferrer` that isn't a valid `http` or `https` URL.

### Navigation process errors

If a failure occurs during the network request or page load (such as a HTTP 404
status code, DNS resolution failure, or SSL error), `WebViewCompat.navigate`
still returns a valid [`Navigation`](https://developer.android.com/reference/androidx/webkit/Navigation.md.txt) object.

When the navigation finishes, inspect the following methods on the `Navigation`
instance inside your [`onNavigationCompleted`](https://developer.android.com/reference/androidx/webkit/NavigationListener.md.txt#onNavigationCompleted(androidx.webkit.Navigation)) callback to diagnose the
failure:

- [`getStatusCode`](https://developer.android.com/reference/androidx/webkit/Navigation.md.txt#getStatusCode()): Returns the HTTP response status code (for example, `404` or `500`).
- [`getWebResourceError`](https://developer.android.com/reference/androidx/webkit/Navigation.md.txt#getWebResourceError()): Returns a [`WebResourceErrorCompat`](https://developer.android.com/reference/androidx/webkit/WebResourceErrorCompat.md.txt) object detailing network errors, such as connection timeouts or host lookup failures.
- [`didCommitErrorPage`](https://developer.android.com/reference/androidx/webkit/Navigation.md.txt#didCommitErrorPage()): Indicates whether `WebView` committed and displayed an error page to the user.
- [`didCommit`](https://developer.android.com/reference/androidx/webkit/Navigation.md.txt#didCommit()): Indicates whether the navigation successfully committed into a target page without being aborted.

## Save state bundle management

When you pass additional headers with `NavigationParameters`, `WebView` saves
these headers in its saved state bundle so that they can be reused upon state
restore. However, large collections of headers can substantially increase the
size of the saved state `Bundle`.

If you need to constrain bundle size to prevent `TransactionTooLargeException`
during Android state saves, use [`WebViewCompat.saveState`](https://developer.android.com/reference/androidx/webkit/WebViewCompat.md.txt#saveState(android.webkit.WebView,android.os.Bundle,int,boolean)). This method
lets you set a maximum bundle size limit in bytes and optionally exclude forward
history items:

### Kotlin

```kotlin
// Save state with a maximum bundle size limit (for example, 64 KB)
val maxSizeBytes = 64 * 1024
val includeForwardState = false
val outState = Bundle()

WebViewCompat.saveState(webView, outState, maxSizeBytes, includeForwardState)
```

### Java

```java
// Save state with a maximum bundle size limit (for example, 64 KB)
int maxSizeBytes = 64 * 1024;
boolean includeForwardState = false;
Bundle outState = new Bundle();

WebViewCompat.saveState(webView, outState, maxSizeBytes, includeForwardState);
```

The resulting bundle remains compatible with the standard
[`WebView.restoreState`](https://developer.android.com/reference/android/webkit/WebView.md.txt#restoreState(android.os.Bundle)) method.

## Migration and implementation recommendations

To ensure optimal performance and stability when navigating in `WebView`,
follow these recommendations:

- **Migrate from `loadUrl` to `navigate`:** Migrate all legacy
  `WebView.loadUrl` calls to `WebViewCompat.navigate`. This ensures uniform
  history management and ensures headers are always saved as part of the
  saved state. If a `loadUrl` call passes a `Referer` header, use
  `setReferrer` instead. See [Set the referrer](https://developer.android.com/develop/ui/views/layout/webapps/navigate.md.txt#set-the-referrer).

- **Always verify feature support:** Before invoking the API, confirm
  runtime support with `WebViewFeature.isFeatureSupported` to safeguard
  against older WebView versions.

- **Correlate navigation instances:** Use the returned `Navigation` object to
  differentiate concurrent navigations or filter callbacks when managing
  multiple `WebView` instances.

- **Register listener once during initialization:** Because
  `WebViewCompat.addNavigationListener` adds a listener rather than replacing
  an existing one, register your `NavigationListener` once during `WebView`
  setup to avoid memory leaks and duplicate callback executions across
  subsequent navigations.

- **Monitor save state size:** When passing large header payloads, use
  `WebViewCompat.saveState` with explicit size boundaries to avoid saving
  excessive state data.

## Additional resources

To learn more about embedded web capabilities and performance optimization, see
the following guides:

- [Simplify your WebView implementation with Jetpack Webkit](https://developer.android.com/develop/ui/views/layout/webapps/jetpack-webkit-overview.md.txt)
- [Speculative loading in WebView](https://developer.android.com/develop/ui/views/layout/webapps/speculative-loading.md.txt)
- [Optimize WebView startup](https://developer.android.com/develop/ui/views/layout/webapps/optimize-webview-startup.md.txt)
- [Handle WebView renderer process termination](https://developer.android.com/develop/ui/views/layout/webapps/handle-termination.md.txt)