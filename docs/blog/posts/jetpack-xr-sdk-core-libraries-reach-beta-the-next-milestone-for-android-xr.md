---
title: https://developer.android.com/blog/posts/jetpack-xr-sdk-core-libraries-reach-beta-the-next-milestone-for-android-xr
url: https://developer.android.com/blog/posts/jetpack-xr-sdk-core-libraries-reach-beta-the-next-milestone-for-android-xr
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[Product News](https://developer.android.com/blog/categories/product-news.md.txt)

# Jetpack XR SDK core libraries reach beta: The next milestone for Android XR

2 min read ![](https://developer.android.com/static/blog/assets/Android_XR_beta_release_Strapi_a23ed1d892_2wR9tl.webp) 18 Aug 2026 3 Authors [Amy Zeppenfeld,](https://developer.android.com/blog/authors/amy-zeppenfeld.md.txt) [Greg Underwood,](https://developer.android.com/blog/authors/greg-underwood.md.txt) [Yasmine Evjen](https://developer.android.com/blog/authors/yasmine-evjen.md.txt) Since introducing the Android XR SDK, developers have transformed their ideas into innovative, immersive experiences for XR headsets and wired XR glasses. As the ecosystem expands, you can more easily take those experiences from preview to production and reach users wherever they are.

Today, we're excited to announce that **Jetpack SceneCore** , **ARCore for Jetpack XR** , and **XR Runtime** have reached beta with **Jetpack Compose for XR** to follow soon! This means the APIs are stabilizing, making it a great time to start integrating them into your production workflows and creating for Android XR.

### Why the Jetpack XR SDK?

The Jetpack XR SDK includes all the tools and libraries you need to build immersive and augmented experiences for Android XR. Whether you're porting an existing 2D app or creating a new 3D XR app from scratch, you can do so using the familiar Android development tools you already know and love.

To support your development, this release focuses on providing the fundamental building blocks across the SDK:

- [**Jetpack SceneCore**](https://developer.android.com/jetpack/androidx/releases/xr-scenecore.md.txt): Build and manipulate the Android XR scene graph with 3D content. You can arrange [3D models](https://developer.android.com/develop/xr/jetpack-xr-sdk/add-3d-models.md.txt#place-3d-scenecore), play [spatial audio](https://developer.android.com/develop/xr/jetpack-xr-sdk/add-spatial-audio.md.txt), and use the robust [entity-component](https://developer.android.com/develop/xr/jetpack-xr-sdk/work-with-entities.md.txt) system to create, control, and manage entities.
- [**ARCore for Jetpack XR**](https://developer.android.com/jetpack/androidx/releases/xr-arcore.md.txt): Bring digital content into the real world with perception capabilities. This library powers [depth estimation](https://developer.android.com/develop/xr/jetpack-xr-sdk/arcore/depth.md.txt), [persistent anchors](https://developer.android.com/develop/xr/jetpack-xr-sdk/arcore/anchors.md.txt), [hit testing](https://developer.android.com/develop/xr/jetpack-xr-sdk/arcore/planes.md.txt#perform-hit-test), and [plane identification](https://developer.android.com/develop/xr/jetpack-xr-sdk/arcore/planes.md.txt).
- [**XR Runtime**](https://developer.android.com/jetpack/androidx/releases/xr-runtime.md.txt): Provides the essential runtime foundation of the SDK, handling device lifecycles, session creation, and system configurations that enable the API surface.
- [**Jetpack Compose for XR**](https://developer.android.com/jetpack/androidx/releases/xr-compose.md.txt): Create[spatial UI layouts](https://developer.android.com/develop/xr/jetpack-xr-sdk/ui-compose.md.txt) that take advantage of Android XR's spatial capabilities. This library lets you use familiar Compose concepts to create spatial UIs and will be reaching Beta soon.

### What's new in Beta?

Direct feedback from the developer previews helped shape these beta releases, introducing several important API refinements to ensure these libraries are ready for production.

- **Expanded testing support: New capabilities are now available across the immersive XR libraries, including testing for** [**spatial audio**](https://developer.android.com/reference/androidx/xr/scenecore/testing/SpatialAudioTrackTester.md.txt)**,** [**XR devices**](https://developer.android.com/reference/androidx/xr/runtime/testing/XrDeviceTestRule.md.txt)**, and** [**session configuration**](https://developer.android.com/reference/kotlin/androidx/xr/runtime/testing/SessionTestRule.md.txt)**. See the** [**release notes for each library**](https://developer.android.com/jetpack/androidx/explorer.md.txt?case=all)**for details.**
- **Kotlin coroutines support** : To better align with Kotlin coroutines, [Session.create](https://developer.android.com/reference/kotlin/androidx/xr/runtime/Session.md.txt) is now a suspend function.
- **Terminology and class updates** : AnchorEntity has been renamed to [AnchorSpace](https://developer.android.com/reference/kotlin/androidx/xr/scenecore/AnchorSpace.md.txt), and both [ActivitySpace](https://developer.android.com/reference/kotlin/androidx/xr/scenecore/ActivitySpace.md.txt) and [AnchorSpace](https://developer.android.com/reference/kotlin/androidx/xr/scenecore/AnchorSpace.md.txt) now extend a common [SpaceEntity](https://developer.android.com/reference/kotlin/androidx/xr/scenecore/SpaceEntity.md.txt) class for more consistent spatial management across scenes.

See the full [release notes](https://developer.android.com/jetpack/androidx/versions.md.txt) for each library to check out specific details on naming and API changes.

### Get started and provide feedback

To add these dependencies, include the Google Maven repository in your project and add the newest XR libraries to your build.gradle files.

```kotlin
dependencies {
    implementation("androidx.xr.scenecore:scenecore:1.0.0-beta02")
    implementation("androidx.xr.arcore:arcore:1.0.0-beta02")
    implementation("androidx.xr.runtime:runtime:1.0.0-beta02")

    implementation("androidx.xr.compose:compose:1.0.0-alpha17")

}
```

The ecosystem of Android XR devices that power immersive experiences is expanding, ranging from XR headsets to wired XR glasses. There's never been a better time to start building immersive experiences with the Jetpack XR SDK Beta. Dive in and start building and testing on [Samsung Galaxy XR](https://www.samsung.com/us/xr/galaxy-xr/galaxy-xr/) or [Android XR Emulator](https://developer.android.com/develop/xr/jetpack-xr-sdk/run/create-avds/xr-headsets-glasses.md.txt) today.
- [#Jetpack XR SDK](https://developer.android.com/blog/topics/jetpack-xr-sdk.md.txt)
- [#Android XR](https://developer.android.com/blog/topics/android-xr.md.txt)
- [#Android XR SDK](https://developer.android.com/blog/topics/android-xr-sdk.md.txt)
Written by:

-

  ## [Amy Zeppenfeld](https://developer.android.com/blog/authors/amy-zeppenfeld.md.txt)

  ###### Developer Relations Engineer

  [read_more
  View profile](https://developer.android.com/blog/authors/amy-zeppenfeld) ![View Amy Zeppenfeld's profile](https://developer.android.com/static/blog/assets/IO_69af575bf3_ZUTGe6.webp) ![View Amy Zeppenfeld's profile](https://developer.android.com/static/blog/assets/IO_69af575bf3_ZUTGe6.webp)
-

  ## [Greg Underwood](https://developer.android.com/blog/authors/greg-underwood.md.txt)

  ###### Software Engineering Manager

  [read_more
  View profile](https://developer.android.com/blog/authors/greg-underwood) ![View Greg Underwood's profile](https://developer.android.com/static/blog/assets/PXL_20260813_200301431_PORTRAIT_7a5276fd7a_Au7Pf.webp) ![View Greg Underwood's profile](https://developer.android.com/static/blog/assets/PXL_20260813_200301431_PORTRAIT_7a5276fd7a_Au7Pf.webp)
-

  ## [Yasmine Evjen](https://developer.android.com/blog/authors/yasmine-evjen.md.txt)

  ###### Senior Product Manager

  [read_more
  View profile](https://developer.android.com/blog/authors/yasmine-evjen) ![View Yasmine Evjen's profile](https://developer.android.com/static/blog/assets/unnamed_3_41b10aa98e_ZXr0BV.webp) ![View Yasmine Evjen's profile](https://developer.android.com/static/blog/assets/unnamed_3_41b10aa98e_ZXr0BV.webp)
Continue reading
- ![](https://developer.android.com/static/blog/assets/Google_For_Developers_Android_Text_Strapi_2000x1000_2d4221d884_2cdxMf.webp) [![View Amy Zeppenfeld's profile](https://developer.android.com/static/blog/assets/IO_69af575bf3_ZUTGe6.webp)](https://developer.android.com/blog/authors/amy-zeppenfeld.md.txt)[![View Stevan Silva's profile](https://developer.android.com/static/blog/assets/Stevan_Silva_7661118077_ZaY4rR.webp)](https://developer.android.com/blog/authors/stevan-silva.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Updates to the Android XR SDK: Introducing Developer Preview 4](https://developer.android.com/blog/posts/updates-to-the-android-xr-sdk-introducing-developer-preview-4.md.txt)

  [Amy Zeppenfeld](https://developer.android.com/blog/authors/amy-zeppenfeld.md.txt), [Stevan Silva](https://developer.android.com/blog/authors/stevan-silva.md.txt)


  We're excited to launch Developer Preview 4 of the Android XR SDK, continuing our focus on unifying cross-device development for headsets, wired XR glasses, and intelligent eyewear.
  May 19, 2026 5 min read
  - [#Android XR](https://developer.android.com/blog/topics/android-xr.md.txt)
  - [#Android XR SDK](https://developer.android.com/blog/topics/android-xr-sdk.md.txt)
  - [#Developer Preview](https://developer.android.com/blog/topics/developer-preview.md.txt)
  - [#Unity](https://developer.android.com/blog/topics/unity.md.txt)
  - [#Google I/O](https://developer.android.com/blog/topics/google-i-o.md.txt)
  - +3 ↩
- ![](https://developer.android.com/static/blog/assets/image_7_41c39ddd7d_Z1jLBOK.webp) [![View Loryn Hairston's profile](https://developer.android.com/static/blog/assets/unnamed_13_777347786d_24gdiI.webp)](https://developer.android.com/blog/authors/loryn-hairston.md.txt)[![View Amy Zeppenfeld's profile](https://developer.android.com/static/blog/assets/IO_69af575bf3_ZUTGe6.webp)](https://developer.android.com/blog/authors/amy-zeppenfeld.md.txt)[![View Stevan Silva's profile](https://developer.android.com/static/blog/assets/Stevan_Silva_7661118077_ZaY4rR.webp)](https://developer.android.com/blog/authors/stevan-silva.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Start building audio experiences for intelligent eyewear today](https://developer.android.com/blog/posts/start-building-audio-experiences-for-intelligent-eyewear-today.md.txt)

  [Loryn Hairston](https://developer.android.com/blog/authors/loryn-hairston.md.txt), [Amy Zeppenfeld](https://developer.android.com/blog/authors/amy-zeppenfeld.md.txt), [Stevan Silva](https://developer.android.com/blog/authors/stevan-silva.md.txt)


  Android XR unlocks an exciting way to build helpful audio experiences using the Android tools and code patterns you already know. And today, Gentle Monster and Warby Parker Intelligent Eyewear collections are available for purchase.
  December 10, 2026 3 min read
  - [#Android XR](https://developer.android.com/blog/topics/android-xr.md.txt)
- ![](https://developer.android.com/static/blog/assets/ABL_149_Strapi_A2_B_8fa837edce_1zewyL.webp) [![View Amy Zeppenfeld's profile](https://developer.android.com/static/blog/assets/IO_69af575bf3_ZUTGe6.webp)](https://developer.android.com/blog/authors/amy-zeppenfeld.md.txt)[![View Vinny DaSilva's profile](https://developer.android.com/static/blog/assets/unnamed_5_cdab7ecfba_Z1iwWr5.webp)](https://developer.android.com/blog/authors/vinny-da-silva.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Build for an expanding lineup of Android XR devices with production-ready tools from Android Developer Summit](https://developer.android.com/blog/posts/build-android-xr-devices-tools.md.txt)

  [Amy Zeppenfeld](https://developer.android.com/blog/authors/amy-zeppenfeld.md.txt), [Vinny DaSilva](https://developer.android.com/blog/authors/vinny-da-silva.md.txt)


  From full immersion at home to glanceable experiences on the go, building on Android XR lets you meet users at any moment across the entire spectrum of spatial applications. At Android Developer Summit, we marked an exciting milestone with the launch of XREAL AURA.
  November 6, 2026 3 min read
  - [#Android XR](https://developer.android.com/blog/topics/android-xr.md.txt)
- ![](https://developer.android.com/static/blog/assets/MM_Android_XR_Meta_a489e757ed_Z1JMs6H.webp) [![View Stevan Silva's profile](https://developer.android.com/static/blog/assets/Stevan_Silva_7661118077_ZaY4rR.webp)](https://developer.android.com/blog/authors/stevan-silva.md.txt)[![View Vinny DaSilva's profile](https://developer.android.com/static/blog/assets/unnamed_5_cdab7ecfba_Z1iwWr5.webp)](https://developer.android.com/blog/authors/vinny-da-silva.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [What's New in Android XR: Tooling, Engine Support, and Ecosystem Updates](https://developer.android.com/blog/posts/what-s-new-in-android-xr-tooling-engine-support-and-ecosystem-updates.md.txt)

  [Stevan Silva](https://developer.android.com/blog/authors/stevan-silva.md.txt), [Vinny DaSilva](https://developer.android.com/blog/authors/vinny-da-silva.md.txt)


  From augmented overlays to fully immersive environments, the Android XR ecosystem is expanding rapidly, with the Samsung Galaxy XR already available today.
  June 15, 2026 2 min read
  - [#Android XR](https://developer.android.com/blog/topics/android-xr.md.txt)
  - [#Developer Preview 4](https://developer.android.com/blog/topics/developer-preview-4.md.txt)
Stay in the loop


Get the latest Android development insights delivered to your inbox
weekly.
[mail
Subscribe](https://developer.android.com/subscribe) ![A 3D illustration of the Android mascot, wearing a jetpack that's emitting a large cloud of bubbles](https://developer.android.com/static/blog/assets/rocket-android.CVJQZOf1_1zVtXW.webp)