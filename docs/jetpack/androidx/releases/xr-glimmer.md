---
title: https://developer.android.com/jetpack/androidx/releases/xr-glimmer
url: https://developer.android.com/jetpack/androidx/releases/xr-glimmer
source: md.txt
---

> Documentation index: https://developer.android.com/jetpack/androidx/llms.txt

# Jetpack Compose Glimmer

Design language and UI toolkit for building augmented Android XR experiences

| Latest Update | Stable Release | Release Candidate | Beta Release | Alpha Release |
|---|---|---|---|---|
| December 16, 2026 | - | - | - | [1.0.0-alpha24](https://developer.android.com/jetpack/androidx/releases/xr-glimmer.md.txt#1.0.0-alpha24) |

## Declaring dependencies

To add a dependency on Jetpack Compose Glimmer, you must add the Google Maven  

repository to your project. Read
[Google's Maven repository](https://developer.android.com/studio/build/dependencies#google-maven)
for more information.

Add the dependencies for the artifacts you need in the `build.gradle` file for
your app or module:

### Groovy

```groovy
dependencies {
    implementation "androidx.xr.glimmer:glimmer:1.0.0-alpha24"
}
```

### Kotlin

```kotlin
dependencies {
    implementation("androidx.xr.glimmer:glimmer:1.0.0-alpha24")
}
```

For more information about dependencies, see [Add build dependencies](https://developer.android.com/studio/build/dependencies).

## Feedback

Your feedback helps make Jetpack better. Let us know if you discover new issues or have
ideas for improving this library. Please take a look at the
[existing issues](https://issuetracker.google.com/issues?q=componentid:1935653+status:open)
in this library before you create a new one. You can add your vote to an existing issue by
clicking the star button.

[Create a new issue](https://issuetracker.google.com/issues/new?component=1935653&template=2209255)

See the [Issue Tracker documentation](https://developers.google.com/issue-tracker)
for more information.

## Version 1.0

### Version 1.0.0-alpha24

December 16, 2026

`androidx.xr.glimmer:glimmer:1.0.0-alpha24` and `androidx.xr.glimmer:glimmer-google-fonts:1.0.0-alpha24` are released. Version 1.0.0-alpha24 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/5086ec67fb0ed9263046241f1efff502af9cf5ba..d9737c4ae4c2cc17d7f226268150fd4a5f7c96f7/xr/glimmer).

**API Changes**

- Adds determinate and indeterminate `CircularWavyProgressIndicator` and `CircularProgressIndicator` ([Ie728e](https://android-review.googlesource.com/#/q/Ie728e7c08144ca5cb249b77cf6c049edf71f169b))

**Bug Fixes**

- Updated default `primary`, `positive`, and `negative` values in `Colors`. ([I14481](https://android-review.googlesource.com/#/q/I14481fcbe8adfc4739185056f106e3e0187b95e2))
- Updated default `primary`, `positive`, and `negative` values in `RemoteColors`. ([I81edf](https://android-review.googlesource.com/#/q/I81edfe0194938255fd14fb37f92f4931a53dbfe2))
- Fixed a `VerticalStack` issue where reordering keyed items could unexpectedly shift focus and scroll position. ([Ic46be](https://android-review.googlesource.com/#/q/Ic46be11e005be5403944fb67c8a65a6aa0c6b51f))

### Version 1.0.0-alpha23

December 02, 2026

`androidx.xr.glimmer:glimmer:1.0.0-alpha23` and `androidx.xr.glimmer:glimmer-google-fonts:1.0.0-alpha23` are released. Version 1.0.0-alpha23 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/3566803898b060d7136357220affc9ece8236019..5086ec67fb0ed9263046241f1efff502af9cf5ba/xr/glimmer).

**API Changes**

- Adds determinate and indeterminate `LinearWavyProgressIndicator` and `LinearProgressIndicator` ([I76d5c](https://android-review.googlesource.com/#/q/I76d5c0b342f380dacdf9ef06f78377ff8dc60bce))
- Removed `GlimmerHorizontalPagerDefaults.UnselectedIndicatorAlpha`. The default `PageIndicator` now draws unselected dots in an opaque, less prominent shade of the content color. ([I7335a](https://android-review.googlesource.com/#/q/I7335a7c92f3494d679a89fe9665fcf0535ce97dd))
- `ButtonDefaults.focusedColor` replaced with non-Composable `ButtonDefaults.calculateFocusedColor`. `focusedBackgroundColor`, `checkedBackgroundColor` and `focusedCheckedBackgroundColor` in `ToggleButtonDefaults` and `IconToggleButtonDefaults` replaced with non-Composable `calculateFocusedBackgroundColor`, `calculateCheckedBackgroundColor` and `calculateFocusedCheckedBackgroundColor`. ([I17f59](https://android-review.googlesource.com/#/q/I17f591b79950f95b540eb25376653395e969bbbf))
- `SurfaceDefaults.focusedColor` replaced with non-Composable `SurfaceDefaults.calculateFocusedColor` ([I7b910](https://android-review.googlesource.com/#/q/I7b910a651491260884ed9a3bea5b8ab06a6a6964))

**Bug Fixes**

- `compileSdk` for Compose UI and the Compose libraries that
  build against it (Animation, Foundation, Material 3, UI Test,
  UI Tooling, UI `ViewBinding` and Navigation3 UI) updated to 37.2.
  This will require transitively updating `compileSdk` for all
  apps and libraries using them. ([I2859d](https://android-review.googlesource.com/#/q/I2859d6c2a90dea97c73f0c19bb1558ee6d076166))

- `ButtonGroup` scrolling is now limited to moving one item per scroll gesture ([I67909](https://android-review.googlesource.com/#/q/I679096f5f984b5215f436b7edc4e68d96a6a6964))

### Version 1.0.0-alpha22

October 21, 2026

`androidx.xr.glimmer:glimmer:1.0.0-alpha22` and `androidx.xr.glimmer:glimmer-google-fonts:1.0.0-alpha22` are released. Version 1.0.0-alpha22 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/988ac9734e8223273eb7f186ee1639ee68deb025..b463fe32f4f38cfc70d99bf57a4587ff83459dcc/xr/glimmer).

**API Changes**

- `AlertDialog`'s text parameter is now optional and has moved to after title. ([I0e0d4](https://android-review.googlesource.com/#/q/I0e0d46f64fc6745e4c1572c0a043c998f5c4e56e))
- Introduce `focusedBackgroundColor` and `focusedCheckedBackgroundColor` for `ToggleButton` ([Iab0ba](https://android-review.googlesource.com/#/q/Iab0ba2fc6f16f1b51ca53a85f1b5aaff7676c388))
- Renamed `AlertDialog`'s `shape`, `contentColor`, and `contentPadding` parameters (and the matching `AlertDialogDefaults` members) to `containerShape`, `containerContentColor`, and `containerContentPadding`, to clarify that they only apply to the dialog container, not the buttons. ([I24f24](https://android-review.googlesource.com/#/q/I24f24d29c743e7a9b7d45f932469116b56dcb890))
- Introduce `focusedBackgroundColor` and `focusedCheckedBackgroundColor` for `IconToggleButton` ([Id5d8d](https://android-review.googlesource.com/#/q/Id5d8dab3b1defcdf300727fb30182d8d63115310))
- Fixes an edge case bug with rendering certain rounded rectangle outlines in `Modifier.border`. `ComposeFoundationFlags.isRoundedRectangleBorderRenderingFixEnabled` can be used to disable this change if it causes issues. ([I19141](https://android-review.googlesource.com/#/q/I191415aaa3e9b2a7816c14b7ebd0fc1ed0a90931))

**Bug Fixes**

- `Modifier.border` now supports rendering generic / polygon shapes with a runtime shader, when using the new border implementation. ([I128ca](https://android-review.googlesource.com/#/q/I128cacfaad9825dcef47d479d71291357fe48463))

### Version 1.0.0-alpha21

October 07, 2026

`androidx.xr.glimmer:glimmer:1.0.0-alpha21` and `androidx.xr.glimmer:glimmer-google-fonts:1.0.0-alpha21` are released. Version 1.0.0-alpha21 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/b2b5ae7b0fe1bb4eece7018878fe5f18c5967a2f..5410cea755abeebde8e61592323beeddcb51719b/xr/glimmer).

**API Changes**

- Add focused color customization to Button ([I6524a](https://android-review.googlesource.com/#/q/I6524a2423f360c2e5c5f4e4711bf2dc96981db80))

### Version 1.0.0-alpha20

September 23, 2026

`androidx.xr.glimmer:glimmer:1.0.0-alpha20` and `androidx.xr.glimmer:glimmer-google-fonts:1.0.0-alpha20` are released. Version 1.0.0-alpha20 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/e4bd62f853853bf3522ed15681c58ef28b09ed44..89e86b645127754c154f3679b6f0aa29678a0c47/xr/glimmer).

**API Changes**

- Adds Glimmer `AlertDialog` ([I01019](https://android-review.googlesource.com/#/q/I01019c1ac5da1d3c86175a57698ceda0bd3b185a))
- Libraries now target Kotlin 2.2 and require kotlinc 2.2 ([I82396](https://android-review.googlesource.com/#/q/I823967fe6b9524b448184ef366c562316bd6a323), [b/498369605](https://issuetracker.google.com/issues/498369605))
- add `LeadingImageCard` and `TrailingImageCard` ([Icdf91](https://android-review.googlesource.com/#/q/Icdf91f7c7f5af3b499975f1fbe0c6f85f100fab3))
- Add `ImageCard` API and remove `header` param from `Card` and `ActionCard` ([I81f62](https://android-review.googlesource.com/#/q/I81f625f51086f9d51cdd08efca087f90621a46cd))
- Added `IconMarker` components used for anchoring to real-world objects. ([I958d6](https://android-review.googlesource.com/#/q/I958d6008ef36935141bb7761326128655195a609))

**Bug Fixes**

- `androidx.lifecycle:lifecycle-runtime` dependency was updated to 2.10.0. This version is required for bundled lifecycle runtime lint checks to run with AGP version 9.5.0-alpha04 or later. ([I99bfd](https://android-review.googlesource.com/#/q/I99bfdb355ffd7f1083dbdac4167b1f5577740116), [b/556807521](https://issuetracker.google.com/issues/556807521))

### Version 1.0.0-alpha19

September 09, 2026

`androidx.xr.glimmer:glimmer:1.0.0-alpha19` and `androidx.xr.glimmer:glimmer-google-fonts:1.0.0-alpha19` are released. Version 1.0.0-alpha19 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/f3ed195f0c9ef9eafe437351d974c9ec49ecc2ea..29145690a62ff2392f25acec3dfe7baadff4c72d/xr/glimmer).

**API Changes**

- Change parameter name of `color` to `baseColor` for both `SurfaceDefaults.color` and `SurfaceDefaults.focusedColor` ([Id1a08](https://android-review.googlesource.com/#/q/Id1a0851d2af92c381440673a9b9edb546a1a41a1))
- Add `pageOffsetFraction` parameter to `animateScrollToPage` and `scrollToPage` functions in `GlimmerPagerState`. ([I5ed0d](https://android-review.googlesource.com/#/q/I5ed0de61b83b2d0df0b905d8cdf63a2e7ef7937b))

**Bug Fixes**

- `compileSdk` for Compose libraries updated to 37.1. This will require transitively updating `compileSdk` for all apps and libraries using Compose. ([I05b0f](https://android-review.googlesource.com/#/q/I05b0f9385d2b99ddcc4041b2ce2d96aea3bd391e))

### Version 1.0.0-alpha18

August 26, 2026

`androidx.xr.glimmer:glimmer:1.0.0-alpha18` and `androidx.xr.glimmer:glimmer-google-fonts:1.0.0-alpha18` are released. Version 1.0.0-alpha18 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/384f3c27346bf5812f359330dc2310f0cbb66402..e803e681a62cf709ac0eef07a56ac6cc0bba332a/xr/glimmer).

**API Changes**

- Change `ButtonGroupState.Saver` serialized type from `Int` to `*`. ([I78af5](https://android-review.googlesource.com/#/q/I78af53fffaf6f242d01ca0741c249eaa6a6a6964))
- Make `SurfaceDefaults.color` and `SurfaceDefaults.focusedColor`, and `checkedBackgroundColor` function in `IconToggleButton` and `ToggleButton`, `@Composable` functions. ([I52eb5](https://android-review.googlesource.com/#/q/I52eb51936311a48a29fb746f1dedde4226792333), [b/481943080](https://issuetracker.google.com/issues/481943080))
- Add `focusedColor` and `focusedContentColor` parameters to `Modifier.surface()` function to customize colors of the focused surface. ([Ied24a](https://android-review.googlesource.com/#/q/Ied24a423eb2222e35c025de71d2d68a014ef964e))
- Remove border customization from all components and outline color from `GlimmerTheme.colors`. ([I0d814](https://android-review.googlesource.com/#/q/I0d8142155934e8491a01995fee8ad1bfd0dc5afd))

### Version 1.0.0-alpha17

August 12, 2026

`androidx.xr.glimmer:glimmer:1.0.0-alpha17` and `androidx.xr.glimmer:glimmer-google-fonts:1.0.0-alpha17` are released. Version 1.0.0-alpha17 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/61ee8cd421d0c0252d8db0253b739de537999371..c1483f552a9921196c38eb6f6e88c0145afb18e6/xr/glimmer).

### Version 1.0.0-alpha16

July 29, 2026

`androidx.xr.glimmer:glimmer:1.0.0-alpha16` and `androidx.xr.glimmer:glimmer-google-fonts:1.0.0-alpha16` are released. Version 1.0.0-alpha16 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/ba3014c143b9c9782fe30bc766c5dced55e13453..dfb121e34f93d3d85ec4bfdd682e8022b7435a1d/xr/glimmer).

**API Changes**

- Add page indicator API for use with the `GlimmerHorizontalPager`. This component is bundled by default when using the Pager, but may also be used separately as long as it is provided a `GlimmerPagerState` ([I54990](https://android-review.googlesource.com/#/q/I549905a1208c8d2f08d1fefd3822df4ce629e65d), [b/481669397](https://issuetracker.google.com/issues/481669397))
- Add `ButtonGroup` component ([I26324](https://android-review.googlesource.com/#/q/I263240c6e18f7c196ea59cbc21a7c6246a6a6964), [b/481662773](https://issuetracker.google.com/issues/481662773))

### Version 1.0.0-alpha15

July 01, 2026

`androidx.xr.glimmer:glimmer:1.0.0-alpha15` and `androidx.xr.glimmer:glimmer-google-fonts:1.0.0-alpha15` are released. Version 1.0.0-alpha15 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/d0d5e8b902b1ded8854df7d27fa1d1ee14e3bb4c..f7668b81600bdf22bc975d3fc38e6fd22c94b585/xr/glimmer).

### Version 1.0.0-alpha14

June 03, 2026

`androidx.xr.glimmer:glimmer:1.0.0-alpha14` and `androidx.xr.glimmer:glimmer-google-fonts:1.0.0-alpha14` are released. Version 1.0.0-alpha14 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/b5d2acb5ad0a36c9d2aba8feb4c7951165f30fbe..7a823b9c87199a8590f9279bc70102656ba758d4/xr/glimmer).

## glimmer and glimmer-google-fonts version 1.0

### Version 1.0.0-alpha13

May 19, 2026

`androidx.xr.glimmer:glimmer:1.0.0-alpha13` and `androidx.xr.glimmer:glimmer-google-fonts:1.0.0-alpha13` are released. Version 1.0.0-alpha13 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/e29a10982f4299b1fa812e229d76792092a62814..b5d2acb5ad0a36c9d2aba8feb4c7951165f30fbe/xr/glimmer).

**API Changes**

- Added an optional `enabled` parameter to `Modifier.surface` which applies a visual overlay when the surface is disabled. ([I8b781](https://android-review.googlesource.com/#/q/I8b781ec1db421ae48252d64692525b2087da0972))
- Introduced `reverseLayout` in `GlimmerPagerLayoutInfo` ([I73818](https://android-review.googlesource.com/#/q/I73818826ac7a174f5f5148d0fe09aa8918624ccd), [b/481669559](https://issuetracker.google.com/issues/481669559))
- Rename `animateShape` to `animatedShape` in `ToggleButtonDefaults` and `IconToggleButtonDefaults` ([I15f00](https://android-review.googlesource.com/#/q/I15f00e116bf1f79c0a395d982e7087a86ba24405))
- Renamed `List`-related components to use the `GlimmerLazyList` prefix. ([If0737](https://android-review.googlesource.com/#/q/If07379f60ac061ed2edcf8b1680f1451c634b089), [b/425919254](https://issuetracker.google.com/issues/425919254), [b/483126735](https://issuetracker.google.com/issues/483126735))
- Initial implementation of voice indicator for Glimmer ([I446c7](https://android-review.googlesource.com/#/q/I446c740d99cc14927e68b7a0d67246fc8f15e5b4), [b/481998624](https://issuetracker.google.com/issues/481998624))
- Remove focusable and clickable overloads for 'surface' modifier. Now it's a single modifier that is responsible only for visual effects. Manually add 'focusable' / 'clickable' / other modifiers to create interactive surfaces - see the samples for more information. ([I12dbe](https://android-review.googlesource.com/#/q/I12dbe10738c2a25db50998986b8d999c536c3248))

### Version 1.0.0-alpha12

May 06, 2026

`androidx.xr.glimmer:glimmer:1.0.0-alpha12` and `androidx.xr.glimmer:glimmer-google-fonts:1.0.0-alpha12` are released. Version 1.0.0-alpha12 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/df4b49eda6f6834b6bc4c8aa30a581fa577a511e..5ec3fd7563f4f9b2ba745aac0ad7770cc4cd087f/xr/glimmer).

**API Changes**

- Introduce Glimmer Pager API ([I2d830](https://android-review.googlesource.com/#/q/I2d8308b83d326df2d8685ba21bd6c19479cebc9b), [b/481670271](https://issuetracker.google.com/issues/481670271))
- Added `ToggleButton` and `IconToggleButton` APIs ([I2656b](https://android-review.googlesource.com/#/q/I2656bf9eef8e5a2e65fb98465c31147d9cc6b9e0), [Ib1667](https://android-review.googlesource.com/#/q/Ib16670db1d9300644aa033a79b38da170fe3f365), [b/481299196](https://issuetracker.google.com/issues/481299196), [b/481663547](https://issuetracker.google.com/issues/481663547))

### Version 1.0.0-alpha11

April 22, 2026

`androidx.xr.glimmer:glimmer:1.0.0-alpha11` and `androidx.xr.glimmer:glimmer-google-fonts:1.0.0-alpha11` are released. Version 1.0.0-alpha11 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/951845221205b7a428a9d779107760fc929863ee..885dafb47387f4ea0318276b4dd9fa6a896a87c6/xr/glimmer).

**API Changes**

- `glimmer-google-fonts` is released - add this dependency and use `createGoogleSansFlexTypography` to create a `Typography` instance with the recommended Google Sans Flex configuration. This `Typography` instance can be provided as normal through `GlimmerTheme`. ([Iec9e4](https://android-review.googlesource.com/#/q/Iec9e4f4c332acc3b24919e319d6fa54cc1a6cea1), [b/458447191](https://issuetracker.google.com/issues/458447191))

### Version 1.0.0-alpha10

April 08, 2026

`androidx.xr.glimmer:glimmer:1.0.0-alpha10` is released. Version 1.0.0-alpha10 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/4f1927c2c3b66d0c3a6b9118974d818d2dc5a06a..951845221205b7a428a9d779107760fc929863ee/xr/glimmer/glimmer).

**API Changes**

- Added `IconButton` API. ([I0f3dd](https://android-review.googlesource.com/#/q/I0f3dd7df505aa1067631ee7e28f13bbe7c09b04b), [b/481298420](https://issuetracker.google.com/issues/481298420))
- Genericized the type of the `StackState` saver as `Saver<StackState, *>`. ([Ic164f](https://android-review.googlesource.com/#/q/Ic164fa5853a1fd02aef746cb1e7f1599c4fea33e), [b/491893461](https://issuetracker.google.com/issues/491893461))

**Bug Fixes**

- Updated Compose `compileSdk` to API 37. This means that a minimum AGP version of 9.2.0 is required when using Compose. ([Id45cd](https://android-review.googlesource.com/#/q/Id45cdca34ef948e06259b2dd9adc901b7c930492), [b/413674743](https://issuetracker.google.com/issues/413674743))

### Version 1.0.0-alpha09

March 25, 2026

`androidx.xr.glimmer:glimmer:1.0.0-alpha09` is released. Version 1.0.0-alpha09 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/1a508f033de883ba2853b9f9ae1853eec7010638..4f1927c2c3b66d0c3a6b9118974d818d2dc5a06a/xr/glimmer/glimmer).

**API Changes**

- Adjusted the default values for primary, positive, negative, and surface. Added a new color axis called "background". ([I6bb6c](https://android-review.googlesource.com/#/q/I6bb6cc19998f938b23838c06fc7c71b23961eb56), [b/481671956](https://issuetracker.google.com/issues/481671956))
- Added a `ComponentSpacingValues` subsystem in `GlimmerTheme` that provides values for use across components for paddings and other spacing elements. Existing `PascalCase` spacing and padding constants in component Defaults objects (e.g., `ContentPadding`, `ItemSpacing`) have been renamed to `camelCase` and converted to Composable properties. ([I96e30](https://android-review.googlesource.com/#/q/I96e306ab5dd6aca0cb176c8a2101e1fb9da90213), [b/491166461](https://issuetracker.google.com/issues/491166461))
- Move `onClick` to the last position in parameter list to be used as trailing lambda. Don't consume `IndirectPointerEvent(s)` if no applicable lambda is provided ([I9343e](https://android-review.googlesource.com/#/q/I9343e536af5d22574a73ecc2f4261453f13bc88d), [b/486965466](https://issuetracker.google.com/issues/486965466))
- Renamed Depth and related entities to `DepthEffect`. The layer properties of `DepthEffect` are made public. ([Ie26d2](https://android-review.googlesource.com/#/q/Ie26d2fdab839cec2d2cf0d4b46d07164df3b51e3), [b/485632564](https://issuetracker.google.com/issues/485632564))

### Version 1.0.0-alpha08

March 11, 2026

`androidx.xr.glimmer:glimmer:1.0.0-alpha08` is released. Version 1.0.0-alpha08 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/6e23fc0c137022098ae2d043778ffdc56402ba5e..1a508f033de883ba2853b9f9ae1853eec7010638/xr/glimmer/glimmer).

**API Changes**

- Replaced `TitleChipDefaults.contentPadding` with a `ContentPadding` constant. ([If992f](https://android-review.googlesource.com/#/q/If992fd165af7e4d9ebd8b32bb8b84e3caa08200b), [b/489451530](https://issuetracker.google.com/issues/489451530))
- Glimmer `ListState` now provides `ScrollIndicatorState` ([I0a2f8](https://android-review.googlesource.com/#/q/I0a2f870b000c67e5c1105550301946296a6a6964), [b/481662773](https://issuetracker.google.com/issues/481662773))
- Added a new `TextStyle` called `caption`. For the existing `TextStyles`, Updated `fontWeight`, `fontSize` and `lineHeight`. ([I2319f](https://android-review.googlesource.com/#/q/I2319feefb136d89c10682ffe4835b2f3871b0916), [b/473560419](https://issuetracker.google.com/issues/473560419))

### Version 1.0.0-alpha07

February 25, 2026

`androidx.xr.glimmer:glimmer:1.0.0-alpha07` is released. Version 1.0.0-alpha07 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/cdf076c6abd0f3125cb0302756fcb77fe981ab7c..6e23fc0c137022098ae2d043778ffdc56402ba5e/xr/glimmer/glimmer).

### Version 1.0.0-alpha06

February 11, 2026

`androidx.xr.glimmer:glimmer:1.0.0-alpha06` is released. Version 1.0.0-alpha06 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/c26c6f088b95903b7b9cd5e6f2092988f1e64dc3..cdf076c6abd0f3125cb0302756fcb77fe981ab7c/xr/glimmer/glimmer).

**API Changes**

- Add an overloaded version of `VerticalList` API with the slot for a title. ([Ic3d44](https://android-review.googlesource.com/#/q/Ic3d4452fb59503fae78426f82c20b874eedee614))
- Updated Glimmer Text `autoSize` parameter ordering for consistency with material3. ([Ic24bd](https://android-review.googlesource.com/#/q/Ic24bdfb39ca374baf64d988e977dac56c0ea5ebf), [b/477669012](https://issuetracker.google.com/issues/477669012))

### Version 1.0.0-alpha05

January 28, 2026

`androidx.xr.glimmer:glimmer:1.0.0-alpha05` is released. Version 1.0.0-alpha05 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/adeb519268e4eeff7d0a5a9d024dbe26d88bb6ad..b0ea337f3538c22dae2295d6a9265ab0c753e301/xr/glimmer/glimmer).

### Version 1.0.0-alpha04

January 14, 2026

`androidx.xr.glimmer:glimmer:1.0.0-alpha04` is released. Version 1.0.0-alpha04 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/ec985eed3cba8444e5aaa52a748333397a1298f3..adeb519268e4eeff7d0a5a9d024dbe26d88bb6ad/xr/glimmer/glimmer).

**New Features**

- Added support for multiple item decorations per item for `VerticalStack` ([22daab3](https://android-review.googlesource.com/c/platform/frameworks/support/+/3895807)) and support for generic decoration shapes ([033e015](https://android-review.googlesource.com/c/platform/frameworks/support/+/3899124)).

**API Changes**

- Added `VerticalListDefaults` to provide recommended values for the `VerticalList` composable. ([I07b1a](https://android-review.googlesource.com/#/q/I07b1aee8bf6730458b9f251d51689d1cddf8cac8), [b/448364605](https://issuetracker.google.com/issues/448364605))

**Bug Fixes**

- Added initial focus handling to `VerticalStack` to make sure the top item gets focus when focus enters the stack. This fixes an issue where initial focus gets assigned to the next item resulting in an immediate scroll to that item. ([bd69841](https://android-review.googlesource.com/c/platform/frameworks/support/+/3880202))
- Fixed a bug in `VerticalStack`'s `ItemDecorationNode`, where the decorations were not updated in the item scope when the modifier node is reused. ([7ec2c94](https://android-review.googlesource.com/c/platform/frameworks/support/+/3899284))

### Version 1.0.0-alpha03

December 17, 2025

`androidx.xr.glimmer:glimmer:1.0.0-alpha03` is released. Version 1.0.0-alpha03 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/deb96499dfe95073f5c1215c1287787683cb1e92..ec985eed3cba8444e5aaa52a748333397a1298f3/xr/glimmer/glimmer).

**Bug Fixes**

- Behavior updates and bug fixes for Stacks

### Version 1.0.0-alpha02

December 03, 2025

`androidx.xr.glimmer:glimmer:1.0.0-alpha02` is released. Version 1.0.0-alpha02 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/c907d5394acb1b40d6145046653734db55e55b8b..deb96499dfe95073f5c1215c1287787683cb1e92/xr/glimmer/glimmer).

**API Changes**

- New `items(items: List<T>)` and `itemsIndexed(items: List<T>)` extension methods on the `ListScope`. ([Ic2afe](https://android-review.googlesource.com/#/q/Ic2afeb0a723367174de1b5ebd5205533cf1c0db8))
- Provide `FlingBehavior` API for `VerticaList`. ([I16de7](https://android-review.googlesource.com/#/q/I16de7549a51f0c047eafa505756b5e131ef214cd))
- Provide a factory for `VerticalList` focus aware snapping behavior. ([I4a528](https://android-review.googlesource.com/#/q/I4a528a9724944ab72fc80023da266e999edec6d6))

### Version 1.0.0-alpha01

November 05, 2025

`androidx.xr.glimmer:glimmer:1.0.0-alpha01` is released. Version 1.0.0-alpha01 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/c907d5394acb1b40d6145046653734db55e55b8b/xr/glimmer/glimmer).

**New Features**

- Initial developer release of Jetpack Compose Glimmer, design language and UI components for building augmented Android XR experiences. Designed for clarity, legibility, and minimal distraction with simplified styling, differentiated focus, and optimized elevation.
- Get started with our initial set of Jetpack Compose Glimmer components:
  - Text
  - Icons
  - Title Chips
  - Cards
  - Lists
  - Buttons
  - Stacks (Under development)