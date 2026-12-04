---
title: https://developer.android.com/training/wearables/wff/release-notes
url: https://developer.android.com/training/wearables/wff/release-notes
source: md.txt
---

> Documentation index: https://developer.android.com/training/wearables/wff/llms.txt

All versions of the Watch Face Format offer the following capabilities:

- **Style editing:** Customize the watch face, including its color, background
  image, and font.

- **Groups and complications:** Group components so that you can control or
  move those components with a single action. You can also handle an entire
  [complication](https://developer.android.com/design/ui/wear/guides/m2-5/surfaces/complications.md.txt) as one group.

- **Tag expressions:** Add tags with date, time, battery, step count
  information, and more.

## Version 5

Version 5 of the Watch Face Format adds several capabilities, including the
following:

- Support for [blend mode](https://developer.android.com/reference/wear-os/wff/common/attributes/blend-mode.md.txt) on [`Group`](https://developer.android.com/reference/wear-os/wff/group/group.md.txt) and [`ComplicationSlot`](https://developer.android.com/reference/wear-os/wff/complication/complication-slot.md.txt) elements.
- Support for line spacing and vertical alignment on [`Text`](https://developer.android.com/reference/wear-os/wff/group/part/text/text.md.txt) elements.
- Support for auto-sizing and vertical alignment on [`TextCircular`](https://developer.android.com/reference/wear-os/wff/group/part/text/text-circular.md.txt) elements.
- Support for a minimum font size ([`minSize`](https://developer.android.com/reference/wear-os/wff/group/part/text/font.md.txt)) on [`Font`](https://developer.android.com/reference/wear-os/wff/group/part/text/font.md.txt) elements when auto-sizing is enabled.
- Support for corner rendering control (`join` attribute) on [`Stroke`](https://developer.android.com/reference/wear-os/wff/group/part/draw/style/stroke.md.txt) and [`WeightedStroke`](https://developer.android.com/reference/wear-os/wff/group/part/draw/style/weighted-stroke.md.txt) elements.
- Support for nested settings and dynamic complications on [`ListOption`](https://developer.android.com/reference/wear-os/wff/group/configuration/list-configuration.md.txt) elements.

To view features from version 5 in the [XML reference](https://developer.android.com/reference/wear-os/wff/watch-face.md.txt), check that the
**Version 5** button is selected at the top of the documentation page.

## Version 4

Version 4 of the Watch Face Format adds several capabilities, including the
following:

- Support for [user-selected photos](https://developer.android.com/training/wearables/wff/personalization/photos.md.txt).
- [Transitions](https://developer.android.com/training/wearables/wff/transform.md.txt) when entering and exiting ambient mode.
- Support for [color transformations](https://developer.android.com/reference/wear-os/wff/common/transform/transform.md.txt#transformable) on most elements and [color tinting](https://developer.android.com/reference/wear-os/wff/user-configuration/color-configuration.md.txt) on grouped elements.
- A new [`Reference`](https://developer.android.com/reference/wear-os/wff/common/reference/reference.md.txt) element that lets you single-source your transform configurations.

To view features from version 4 in the [XML reference](https://developer.android.com/reference/wear-os/wff/watch-face.md.txt), check that the
**Version 4** button is selected at the top of the documentation page.

## Version 3

Version 3 of the Watch Face Format adds several capabilities, including the
following:

- [Auto-sizing text](https://developer.android.com/reference/wear-os/wff/group/part/text/text.md.txt).
- More capabilities for combining graphical objects, including [blend mode](https://developer.android.com/reference/wear-os/wff/common/attributes/blend-mode.md.txt).
- Support for weighted constraints on [line elements](https://developer.android.com/reference/wear-os/wff/group/part/draw/shape/line.md.txt).
- Several additional [data sources](https://developer.android.com/reference/wear-os/wff/common/attributes/source-type.md.txt), primarily related to time zones.

To view features from version 3 in the [XML reference](https://developer.android.com/reference/wear-os/wff/watch-face.md.txt), check that the
**Version 3** button is selected at the top of the documentation page.

## Version 2

Version 2 of the Watch Face Format adds several capabilities related to data
visualization, weather forecasts, and system data source types.

Highlights include the following:

- [Flavors](https://developer.android.com/reference/wear-os/wff/user-configuration/flavor.md.txt): Preset configurations for your watch face that users can browse in a companion app.
- **Goal progress complication type:** Useful when users can exceed a goal such as step count.
- **Weighted elements complication type:** Useful for showing discrete subsets of data.
- **Weather conditions:** Show the current weather, as well as forecast conditions for hours or days into the future.
- A new **heart rate** system data source for complications.

To view features from version 2 in the [XML reference](https://developer.android.com/reference/wear-os/wff/watch-face.md.txt), check that the
**Version 2** button is selected at the top of the documentation page.