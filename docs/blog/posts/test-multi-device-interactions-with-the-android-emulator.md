---
title: https://developer.android.com/blog/posts/test-multi-device-interactions-with-the-android-emulator
url: https://developer.android.com/blog/posts/test-multi-device-interactions-with-the-android-emulator
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[Product News](https://developer.android.com/blog/categories/product-news.md.txt)

# Test Multi-Device Interactions with the Android Emulator

1 min read ![](https://developer.android.com/static/blog/assets/Multi_Device_Interactions_with_Android_Emulator_Strapi_5d6ea711e7_zosMV.webp) 13 Apr 2026 [![View Steven Jenkins's profile](https://developer.android.com/static/blog/assets/headshot_e042d23f90_dYVWq.webp)](https://developer.android.com/blog/authors/steven-jenkins.md.txt) [Steven Jenkins](https://developer.android.com/blog/authors/steven-jenkins.md.txt) Product Manager, Android Studio Testing multi-device interactions is now easier than ever with the Android Emulator. Whether you are building a multiplayer game, extending your mobile application across form factors, or launching virtual devices that require a device connection, the Android Emulator now natively supports these developer experiences.

Previously, interconnecting multiple Android Virtual Devices (AVDs) caused significant friction. It required manually managing complex port forwarding rules just to get two emulators to connect.

Now you can take advantage of a new networking stack for the Android Emulator which brings zero-configuration peer-to-peer connectivity across all your AVDs.

### Interconnecting emulator instances

The new networking stack for the Android Emulator transforms how emulators communicate. Previously, each virtual device operated on its own local area network (LAN), effectively isolating it from other AVDs. The new Wi-Fi network stack changes this by creating a shared virtual network backplane that bridges all running instances on the same host machine.

#### Key benefits:

- **Zero-configuration:** No more manual port forwarding or scripting `adb` commands. AVDs on the same host appear on the same virtual network.
- **Peer-to-peer connectivity:** Critical protocols like Wi-Fi Direct and Network Service Discovery (NSD) work out of the box between emulators.
- **Improved stability:** Resolves long-standing stability issues, such as data loss and connection drops found in the legacy stack.
- **Cross-platform consistency:** Works the same across Windows, macOS, and Linux.

### Use Cases

The enhanced emulator networking supports a wide range of multi-device development scenarios:

- **Multi-device apps:** Test file sharing, local multiplayer gaming, or control flows between a phone and another Android device.
- **Continuous integration:** Create robust, automated multi-device test pipelines without flaky network scripts.
- **Android XR \& AI glasses:** Easily test companion app pairing and data streaming between a phone and glasses within Android Studio.
- **Automotive \& Wear OS:** Validate connectivity flows between a mobile device and a vehicle head unit or smartwatch.

*The new emulator networking stack allows multiple AVDs to share a virtual network, enabling direct peer-to-peer communication with zero configuration.*

### Get Started

The new networking capability is enabled by default in the latest Android Emulator release (36.5), which is available via the [Android Studio SDK Manager](https://developer.android.com/studio/intro/update.md.txt#sdk-manager). Just update your emulator and launch multiple devices!

If you need to disable this feature or want to learn more, please refer to our [documentation](https://developer.android.com/studio/run/emulator-networking-interconnect.md.txt).  

As always, we appreciate any feedback. If you find a bug or issue, please [file an issue](https://developer.android.com/studio/report-bugs.md.txt). Also you can be part of our vibrant Android developer community on [LinkedIn](https://www.linkedin.com/showcase/androiddev/posts/?feedView=all), [Medium](https://medium.com/androiddevelopers), [Youtube](https://www.youtube.com/c/AndroidDevelopers/videos), or [X](https://x.com/androidstudio).
Written by:

-

  ## [Steven Jenkins](https://developer.android.com/blog/authors/steven-jenkins.md.txt)

  ###### Product Manager

  [read_more
  View profile](https://developer.android.com/blog/authors/steven-jenkins) ![View Steven Jenkins's profile](https://developer.android.com/static/blog/assets/headshot_e042d23f90_dYVWq.webp) ![View Steven Jenkins's profile](https://developer.android.com/static/blog/assets/headshot_e042d23f90_dYVWq.webp)
Continue reading
- 3 Authors 09 Sep 2026 09 Sep 2026 ![](https://developer.android.com/static/blog/assets/Introducing_Fast_and_Reliable_Wireless_Debugging_Strapi_cf55ad145b_2vFLdh.webp) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Introducing Fast and Reliable Wireless Debugging with Android Debug Bridge (ADB) Wi-Fi 2.0](https://developer.android.com/blog/posts/introducing-fast-and-reliable-wireless-debugging-with-android-debug-bridge-adb-wi-fi-2-0.md.txt)

  [arrow_forward](https://developer.android.com/blog/posts/introducing-fast-and-reliable-wireless-debugging-with-android-debug-bridge-adb-wi-fi-2-0.md.txt) Wireless debugging on Android is now faster, more reliable, and easier to set up than ever. With ADB Wi-Fi 2.0, we've introduced a new server stack and smarter network handling to directly address developer feedback around usability gaps.
  [Steven Jenkins](https://developer.android.com/blog/authors/steven-jenkins.md.txt), [Sherif Eid](https://developer.android.com/blog/authors/sherif-eid.md.txt), [Fabien Sanglard](https://developer.android.com/blog/authors/fabien-sanglard.md.txt) • 1 min read
  - [#Wireless Debugging](https://developer.android.com/blog/topics/wireless-debugging.md.txt)
  - [#ADB Wi-Fi 2.0](https://developer.android.com/blog/topics/adb-wi-fi-2-0.md.txt)
  - [#Android Studio](https://developer.android.com/blog/topics/android-studio.md.txt)
  - +1 ↩
- [![View Simona Milanovic's profile](https://developer.android.com/static/blog/assets/Screenshot_2026_05_19_at_9_30_31_AM_4ebf3b750d_OxFbo.webp)](https://developer.android.com/blog/authors/simona-milanovic.md.txt) 15 Dec 2026 15 Dec 2026 ![](https://developer.android.com/static/blog/assets/ABL_186_1_24313f7522_Z1EOl0B.webp) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Compose Previews, Crashlytics signals, profiling, and 40+ skills --- what's new in Android CLI and skills](https://developer.android.com/blog/posts/android-cli-skills-compose-previews-crashlytics-profiling.md.txt)

  [arrow_forward](https://developer.android.com/blog/posts/android-cli-skills-compose-previews-crashlytics-profiling.md.txt) Today, we're sharing the latest updates to Android CLI.
  [Simona Milanovic](https://developer.android.com/blog/authors/simona-milanovic.md.txt) • 5 min read
- [![View Irene Ang's profile](https://developer.android.com/static/blog/assets/unnamed_35_b07a3afb30_ZO3dCX.webp)](https://developer.android.com/blog/authors/irene-ang.md.txt)[![View Austin Delgado's profile](https://developer.android.com/static/blog/assets/image_10_c89504c38f_Z1CgfRp.webp)](https://developer.android.com/blog/authors/austin-delgado.md.txt) 15 Dec 2026 15 Dec 2026 ![](https://developer.android.com/static/blog/assets/ABL_170_Refreshed_Android_X_Biometric_Libraries_Blog_DESIGN_Header_and_metadataai_17a76cfc68_Z9IsWh.webp) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Introducing the Refreshed AndroidX Biometric Libraries: Built for Jetpack Compose and Modern Android](https://developer.android.com/blog/posts/androidx-biometric-libraries-jetpack-compose-android.md.txt)

  [arrow_forward](https://developer.android.com/blog/posts/androidx-biometric-libraries-jetpack-compose-android.md.txt) Today, we are thrilled to announce the release of the refreshed AndroidX Biometric (version 1.4.0) and the brand-new AndroidX Biometric Compose (version 1.4.0) libraries, redesigned from the ground up for modern Android app development.
  [Irene Ang](https://developer.android.com/blog/authors/irene-ang.md.txt), [Austin Delgado](https://developer.android.com/blog/authors/austin-delgado.md.txt) • 2 min read
  - [#Android X](https://developer.android.com/blog/topics/android-x.md.txt)
Stay in the loop


Get the latest Android development insights delivered to your inbox
weekly.
[mail
Subscribe](https://developer.android.com/subscribe) ![A 3D illustration of the Android mascot, wearing a jetpack that's emitting a large cloud of bubbles](https://developer.android.com/static/blog/assets/rocket-android.CVJQZOf1_1zVtXW.webp)