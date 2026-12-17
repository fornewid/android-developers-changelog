---
title: https://developer.android.com/design/ui/gallery/media/jetcaster
url: https://developer.android.com/design/ui/gallery/media/jetcaster
source: md.txt
---

> Documentation index: https://developer.android.com/design/ui/llms.txt

<br />

An open-source podcast sample, [Jetcaster](https://github.com/android/compose-samples/tree/main/Jetcaster) showcases
contemporary Android engineering and Jetpack Compose standards across diverse
form factors---from mobile devices and foldables to tablets, Wear OS, and Google
TV. Serving as a flagship implementation, it demonstrates the dynamic
integration of Material 3 Expressive features.

## Material 3 Expressive

Material 3 Expressive represents an evolution of the Material 3 design system,
introducing additional features, design tactics, and motion physics intended to
create emotionally impactful and engaging user experiences. It focuses on
enhancing visual personality and usability through enhanced components and
styling without replacing the core Material 3 system. Key capabilities
include:

- **Vibrant color schemes**: Expanded dynamic color roles provide richer, higher-contrast accent palettes such as bold pinks and yellows.
- **Morphing shapes**: An expanded library of 30+ versatile shapes goes beyond standard corner rounding to signal visual hierarchy and component state transitions.
- **Delightful motion and micro-interactions**: Material 3 Expressive uses fluid physics, spring easing, and dynamic interactions such as shape morphing on tap.
- **Next-generation components** : Versatile UI controls include `HorizontalMultiBrowseCarousel`, `HorizontalFloatingToolbar`, and connected `ButtonGroup` components.

## Material 3 Expressive components

Material 3 Expressive introduces several components that expand design
possibilities in Jetcaster, as shown in the following updates.

An updated floating toolbar replaces previous tabs, streamlining access to
library items and discovery features.

![Jetcaster episode list with a horizontal floating toolbar containing Library and Discover tabs](https://developer.android.com/static/images/large-screens/gallery/media/blog_expressive_01_floating-toolbar.webp)

Dynamic button groups and playback indicators appear throughout the layout,
bringing playful motion physics and clearer visual grouping.

Expanded button sizing choices inject distinct personality into the media
player, establishing a prominent visual hierarchy.

![Jetcaster player controls contrasting an oversized play button with smaller secondary playback buttons](https://developer.android.com/static/images/large-screens/gallery/media/blog_expressive_03_button-sizes.webp)

While list structures and cards derive from core Material components, Jetcaster
uses customized versions centered around expressiveness, where individual list
entries double as active progress indicators.

## Color and type

Material 3 introduced dynamic color and roles that significantly enhance the
flexibility of app designs. Because Material 3 uses more vibrant color palettes,
Jetcaster builds on that foundation with yellow and lavender accents to express
a stronger visual personality.

![Jetcaster discovery feed and player screens using a dynamic color scheme with yellow and lavender accents](https://developer.android.com/static/images/large-screens/gallery/media/blog_expressive_05_color-scheme.webp)

To complement the dynamic color scheme, Jetcaster uses the variable Roboto Flex
typeface for podcast titles and descriptions.

![Jetcaster typography using variable Roboto Flex for podcast titles and descriptions](https://developer.android.com/static/images/large-screens/gallery/media/blog_expressive_04_type-highlight.webp)

## Shape

The most noticeable update for Material 3 Expressive is shapes. The shape
library provides a wide range of options beyond standard rounded corners.

Because Jetcaster is a media player, the Player screen highlights expressive
shapes for both the podcast artwork and playback progress indicator.

![Jetcaster player screen featuring expressive scalloped artwork framing and a curved progress indicator](https://developer.android.com/static/images/large-screens/gallery/media/blog_expressive_06_player-shape.webp)

## Across screens

Jetcaster is adaptive, so these updates apply across window size classes and
form factors.

On tablets, Jetcaster uses a two-pane layout: a primary pane for browsing
podcasts and episode lists, paired with a supporting pane for viewing episode
descriptions and controlling playback.

![Jetcaster adaptive two-pane layout on a tablet](https://developer.android.com/static/images/large-screens/gallery/media/blog_expressive_07_tablet.webp)

On foldables in flat posture, Jetcaster displays the browse feed and podcast
details in a two-pane layout. In tabletop posture, the media player splits
across the fold to separate the podcast artwork and progress indicator from the
playback controls.

![Jetcaster adaptive layouts on a foldable device in flat and tabletop postures](https://developer.android.com/static/images/large-screens/gallery/media/blog_expressive_08_fold.webp)

On Wear OS, Jetcaster adapts to circular displays with a scrollable episode list
and dedicated play and download buttons. The compact media player provides skip,
audio output, and menu controls around a primary playback button framed by the
expressive progress indicator.

![Jetcaster episode list and media player controls on Wear OS](https://developer.android.com/static/images/large-screens/gallery/media/blog_expressive_09_wear.webp)

For the design kit, see [Jetcaster on Figma](https://www.figma.com/community/file/1713007694147253471/jetcaster-sample-app).

*** ** * ** ***


## Android AdaptiveUI Samples

Explore inspiring, optimized designs for large screen devices. Browse UI/UX
templates for popular app categories, including media, creativity, games, and
more.

[View Figma
Kit](https://www.figma.com/community/file/1539759053650269019/android-adaptive-ui-samples)
![](https://developer.android.com/static/images/large-screens/gallery/samples/callouts/android-adaptive-samples.png)

<br />


## Implement a supporting pane

A mobile view may require supporting content or controls, typically in the form
of sheets or dialogs, to help the primary view stay focused and uncluttered.

[Learn
more](https://developer.android.com/develop/ui/compose/layouts/adaptive/canonical-layouts#supporting-pane)
[Material Design
website](https://material.io/foundations/layout/canonical-layouts/supporting-pane)
![](https://developer.android.com/static/images/large-screens/gallery/samples/callouts/supporting-pane.png)

<br />


## Implement a feed

A feed layout arranges equivalent content elements in a configurable grid for
quick, convenient viewing of a large amount of content.

[Learn
more](https://developer.android.com/develop/ui/compose/layouts/adaptive/canonical-layouts#feed)
[Material Design
website](https://material.io/foundations/layout/canonical-layouts/feed)
![](https://developer.android.com/static/images/large-screens/gallery/samples/callouts/feed.png)

<br />