---
title: https://developer.android.com/blog/posts/upcoming-changes-to-the-nearby-connections-api
url: https://developer.android.com/blog/posts/upcoming-changes-to-the-nearby-connections-api
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[Documentation](https://developer.android.com/blog/categories/documentation.md.txt)

# Upcoming Changes to the Nearby Connections API

1 min read ![](https://developer.android.com/static/blog/assets/Upcoming_Changes_to_the_Nearby_Connections_API_Strapi_11b1de50e2_ZGVCnW.webp) 20 Jul 2026 [![View Wei Wang's profile](https://developer.android.com/static/blog/assets/weiwa_web_6a7b6f6114_ZCJJeG.webp)](https://developer.android.com/blog/authors/wei-wang.md.txt) [Wei Wang](https://developer.android.com/blog/authors/wei-wang.md.txt) Engineering Manager, Android BeTo User privacy and transparency are core to the Android experience. To better align with these principles, we are updating the default behavior of the Nearby Connections API regarding how it interacts with device radios.

### **What is changing?**

Previously, the Nearby Connections API could automatically toggle Wi-Fi and Bluetooth radios ON to facilitate connections without explicit user intervention. Moving forward, the API will no longer automatically enable these radios for 1P and 3P applications.

### **What this means for developers**

If your app relies on Nearby Connections, you will need to update your implementation to account for these changes:

- **Manual Radio Management:**You must ensure that the necessary radios (Wi-Fi or Bluetooth) are enabled before initiating Nearby Connections tasks.
- **User Notification:**If the required radios are disabled, your app must now inform the user and request that they enable them manually. The API will no longer programmatically turn them on for you.

### **Timing**

These changes are scheduled to take effect in late 2026. We recommend reviewing your connection workflows now to ensure a seamless transition for your users.
Written by:

-

  ## [Wei Wang](https://developer.android.com/blog/authors/wei-wang.md.txt)

  ###### Engineering Manager

  [read_more
  View profile](https://developer.android.com/blog/authors/wei-wang) ![View Wei Wang's profile](https://developer.android.com/static/blog/assets/weiwa_web_6a7b6f6114_ZCJJeG.webp) ![View Wei Wang's profile](https://developer.android.com/static/blog/assets/weiwa_web_6a7b6f6114_ZCJJeG.webp)
Continue reading
- ![](https://developer.android.com/static/blog/assets/ABL_176_Opinionated_Build_Guidance_for_Large_Projects_02_63ea297b64_xLsNM.webp) [![View Aurimas Liutikas's profile](https://developer.android.com/static/blog/assets/DSC_0986_3a2188d130_1xTHBJ.webp)](https://developer.android.com/blog/authors/aurimas-liutikas.md.txt) [Documentation](https://developer.android.com/blog/categories/documentation.md.txt)

  ## [Opinionated Build Guidance for Large Projects](https://developer.android.com/blog/posts/opinionated-build-guidance-for-large-projects.md.txt)

  [Aurimas Liutikas](https://developer.android.com/blog/authors/aurimas-liutikas.md.txt)


  Over the years, we have heard from many development teams that one of their biggest challenges as their app grows in size and complexity, is around build performance and speed. To add to the difficulty, our Android documentation didn't provide many specifics around how to tackle these challenges.
  December 9, 2026 1 min read
  - [#Android Studio](https://developer.android.com/blog/topics/android-studio.md.txt)
- ![](https://developer.android.com/static/blog/assets/ABL_123_Streamline_adaptive_testing_with_emulator_commands_Strapi_0d1336f9a2_1recRz.webp) [![View Rob Orgiu's profile](https://developer.android.com/static/blog/assets/Rob_Orgiu_f45ebe80ce_Z2l461S.webp)](https://developer.android.com/blog/authors/rob-orgiu.md.txt) [Documentation](https://developer.android.com/blog/categories/documentation.md.txt)

  ## [Emulator control for adaptive app development](https://developer.android.com/blog/posts/emulator-control-for-adaptive-app-development.md.txt)

  [Rob Orgiu](https://developer.android.com/blog/authors/rob-orgiu.md.txt)


  Adaptive app development is fundamental on Android, but making sure everything looks good and every feature works the way it should require multiple tests on multiple devices. Or does it?
  August 31, 2026 2 min read
  - [#Adaptive apps](https://developer.android.com/blog/topics/adaptive-apps.md.txt)
  - [#Adaptive development](https://developer.android.com/blog/topics/adaptive-development.md.txt)
- ![](https://developer.android.com/static/blog/assets/Strapi_12_28_26_1_c4a6059682_QHttS.webp) [![View Bram Bonné's profile](https://developer.android.com/static/blog/assets/unnamed_36_9de586e13b_Z2f8V4J.webp)](https://developer.android.com/blog/authors/bram-bonne.md.txt)[![View Sebastian Poreba's profile](https://developer.android.com/static/blog/assets/IMG_20260405_130722_dccd84bda6_Z2drvae.webp)](https://developer.android.com/blog/authors/sebastian-poreba.md.txt)[![View Shuaibo Huang's profile](https://developer.android.com/static/blog/assets/unnamed_38_f089ad0c15_2gy4WN.webp)](https://developer.android.com/blog/authors/shuaibo-huang.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Securing Android's network connections for the quantum era](https://developer.android.com/blog/posts/securing-androids-network-connections-for-the-quantum-era.md.txt)

  [Bram Bonné](https://developer.android.com/blog/authors/bram-bonne.md.txt), [Sebastian Poreba](https://developer.android.com/blog/authors/sebastian-poreba.md.txt), [Shuaibo Huang](https://developer.android.com/blog/authors/shuaibo-huang.md.txt)


  We are upgrading Android's network stack to be quantum-resistant to help protect users against future quantum computing threats.
  December 29, 2026 3 min read
  - [#Android Security](https://developer.android.com/blog/topics/android-security.md.txt)
- ![](https://developer.android.com/static/blog/assets/1216_ABL_187_Aura_feature_drop_moment_x_Catalyst_Program_03_b07bcbc389_Z2vv8DY.webp) [![View Loryn Hairston's profile](https://developer.android.com/static/blog/assets/unnamed_13_777347786d_24gdiI.webp)](https://developer.android.com/blog/authors/loryn-hairston.md.txt)[![View Bryan Dellorusso's profile](https://developer.android.com/static/blog/assets/bryan_9de7407503_d30Ca.webp)](https://developer.android.com/blog/authors/bryan-dellorusso.md.txt) [Community](https://developer.android.com/blog/categories/community.md.txt)

  ## [Meet the developers shaping the next wave of Android XR apps](https://developer.android.com/blog/posts/meet-the-developers-shaping-the-next-wave-of-android-xr-apps-2026.md.txt)

  [Loryn Hairston](https://developer.android.com/blog/authors/loryn-hairston.md.txt), [Bryan Dellorusso](https://developer.android.com/blog/authors/bryan-dellorusso.md.txt)


  Google Play now features more than 200 differentiated Made for XR apps and games for immersive experiences, and several Catalyst Program teams are right in the middle of that momentum.
  December 17, 2026 3 min read
  - [#Android XR](https://developer.android.com/blog/topics/android-xr.md.txt)
Stay in the loop


Get the latest Android development insights delivered to your inbox
weekly.
[mail
Subscribe](https://developer.android.com/subscribe) ![A 3D illustration of the Android mascot, wearing a jetpack that's emitting a large cloud of bubbles](https://developer.android.com/static/blog/assets/rocket-android.CVJQZOf1_1zVtXW.webp)