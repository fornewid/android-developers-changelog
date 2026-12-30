---
title: https://developer.android.com/blog/posts/whats-new-in-the-jetpack-compose-april-26-release
url: https://developer.android.com/blog/posts/whats-new-in-the-jetpack-compose-april-26-release
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[Product News](https://developer.android.com/blog/categories/product-news.md.txt)

# What's new in the Jetpack Compose April '26 release

6 min read ![](https://developer.android.com/static/blog/assets/0420_Compose_1_11_Strapi_9c17b19a5e_cAfHS.webp) 22 Apr 2026 [![View Meghan Mehta's profile](https://developer.android.com/static/blog/assets/meghan_d663ed9c69_e0a5b5a564_Z2r6wan.webp)](https://developer.android.com/blog/authors/meghan-mehta.md.txt) [Meghan Mehta](https://developer.android.com/blog/authors/meghan-mehta.md.txt) Developer Advocate, Android Today, the Jetpack Compose April '26 release is stable. This release contains version 1.11 of core Compose modules (see the full [BOM mapping](https://developer.android.com/develop/ui/compose/bom/bom-mapping.md.txt)), shared element debug tools, trackpad events, and more. We also have a few experimental APIs that we'd love you to try out and give us feedback on.

To use today's release, upgrade your [Compose BOM](https://developer.android.com/develop/ui/compose/bom.md.txt) version to:

```kotlin
implementation(platform("androidx.compose:compose-bom:2026.04.01"))
```

## Changes in Compose 1.11.0

### **Coroutine execution in tests**

We're introducing a major update to how Compose handles test timing. Following the opt-in period announced in Compose 1.10, the v2 testing APIs are now the default, and the v1 APIs have been deprecated. The key change is a shift in the default test dispatcher. While the v1 APIs relied on the [`UnconfinedTestDispatcher`](https://developer.android.com/kotlin/coroutines/test.md.txt#unconfinedtestdispatcher), which executed coroutines immediately, the v2 APIs use the [`StandardTestDispatcher`](https://developer.android.com/kotlin/coroutines/test.md.txt#standardtestdispatcher). This means that when a coroutine is launched in your tests, it is now queued and does not execute until the virtual clock is advanced.

This better mimics production conditions, effectively flushing out race conditions and making your test suite significantly more robust and less flaky.

To ensure your tests align with standard coroutine behavior and to avoid future compatibility issues, we strongly recommend migrating your test suite. Check out our comprehensive [migration guide](https://developer.android.com/develop/ui/compose/testing/migrate-v2.md.txt) for API mappings and common fixes.

### **Shared element improvements and animation tooling**

We've also added some handy visual debugging tools for shared elements and `Modifier.animatedBounds`. You can now see exactly what's happening under the hood---like target bounds, animation trajectories, and how many matches are found---making it much easier to spot why a transition might not be behaving as expected. To use the new tooling, simply surround your SharedTransitionLayout with the [`LookaheadAnimationVisualDebugging`](https://developer.android.com/reference/kotlin/androidx/compose/animation/package-summary.md.txt#LookaheadAnimationVisualDebugging(kotlin.Boolean,androidx.compose.ui.graphics.Color,androidx.compose.ui.graphics.Color,androidx.compose.ui.graphics.Color,kotlin.Boolean,kotlin.Function0)) composable.

```kotlin
LookaheadAnimationVisualDebugging(
    overlayColor = Color(0x4AE91E63),
    isEnabled = true,
    multipleMatchesColor = Color.Green,
    isShowKeylabelEnabled = false,
    unmatchedElementColor = Color.Red,
) {
    SharedTransitionLayout {
        CompositionLocalProvider(
            LocalSharedTransitionScope provides this,
        ) {
            // your content
        }
    }
}
```

### **Trackpad events**

We've revamped Compose support for trackpads, like built-in laptop trackpads, attachable trackpads for tablets, or external/virtual trackpads. Basic trackpad events will now generally be considered PointerType.Mouse events, aligning mouse and trackpad behavior to better match user expectations. Previously, these trackpad events were interpreted as fake touchscreen fingers of `PointerType.Touch`, which led to confusing user experiences. For example, clicking and dragging with a trackpad would scroll instead of selecting. By changing the pointer type these events have in the latest release of Compose, clicking and dragging with a trackpad will no longer scroll.

We also added support for more complicated trackpad gestures as recognized by the platform since API 34, including [two finger swipes](https://developer.android.com/reference/android/view/MotionEvent.md.txt#CLASSIFICATION_TWO_FINGER_SWIPE) and [pinches](https://developer.android.com/reference/android/view/MotionEvent.md.txt#CLASSIFICATION_PINCH). These gestures are automatically recognized by components like `Modifier.scrollable` and `Modifier.transformable` to have better behavior with trackpads.

These changes improve behavior for trackpads across built-in components, with redundant touch slop removed, a more intuitive drag-and-drop starting gesture, double-click and triple-click selection in text fields, and desktop-styled context menus in text fields.

To test trackpad behavior, there are new testing APIs with [`performTrackpadInput`](https://developer.android.com/reference/kotlin/androidx/compose/ui/test/SemanticsNodeInteraction.md.txt#(androidx.compose.ui.test.SemanticsNodeInteraction).performTrackpadInput(kotlin.Function1))`,` which allow validating the behavior of your apps when being used with a trackpad. If you have custom gesture detectors, validate behavior across input types, including touchscreens, mice, trackpads, and styluses, and ensure support for mouse scroll wheels and trackpad gestures.
![](https://developer.android.com/static/blog/assets/before_And_After_9a75e8a0d1_285ypC.webp)

**Composition host defaults (Compose runtime)**

We introduced [`HostDefaultProvider`](https://developer.android.com/reference/kotlin/androidx/compose/runtime/HostDefaultProvider.md.txt), `LocalHostDefaultProvider`, `HostDefaultKey`, and `ViewTreeHostDefaultKey` to supply host-level services directly through compose-runtime. This removes the need for libraries to depend on `compose-ui` for lookups, better supporting Kotlin Multiplatform. To link these values to the composition tree, library authors can use `compositionLocalWithHostDefaultOf` to create a `CompositionLocal` that resolves defaults from the host.

### **Preview wrappers**

**Android Studio custom previews** is a new feature that allows you to define exactly how the contents of a Compose preview are displayed.

By implementing the `PreviewWrapperProvider` interface and applying the new `@PreviewWrapper` annotation, you can easily inject custom logic, such as applying a specific `Theme`. The annotation can be applied to a function annotated with `@Composable` and `@Preview` or `@MultiPreview`, offering a generic, easy-to-use solution that works across preview features and significantly reduces repetitive code.

```kotlin
class ThemeWrapper: PreviewWrapperProvider {
    @Composable
    override fun Wrap(content: @Composable (() -> Unit)) {
        JetsnackTheme {
            content()
        }
    }
}


@PreviewWrapper(ThemeWrapper::class)
@Preview
@Composable
private fun ButtonPreview() {
    // JetsnackTheme in effect
    Button(onClick = {}) {
        Text(text = "Demo")
    }
}
```

## Deprecations and removals

- As announced in the [Compose 1.10 blog post](https://android-developers.googleblog.com/2025/12/whats-new-in-jetpack-compose-december.html), we're deprecating `Modifier.onFirstVisible()`. Its name often led to misconceptions, particularly within lazy layouts, where it would trigger multiple times during scrolling. We recommend migrating to [`Modifier.onVisibilityChanged()`](https://developer.android.com/reference/kotlin/androidx/compose/ui/layout/package-summary.md.txt#(androidx.compose.ui.Modifier).onVisibilityChanged(kotlin.Long,kotlin.Float,androidx.compose.ui.layout.LayoutBoundsHolder,kotlin.Function1)), which allows for more precise manual tracking of visibility states tailored to your specific use case requirements.
- The `ComposeFoundationFlags.isTextFieldDpadNavigationEnabled` flag was removed because D-pad navigation for `TextFields` is now always enabled by default. The new behavior ensures that the D-pad events from a gamepad or a TV remote first move the cursor in the given direction. The focus can move to another element only when the cursor reaches the end of the text.

## Upcoming APIs

In the upcoming Compose 1.12.0 release, the `compileSdk` will be upgraded to `compileSdk 37`, with AGP 9 and all apps and libraries that depend on Compose inheriting this requirement. We recommend keeping up to date with the latest released versions, as Compose aims to promptly adopt new `compileSdks` to provide access to the latest Android features. Be sure to check out the [documentation here](https://developer.android.com/build/releases/about-agp.md.txt#api-level-support) for more information on which version of AGP is supported for different API levels.

In Compose 1.11.0, the following APIs are introduced as `@Experimental`, and we look forward to hearing your feedback as you explore them in your apps. Note that `@Experimental APIs` are provided for early evaluation and feedback and may undergo significant changes or removal in future releases.

### **Styles (Experimental)**

We are introducing a new experimental foundation API for [styling](https://developer.android.com/develop/ui/compose/styles). The Style API is a new paradigm for customizing visual elements of components, which has traditionally been performed with modifiers. It is designed to unlock deeper, easier customization by exposing a standard set of styleable properties with simple state-based styling and animated transitions. With this new API, we're already seeing promising [performance benefits](https://developer.android.com/develop/ui/compose/styles/performance). We plan to adopt Styles in Material components once the Style API stabilizes.

A basic example of overriding a pressed state style background:

```kotlin
@Composable
fun LoginButton(modifier: Modifier = Modifier) {
    Button(
        onClick = {
            // Login logic
        },
        modifier = modifier,
        style = {
            background(
                Brush.linearGradient(
                    listOf(lightPurple, lightBlue)
                )
            )
            width(75.dp)
            height(50.dp)
            textAlign(TextAlign.Center)
            externalPadding(16.dp)

            pressed {
                background(
                    Brush.linearGradient(
                        listOf(Color.Magenta, Color.Red)
                    )
                )
            }
        }
    ){
        Text(
            text = "Login",
        )
    }
}
```
![](https://developer.android.com/static/blog/assets/styles_dccbb26cfe_2v8t8.webp)

Check out the [documentation](https://developer.android.com/develop/ui/compose/styles) and file any bugs [here](https://issuetracker.google.com/issues/new?component=612128).

### **MediaQuery (Experimental)**

The new [mediaQuery](https://developer.android.com/develop/ui/compose/layouts/adaptive/mediaquery.md.txt) API provides a declarative and performant way to adapt your UI to its environment. It abstracts complex information retrieval into simple conditions within a [`UiMediaScope`](https://developer.android.com/reference/kotlin/androidx/compose/ui/UiMediaScope.md.txt), ensuring recomposition only happens when needed.

With support for a wide range of environmental signals---from device capabilities like keyboard types and pointer precision, to contextual states like window size and posture---you can build deeply responsive experiences. Performance is baked in with [`derivedMediaQuery`](https://developer.android.com/reference/kotlin/androidx/compose/ui/package-summary.md.txt#derivedMediaQuery(kotlin.Function1)) to handle high-frequency updates, while the ability to override scopes makes testing and previews seamless across hardware configurations. Previously, to get access to certain device properties --- like if a device was in [tabletop mode](https://developer.android.com/develop/ui/compose/layouts/adaptive/foldables/make-your-app-fold-aware.md.txt#features_of_foldable_displays) --- you'd need to write a lot of boilerplate to do so:

```kotlin
@Composable
fun isTabletopPosture(
    context: Context = LocalContext.current
): Boolean {
    val windowLayoutInfo by
        WindowInfoTracker
            .getOrCreate(context)
            .windowLayoutInfo(context)
            .collectAsStateWithLifecycle(null)

    return windowLayoutInfo.displayFeatures.any { displayFeature ->
        displayFeature is FoldingFeature &&
            displayFeature.state == FoldingFeature.State.HALF_OPENED &&
            displayFeature.orientation == FoldingFeature.Orientation.HORIZONTAL
    }
}

@Composable
fun VideoPlayer() {
    if(isTabletopPosture()) {
        TabletopLayout()
    } else {
        FlatLayout()
    }
}
```

Now, with `UIMediaQuery`, you can add the `mediaQuery` syntax to query device properties, such as if a device is in tabletop mode:

```kotlin
@OptIn(ExperimentalMediaQueryApi::class)
@Composable
fun VideoPlayer() {
    if (mediaQuery { windowPosture == UiMediaScope.Posture.Tabletop }) {
        TabletopLayout()
    } else {
        FlatLayout()
    }
}
```

Check out the [documentation](https://developer.android.com/develop/ui/compose/layouts/adaptive/mediaquery.md.txt) and file any bugs [here](https://issuetracker.google.com/issues?q=componentid:1876021).

### **Grid (Experimental)**

[`Grid`](https://developer.android.com/develop/ui/compose/layouts/adaptive/grid.md.txt) is a powerful new API for building complex, two-dimensional layouts in Jetpack Compose. While `Row` and `Column` are great for linear designs, `Grid` gives you the structural control needed for screen-level architecture and intricate components without the overhead of a scrollable list. `Grid` allows you to define your layout using tracks, gaps, and cells, offering familiar sizing options like `Dp`, percentages, intrinsic content sizes, and flexible "Fr" units.

```kotlin
@OptIn(ExperimentalGridApi::class)
@Composable
fun GridExample() {
    Grid(
        config = {
            repeat(4) { column(0.25f) }
            repeat(2) { row(0.5f) }
            gap(16.dp)
        }
    ) {
        Card1(modifier = Modifier.gridItem(rowSpan = 2)
        Card2(modifier = Modifier.gridItem(colmnSpan = 3)
        Card3(modifier = Modifier.gridItem(columnSpan = 2)
        Card4()
    }
}
```

You can place items automatically or explicitly span them across multiple rows and columns for precision. Best of all, it's highly adaptive---you can dynamically reconfigure your grid tracks and spans to respond to device states like tabletop mode or orientation changes, ensuring your UI looks great across form factors.
![](https://developer.android.com/static/blog/assets/Grid_eb3d39af12_Z23XoM7.webp)

Check out the [documentation](https://developer.android.com/develop/ui/compose/layouts/adaptive/grid.md.txt) and file any bugs [here](https://issuetracker.google.com/issues/new?component=1876021&template=1424126).

### **FlexBox (Experimental)**

[FlexBox](https://developer.android.com/reference/kotlin/androidx/compose/foundation/layout/package-summary.md.txt#FlexBox(androidx.compose.ui.Modifier,androidx.compose.foundation.layout.FlexBoxConfig,kotlin.Function1)) is a layout container designed for high performance, adaptive UIs. It manages item sizing and space distribution based on available container dimensions. It handles complex tasks like wrapping (`wrap`) and multi-axis alignment of items (`justifyContent, alignItems, alignContent`). It allows items to grow (`grow`) or shrink (`shrink`) to fill the container.

```kotlin
@OptIn(ExperimentalFlexBoxApi::class)
fun FlexBoxWrapping(){
    FlexBox(
        config = {
            wrap(FlexWrap.Wrap)
            gap(8.dp)
        }
    ) {
        RedRoundedBox()
        BlueRoundedBox()
        GreenRoundedBox(modifier = Modifier.width(350.dp).flex { grow(1.0f) })
        OrangeRoundedBox(modifier = Modifier.width(200.dp).flex { grow(0.7f) })
        PinkRoundedBox(modifier = Modifier.width(200.dp).flex { grow(0.3f) })
    }
}
```
![](https://developer.android.com/static/blog/assets/Animation_Gif_9b060dce28_Z2oO8zX.webp)

Check out the [documentation](https://developer.android.com/develop/ui/compose/layouts/adaptive/flexbox.md.txt) and file any bugs [here](https://b.corp.google.com/issues/new?component=1876021&title=%5BFlexBox%5D&pli=1&template=0).

### **New SlotTable implementation (Experimental)**

We've introduced a new implementation of the `SlotTable`, which is disabled by default in this release. `SlotTable` is the internal data structure that the Compose runtime uses to track the state of your composition hierarchy, track invalidations/recompositions, store remembered values, and track all metadata of the composition at runtime. This new implementation is designed to improve performance, primarily around random edits.

To try the new `SlotTable`, enable [`ComposeRuntimeFlags.isLinkBufferComposerEnabled`](https://developer.android.com/reference/kotlin/androidx/compose/runtime/ComposeRuntimeFlags.md.txt#isLinkBufferComposerEnabled()).

## Start coding today!

With so many exciting new APIs in Jetpack Compose, and many more coming up, it's never been a better time to [migrate to Jetpack Compose](https://developer.android.com/develop/ui/compose/migrate/migrate-xml-views-to-jetpack-compose.md.txt). As always, we value your feedback and feature requests (especially on `@Experimental` features that are still baking) --- please file them [here](https://goo.gle/compose-feedback). Happy composing!
Written by:

-

  ## [Meghan Mehta](https://developer.android.com/blog/authors/meghan-mehta.md.txt)

  ###### Developer Advocate, Android

  [read_more
  View profile](https://developer.android.com/blog/authors/meghan-mehta) ![View Meghan Mehta's profile](https://developer.android.com/static/blog/assets/meghan_d663ed9c69_e0a5b5a564_Z2r6wan.webp) ![View Meghan Mehta's profile](https://developer.android.com/static/blog/assets/meghan_d663ed9c69_e0a5b5a564_Z2r6wan.webp)
Continue reading
- ![](https://developer.android.com/static/blog/assets/0420_Compose_1_11_Strapi_812f851abd_WuQ5h.webp) [![View Meghan Mehta's profile](https://developer.android.com/static/blog/assets/meghan_d663ed9c69_e0a5b5a564_Z2r6wan.webp)](https://developer.android.com/blog/authors/meghan-mehta.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [What's new in the Jetpack Compose November '26 release](https://developer.android.com/blog/posts/jetpack-compose-november-2026-release.md.txt)

  [Meghan Mehta](https://developer.android.com/blog/authors/meghan-mehta.md.txt)


  The Jetpack Compose November '26 release is stable! This release brings version 1.13 across core Compose modules (see the full BOM mapping), introducing updates to text, graphics, layouts, performance, and more---along with a few important deprecations and behavior changes to be aware of.

  November 18, 2026 10 min read
  - [#Adaptive \& Differentiated](https://developer.android.com/blog/topics/adaptive-and-differentiated.md.txt)
- ![](https://developer.android.com/static/blog/assets/Strapi_12_28_26_1_c4a6059682_QHttS.webp) [![View Bram Bonné's profile](https://developer.android.com/static/blog/assets/unnamed_36_9de586e13b_Z2f8V4J.webp)](https://developer.android.com/blog/authors/bram-bonne.md.txt)[![View Sebastian Poreba's profile](https://developer.android.com/static/blog/assets/IMG_20260405_130722_dccd84bda6_Z2drvae.webp)](https://developer.android.com/blog/authors/sebastian-poreba.md.txt)[![View Shuaibo Huang's profile](https://developer.android.com/static/blog/assets/unnamed_38_f089ad0c15_2gy4WN.webp)](https://developer.android.com/blog/authors/shuaibo-huang.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Securing Android's network connections for the quantum era](https://developer.android.com/blog/posts/securing-androids-network-connections-for-the-quantum-era.md.txt)

  [Bram Bonné](https://developer.android.com/blog/authors/bram-bonne.md.txt), [Sebastian Poreba](https://developer.android.com/blog/authors/sebastian-poreba.md.txt), [Shuaibo Huang](https://developer.android.com/blog/authors/shuaibo-huang.md.txt)


  We are upgrading Android's network stack to be quantum-resistant to help protect users against future quantum computing threats.
  December 29, 2026 3 min read
  - [#Android Security](https://developer.android.com/blog/topics/android-security.md.txt)
- ![](https://developer.android.com/static/blog/assets/Timed_Garbage_strapi_83efb00db9_19jIPH.webp) [![View Richard Uhler's profile](https://developer.android.com/static/blog/assets/Code_Generated_Image_ca4815efd8_1BGS8B.webp)](https://developer.android.com/blog/authors/richard-uhler.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [How it works: time-based garbage collection triggering](https://developer.android.com/blog/posts/time-based-garbage-collection-triggering.md.txt)

  [Richard Uhler](https://developer.android.com/blog/authors/richard-uhler.md.txt)


  Android is fundamentally changing the way garbage collection is triggered in apps managed by the Android Runtime (ART).
  December 17, 2026 19 min read
  - [#Performance](https://developer.android.com/blog/topics/performance.md.txt)
  - [#Memory](https://developer.android.com/blog/topics/memory.md.txt)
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