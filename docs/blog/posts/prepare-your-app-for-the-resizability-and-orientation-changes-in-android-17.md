---
title: https://developer.android.com/blog/posts/prepare-your-app-for-the-resizability-and-orientation-changes-in-android-17
url: https://developer.android.com/blog/posts/prepare-your-app-for-the-resizability-and-orientation-changes-in-android-17
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[Product News](https://developer.android.com/blog/categories/product-news.md.txt)

# Prepare your app for the resizability and orientation changes in Android 17

6 min read ![](https://developer.android.com/static/blog/assets/a17beta_bfff40b895_Zm1nii.webp) 13 Feb 2026 [![View Miguel Montemayor's profile](https://developer.android.com/static/blog/assets/miguel_montemayor_552207c1c6_1bnNQc.webp)](https://developer.android.com/blog/authors/miguel-montemayor.md.txt) [Miguel Montemayor](https://developer.android.com/blog/authors/miguel-montemayor.md.txt) Developer Relations Engineer With the release of Android 16 in 2025, we shared our vision for a device ecosystem where apps adapt seamlessly to any screen---whether it's a phone, foldable, tablet, desktop, car display, or XR. Users expect their apps to work everywhere. Whether multitasking on a tablet, unfolding a device to read comfortably, or running apps in a desktop windowing environment, users expect the UI to fill the available display space and adapt to the device posture.

We [introduced significant changes](https://android-developers.googleblog.com/2025/01/orientation-and-resizability-changes-in-android-16.html) to orientation and resizability APIs to facilitate adaptive behavior, while providing a temporary opt-out to help you make the transition. We've already seen many developers successfully adapt to this transition when targeting API level 36.

Now with the release of the Android 17 Beta, we're moving to the next phase of our adaptive roadmap: **Android 17 (API level 37) removes the developer opt-out for orientation and resizability restrictions on large screen devices** (sw \> 600 dp). When you target API level 37, your app must be capable of adapting to a variety of display sizes.

The behavior changes ensure that the Android ecosystem offers a consistent, high-quality experience on all device form factors.

### **What's changing in Android 17**

Apps targeting Android 17 must ensure their compatibility with the phase out of manifest attributes and runtime APIs introduced in Android 16. We understand for some apps this may be a big transition, so we've included best practices and tools for helping avoid common issues later in this blog post.

No new changes have been introduced since Android 16, but the developer opt-out is no longer possible. As a reminder: when your app is running on a large screen---where *large screen* means that the smaller dimension of the display is greater than or equal to 600 dp---the following manifest attributes and APIs are ignored:

**Note:** As previously mentioned with Android 16, these changes do not apply for screens that are smaller than sw 600 dp or apps categorized as games based on the [android:appCategory](https://developer.android.com/guide/topics/manifest/application-element.md.txt#appCategory) flag.

|---|---|
| **Manifest attributes/API** | **Ignored values** |
| [screenOrientation](https://developer.android.com/guide/topics/manifest/activity-element.md.txt#screen) | portrait, reversePortrait, sensorPortrait, userPortrait, landscape, reverseLandscape, sensorLandscape, userLandscape |
| [setRequestedOrientation()](https://developer.android.com/reference/android/app/Activity.md.txt#setRequestedOrientation%28int%29) | portrait, reversePortrait, sensorPortrait, userPortrait, landscape, reverseLandscape, sensorLandscape, userLandscape |
| [resizeableActivity](https://developer.android.com/guide/topics/manifest/application-element.md.txt#resizeableActivity) | all |
| [minAspectRatio](https://developer.android.com/reference/android/R.attr.md.txt#minAspectRatio) | all |
| [maxAspectRatio](https://developer.android.com/reference/android/R.attr.md.txt#maxAspectRatio) | all |

Also, users retain control. In the [aspect ratio settings](https://developer.android.com/guide/practices/device-compatibility-mode.md.txt#user_per-app_overrides), users can explicitly opt-in to using the app's requested behavior.

#### **Prepare your app**

Apps will need to support landscape and portrait layouts for display sizes in the full range of aspect ratios in which users can choose to use apps, including resizable windows, as there will no longer be a way to restrict the aspect ratio and orientation to portrait or to landscape.

#### **Test your app**

Your first step is to test your app with these changes to make sure the app works well across display sizes.

Use Android 17 Beta 1 with the Pixel Tablet and Pixel Fold series emulators in Android Studio, and set the `targetSdkPreview = "CinnamonBun"`. Alternatively, you can use the [app compatibility framework](https://developer.android.com/guide/app-compatibility/test-debug.md.txt) by enabling the `UNIVERSAL_RESIZABLE_BY_DEFAULT` flag if your app does not target API level 36 yet.

We have additional tools to ensure your layouts adapt correctly. You can automatically audit your UI and get suggestions to make your UI more adaptive with [Compose UI Check](https://developer.android.com/develop/ui/compose/tooling/debug.md.txt#compose_ui_check), and simulate specific display characteristics in your tests using [DeviceConfigurationOverride](https://developer.android.com/training/testing/different-screens/tools.md.txt#deviceconfigurationoverride).

For apps that have historically restricted orientation and aspect ratio, we commonly see issues with skewed or misoriented camera previews, stretched layouts, inaccessible buttons, or loss of user state when handling configuration changes.

Let's take a look at some strategies for addressing these common issues.

#### **Ensure camera compatibility**

A common problem on landscape foldables or for aspect ratio calculations in scenarios like multi-window, desktop windowing, or connected displays, is when the camera preview appears stretched, rotated, or cropped.
![](https://developer.android.com/static/blog/assets/camera_preview_issue_463c9db9b7_1br8d2.webp)

*Ensure your camera preview isn't stretched or rotated.*

This issue often happens on large screen and foldable devices because apps assume fixed relationships between camera features (like aspect ratio and sensor orientation) and device features (like device orientation and natural orientation).

To ensure your camera preview adapts correctly to any window size or orientation, consider these four solutions:

#### ***Solution 1: Jetpack CameraX (preferred)***

The simplest and most robust solution is to use the Jetpack CameraX library. Its `PreviewView` UI element is designed to handle all preview complexities automatically:

- `PreviewView` correctly adjusts for sensor orientation, device rotation, and scaling
- PreviewView maintains the aspect ratio of the camera image, typically by centering and cropping (`FILL_CENTER`)
- You can set the scale type to `FIT_CENTER` to letterbox the preview if needed

For more information, see [Implement a preview](https://developer.android.com/training/camerax/preview) in the CameraX documentation.

#### ***Solution 2: CameraViewfinder***

If you are using an existing Camera2 codebase, the `CameraViewfinder` library (backward compatible to API level 21) is another modern solution. It simplifies displaying the camera feed by using a `TextureView` or `SurfaceView` and applying all the necessary transformations (aspect ratio, scale, and rotation) for you.

For more information, see the [Introducing Camera Viewfinder](https://android-developers.googleblog.com/2022/11/introducing-camera-viewfinder.html) blog post and [Camera preview](https://developer.android.com/media/camera/camera2/camera-preview.md.txt#cameraviewfinder) developer guide.

#### ***Solution 3: Manual Camera2 implementation***

If you can't use CameraX or `CameraViewfinder`, you must manually calculate the orientation and aspect ratio and ensure the calculations are updated on each configuration change:

- Get the camera sensor orientation (for example, 0, 90, 180, 270 degrees) from `CameraCharacteristics`
- Get the device's current display rotation (for example, 0, 90, 180, 270 degrees)
- Use the camera sensor orientation and display rotation values to determine the necessary transformations for your `SurfaceView` or `TextureView`
- Ensure the aspect ratio of your output `Surface` matches the aspect ratio of the camera preview to prevent distortion

**Important:** Note the camera app might be running in a portion of the screen, either in multi-window or desktop windowing mode or on a connected display. For this reason, screen size should not be used to determine the dimensions of the camera viewfinder; use [window metrics](https://developer.android.com/media/camera/camera2/camera-preview.md.txt#window_metrics) instead. Otherwise you risk a stretched camera preview.

For more information, see the [Camera preview](https://developer.android.com/media/camera/camera2/camera-preview.md.txt) developer guide and [Your Camera app on different form factors](https://www.youtube.com/watch?v=XcJIrTedfus) video.

#### ***Solution 4: Perform basic camera actions using an Intent***

If you don't need many camera features, a simple and straightforward solution is to perform basic camera actions like capturing a photo or video using the device's default camera application. In this case, you can simply use an `Intent` instead of integrating with a camera library, for easier maintenance and adaptability.

For more information, see [Camera intents](https://developer.android.com/media/camera/camera-intents.md.txt).

#### **Avoid stretched UI or inaccessible buttons**

If your app assumes a specific device orientation or display aspect ratio, the app may run into issues when it's now used across various orientations or window sizes.
![](https://developer.android.com/static/blog/assets/elements_LS_738cafe7fa_ZMU8Us.webp)

*Ensure buttons, textfields, and other elements aren't stretched on large screens.*

You may have set buttons, text fields, and cards to `fillMaxWidth` or `match_parent`. On a phone, this looks great. However, on a tablet or foldable in landscape, UI elements stretch across the entire large screen. In Jetpack Compose, you can use the widthIn modifier to set a maximum width for components to avoid stretched content:

```
Box(
    contentAlignment = Alignment.Center,
    modifier = Modifier.fillMaxSize()
) {
    Column(
        modifier = Modifier
            .widthIn(max = 300.dp) // Prevents stretching beyond 300dp
            .fillMaxWidth()        // Fills width up to 300dp
            .padding(16.dp)
    ) {
        // Your content
    }
}
```

If a user opens your app in landscape orientation on a foldable or tablet, action buttons like **Save** or **Login** at the bottom of the screen may be rendered offscreen. If the container is not scrollable, the user can be blocked from proceeding. In Jetpack Compose, you can add a verticalScroll modifier to your component:

```
Column(
    modifier = Modifier
        .fillMaxSize()
        .verticalScroll(rememberScrollState())
        .padding(16.dp)
)
```

By combining max-width constraints with vertical scrolling, you ensure your app remains functional and usable, regardless of how wide or short the app window size becomes.

See our guide on [building adaptive layouts](https://developer.android.com/develop/ui/compose/build-adaptive-apps.md.txt).

#### **Preserve state with configuration changes**

Removing orientation and aspect ratio restrictions means your app's window size will change much more frequently. Users may rotate their device, fold/unfold it, or resize your app dynamically in split-screen or desktop windowing modes.

By default, these configuration changes destroy and recreate your activity. If your app does not properly manage this lifecycle event, users will have a frustrating experience: scroll positions are reset to the top, half-filled forms are wiped clean, and navigation history is lost. To ensure a seamless adaptive experience, it's critical your app preserves state through these configuration changes. With Jetpack Compose, you can opt-out of recreation, and instead allow window size changes to recompose your UI to reflect the new amount of space available.

See our guide on [saving UI state](https://developer.android.com/topic/libraries/architecture/saving-states.md.txt).

### **Targeting API level 37 by August 2027**

If your app previously opted out of these changes when targeting API level 36, your app will only be impacted by the Android 17 opt-out removal after your app targets API level 37. To help you plan ahead and make the necessary adjustments to your app, here's the timeline when these changes will take effect:

- Android 17: Changes described above will be the baseline experience for large screen devices (smallest screen width \> 600 dp) for **apps that target API level 37** . Developers *will not* have an option to opt-out.

The deadlines for targeting a specific API level are app-store specific. For Google Play, new apps and updates will be required to target API level 37, making this behavior mandatory for distribution in August 2027.

### **Preparing for Android 17**

Refer to the [Android 17 changes page](https://developer.android.com/about/versions/17/behavior-changes-17.md.txt) for all changes impacting apps in Android 17. To test your app, download Android 17 Beta 1 and update to `targetSdkPreview = "CinnamonBun"` or use the [app compatibility framework](https://developer.android.com/guide/app-compatibility/test-debug.md.txt) to enable specific changes.

The future of Android is adaptive, and we're here to help you get there. As you prepare for Android 17, we encourage you to review our guides for [building adaptive layouts](https://developer.android.com/develop/ui/compose/build-adaptive-apps.md.txt) and our [large screen quality guidelines](https://developer.android.com/docs/quality-guidelines/large-screen-app-quality). These resources are designed to help you handle multiple form factors and window sizes with confidence.

Don't wait. Start getting ready for Android 17 today!
Written by:

-

  ## [Miguel Montemayor](https://developer.android.com/blog/authors/miguel-montemayor.md.txt)

  ###### Developer Relations Engineer

  [read_more
  View profile](https://developer.android.com/blog/authors/miguel-montemayor) ![View Miguel Montemayor's profile](https://developer.android.com/static/blog/assets/miguel_montemayor_552207c1c6_1bnNQc.webp) ![View Miguel Montemayor's profile](https://developer.android.com/static/blog/assets/miguel_montemayor_552207c1c6_1bnNQc.webp)
Continue reading
- ![](https://developer.android.com/static/blog/assets/MM_Adaptive_and_device_Meta_18e67bafd8_1vfHD.webp) [![View Fahd Imtiaz's profile](https://developer.android.com/static/blog/assets/Fahd_Imtiaz_259fcb7c47_Z2vO4ST.webp)](https://developer.android.com/blog/authors/fahd-imtiaz.md.txt)[![View Miguel Montemayor's profile](https://developer.android.com/static/blog/assets/miguel_montemayor_552207c1c6_1bnNQc.webp)](https://developer.android.com/blog/authors/miguel-montemayor.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Optimize your apps for the next generation of Samsung Galaxy devices](https://developer.android.com/blog/posts/optimize-your-apps-for-the-next-generation-of-samsung-galaxy-devices.md.txt)

  [Fahd Imtiaz](https://developer.android.com/blog/authors/fahd-imtiaz.md.txt), [Miguel Montemayor](https://developer.android.com/blog/authors/miguel-montemayor.md.txt)


  Today at Galaxy Unpacked, Samsung unveiled its latest lineup of foldable and wearable devices. For developers, this means that the variety of form factors, screen sizes, and device postures your app needs to support is expanding once again.
  July 22, 2026 3 min read
- ![](https://developer.android.com/static/blog/assets/yt_MBG_2_a56f169e60_Z1m2tOK.webp) [![View Fahd Imtiaz's profile](https://developer.android.com/static/blog/assets/Fahd_Imtiaz_259fcb7c47_Z2vO4ST.webp)](https://developer.android.com/blog/authors/fahd-imtiaz.md.txt)[![View Miguel Montemayor's profile](https://developer.android.com/static/blog/assets/miguel_montemayor_552207c1c6_1bnNQc.webp)](https://developer.android.com/blog/authors/miguel-montemayor.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Unfold new possibilities with Compose Adaptive Layouts 1.2 beta](https://developer.android.com/blog/posts/unfold-new-possibilities-with-compose-adaptive-layouts.md.txt)

  [Fahd Imtiaz](https://developer.android.com/blog/authors/fahd-imtiaz.md.txt), [Miguel Montemayor](https://developer.android.com/blog/authors/miguel-montemayor.md.txt)


  With new form factors like the Pixel 10 Pro Fold joining the Android ecosystem, adaptive app development is essential for creating high-quality user experiences across phones, tablets, and foldables.
  September 3, 2025 3 min read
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
Stay in the loop


Get the latest Android development insights delivered to your inbox
weekly.
[mail
Subscribe](https://developer.android.com/subscribe) ![A 3D illustration of the Android mascot, wearing a jetpack that's emitting a large cloud of bubbles](https://developer.android.com/static/blog/assets/rocket-android.CVJQZOf1_1zVtXW.webp)