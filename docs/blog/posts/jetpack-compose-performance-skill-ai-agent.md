---
title: https://developer.android.com/blog/posts/jetpack-compose-performance-skill-ai-agent
url: https://developer.android.com/blog/posts/jetpack-compose-performance-skill-ai-agent
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[How-tos](https://developer.android.com/blog/categories/how-tos.md.txt)

# Catching Jetpack Compose performance gotchas with your AI coding agent

10 min read ![](https://developer.android.com/static/blog/assets/blog_hero_2000x1000_f8bfada59e_ZCw5m0.webp) 15 Dec 2026 [![View Rebecca Franks's profile](https://developer.android.com/static/blog/assets/unnamed_12_b05cc1bf55_Z1XnKqa.webp)](https://developer.android.com/blog/authors/rebecca-franks.md.txt) [Rebecca Franks](https://developer.android.com/blog/authors/rebecca-franks.md.txt) Developer Relations Engineer On a modern 120 Hz Android phone, your app gets roughly 8.3 milliseconds to produce each frame. Meet that metric every time and everything feels smooth. Miss it, and your users feel the stutter right away.

To help catch those subtle frame-dropping issues, we built the official [`jetpack-compose-performance skill`](https://github.com/android/skills/tree/main/jetpack-compose/jetpack-compose-performance). It teaches your AI coding agent how to inspect and refactor Compose UI with up-to-date framework knowledge, spotting tricky problems like backwards writes hiding inside a layout callback or animated values accidentally read during composition that are easy to miss when you're trying to ship a new feature.

While many of us already use AI coding agents to review and clean up Compose code, out-of-the-box agents without the skill often run into common pitfalls with Compose performance:

- **They still repeat outdated Compose advice.** Ask an unguided agent to optimize a screen today and there's a good chance it will sprinkle `@Immutable` on every data class or suggest wrapping every List in ImmutableList. With [Strong Skipping Mode](https://developer.android.com/develop/ui/compose/performance/stability/strongskipping.md.txt)enabled in modern Compose, that kind of churn is often unnecessary, and in some cases can actually make things slower.
- **They take the path of least resistance,**which is why sometimes the code they produce is not the most optimal.
- **They often stop too early.** Agents often find the first obvious issue in a file, fix it, see the build go green, and call it a day, leaving two or three real frame-dropping bottlenecks sitting right below it.

[Video](https://www.youtube.com/watch?v=v3C9uNATfx8)

In this post, we'll look at how to set the skill up in seconds, walk through three real performance bugs it caught in our Androidify sample app, and share what happened when our internal Google Photos and Google Health teams used it on production code.

Let's dive in!

## Getting started

First, install the [**Android CLI**](http://goo.gle/android-cli.). Once you have it, you can add the jetpack-compose-performance skill straight to your project with one command:

```bash
# Add the Jetpack Compose performance skill
$ android skills add jetpack-compose-performance


# Or list the full set of official Android developer skills and choose which to install
$ android skills list
```

That drops the skill into your workspace so your coding agent can pick it up automatically whenever you're working on Compose UI. From there, try asking your agent something like:
> *Audit this app for Compose performance issues, and explain each finding with a before and after fix.*

Before the skill dives into individual composables, it reminds your agent to check the big-picture basics first (making sure you're testing Release builds, keeping R8 enabled, and setting up Baseline Profiles for key user flows). Then, it walks systematically through **7 areas of Compose UI performance**:

1. State, snapshots, and stability
2. Layouts and measurement
3. Lazy layouts
4. Animations and transitions
5. Effects and lifecycle
6. Graphics and custom drawing
7. Custom modifiers

## Putting it to the test on Androidify

To see how the skill holds up on a real codebase, we tested it on [**Androidify**](https://github.com/android/androidify), our open-source Compose sample app. Androidify was built to showcase modern Compose patterns and already ships with R8, Baseline Profiles, and Modifier.Node custom modifiers, so we wanted to see what the agent would still uncover.

Turns out, quite a bit! Here are three of my top fixes the skill found in Androidify:

### 1. Fixing a backwards write (and a 1-frame jump) in DancingBotHeadlineText

On Androidify's home screen, `DancingBotHeadlineText` displays an auto-sized headline with a cute animated Android bot sitting inline inside the text.
![](https://developer.android.com/static/blog/assets/blog_resize_before_after_16x9_56dbbb8c3e_Z2as1n1.webp)

To keep the bot proportional to the headline text, the composable stored `placeHolderSize` in `mutableStateOf(220.sp)`, read it during **Composition** to configure `Placeholder(...)`, and then updated that same state inside `BasicText`'s `onTextLayout` callback, which runs during **Layout**:

```kotlin
// Before: reads placeHolderSize in Composition, then writes to it in Layout
var placeHolderSize by remember {
    mutableStateOf(220.sp)
}
val inlineContent = mapOf(
    animatedBot to InlineTextContent(
        Placeholder(
            width = placeHolderSize,          // 1. Read during Composition
            height = placeHolderSize,
            placeholderVerticalAlign = PlaceholderVerticalAlign.TextCenter,
        ),
    ) {
        DancingBot(...)
    },
)


BasicText(
    text = text,
    style = MaterialTheme.typography.titleLarge,
    autoSize = TextAutoSize.StepBased(maxFontSize = 220.sp),
    maxLines = 5,
    onTextLayout = { result ->
        // 2. Written in Layout -> invalidates Composition and forces another pass!
        placeHolderSize = result.layoutInput.style.fontSize * 3.5f
    },
    inlineContent = inlineContent,
)
```

This looks harmless enough at first glance. The problem is that writing back to state that Composition already read in the same frame is a classic [**backwards write**](https://developer.android.com/develop/ui/compose/performance/backwards-write.md.txt). Whenever the container resizes, Compose draws Frame 1 using the *stale* bot size (232dp instead of 180dp), so the bot briefly overlaps the words around it, and then has to kick off a second recomposition pass just to snap to the right size on Frame 2.

The fix is to remove the `MutableState` and `onTextLayout` callback completely and use contextual **em units** (3.5.em) instead. Compose resolves em directly against the auto-sized font size during text layout, eliminating extra state, recomposition loops, and ensuring the bot appears at the correct size on Frame 1:

```kotlin
// After: contextual em sizing resolves during text layout with zero extra state
val inlineContent = mapOf(
    animatedBot to InlineTextContent(
        Placeholder(
            width = 3.5.em,
            height = 3.5.em,
            placeholderVerticalAlign = PlaceholderVerticalAlign.TextCenter,
        ),
    ) {
        DancingBot(...)
    },
)


BasicText(
    text = text,
    style = MaterialTheme.typography.titleLarge,
    autoSize = TextAutoSize.StepBased(maxFontSize = 220.sp),
    maxLines = 5,
    inlineContent = inlineContent,
)
```

See the full change in [Androidify PR #220](https://github.com/android/androidify/pull/220).

### 2. Deferring an animated size read to Draw in ColorSplashTransition

Androidify plays a fun circular color splash when transitioning between screens, driven by an Animatable that expands the circle across the viewport.
![](https://developer.android.com/static/blog/assets/blog_color_splash_16x9_93889e318b_211AXK.webp)

Here is what the code looked like before:

```kotlin
// Before: reads sizeAnimation.value during Composition -> recomposes & re-measures every frame
val currentSize = sizeAnimation.value
Box(
    modifier = Modifier
        .size(currentSize)
        .drawBehind {
            translate(startPoint.x.toFloat(), startPoint.y.toFloat()) {
                translate(-size.width / 2f, -size.height / 2f) {
                    drawCircle(
                        color = color,
                        radius = currentSize.width.value,
                    )
                }
            }
        },
)
```

Because `sizeAnimation.value` was read directly inside the composable body and handed to `Modifier.size(currentSize)`, every single animation tick forced Compose to run **Composition** , **Layout** , and **Drawing** all over again, even though all we really wanted to do was draw a bigger circle!

Here's the updated version using Draw-phase deferral:

```kotlin
// After: keeps a stable size and reads sizeAnimation.value inside drawBehind
Box(
    modifier = Modifier
        .fillMaxSize()
        .drawBehind {
            drawCircle(
                color = color,
                radius = sizeAnimation.value.width.value,
                center = Offset(startPoint.x.toFloat(), startPoint.y.toFloat()),
            )
        },
)
```

By giving the Box a fixed `Modifier.fillMaxSize()` and reading `sizeAnimation.value` only inside `drawBehind`, Compose skips Composition and Layout completely on every frame of the animation and just redraws the circle. See the full change in [Androidify PR #226](https://github.com/android/androidify/pull/226).

### 3. Swapping Modifier.rotate(...) for Modifier.graphicsLayer { } in ImageRenderer

This third one is a pattern I see *a lot * in Compose apps (and I've definitely written it myself before!). On Androidify's results customization screen, the bot image smoothly rotates when you switch styles.

The original code used Kotlin's by delegate on `animateFloatAsState(...)` and passed the float into `Modifier.rotate(...)`:

```kotlin
// Before: `by` unwraps the animated float in Composition for Modifier.rotate
val rotationAnimation by animateFloatAsState(
    targetValue = exportImageCanvas.imageRotation,
    label = "rotation",
    animationSpec = MaterialTheme.motionScheme.slowEffectsSpec(),
)


Box(
    modifier = Modifier
        .fillMaxSize()
        .layout { ... }
        .then(safeAnimateBounds)
        .rotate(rotationAnimation),
)
```

Since `Modifier.rotate(Float)` takes a plain value rather than a lambda, unwrapping `rotationAnimation` with by forces a read during Composition. That means the whole container recomposes on every single frame of the rotation.

The fix is to hold onto the State object `(val rotationAnimation = ...)` and read .`value` inside the lambda form of `Modifier.graphicsLayer { }`:

```kotlin
// After: holds State<Float> and reads .value inside graphicsLayer { }
val rotationAnimation = animateFloatAsState(
    targetValue = exportImageCanvas.imageRotation,
    label = "rotation",
    animationSpec = MaterialTheme.motionScheme.slowEffectsSpec(),
)


Box(
    modifier = Modifier
        .fillMaxSize()
        .layout { ... }
        .then(safeAnimateBounds)
        .graphicsLayer { rotationZ = rotationAnimation.value },
)
```

Now Compose updates rotationZ directly on the graphics layer during the Draw phase with zero recompositions per frame. You can read more about what modifiers execute in which phase in [Modifier breakdown by phase documentation](https://developer.android.com/develop/ui/compose/performance/modifier-phases.md.txt). See the full change in [Androidify PR #227](https://github.com/android/androidify/pull/227).

What I appreciated just as much as the bugs the skill found was **what it left alone** . Androidify already uses modern `Modifier.Node` custom modifiers and keeps small helper classes cleanly structured. Because the skill teaches the agent how Strong Skipping Mode works, it didn't clutter our diff with unnecessary `@Immutable` annotations or pointless refactors.

## How Google Photos and Google Health used it

Before publishing `jetpack-compose-performance` externally, we piloted it across several of Google's own Android apps, including **Google Photos** and **Google Health**, in both automated code reviews and deeper codebase audits.

On theGoogle Photos team, engineers enabled the skill to review incoming Compose changes. It caught real issues that can be hard to spot in a diff, including backwards writes from reading scroll or layout state back into composition, overly broad recomposition scopes where an entire screen was recomposing for a single child component, missing lazy list keys and content types, and allocations tucked inside `drawBehind`.

For example, one catch in code review was a subtle backwards write that looks completely reasonable at first glance: checking `scrollState.maxValue > 0` to enable scrolling on a sheet:

```kotlin
// Before: scrollState.maxValue is computed during Layout.
// Reading it during Composition creates a Composition Read -> Layout Write backwards write.
val scrollState = rememberScrollState()
Column(
    modifier = Modifier.verticalScroll(
        state = scrollState,
        enabled = scrollState.maxValue > 0,
    )
)


// After: verticalScroll already no-ops cleanly when content fits on screen
val scrollState = rememberScrollState()
Column(
    modifier = Modifier.verticalScroll(state = scrollState)
)
```

Another common pattern the skill caught across reviews was narrowing composition invalidation scopes: moving asynchronous `collectAsStateWithLifecycle()` calls out of a screen root and into the small child composable that actually displays the state, so the rest of the screen skips recomposition completely.
![](https://developer.android.com/static/blog/assets/blog_quote_photos_16x9_c53b617278_Z1uDDe6.webp)

The Google Health team pointed the skill at the **entire Google Health mobile design system** for a full retrospective audit.

Auditing a shared design system is an effective use of this skill because every component is reused across multiple screens and scrolling lists, so any benefits in small reusable components improve across the whole app. That single run of the skill surfaced a shared skeleton loading indicator running an infinite animation frame loop even when nothing on screen was actively loading.

When the team implemented that skeleton loader fix, the on-device Perfetto results on a Pixel Fold Release build were huge:

- **100% of idle animation frames eliminated** , cutting 5-second idle main-thread CPU time from **1,370 ms down to 3 ms**
- **42.5% less main-thread CPU time** across an 8-second navigation flow (saving over a second of CPU time)
- **1.7x faster** `ListItem`**composition**

Here is a simplified version of that before and after pattern:

```kotlin
// Before: infinite shimmer ticks every frame even when nothing is loading,
// and onGloballyPositioned writes layout coordinates back into snapshot state.
@Composable
fun SkeletonContainer(content: @Composable () -> Unit) {
    val transition = rememberInfiniteTransition(label = "shimmer")
    val progress = transition.animateFloat(
        initialValue = 0f,
        targetValue = 1f,
        animationSpec = infiniteRepeatable(tween(1200, easing = LinearEasing)),
        label = "shimmerProgress",
    )
    var containerPos by remember { mutableStateOf(Offset.Zero) }


    Box(Modifier.onGloballyPositioned { containerPos = it.positionInRoot() }) {
        // Provide progress & containerPos to descendants
        content()
    }
}


// After: only run the infinite transition while active placeholders exist,
// and capture LayoutCoordinates with onPlaced to read on demand during Draw.
@Composable
fun SkeletonContainer(
    state: SkeletonLoaderState,
    content: @Composable () -> Unit,
) {
    val transition = rememberInfiniteTransition(label = "shimmer")
    val progress: State<Float> = if (state.hasActiveLoadingConsumers) {
        transition.animateFloat(
            initialValue = 0f,
            targetValue = 1f,
            animationSpec = infiniteRepeatable(tween(1200, easing = LinearEasing)),
            label = "shimmerProgress",
        )
    } else {
        ZeroProgress // static State<Float> returning 0f -> zero idle VSYNC wakeups
    }


    Box(Modifier.onPlaced { state.containerCoordinates = it }) {
        // Child draw modifiers read containerCoordinates?.positionInRoot() in Draw
        content()
    }
}
```

Even better, fixing performance issues also fixed a sneaky UX bug in their charts: reading animated chart progress during composition rebuilt the selection target list on every frame, which restarted `pointerInput` and silently canceled in-progress long presses during transitions. Moving those reads into `drawBehind` and reusing `Path` instances with `rewind()` fixed both the jank and the dropped gesture.
![](https://developer.android.com/static/blog/assets/blog_quote_health_16x9_0a72794e0d_NULax.webp)

## A quick reminder on AI-assisted performance work

Static code review is not a replacement for profiling. Real frame times depend on real user data, device hardware, images, and runtime behavior. Think of the skill like a teammate doing a first pass over your Compose code:

- **Review every diff yourself.** Double-check that refactored animations, state reads, and layouts still behave the way your UI expects, especially around edge cases.
- **Skip micro-optimizations on cold paths.** If a change makes a rarely used screen harder to read for negligible gain, leave it clean.
- **Verify on real devices.** For bigger changes, confirm the win with **Layout Inspector** (recomposition counts), the [profiler skill](https://github.com/android/skills/tree/main/profilers/android-profiler) and [command](https://developer.android.com/tools/agents/android-cli/commands/profiler.md.txt), **Perfetto traces** , and **Jetpack Macrobenchmark** on a Release build.

## Try it on your own app

Ready to see what the skill finds in your Compose screens?

1. Install the **Android CLI** at [goo.gle/android-cli](https://goo.gle/android-cli).

2. Add the skill to your project:

```bash
$ android skills add jetpack-compose-performance
```

3. Ask your coding agent to take a pass over one of your trickier screens, a scrolling list, or your shared design system components:
> *Audit \<YourScreen.kt\> across all 7 performance categories and walk me through any high-impact fixes.*

You can browse all of our official Android developer skills at [developer.android.com/tools/agents/android-skills](https://developer.android.com/tools/agents/android-skills.md.txt) or check out the open-source skill repository (and file issues or PRs!) on GitHub at [github.com/android/skills](https://github.com/android/skills).

Give it a spin and let us know what sneaky Compose gotchas it catches in your app. Happy optimizing!
Written by:

-

  ## [Rebecca Franks](https://developer.android.com/blog/authors/rebecca-franks.md.txt)

  ###### Developer Relations Engineer

  [read_more
  View profile](https://developer.android.com/blog/authors/rebecca-franks) ![View Rebecca Franks's profile](https://developer.android.com/static/blog/assets/unnamed_12_b05cc1bf55_Z1XnKqa.webp) ![View Rebecca Franks's profile](https://developer.android.com/static/blog/assets/unnamed_12_b05cc1bf55_Z1XnKqa.webp)
Continue reading
- ![](https://developer.android.com/static/blog/assets/ABL_167_Strapi_264096a359_1cAtKp.webp) [![View Dohyun Kim 's profile](https://developer.android.com/static/blog/assets/unnamed_9_32194bcd5a_1BsIwy.webp)](https://developer.android.com/blog/authors/dohyun-kim.md.txt) [How-tos](https://developer.android.com/blog/categories/how-tos.md.txt)

  ## [Vulkan: The Essential Standard for High-Performance Android Gaming](https://developer.android.com/blog/posts/vulkan-high-performance-android-gaming.md.txt)

  [Dohyun Kim](https://developer.android.com/blog/authors/dohyun-kim.md.txt)


  Vulkan is not just a replacement for older APIs; it is a fundamental shift in how software communicates with graphics hardware. By shifting direct control from the driver to the application, Vulkan empowers developers to unlock key advantages.
  December 2, 2026 5 min read
- ![](https://developer.android.com/static/blog/assets/1109_ABL_160_Ship_smarter_keep_rules_How_library_providers_can_unblock_app_level_DEX_code_optimization_1_44aba4f3cd_1kr2I.webp) [![View Breana Tate's profile](https://developer.android.com/static/blog/assets/Breana_Tate_24c1d03bf2_1PpSPG.webp)](https://developer.android.com/blog/authors/breana-tate.md.txt) [How-tos](https://developer.android.com/blog/categories/how-tos.md.txt)

  ## [Ship smarter keep rules: How library providers can unblock app-level DEX code optimization](https://developer.android.com/blog/posts/ship-smarter-keep-rules-unblock-dex-optimization.md.txt)

  [Breana Tate](https://developer.android.com/blog/authors/breana-tate.md.txt)


  As Android app and library developers, we all strive for the same goal: performant apps that provide a smooth user experience. A major part of that involves R8, Android's app optimizer. R8 improves app performance by removing unused code, and optimizing and obfuscating the rest.

  November 17, 2026 6 min read
  - [#Adaptive \& Differentiated](https://developer.android.com/blog/topics/adaptive-and-differentiated.md.txt)
- ![](https://developer.android.com/static/blog/assets/0817_Booking_assistant_agentic_cloud_Strapi_36710f6e0c_hrRjy.webp) [![View Jolanda Verhoef's profile](https://developer.android.com/static/blog/assets/jolanda_b0e2beee3e_1gwMmp.webp)](https://developer.android.com/blog/authors/jolanda-verhoef.md.txt) [How-tos](https://developer.android.com/blog/categories/how-tos.md.txt)

  ## [Build intelligent Android apps: In-app agentic workflows](https://developer.android.com/blog/posts/build-intelligent-android-apps-in-app-agentic-workflows.md.txt)

  [Jolanda Verhoef](https://developer.android.com/blog/authors/jolanda-verhoef.md.txt)


  Welcome back to the blog post series "Build intelligent Android apps" where you take a basic Android app and transform it into a personalized, intelligent, and agentic experience. In our previous post you learned how to connect to the intelligence system using AppFunctions.
  September 28, 2026 9 min read
  - [#Intelligent Apps](https://developer.android.com/blog/topics/intelligent-apps.md.txt)
- ![](https://developer.android.com/static/blog/assets/AFD_ABL_101_Media3_1_11_is_out_Strapi_bebd1c9efc_Zpob7z.webp) [![View Toni Heidenreich's profile](https://developer.android.com/static/blog/assets/profile_picture_6cdbf09ec9_Z1i2yxW.webp)](https://developer.android.com/blog/authors/toni-heidenreich.md.txt) [How-tos](https://developer.android.com/blog/categories/how-tos.md.txt)

  ## [Media3 1.11 - What's new?](https://developer.android.com/blog/posts/media3-1-11-whats-new.md.txt)

  [Toni Heidenreich](https://developer.android.com/blog/authors/toni-heidenreich.md.txt)


  Media3 1.11 is out. Powering the vast majority of top Android media apps, this release brings new features, bug fixes, and improvements across playback, editing, and UI components.
  August 11, 2026 3 min read
  - [#Media3](https://developer.android.com/blog/topics/media3.md.txt)
  - [#Jetpack](https://developer.android.com/blog/topics/jetpack.md.txt)
  - [#ExoPlayer](https://developer.android.com/blog/topics/exo-player.md.txt)
  - +1 ↩
Stay in the loop


Get the latest Android development insights delivered to your inbox
weekly.
[mail
Subscribe](https://developer.android.com/subscribe) ![A 3D illustration of the Android mascot, wearing a jetpack that's emitting a large cloud of bubbles](https://developer.android.com/static/blog/assets/rocket-android.CVJQZOf1_1zVtXW.webp)