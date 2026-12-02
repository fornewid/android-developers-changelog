---
title: https://developer.android.com/develop/ui/compose/quick-guides/content/display-app-bar
url: https://developer.android.com/develop/ui/compose/quick-guides/content/display-app-bar
source: md.txt
---

> Documentation index: https://developer.android.com/develop/ui/compose/quick-guides/llms.txt

<br />

App bars are containers at the top or the bottom of the screen that give your
users access to key features and navigation items:

| Type | Appearance | Purpose |
|---|---|---|
| [Top app bar](https://developer.android.com/develop/ui/compose/quick-guides/content/display-app-bar.md.txt#top) | Across the top of the screen. | Provides access to key tasks and information. Typically hosts a title, core action items, and certain navigation items. |
| [Bottom app bar](https://developer.android.com/develop/ui/compose/quick-guides/content/display-app-bar.md.txt#bottom) | Across the bottom of the screen. | Typically includes core navigation items. Might give access to other actions, for example, by using a floating action button. |

## Version compatibility

This implementation requires that your project minSDK be set to API level 21 or
higher.

### Dependencies

<iframe src="https://android.devsite.google/frame/develop/ui/compose/quick-guides/content/display-app-bar_630dc3fda361b26b3f06afc462e52e395d9965e06f499e54a9885213163de133.frame" class="framebox inherit-locale " allow="clipboard-write https://android.devsite.google" allowfullscreen is-upgraded></iframe>

## Implement a top app bar

The following code shows implementations for the four types of top app bars,
including varying examples of how you can control scroll behavior.

- [Small top app bar](https://developer.android.com/develop/ui/compose/quick-guides/content/display-app-bar.md.txt#small)
- [Center-aligned top app bar](https://developer.android.com/develop/ui/compose/quick-guides/content/display-app-bar.md.txt#center)
- [Medium top app bar](https://developer.android.com/develop/ui/compose/quick-guides/content/display-app-bar.md.txt#medium)
- [Large top app bar](https://developer.android.com/develop/ui/compose/quick-guides/content/display-app-bar.md.txt#large)

### Small top app bar

To create a small top app bar, use the [`TopAppBar`](https://developer.android.com/reference/kotlin/androidx/compose/material3/TopAppBar.composable.md.txt) composable. This is the
simplest possible top app bar and in this example just contains a title.

#### Result

![An example of a small top app bar.](https://developer.android.com/static/develop/ui/compose/images/components/appbar-small.png) **Figure 1.** A small top app bar.

#### Implement a small top app bar

The following example does not pass `TopAppBar` a value for
`scrollBehavior`, so the top app bar does not react to scrolling of the inner
content.
<iframe src="https://android.devsite.google/frame/develop/ui/compose/quick-guides/content/display-app-bar_067d13c8a8205b81fac574e479b95e4a90557dd1cc3248b0d04259ccf63ff97d.frame" class="framebox inherit-locale " allow="clipboard-write https://android.devsite.google" allowfullscreen is-upgraded></iframe>

### Center-aligned top app bar

The center-aligned top app bar is the same as the small app bar,
except the title is centered within the component. To implement it, use the
dedicated [`CenterAlignedTopAppBar`](https://developer.android.com/reference/kotlin/androidx/compose/material/Scaffold.composable.md.txt#Scaffold(androidx.compose.foundation.layout.WindowInsets,androidx.compose.ui.Modifier,androidx.compose.material.ScaffoldState,kotlin.Function0,kotlin.Function0,kotlin.Function1,kotlin.Function0,androidx.compose.material.FabPosition,kotlin.Boolean,kotlin.Function1,kotlin.Boolean,androidx.compose.ui.graphics.Shape,androidx.compose.ui.unit.Dp,androidx.compose.ui.graphics.Color,androidx.compose.ui.graphics.Color,androidx.compose.ui.graphics.Color,androidx.compose.ui.graphics.Color,androidx.compose.ui.graphics.Color,kotlin.Function1)) composable.

#### Result

![Write your alt text here](https://developer.android.com/static/develop/ui/compose/images/components/appbar-centered.png) **Figure 2.** A center-aligned top app bar.

#### Implement a center-aligned top app bar

This example uses `enterAlwaysScrollBehavior()` to get the value that it passes
for `scrollBehavior`. The bar collapses when the user scrolls the
scaffold's inner content.
<iframe src="https://android.devsite.google/frame/develop/ui/compose/quick-guides/content/display-app-bar_863757e4d38cba6a736ca0cc2f74f974762b4a94e64355e3047c06f95c8d4160.frame" class="framebox inherit-locale " allow="clipboard-write https://android.devsite.google" allowfullscreen is-upgraded></iframe>

### Medium top app bar

The medium top app bar places the title beneath any additional icons. To create
one, use the [`MediumTopAppBar`](https://developer.android.com/reference/kotlin/androidx/compose/material3/MediumTopAppBar.composable.md.txt#MediumTopAppBar(kotlin.Function0,androidx.compose.ui.Modifier,kotlin.Function0,kotlin.Function1,androidx.compose.ui.unit.Dp,androidx.compose.ui.unit.Dp,androidx.compose.foundation.layout.WindowInsets,androidx.compose.material3.TopAppBarColors,androidx.compose.material3.TopAppBarScrollBehavior)) composable.

#### Result

<br />

**Figure 3.** A medium top app bar demonstrating the scroll behavior from `enterAlwaysScrollBehavior`.

<br />

#### Implement a medium top app bar

Like the previous code, this example uses `enterAlwaysScrollBehavior()` to
get the value that it passes for `scrollBehavior`.
<iframe src="https://android.devsite.google/frame/develop/ui/compose/quick-guides/content/display-app-bar_10bdd89f0042610657fe91332c435f6c034b3e2be803411882b38dba0f6302c6.frame" class="framebox inherit-locale " allow="clipboard-write https://android.devsite.google" allowfullscreen is-upgraded></iframe>

### Large top app bar

A large top app bar is similar to the medium, though the padding between the
title and the icons is greater and it occupies more space on screen overall. To
create one, use the [`LargeTopAppBar`](https://developer.android.com/reference/kotlin/androidx/compose/material3/LargeTopAppBar.composable.md.txt#LargeTopAppBar(kotlin.Function0,androidx.compose.ui.Modifier,kotlin.Function0,kotlin.Function1,androidx.compose.ui.unit.Dp,androidx.compose.ui.unit.Dp,androidx.compose.foundation.layout.WindowInsets,androidx.compose.material3.TopAppBarColors,androidx.compose.material3.TopAppBarScrollBehavior)) ) composable.

#### Result

![A screen in an app with a bottom app bar that holds for action icons on the left side, and a floating action button on the right.](https://developer.android.com/static/develop/ui/compose/images/components/appbar-large.png) **Figure 4.** An example implementation of a large top app bar.

#### Implement a large top app bar

This example uses
`exitUntilCollapsedScrollBehavior()` to get the value that it passes for
`scrollBehavior`. The bar collapses when the user scrolls the
scaffold's inner content, but then expands when the user scrolls to the end of
the inner content.
<iframe src="https://android.devsite.google/frame/develop/ui/compose/quick-guides/content/display-app-bar_a32c8c9e76e6d2738e0c734dd12f378b69e47ba2218b9865fae2c801d6764e4e.frame" class="framebox inherit-locale " allow="clipboard-write https://android.devsite.google" allowfullscreen is-upgraded></iframe>

## Implement a bottom app bar

To create a bottom app bar, use the [`BottomAppBar`](https://developer.android.com/reference/kotlin/androidx/compose/material3/BottomAppBar.composable.md.txt#BottomAppBar(androidx.compose.ui.Modifier,androidx.compose.ui.graphics.Color,androidx.compose.ui.graphics.Color,androidx.compose.ui.unit.Dp,androidx.compose.foundation.layout.PaddingValues,androidx.compose.foundation.layout.WindowInsets,kotlin.Function1)) composable, which is
similar to the top app bar composable.

### Result

![A screen in an app with a bottom app bar that holds for action icons on the left side, and a floating action button on the right.](https://developer.android.com/static/develop/ui/compose/images/components/appbar-bottom.png) **Figure 5.** An example implementation of a bottom app bar.

#### Implement a bottom app bar

You pass composables for the following key
parameters:

- `actions`: A series of icons that appear on the left side of the bar. These are commonly either key actions for the given screen, or navigation items.
- `floatingActionButton`: The floating action button that appears on the right side of the bar.

> [!NOTE]
> **Note:** You can also use `BottomAppBar` without passing a value for `actions` and `floatingActionButton`. You create a custom bottom app bar by filling `BottomAppBar` with content as you would other containers.

<iframe src="https://android.devsite.google/frame/develop/ui/compose/quick-guides/content/display-app-bar_7e0b59b6104ee2351771db4f24f3f1baf7108eb44257fc02ab88217e811e519b.frame" class="framebox inherit-locale " allow="clipboard-write https://android.devsite.google" allowfullscreen is-upgraded></iframe>

## Key points

- You generally pass app bars to the `Scaffold` composable, which has specific parameters to receive them.
- The composables that you use to implement top app
  bars share key parameters:

  - `title`: The text that appears across the app bar.
  - `navigationIcon`: The primary icon for navigation, which appears on the left of the app bar.
  - `actions`: Icons that provide the user access to key actions, which appear on the right of the app bar.
  - `scrollBehavior`: Determines how the top app bar responds to scrolling of the scaffold's inner content.
  - `colors`: Determines how the app bar appears.
- You can control how the app bar responds when the user scrolls the
  scaffold's inner content. To do so, create an instance of
  [`TopAppBarScrollBehavior`](https://developer.android.com/reference/kotlin/androidx/compose/material3/TopAppBarScrollBehavior.md.txt) and pass it to your top app bar for the
  `scrollBehavior` parameter. There are three types of `TopAppBarScrollBehavior`:

  - `enterAlwaysScrollBehavior`: When the user pulls up the scaffold's inner content, the top app bar collapses. The app bar expands when the user pulls down the inner content.
  - `exitUntilCollapsedScrollBehavior`: Similar to `enterAlwaysScrollBehavior`, though the app bar also expands when the user reaches the end of the scaffold's inner content.
  - `pinnedScrollBehavior`: The app bar remains in place and does not react to scrolling.

## Collections that contain this guide

This guide is part of these curated Quick Guide collections that cover
broader Android development goals:
![](https://developer.android.com/static/images/quick-guides/collection-illustration.png) ![](https://developer.android.com/static/images/picto-icons/collection.svg)

### Display interactive components

Learn how composable functions can enable you to easily create beautiful UI components based on the Material Design design system. [Quick guide collection](https://developer.android.com/develop/ui/compose/quick-guides/collections/display-interactive-components) ![](https://developer.android.com/static/images/picto-icons/help.svg)

## Have questions or feedback

Go to our frequently asked questions page and learn about quick guides or reach out and let us know your thoughts. [Go to FAQ](https://developer.android.com/quick-guides/faq.md.txt) [Leave feedback](https://issuetracker.google.com/issues/new?component=1573691&template=1993320)