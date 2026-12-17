---
title: https://developer.android.com/jetpack/androidx/releases/glance-wear
url: https://developer.android.com/jetpack/androidx/releases/glance-wear
source: md.txt
---

> Documentation index: https://developer.android.com/jetpack/androidx/llms.txt

# Glance Wear

Glance Wear is a library for building Widgets for Wear OS

| Latest Update | Stable Release | Release Candidate | Beta Release | Alpha Release |
|---|---|---|---|---|
| December 16, 2026 | - | - | - | [1.0.0-alpha25](https://developer.android.com/jetpack/androidx/releases/glance-wear.md.txt#1.0.0-alpha25) |

## Declaring dependencies

To add a dependency on glance-wear, you must add the Google Maven repository to your
project. Read [Google's Maven repository](https://developer.android.com/studio/build/dependencies#google-maven)
for more information.

Add the dependencies for the artifacts you need in the `build.gradle` file for
your app or module:

### Groovy

```groovy
dependencies {
    implementation "androidx.glance.wear:wear:1.0.0-alpha25"

    implementation "androidx.glance.wear:wear-core:1.0.0-alpha25"
    implementation "androidx.glance.wear:wear-testing:1.0.0-alpha25"
}
```

### Kotlin

```kotlin
dependencies {
    implementation("androidx.glance.wear:wear:1.0.0-alpha25")

    implementation("androidx.glance.wear:wear-core:1.0.0-alpha25")
    implementation("androidx.glance.wear:wear-testing:1.0.0-alpha25")
}
```

For more information about dependencies, see [Add build dependencies](https://developer.android.com/studio/build/dependencies).

## Feedback

Your feedback helps make Jetpack better. Let us know if you discover new issues or have
ideas for improving this library. Please take a look at the
[existing issues](https://issuetracker.google.com/issues?q=componentid:1112273+status:open)
in this library before you create a new one. You can add your vote to an existing issue by
clicking the star button.

[Create a new issue](https://issuetracker.google.com/issues/new?component=1112273&template=1623657)

See the [Issue Tracker documentation](https://developers.google.com/issue-tracker)
for more information.

## Glance Wear Version 1.0

### Version 1.0.0-alpha25

December 16, 2026

`androidx.glance.wear:wear-*:1.0.0-alpha25` is released. Version 1.0.0-alpha25 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/5086ec67fb0ed9263046241f1efff502af9cf5ba..c475589af9bd1f8c6dde8510a05af9461d90bb4d/glance/wear).

**API Changes**

- Added an `edgeToEdge` parameter to `WearWidgetDocument` to allow the content area to extend all the way to the container edges without inner padding, and replaced the composable lambda `WearWidgetPreview` overload with one accepting `WearWidgetDocument` directly. ([I99530](https://android-review.googlesource.com/#/q/I99530d956998066f00643256818863d3be277fc8))

### Version 1.0.0-alpha24

December 02, 2026

`androidx.glance.wear:wear:1.0.0-alpha24`, `androidx.glance.wear:wear-core:1.0.0-alpha24`, and `androidx.glance.wear:wear-tooling-preview:1.0.0-alpha24` are released. Version 1.0.0-alpha24 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/3e55c1ad889c6c0087b0bf6720b1a970b6e8ea3b..5086ec67fb0ed9263046241f1efff502af9cf5ba/glance/wear).

**API Changes**

- Added `WearWidgetDocument` constructor and `WearWidgetPreview` overload accepting a `@RemoteComposable @Composable () -> Unit` background. `WearWidgetBrush` and its overloads will be removed in a future alpha release. ([Id4cd0](https://android-review.googlesource.com/#/q/Id4cd063e2737bcaf7f99334869adb5db1fbbcf81))
- Added `wear-testing` submodule in group androidx.glance.wear ([I44449](https://android-review.googlesource.com/#/q/I44449172d7ee5205afcc1fc1fcd07aa3d202266b))

**Bug Fixes**

- Removed `WearWidgetBrush` background lint checks (`WearWidgetInvalidBackground` and empty `WearWidgetBrush` detection) as `WearWidgetBrush` is being replaced by composable backgrounds. ([Ia2404](https://android-review.googlesource.com/#/q/Ia240475b0bae97b77b7e1243e8d663b6b1209876))

### Version 1.0.0-alpha23

November 18, 2026

`androidx.glance.wear:wear:1.0.0-alpha23`, `androidx.glance.wear:wear-core:1.0.0-alpha23`, and `androidx.glance.wear:wear-tooling-preview:1.0.0-alpha23` are released. Version 1.0.0-alpha23 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/a021adf44194ae86e596ae25ca43d5e4e18f6926..fada7ec3895a502f299e1c8e230423bcc9b37f16/glance/wear).

**Additional changes**

- Updated the default squircle widget preview container specs ([I4bef6](https://android-review.googlesource.com/#/q/I4bef61b36630db52d6178e0783be9ee6d1612555)):
  - Height updated to 64dp (small) and 124dp (large)
  - Corner Radius updated to 32dp
  - Safe inner padding updated to 10dp
- Added Lint check to ensure Wear widget configuration activities include the required `PROVIDER_CONFIG` category in their `<intent-filter>`. ([Id30a6](https://android-review.googlesource.com/#/q/Id30a61c2df3d8d332407cefe0ae86adad9550dad))

### Version 1.0.0-alpha22

November 04, 2026

`androidx.glance.wear:wear:1.0.0-alpha22`, `androidx.glance.wear:wear-core:1.0.0-alpha22`, and `androidx.glance.wear:wear-tooling-preview:1.0.0-alpha22` are released. Version 1.0.0-alpha22 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/3566803898b060d7136357220affc9ece8236019..a021adf44194ae86e596ae25ca43d5e4e18f6926/glance/wear).

**API Changes**

- Glance Wear now throws `WearWidgetContentTooLargeException` with actionable guidance when a widget's content is too large to be sent to the host (for example due to large bitmaps in `RemoteImage`), instead of failing with an obscure Binder error. ([I9eb1c](https://android-review.googlesource.com/#/q/I9eb1cf1f99f4e4162ac5125d1827f66f40bf04e5))
- Added `WearWidgetConfigExtras` with helper to extract widget configuration parameters and moved constants from `GlanceWearWidget` to `WearWidgetConfigExtras`. ([I70561](https://android-review.googlesource.com/#/q/I7056161b8fabeb8cb173e9ed03034e5165ecaa97))
- Added `GlanceWearProfiles.createWearWidgetsProfile(WearWidgetParams)` to create a profile configured with the host-supported operations. ([I51f28](https://android-review.googlesource.com/#/q/I51f284bc74acdcb5a5cac7eb54f0004562b38598))
- Exposed `horizontalPaddingDp`, `verticalPaddingDp`, and `cornerRadiusDp` in `WearWidgetParams`. ([I19925](https://android-review.googlesource.com/#/q/I19925bc109768e7b075279fade17e4d9651e5ced))

**Additional changes**

- Changes to use newly aligned parameter names and order across Remote Compose library.([I2e164](https://android-review.googlesource.com/#/q/I2e16470215ea1568e5667056d44f6e17db4310f1))
- Wear Widgets can now use the `onTouchDown`, `onTouchUp` and `onTouchCancel` modifiers on all Wear OS devices that support widgets, not only on devices with the latest widget renderer. Use them to show press feedback, such as a pressed state on a button. ([I6dce7](https://android-review.googlesource.com/#/q/I6dce7d3fa15ef09258f4411406270e2cb6646911))
- Added the `MODIFIER_TOUCH_DOWN`, `MODIFIER_TOUCH_UP` and `MODIFIER_TOUCH_CANCEL` operations to the Wear Widgets profile (`GlanceWearProfiles`), so widgets can use `onTouchDown`, `onTouchUp` and `onTouchCancel` on hosts that support them. ([Id4a9a](https://android-review.googlesource.com/#/q/Id4a9a4520d6f123af811dc4b715e4d3fa409ab98))

### Version 1.0.0-alpha21

October 21, 2026

`androidx.glance.wear:wear:1.0.0-alpha21`, `androidx.glance.wear:wear-core:1.0.0-alpha21`, and `androidx.glance.wear:wear-tooling-preview:1.0.0-alpha21` are released. Version 1.0.0-alpha21 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/988ac9734e8223273eb7f186ee1639ee68deb025..a61b956e948f613f1f05085e98efb56302b159b7/glance/wear).

**API Changes**

- Added `GlanceWearProfiles.wearWidgets` `RemoteCompose` profile for Glance Wear widgets and their supported operations. ([I84225](https://android-review.googlesource.com/#/q/I842250188fb9b09dab7933047fcf417c30c34d5f))

### Version 1.0.0-alpha20

October 07, 2026

`androidx.glance.wear:wear:1.0.0-alpha20`, `androidx.glance.wear:wear-core:1.0.0-alpha20`, and `androidx.glance.wear:wear-tooling-preview:1.0.0-alpha20` are released. Version 1.0.0-alpha20 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/b2b5ae7b0fe1bb4eece7018878fe5f18c5967a2f..988ac9734e8223273eb7f186ee1639ee68deb025/glance/wear).

**API Changes**

- Added `CATEGORY_PROVIDER_CONFIG`, `EXTRA_CONFIG_WIDGET_ID`, and `EXTRA_CONFIG_PROVIDER_COMPONENT` constants to `GlanceWearWidget` for handling widget provider configuration intents. ([I32fa4](https://android-review.googlesource.com/#/q/I32fa43745cf396b44a4ea3c9a9a433ec45e7ec0f))
- Renamed `useSafeFallbackRendererVersion` parameter in the `WearWidgetPreview` to `useBaselineHostVersion`. ([I07bca](https://android-review.googlesource.com/#/q/I07bca2454493419942790f3ddecef72d4ea1f453))

**Bug Fixes**

- Fixed widget updates in the Widget Tray Emulator when calling `triggerUpdateAll` on debuggable builds. ([I22d3f](https://android-review.googlesource.com/#/q/I22d3f0648dec97e25ee2443bc14c96455a08c8c1))
- Changed the default value of `useSafeFallbackRendererVersion` in `WearWidgetPreview` from `true` to `false` so previews render with the latest renderer version by default. ([Ied6b9](https://android-review.googlesource.com/#/q/Ied6b9490e4ebdc068dd84027cac798dbcf47543e))

### Version 1.0.0-alpha19

September 23, 2026

`androidx.glance.wear:wear:1.0.0-alpha19`, `androidx.glance.wear:wear-core:1.0.0-alpha19`, and `androidx.glance.wear:wear-tooling-preview:1.0.0-alpha19` are released. Version 1.0.0-alpha19 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/e4bd62f853853bf3522ed15681c58ef28b09ed44..b2b5ae7b0fe1bb4eece7018878fe5f18c5967a2f/glance/wear).

Internal test changes only.

### Version 1.0.0-alpha18

September 09, 2026

`androidx.glance.wear:wear:1.0.0-alpha18`, `androidx.glance.wear:wear-core:1.0.0-alpha18`, and `androidx.glance.wear:wear-tooling-preview:1.0.0-alpha18` are released. Version 1.0.0-alpha18 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/f3ed195f0c9ef9eafe437351d974c9ec49ecc2ea..ff5f9e2dab00ff4a25527186a3232db08dc66d5a/glance/wear).

**API Changes**

- Added `useSafeFallbackRendererVersion` parameter to `WearWidgetPreview` to allow previewing widgets with a safe fallback set of supported operations for older hosts. ([I9c324](https://android-review.googlesource.com/#/q/I9c3240b12f9e8615b736f330345ccda38560a885))

**Bug Fixes**

- `compileSdk` for Compose libraries updated to 37.1. This will require transitively updating `compileSdk` for all apps and libraries using Compose. ([I05b0f](https://android-review.googlesource.com/#/q/I05b0f9385d2b99ddcc4041b2ce2d96aea3bd391e))
- Added lint check to warn against redundant `fontFamily` parameter usages in Wear widgets. ([I7730c](https://android-review.googlesource.com/#/q/I7730ccbdd3e8c0390f0691adc17b72280670f496))

### Version 1.0.0-alpha17

August 26, 2026

`androidx.glance.wear:wear:1.0.0-alpha17`, `androidx.glance.wear:wear-core:1.0.0-alpha17`, and `androidx.glance.wear:wear-tooling-preview:1.0.0-alpha17` are released. Version 1.0.0-alpha17 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/384f3c27346bf5812f359330dc2310f0cbb66402..dbfd25ce92ea92b4960bf8613bbdb777c6357845/glance/wear).

**New features**

- Added lint checks in Glance Wear to enforce that each `<container>` in a `<wearwidget-provider>` XML for Widget Metadata explicitly specifies a type attribute that is supported and does not define duplicate types. ([I52c9a](https://android-review.googlesource.com/#/q/I52c9a35567634046882911f939a7c56f5a0ed0d5), [b/464458215](https://issuetracker.google.com/issues/464458215))

### Version 1.0.0-alpha16

August 12, 2026

`androidx.glance.wear:wear:1.0.0-alpha16`, `androidx.glance.wear:wear-core:1.0.0-alpha16`, and `androidx.glance.wear:wear-tooling-preview:1.0.0-alpha16` are released. Version 1.0.0-alpha16 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/61ee8cd421d0c0252d8db0253b739de537999371..384f3c27346bf5812f359330dc2310f0cbb66402/glance/wear).

**New features**

- Added Lint validation for `<wearwidget-provider>` XML metadata to ensure required configuration elements (such as `container` and `previewImage`) are present. ([Ia9983](https://android-review.googlesource.com/#/q/Ia99833b17e492bfb49f34fa513c6e34f2138f7f5), [b/464458215](https://issuetracker.google.com/issues/464458215))
- Added Lint error warning for setting black or transparent background to a Wear Widget ([Idedb0](https://android-review.googlesource.com/#/q/Idedb0242b97a17aeda7c917c6973fb317939706e), [b/529269573](https://issuetracker.google.com/issues/529269573))
- Enabled `CORE_TEXT` Remote Compose operation for Wear Widgets profile. This allows `RemoteText` to use variable font features, such as font axes, line heights, etc., on supported Host renderers, with automatic fallback when its not supported.

**Fixes**

- Updated KDocs for `AssociateWithGlanceWearWidget` annotation per developers' feedback

### Version 1.0.0-alpha15

July 29, 2026

`androidx.glance.wear:wear:1.0.0-alpha15`, `androidx.glance.wear:wear-core:1.0.0-alpha15`, and `androidx.glance.wear:wear-tooling-preview:1.0.0-alpha15` are released. Version 1.0.0-alpha15 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/e37cf4eae99bdc35def1209921d658612e2edbc3..61ee8cd421d0c0252d8db0253b739de537999371/glance/wear).

**New features**

- Added Lint warning when setting empty background to the Wear Widget document. ([Ic6475](https://android-review.googlesource.com/#/q/Ic6475d9ea8ca02015df3ed22f50786200581b9b8), [b/529269573](https://issuetracker.google.com/issues/529269573))

### Version 1.0.0-alpha14

July 15, 2026

`androidx.glance.wear:wear:1.0.0-alpha14`, `androidx.glance.wear:wear-core:1.0.0-alpha14`, and `androidx.glance.wear:wear-tooling-preview:1.0.0-alpha14` are released. Version 1.0.0-alpha14 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/ba3014c143b9c9782fe30bc766c5dced55e13453..d69490a714532fe8324db40750cd9169294c445f/glance/wear).

**API Changes**

- We have added `RoundAllWidgetPreviewParams`, `RoundSmallWidgetPreviewParams`, and `RoundLargeWidgetPreviewParams` preview parameter providers for fully rounded Glance Wear widgets. ([If5336](https://android-review.googlesource.com/#/q/If5336d9d33778b72e1db0728e10c973adb42349e), [b/512405233](https://issuetracker.google.com/issues/512405233))

**New features**

- We have set up and added Linter library for Glance Wear widgets.([If4218](https://android-review.googlesource.com/#/q/If421854c5ccfcf1639916028c7e33a5d055627af), [b/527402079](https://issuetracker.google.com/issues/527402079))
  - Added a lint check to ensure that subclasses of `GlanceWearWidgetService` explicitly declare their associated widget class using the `@AssociateWithGlanceWearWidget` annotation. ([Idc575](https://android-review.googlesource.com/#/q/Idc575b0e4bc0f8ee90363c8a4fd78f5a45c6173c), [b/477024153](https://issuetracker.google.com/issues/477024153))
- We have improved backwards compatiblity for widgets running on older Hosts by propagating supported operations via `WearWidgetParams` and adding filtering the profile of allowed operations to those. ([Ib0a1b](https://android-review.googlesource.com/#/q/Ib0a1b193a65263dfa68d8cd768f71d39a4d55c3e), [I83cb1](https://android-review.googlesource.com/#/q/I83cb1ee32af7466fb31bb560a167fc081a57c96e), \[b/526716195\])

### Version 1.0.0-alpha13

July 01, 2026

`androidx.glance.wear:wear:1.0.0-alpha13`, `androidx.glance.wear:wear-core:1.0.0-alpha13`, and `androidx.glance.wear:wear-tooling-preview:1.0.0-alpha13` are released. Version 1.0.0-alpha13 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/14c2f2ed81d0f61a3227641684cd875e95dd6529..ba3014c143b9c9782fe30bc766c5dced55e13453/glance/wear).

**API Changes**

- Removed the permission check from `heartRateAccuracy` ([I14269](https://android-review.googlesource.com/#/q/I14269c1e05223e2b3b851749b40cf24b61e6be15), [b/522444636](https://issuetracker.google.com/issues/522444636))

**Bug fixes**

- We have tweaked the Squircle shaped Wear widget params for preview per UX feedback

### Version 1.0.0-alpha12

June 17, 2026

`androidx.glance.wear:wear:1.0.0-alpha12`, `androidx.glance.wear:wear-core:1.0.0-alpha12`, and `androidx.glance.wear:wear-tooling-preview:1.0.0-alpha12` are released. Version 1.0.0-alpha12 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/3fad9a116191a476216752005ae5752c236e4faf..14c2f2ed81d0f61a3227641684cd875e95dd6529/glance/wear).

**New features**

- **Added `AssociateWithGlanceWearWidget` that *must* be used on the `GlanceWearWidgetService` to provide which implementation of `GlanceWearWidget` it is associated to.** ([Ifcabb](https://android-review.googlesource.com/#/q/Ifcabb316a0dc3fcd5fc0d5a5878fe8ad281ed8ad), [b/514679763](https://issuetracker.google.com/issues/514679763))

  - For example:

       @AssociateWithGlanceWearWidget(MyGlanceWearWidget::class)
       class MyGlanceWearWidgetService : GlanceWearWidgetService() {
         override val widget = MyGlanceWearWidget()
       }
       ```

- We have added `image` brush to `WearWidgetBrush` to support bitmap backgrounds in Wear Widgets. ([I9a228](https://android-review.googlesource.com/#/q/I9a22801ae1d5e5d5fe473a51b153f3e0e8e97312), [b/513481558](https://issuetracker.google.com/issues/513481558))

- We have introduced a `@Composable` helper function, `WearWidgetPreview`, to simplify the development of Glance Wear widgets by removing the boilerplate required for IDE previews.

**API Changes**

- Renamed `androidx.glance.wear.health.DataType` to `androidx.glance.wear.health.HealthData` ([I4cb0b](https://android-review.googlesource.com/#/q/I4cb0b961829680053b1611b153d0c5ce9f5dcb0c), [b/516746689](https://issuetracker.google.com/issues/516746689))
- `isHeartRateBpmAvailable` is exposed to determine if `heartRateBpm` is available on the host. ([I5999d](https://android-review.googlesource.com/#/q/I5999d40f4cd432e921a7b10ecdff67d566f0d06c), [b/514641567](https://issuetracker.google.com/issues/514641567))
- Exposed `RemoteInt` compare operators. ([I5fe3d](https://android-review.googlesource.com/#/q/I5fe3d4e06e25650003dcea04cdef1c252612bf06), [b/513228889](https://issuetracker.google.com/issues/513228889))
- Exposed `captureRemoteDocument` Flow API and a new `captureSingleRemoteDocument` overload (which takes `RemoteCreationDisplayInfo`) as public APIs. ([I87b0e](https://android-review.googlesource.com/#/q/I87b0ef46ca9cbaae9375053ab8d0618921aa1957), [b/513228889](https://issuetracker.google.com/issues/513228889))
- We have added `@CallSuper` to `GlanceWearWidgetService` lifecycle methods

### Version 1.0.0-alpha11

June 03, 2026

`androidx.glance.wear:wear:1.0.0-alpha11`, `androidx.glance.wear:wear-core:1.0.0-alpha11`, and `androidx.glance.wear:wear-tooling-preview:1.0.0-alpha11` are released. Version 1.0.0-alpha11 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/b5d2acb5ad0a36c9d2aba8feb4c7951165f30fbe..59d7db8fc3c97056707d1f7a4b415c80d9a8688a/glance/wear).

**API Changes**

- We have added `WearWidgetPreview` for previewing Wear Widgets in Android Studio. ([I36504](https://android-review.googlesource.com/#/q/I36504163576c4869ecd67732321dc7535edf3467), [b/485147770](https://issuetracker.google.com/issues/485147770))
- Expose `is*Available` (`isDailyStepsAvailable`, etc.) variables to verify if the related health data type is available and valid. ([Ib98a7](https://android-review.googlesource.com/#/q/Ib98a78eec469c425b2ab8f3b231e9fae562437e0), [b/498179656](https://issuetracker.google.com/issues/498179656))
- Added `triggerUpdateAll` API to `GlanceWearWidget` to trigger update on all widgets of the given app. ([I6ab20](https://android-review.googlesource.com/#/q/I6ab20fe37b23d531d38c622e31acdbe4e1b83f3c), [b/510896410](https://issuetracker.google.com/issues/510896410))

**Bug Fixes**

- Include Renderer version information in the `WearWidgetParams` as internal field to prevent breakage in the document generated with the alpha10 version. ([Idcf8e](https://android-review.googlesource.com/#/q/Idcf8e6e180db390b74d2b283920d1f81dfb797b2), [b/511263591](https://issuetracker.google.com/issues/511263591), [b/512830184](https://issuetracker.google.com/issues/512830184))
- Trigger force pull update flow in debug mode or emulator for Wear Widgets.

### Version 1.0.0-alpha10

May 19, 2026

`androidx.glance.wear:wear:1.0.0-alpha10`, `androidx.glance.wear:wear-core:1.0.0-alpha10`, and `androidx.glance.wear:wear-tooling-preview:1.0.0-alpha10` are released. Version 1.0.0-alpha10 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/e29a10982f4299b1fa812e229d76792092a62814..376d4304794a4ceb62b09f6b61dd88688bda018d/glance/wear).

**API Changes**

- Expose `glance.wear.health.DataType` APIs in Wear Widget. These APIs can be used by developers to access system health data.

**Bug Fixes**

- Fixed a crash loop happening in the *alpha09* version on Wear 7 emulator or devices running 1.6 renderer by not allowing empty font axis to be send to the Player for Glance Wear Widget.

### Version 1.0.0-alpha09

May 06, 2026

`androidx.glance.wear:wear:1.0.0-alpha09` and `androidx.glance.wear:wear-core:1.0.0-alpha09` are released. Version 1.0.0-alpha09 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/df4b49eda6f6834b6bc4c8aa30a581fa577a511e..7115d2ecdb44b1d7d55e95cae78fa4736ee25d13/glance/wear).

**API Changes**

- We have added `ExperimentalGlanceWearApi` which will be used for experimental Glance Wear features. ([Id2f76](https://android-review.googlesource.com/#/q/Id2f764bcb6fc427eb0e013e76e7554b172bc9f43), [b/498179813](https://issuetracker.google.com/issues/498179813))

**Bug Fixes**

- Updated the parser for Wear Widget XML metadata to be aware of widgets during boot.

### Version 1.0.0-alpha08

April 22, 2026

`androidx.glance.wear:wear:1.0.0-alpha08` and `androidx.glance.wear:wear-core:1.0.0-alpha08` are released. Version 1.0.0-alpha08 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/951845221205b7a428a9d779107760fc929863ee..df4b49eda6f6834b6bc4c8aa30a581fa577a511e/glance/wear).

**Bug Fixes**

- Added `<queries>` tag to the manifest of `glance:wear:wear` library to make sure the `PackageManager` queries the correct services for push updates. ([I192787](https://android-review.googlesource.com/#/q/I192787bae1d03dcd83c824e30a010e2ce7ea514c))

**Other**

- Reverted "Updates Compose compileSdk to 37" ([I6007](https://android-review.googlesource.com/#/q/I60078d5774b303651921c5c0a26ab0cf7ce09205)) which also applies to glance-wear, so the compileSdk requirement is no longer 37 in this release.

### Version 1.0.0-alpha07

April 08, 2026

`androidx.glance.wear:wear:1.0.0-alpha07` and `androidx.glance.wear:wear-core:1.0.0-alpha07` are released. Version 1.0.0-alpha07 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/4f1927c2c3b66d0c3a6b9118974d818d2dc5a06a..4c9e6b44e0f35c9a0595abec3ba2fd139900c25d/glance/wear).

**New Features**

- Add default Wear Widget background when `WearWidgetBrush` is empty or not specified. ([I8300b](https://android-review.googlesource.com/#/q/I8300b8047772ed0bcafbc0d37cd0da8e0307ad88))
- Update `getActiveWidgets` API to return the Container Type of the Widget. ([2772eb1](https://android-review.googlesource.com/#/q/I9383b031feccedbc967e25bd54acc055d968555e))

**API Changes**

- Change Widget update API to take `WidgetInstanceId` and add helper for fetching IDs for a given widget. The new api throws `IllegalArgumentException` if the provided id is invalid or not owned by the caller. ([I6f3c5](https://android-review.googlesource.com/#/q/I6f3c5d0fe4d2e7fa94fecfa3333eb6fa7b424779), [b/446828899](https://issuetracker.google.com/issues/446828899))
- Add vertical and horizontal gradient in `WearWidgetBrush`. ([If70ae](https://android-review.googlesource.com/#/q/If70ae449194e0c30c43053cdbcd7ed8fed3d6fdb), [b/470080675](https://issuetracker.google.com/issues/470080675))

### Version 1.0.0-alpha06

March 25, 2026

`androidx.glance.wear:wear:1.0.0-alpha06` and `androidx.glance.wear:wear-core:1.0.0-alpha06` are released. Version 1.0.0-alpha06 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/1a508f033de883ba2853b9f9ae1853eec7010638..fe367de0a74244126fbc65fbf03d56061fb84f79/glance/wear).

**New Features**

- Define the operations for Wear Widgets profile inline.

**API Changes**

- We have renamed `CONTAINER_TYPE_FULLSCREEN` to `CONTAINER_TYPE_TILE_COMPAT` to better differentiate fullscreen compatibility widget. This includes reverting of mapping previously `FULLSCREEN` type to `LARGE` in Widget params.

### Version 1.0.0-alpha05

March 11, 2026

`androidx.glance.wear:wear:1.0.0-alpha05` and `androidx.glance.wear:wear-core:1.0.0-alpha05` are released. Version 1.0.0-alpha05 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/6e23fc0c137022098ae2d043778ffdc56402ba5e..1a508f033de883ba2853b9f9ae1853eec7010638/glance/wear).

**API Changes**

- We have added `WearWidgetBrush`API with the `color` method to be used for the Wear Widget background. ([I66f54](https://android-review.googlesource.com/#/q/I66f54dde07793ac7a00c48d374ec04824b9b3858), [b/464273091](https://issuetracker.google.com/issues/464273091))
- `fetchActiveWidgetsForProvider` method has been removed as there is already `fetchActiveWidgets`. ([I85e4e](https://android-review.googlesource.com/#/q/I85e4e22abd2144a97e4b2765f285c204bbe0c2ab), [b/486197890](https://issuetracker.google.com/issues/486197890))

### Version 1.0.0-alpha04

February 25, 2026

`androidx.glance.wear:wear:1.0.0-alpha04` and `androidx.glance.wear:wear-core:1.0.0-alpha04` are released. Version 1.0.0-alpha04 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/cdf076c6abd0f3125cb0302756fcb77fe981ab7c..6e23fc0c137022098ae2d043778ffdc56402ba5e/glance/wear).

**API Changes**

- Added `GlanceWearWidgetManager` API for allowing Apps to query their active widgets and tiles. ([I5be95](https://android-review.googlesource.com/#/q/I5be95954c759493c4bf978b812e5a5e53daf6394))
- We have moved APIs from the `glance:wear:wear-core` library into the `androidx.glance.wear.core` package. ([I429cf](https://android-review.googlesource.com/#/q/I429cf4c36d27bc8fc01115194b20806f10950dde))

**Bug Fixes**

- Expose common Remote Composable and Modifier types ([Id1d40](https://android-review.googlesource.com/#/q/Id1d40acae7af63f9acb99438adaa992035fd3c01))

### Version 1.0.0-alpha03

February 11, 2026

`androidx.glance.wear:wear:1.0.0-alpha03` and `androidx.glance.wear:wear-core:1.0.0-alpha03` are released. Version 1.0.0-alpha03 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/c56b41d38e8ee7017db4bb3446a0598f8d80e378..2e98d140740558dc55710bde96311d2e0e8d5cfd/glance/wear).

**API Changes**

- Add support for Interaction Events to `GlanceWearWidget`. ([Ia4e28](https://android-review.googlesource.com/#/q/Ia4e285fc6cab170b37cb647a2a2749c82d2d347e), [b/469808447](https://issuetracker.google.com/issues/469808447))

### Version 1.0.0-alpha02

January 28, 2026

`androidx.glance.wear:wear:1.0.0-alpha02` and `androidx.glance.wear:wear-core:1.0.0-alpha02` are released. Version 1.0.0-alpha02 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/adeb519268e4eeff7d0a5a9d024dbe26d88bb6ad..715e22619094effc2ba1fd528cd9a07b1f5d0046/glance/wear).

**New Features**

- Re-map FULLSCREEN to LARGE in Widget params ([ad78d95](https://android.googlesource.com/platform/frameworks/support/+/ad78d95768ffb0c857248b01e2b485cbf1da2282))

**Bug Fixes**

- Fixed usage of DataStore that would prevent multiple widget instances of being shown ([474f3e4](https://android.googlesource.com/platform/frameworks/support/+/474f3e45918122164889e5a04802b7dd000c530e))

### Version 1.0.0-alpha01

January 14, 2026

`androidx.glance.wear:wear:1.0.0-alpha01` and `androidx.glance.wear:wear-core:1.0.0-alpha01` are released. Version 1.0.0-alpha01 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/adeb519268e4eeff7d0a5a9d024dbe26d88bb6ad/glance/wear).

- Glance Wear is a library for building Widgets for Wear OS using `RemoteCompose`.