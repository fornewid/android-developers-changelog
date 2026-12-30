---
title: https://developer.android.com/blog/posts/whats-new-in-the-jetpack-compose-december-release
url: https://developer.android.com/blog/posts/whats-new-in-the-jetpack-compose-december-release
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[Product News](https://developer.android.com/blog/categories/product-news.md.txt)

# What's new in the Jetpack Compose December '25 release

6 min read ![](https://developer.android.com/static/blog/assets/jetpack_Compose_99733114d6_1iREVR.webp) 03 Dec 2025 [![View Nick Butcher's profile](https://developer.android.com/static/blog/assets/Nick_Butcher_5393f4552a_2d47S.webp)](https://developer.android.com/blog/authors/nick-butcher.md.txt) [Nick Butcher](https://developer.android.com/blog/authors/nick-butcher.md.txt) Product Manager Today, the [Jetpack Compose December '25 release](https://developer.android.com/jetpack/androidx/releases/compose.md.txt) is stable. This contains version 1.10 of the core Compose modules and version 1.4 of Material 3 (see the full [BOM mapping](https://developer.android.com/develop/ui/compose/bom/bom-mapping.md.txt)), adding new features and major performance improvements.

To use today's release, upgrade your Compose BOM version to `2025.12.00`:

```
implementation(platform("androidx.compose:compose-bom:2025.12.00"))
```

## **Performance improvements**

We know that the runtime performance of your app is hugely important to you and your users, so performance has been a major priority for the Compose team. This release brings a number of improvements---and you get them all by just upgrading to the latest version. Our internal scroll benchmarks show that Compose now matches the performance you would see if using Views:
![](https://developer.android.com/static/blog/assets/janky_a31ad00e7e_CmwsW.webp)

*Scroll performance benchmark comparing Views and Jetpack Compose across different versions of Compose*

### **Pausable composition in lazy prefetch**

Pausable composition in lazy prefetch is now enabled by default. This is a fundamental change to how the Compose runtime schedules work, designed to significantly reduce jank during heavy UI workloads.

Previously, once a composition started, it had to run to completion. If a composition was complex, this could block the main thread for longer than a single frame, causing the UI to freeze. With pausable composition, the runtime can now "pause" its work if it's running out of time and resume the work in the next frame. This is particularly effective when used with lazy layout prefetch to prepare frames ahead of time. The Lazy layout [CacheWindow](https://developer.android.com/reference/kotlin/androidx/compose/foundation/lazy/package-summary.md.txt#rememberLazyListState(androidx.compose.foundation.lazy.layout.LazyLayoutCacheWindow,kotlin.Int,kotlin.Int)) APIs introduced in Compose 1.9 are a great way to prefetch more content and benefit from pausable composition to produce much smoother UI performance.
![](https://developer.android.com/static/blog/assets/pausable_b582aa09f6_Z1jmadD.webp)

*Pausable composition combined with Lazy prefetch help reduce jank*

We've also optimized performance elsewhere, with improvements to `Modifier.onPlaced`, `Modifier.onVisibilityChanged`, and other modifier implementations. We'll continue to invest in improving the performance of Compose.

## **New features**

### **Retain**

Compose offers a number of APIs to hold and manage state across different lifecycles; for example, `remember` persists state across compositions, and `rememberSavable`/`rememberSerializable` to persist across activity or process recreation. [`retain`](https://developer.android.com/reference/kotlin/androidx/compose/runtime/retain/package-summary.md.txt#retain(kotlin.Function0)) is a new API that sits between these APIs, enabling you to persist values across configuration changes without being serialized, but not across process death. As `retain` does not serialize your state, you can persist objects like lambda expressions, flows, and large objects like bitmaps, which cannot be easily serialized. For example, you may use `retain` to manage a media player (such as ExoPlayer) to ensure that media playback doesn't get interrupted by a configuration change.

```
@Composable

fun MediaPlayer() {

    val applicationContext = LocalContext.current.applicationContext

    val exoPlayer = retain { ExoPlayer.Builder(applicationContext).apply { ... }.build() }

    ...

}
```

We want to extend our thanks to the AndroidDev community (especially the [Circuit](https://slackhq.github.io/circuit) team), who have influenced and contributed to the design of this feature.

### **Material 1.4**

Version 1.4.0 of the `material3` library adds a number of new components and enhancements:

- `TextField` now offers an experimental `TextFieldState` based version, which provides a [more robust](https://developer.android.com/develop/ui/compose/text/user-input.md.txt) method for managing text's state. In addition, new [`SecureTextField`](https://developer.android.com/reference/kotlin/androidx/compose/material3/package-summary.md.txt#OutlinedSecureTextField(androidx.compose.foundation.text.input.TextFieldState,androidx.compose.ui.Modifier,kotlin.Boolean,androidx.compose.ui.text.TextStyle,androidx.compose.material3.TextFieldLabelPosition,kotlin.Function1,kotlin.Function0,kotlin.Function0,kotlin.Function0,kotlin.Function0,kotlin.Function0,kotlin.Function0,kotlin.Boolean,androidx.compose.foundation.text.input.InputTransformation,androidx.compose.foundation.text.input.TextObfuscationMode,kotlin.Char,androidx.compose.foundation.text.KeyboardOptions,androidx.compose.foundation.text.input.KeyboardActionHandler,kotlin.Function2,androidx.compose.ui.graphics.Shape,androidx.compose.material3.TextFieldColors,androidx.compose.foundation.layout.PaddingValues,androidx.compose.foundation.interaction.MutableInteractionSource)) and [`OutlinedSecureTextField`](https://developer.android.com/reference/kotlin/androidx/compose/material3/package-summary.md.txt#OutlinedSecureTextField(androidx.compose.foundation.text.input.TextFieldState,androidx.compose.ui.Modifier,kotlin.Boolean,androidx.compose.ui.text.TextStyle,androidx.compose.material3.TextFieldLabelPosition,kotlin.Function1,kotlin.Function0,kotlin.Function0,kotlin.Function0,kotlin.Function0,kotlin.Function0,kotlin.Function0,kotlin.Boolean,androidx.compose.foundation.text.input.InputTransformation,androidx.compose.foundation.text.input.TextObfuscationMode,kotlin.Char,androidx.compose.foundation.text.KeyboardOptions,androidx.compose.foundation.text.input.KeyboardActionHandler,kotlin.Function2,androidx.compose.ui.graphics.Shape,androidx.compose.material3.TextFieldColors,androidx.compose.foundation.layout.PaddingValues,androidx.compose.foundation.interaction.MutableInteractionSource)) variants are now offered. The material `Text` composable now supports autoSize behaviour.
- The carousel component now offers a new [`HorizontalCenteredHeroCarousel`](https://developer.android.com/reference/kotlin/androidx/compose/material3/carousel/package-summary.md.txt#HorizontalCenteredHeroCarousel(androidx.compose.material3.carousel.CarouselState,androidx.compose.ui.Modifier,androidx.compose.ui.unit.Dp,androidx.compose.ui.unit.Dp,androidx.compose.foundation.gestures.TargetedFlingBehavior,kotlin.Boolean,androidx.compose.ui.unit.Dp,androidx.compose.ui.unit.Dp,androidx.compose.foundation.layout.PaddingValues,kotlin.Function2)) [variant](https://m3.material.io/components/carousel/specs).
- [`TimePicker`](https://developer.android.com/reference/kotlin/androidx/compose/material3/package-summary.md.txt?_gl=1*1h4dj5y*_up*MQ..*_ga*NDE1MzI0NzAwLjE3NjQ2MTM1MzU.*_ga_6HH9YJMN9M*czE3NjQ2MTM1MzQkbzEkZzAkdDE3NjQ2MTM1MzQkajYwJGwwJGgxODIyOTM4OTMy#TimePicker(androidx.compose.material3.TimePickerState,androidx.compose.ui.Modifier,androidx.compose.material3.TimePickerColors,androidx.compose.material3.TimePickerLayoutType)) now supports switching between the picker and input modes.
- A [vertical drag handle](https://developer.android.com/reference/kotlin/androidx/compose/material3/package-summary.md.txt#VerticalDragHandle(androidx.compose.ui.Modifier,androidx.compose.material3.DragHandleSizes,androidx.compose.material3.DragHandleColors,androidx.compose.material3.DragHandleShapes,androidx.compose.foundation.interaction.MutableInteractionSource)) helps users to change an adaptive pane's size and/or position.

![](https://developer.android.com/static/blog/assets/centered_hero_carousel_9ef806cd6e_Z2maLTx.webp)

*Horizontal centered hero carousel*

Note that [Material 3 Expressive](https://m3.material.io/blog/building-with-m3-expressive) APIs continue to be developed in the alpha releases of the `material3` library. To learn more, see this recent talk:
[Video](https://www.youtube.com/watch?v=t9rrsqfB2tM)

## **New animation features**

We continue to expand on our animation APIs, including updates for customizing shared element animations.

### **Dynamic shared elements**

By default, `sharedElement()` and `sharedBounds()` animations attempt to animate

layout changes whenever a matching key is found in the target state. However, you may want to disable this animation dynamically based on certain conditions, such as the direction of navigation or the current UI state.

To control whether the shared element transition occurs, you can now customize the `SharedContentConfig` passed to `rememberSharedContentState()`. The `isEnabled` property determines if the shared element is active.

```
SharedTransitionLayout {

        val transition = updateTransition(currentState)

        transition.AnimatedContent { targetState ->

            // Create the configuration that depends on state changing.

            fun animationConfig() : SharedTransitionScope.SharedContentConfig {

                return object : SharedTransitionScope.SharedContentConfig {

                    override val SharedTransitionScope.SharedContentState.isEnabled: Boolean

                        get() =

                            // determine whether to perform a shared element transition

                }

            }

}
```

See the [documentation](https://developer.android.com/develop/ui/compose/animation/shared-elements/customize.md.txt#dynamic-enable-disable) for more.

### **Modifier.skipToLookaheadPosition()**

A new modifier, [`Modifier.skipToLookaheadPosition()`](https://developer.android.com/reference/kotlin/androidx/compose/animation/SharedTransitionScope.md.txt#(androidx.compose.ui.Modifier).skipToLookaheadPosition(kotlin.Function0)), has been added in this release, which keeps the final position of a composable when performing shared element animations. This allows for performing transitions like "reveal" type animation, as can be seen in the Androidify sample with the progressive reveal of the camera. See the video tip here for more information:
[Video](https://www.youtube.com/watch?v=0moEXBqNDZI)

### **Initial velocity in shared element transitions**

This release adds a new shared element transition API, `prepareTransitionWithInitialVelocity`, which lets you pass an initial velocity (e.g. from a gesture) to a shared element transition:

```
Modifier.fillMaxSize()

    .draggable2D(

        rememberDraggable2DState { offset += it },

        onDragStopped = { velocity ->

            // Set up the initial velocity for the upcoming shared element

            // transition.

            sharedContentStateForDraggableCat

                ?.prepareTransitionWithInitialVelocity(velocity)

            showDetails = false

        },

    )
```
![](https://developer.android.com/static/blog/assets/fling_shared_0611ccdf1b_Z1wXdey.webp)

*A shared element transition that starts with an initial velocity from a gesture*

### **Veiled transitions**

[`EnterTransition`](https://developer.android.com/reference/kotlin/androidx/compose/animation/EnterTransition.md.txt) and [`ExitTransition`](https://developer.android.com/reference/kotlin/androidx/compose/animation/ExitTransition.md.txt?_gl=1*1m00og2*_up*MQ..*_ga*MjU3NDMyNzc5LjE3NjQ2MTE4NjM.*_ga_6HH9YJMN9M*czE3NjQ2MTE4NjMkbzEkZzAkdDE3NjQ2MTE4NjMkajYwJGwwJGgxMTk2NzM1MDk0) define how an [`AnimatedVisibility`](https://developer.android.com/reference/kotlin/androidx/compose/animation/package-summary.md.txt#AnimatedVisibility(kotlin.Boolean,androidx.compose.ui.Modifier,androidx.compose.animation.EnterTransition,androidx.compose.animation.ExitTransition,kotlin.String,kotlin.Function1))/[`AnimatedContent`](https://developer.android.com/reference/kotlin/androidx/compose/animation/package-summary.md.txt?_gl=1*18ofha4*_up*MQ..*_ga*MjU3NDMyNzc5LjE3NjQ2MTE4NjM.*_ga_6HH9YJMN9M*czE3NjQ2MTE4NjMkbzEkZzAkdDE3NjQ2MTIyMjEkajYwJGwwJGgxMTk2NzM1MDk0#AnimatedContent(kotlin.Any,androidx.compose.ui.Modifier,kotlin.Function1,androidx.compose.ui.Alignment,kotlin.String,kotlin.Function1,kotlin.Function2)) composable appears or disappears. A new experimental veil option allows you to specify a color to veil or scrim content; e.g., fading in/out a semi-opaque black layer over content:
![](https://developer.android.com/static/blog/assets/veil_2_a4f7244888_2ifunn.webp)

*Veiled animated content -- note the semi-opaque veil (or scrim) over the grid content during the animation*

```
AnimatedContent(

    targetState = page,

    modifier = Modifier.fillMaxSize().weight(1f),

    transitionSpec = {

        if (targetState > initialState) {

            (slideInHorizontally { it } togetherWith

                    slideOutHorizontally { -it / 2 } + veilOut(targetColor = veilColor))

        } else {

            slideInHorizontally { -it / 2 } +

                    unveilIn(initialColor = veilColor) togetherWith slideOutHorizontally { it }

        }

    },

) { targetPage ->

    ...

}
```

## **Upcoming changes**

### **Deprecation of Modifier.onFirstVisible**

Compose 1.9 introduced [`Modifier.onVisibilityChanged`](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.md.txt#%28androidx.compose.ui.Modifier%29.onVisibilityChanged%28kotlin.Long,kotlin.Float,androidx.compose.ui.layout.LayoutBoundsHolder,kotlin.Function1%29) and [`Modifier.onFirstVisible`](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.md.txt#%28androidx.compose.ui.Modifier%29.onFirstVisible%28kotlin.Long,kotlin.Float,androidx.compose.ui.layout.LayoutBoundsHolder,kotlin.Function0%29). After reviewing your feedback, it became apparent that the contract of `Modifier.onFirstVisible` was not possible to honor deterministically; specifically, when an item **first** becomes visible. For example, a Lazy layout may dispose of items that scroll out of the viewport, and then compose them again if they scroll back into view. In this circumstance, the `onFirstVisible` callback would fire again, as it is a newly composed item. Similar behavior would also occur when navigating back to a previously visited screen containing `onFirstVisible`. As such, we have decided to deprecate this modifier in the **next** Compose release (1.11) and recommend migrating to `onVisibilityChanged`. See the [documentation](https://developer.android.com/develop/ui/compose/layouts/visibility-modifiers.md.txt) for more information.

### **Coroutine dispatch in tests**

We plan to change coroutine dispatch in tests to improve test flakiness and catch more issues. Currently, tests use the `UnconfinedTestDispatcher`, which differs from production behavior; e.g., [effects](https://developer.android.com/develop/ui/compose/side-effects.md.txt) may run immediately rather than being enqueued. In a future release, we plan to introduce a new API that uses `StandardTestDispatcher` by default to match production behaviours. You can try the new behavior **now** in 1.10:

```
@get:Rule // also createAndroidComposeRule, createEmptyComposeRule

val rule = createComposeRule(effectContext = StandardTestDispatcher())
```

Using the `StandardTestDispatcher` will queue tasks, so you must use synchronization mechanisms like `composeTestRule.waitForIdle()` or `composeTestRule.runOnIdle()`. If your test uses `runTest`, you must ensure that `runTest` and your Compose rule share the same `StandardTestDispatcher` instance for synchronization.

```
// 1. Create a SINGLE dispatcher instance

val testDispatcher = StandardTestDispatcher()



// 2. Pass it to your Compose rule

@get:Rule

val composeRule = createComposeRule(effectContext = testDispatcher)



@Test

// 3. Pass the *SAME INSTANCE* to runTest

fun myTest() = runTest(testDispatcher) {

    composeRule.setContent { /* ... */ }

}
```

## **Tools**

Great APIs deserve great tools, and [Android Studio](http://d.android.com/studio) has a number of recent additions for Compose developers:

- [**Transform UI**](https://developer.android.com/studio/preview/features.md.txt#iterate-ui-agent): Iterate on your designs by right clicking on the `@Preview`, selecting Transform UI, and then describing the change in natural language.
- [**Generate** `@Preview`](https://developer.android.com/studio/preview/features.md.txt#ui-tools-setup): Right-click on a composable and select **Gemini \> Generate \[Composable name\] Preview**.
- [**Customize Material Symbols**](https://developer.android.com/studio/preview/features.md.txt#material-symbols-support) with new support for icon variations in the Vector Asset wizard.
- [**Generate code from a screenshot**](https://developer.android.com/studio/preview/features.md.txt#screen-to-code-agent) or ask Gemini to [match your existing UI to a target image](https://developer.android.com/studio/preview/features.md.txt#match-ui-agent). This can be combined with remote [MCP support](https://developer.android.com/studio/preview/features.md.txt#remote-mcp) e.g. to connect to a Figma file and generate Compose UI from designs.
- [**Fix UI quality issues**](https://developer.android.com/studio/preview/features.md.txt#find-and-fix-ui-quality-issues) audits your UI for common problems, such as accessibility issues, and then proposes fixes.

To see these tools in action, watch this recent demonstration:
[Video](https://www.youtube.com/watch?v=jTlW8JeCClA)

## **Happy Composing**

We continue to invest in Jetpack Compose to provide you with the APIs and tools you need to create beautiful, rich UIs. We value your input, so please share your feedback on these changes or what you'd like to see next in our [issue tracker](https://issuetracker.google.com/issues/new?component=612128).
Written by:

-

  ## [Nick Butcher](https://developer.android.com/blog/authors/nick-butcher.md.txt)

  ###### Product Manager

  [read_more
  View profile](https://developer.android.com/blog/authors/nick-butcher) ![View Nick Butcher's profile](https://developer.android.com/static/blog/assets/Nick_Butcher_5393f4552a_2d47S.webp) ![View Nick Butcher's profile](https://developer.android.com/static/blog/assets/Nick_Butcher_5393f4552a_2d47S.webp)
Continue reading
- ![](https://developer.android.com/static/blog/assets/Social_Android_Jetpack_Compose_January_24_ba31d9063b_ZrjgNw.webp) [![View Nick Butcher's profile](https://developer.android.com/static/blog/assets/Nick_Butcher_5393f4552a_2d47S.webp)](https://developer.android.com/blog/authors/nick-butcher.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [What's new in the Jetpack Compose August '26 release](https://developer.android.com/blog/posts/what-s-new-in-the-jetpack-compose-august-26-release.md.txt)

  [Nick Butcher](https://developer.android.com/blog/authors/nick-butcher.md.txt)


  Today, the Jetpack Compose August '26 release is stable!
  August 11, 2026 5 min read
  - [#Jetpack Compose](https://developer.android.com/blog/topics/jetpack-compose.md.txt)
- ![](https://developer.android.com/static/blog/assets/Jetpack_compose_Strapi_123481f79e_Z6XDT1.webp) [![View Rebecca Franks's profile](https://developer.android.com/static/blog/assets/unnamed_12_b05cc1bf55_Z1XnKqa.webp)](https://developer.android.com/blog/authors/rebecca-franks.md.txt)[![View Nick Butcher's profile](https://developer.android.com/static/blog/assets/Nick_Butcher_5393f4552a_2d47S.webp)](https://developer.android.com/blog/authors/nick-butcher.md.txt)[![View Loryn Hairston's profile](https://developer.android.com/static/blog/assets/unnamed_13_777347786d_24gdiI.webp)](https://developer.android.com/blog/authors/loryn-hairston.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Celebrating 5 years of Jetpack Compose](https://developer.android.com/blog/posts/celebrating-5-years-of-jetpack-compose.md.txt)

  [Rebecca Franks](https://developer.android.com/blog/authors/rebecca-franks.md.txt), [Nick Butcher](https://developer.android.com/blog/authors/nick-butcher.md.txt), [Loryn Hairston](https://developer.android.com/blog/authors/loryn-hairston.md.txt)


  Today, we officially celebrate five years since the release of Jetpack Compose 1.0. From version 1.0, announced on July 28th, 2021, to our latest 1.11 release, we've seen the APIs evolve significantly over the years, and we're taking a moment to celebrate.
  July 28, 2026 4 min read
- ![](https://developer.android.com/static/blog/assets/Compose_first_Meta_04fd0498ba_21k6io.webp) [![View Nick Butcher's profile](https://developer.android.com/static/blog/assets/Nick_Butcher_5393f4552a_2d47S.webp)](https://developer.android.com/blog/authors/nick-butcher.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Android UI Development is Compose First](https://developer.android.com/blog/posts/android-ui-development-is-compose-first.md.txt)

  [Nick Butcher](https://developer.android.com/blog/authors/nick-butcher.md.txt)


  In the almost-5-years since Jetpack Compose launched, we've invested in bringing you all the features, performance and tools that you need to build amazing UIs across the variety of Android devices.
  May 19, 2026 2 min read
  - [#Adaptive \& Differentiated](https://developer.android.com/blog/topics/adaptive-and-differentiated.md.txt)
- ![](https://developer.android.com/static/blog/assets/Strapi_12_28_26_1_c4a6059682_QHttS.webp) [![View Bram Bonné's profile](https://developer.android.com/static/blog/assets/unnamed_36_9de586e13b_Z2f8V4J.webp)](https://developer.android.com/blog/authors/bram-bonne.md.txt)[![View Sebastian Poreba's profile](https://developer.android.com/static/blog/assets/IMG_20260405_130722_dccd84bda6_Z2drvae.webp)](https://developer.android.com/blog/authors/sebastian-poreba.md.txt)[![View Shuaibo Huang's profile](https://developer.android.com/static/blog/assets/unnamed_38_f089ad0c15_2gy4WN.webp)](https://developer.android.com/blog/authors/shuaibo-huang.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Securing Android's network connections for the quantum era](https://developer.android.com/blog/posts/securing-androids-network-connections-for-the-quantum-era.md.txt)

  [Bram Bonné](https://developer.android.com/blog/authors/bram-bonne.md.txt), [Sebastian Poreba](https://developer.android.com/blog/authors/sebastian-poreba.md.txt), [Shuaibo Huang](https://developer.android.com/blog/authors/shuaibo-huang.md.txt)


  We are upgrading Android's network stack to be quantum-resistant to help protect users against future quantum computing threats.
  December 29, 2026 3 min read
  - [#Android Security](https://developer.android.com/blog/topics/android-security.md.txt)
Stay in the loop


Get the latest Android development insights delivered to your inbox
weekly.
[mail
Subscribe](https://developer.android.com/subscribe) ![A 3D illustration of the Android mascot, wearing a jetpack that's emitting a large cloud of bubbles](https://developer.android.com/static/blog/assets/rocket-android.CVJQZOf1_1zVtXW.webp)