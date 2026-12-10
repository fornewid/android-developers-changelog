---
title: https://developer.android.com/blog/posts/bring-native-visibility-to-your-vo-ip-app-experience-with-telecom-s-latest-alpha
url: https://developer.android.com/blog/posts/bring-native-visibility-to-your-vo-ip-app-experience-with-telecom-s-latest-alpha
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[Product News](https://developer.android.com/blog/categories/product-news.md.txt)

# Bring Native Visibility to Your VoIP App Experience with Telecom's Latest Alpha

2 min read ![](https://developer.android.com/static/blog/assets/Bring_Native_Visibilityto_Your_Vo_IP_App_Experience_Strapi_4359a69748_2ewsGa.webp) 14 May 2026 [![View Nataraj K R's profile](https://developer.android.com/static/blog/assets/Nataraj_K_work_profile_20e513e403_2qRRKe.webp)](https://developer.android.com/blog/authors/nataraj-k-r.md.txt) [Nataraj K R](https://developer.android.com/blog/authors/nataraj-k-r.md.txt) Developer Relations Engineer, Android Developer Engineering The initial launch of the Jetpack Telecom library introduced [`CallsManager`](https://developer.android.com/reference/androidx/core/telecom/CallsManager.md.txt), replacing the legacy `ConnectionService` API to simplify VoIP integration. CallsManager streamlines call lifecycle management and audio routing while enabling interactions with remote surfaces like smartwatches, Bluetooth devices, and Android Auto. Additionally, it supports call extensions for richer features---such as participant handling, custom icons, call silencing and meeting summary on remote surfaces ---all while maintaining backward compatibility down to Android O (API Level 26).

Building on this foundation, **Jetpack Telecom v1.1.0** brings native-level visibility and convenience to third-party VoIP apps. This latest release introduces powerful new capabilities, including unified call history, call log exclusion, and native callback functionality, making call management more seamless than ever for users.

Here is a closer look at what's new and how you can implement these features in your applications.

### **Bridging the Dialer Gap: Unified call history and Callbacks**

Historically, users have had to open individual third-party apps to view their VoIP call history or return a missed call. With the new integrated call logging feature, system dialer apps can now surface call logs directly from third-party VoIP apps.

Even better, users can now initiate a callback to a VoIP contact straight from their native system dialer, streamlining the communication experience.

**How it works:**

To opt-in to this feature, do the following:

1. **Register for Callbacks:** Your VoIP app must register a new system-protected intent: `TelecomManager.ACTION_CALL_BACK`.
2. **Log the Call:** Use `TelecomManager.addCall` (or related Jetpack APIs) to ensure the system automatically logs the call.
3. **Manage Call IDs:** When a call is registered, `CallControlScope.getCallId` provides a unique UUID. The system dialer uses this exact `TelecomManager.EXTRA_UUID` when creating the callback intent.
4. **Initiate the Callback:** Your application must store and manage the call details associated with this UUID. When the system dialer fires the callback intent with the `EXTRA_UUID`, your app can seamlessly resolve the ID and initiate the call with the correct details.

![integrated_call_log.png](https://developer.android.com/static/blog/assets/integrated_call_log_2d23491534_o7kba.webp)

### **Fine-Grained Control: Call Log Exclusion**

We recognize that not every VoIP call should be visible in the system's native dialer history. Whether for privacy reasons, ephemeral communication, or app-specific behavior, you need control over what gets surfaced.

To address this, we are introducing **Call Log Exclusion** . You can now prevent specific calls from being logged into the system call logs by setting the `isLogExcluded` boolean to `true` within `CallAttributesCompat`. By configuring this flag, the call remains completely hidden from the system logs, and the native dialer will not display it.

### **Important Note on Compatibility**

These integrated logging and callback features are available for devices running **Android 16.1 (SDK 36.1)** and higher. Refer [here](https://developer.android.com/build.md.txt#module-level) to compile your app with Android SDK 36.1.

### **Get Started**

We encourage developers to test these integrations and explore how unified call history and callbacks can improve the daily user experience of your VoIP applications.

To help you get started and see these APIs in action, we have put together a sample application demonstrating the new integrations.

- **View the sample app here:** <https://github.com/android/platform-samples/tree/main/samples/connectivity/telecom>

Check out the [release notes](https://developer.android.com/jetpack/androidx/releases/core.md.txt#core-telecom_version_11_2) and [documentation](https://developer.android.com/develop/connectivity/telecom/call-log-integration.md.txt) to start implementing these features today!

**Note:** : Although Jetpack Telecom v1.1.0 APIs are accessible for integration, the system dialer's ability to render native call logs is being introduced in phases, beginning with Google Meet. To safeguard against spam, native dialers utilize secure package allowlists to control VoIP display. For local testing of your callback and logging implementations, we recommend using the open-source [Telecom Sample Dialer app](https://github.com/android/platform-samples/tree/main/samples/connectivity/telecom) as your emulator environment.
Written by:

-

  ## [Nataraj K R](https://developer.android.com/blog/authors/nataraj-k-r.md.txt)

  ###### Developer Relations Engineer

  [read_more
  View profile](https://developer.android.com/blog/authors/nataraj-k-r) ![View Nataraj K R's profile](https://developer.android.com/static/blog/assets/Nataraj_K_work_profile_20e513e403_2qRRKe.webp) ![View Nataraj K R's profile](https://developer.android.com/static/blog/assets/Nataraj_K_work_profile_20e513e403_2qRRKe.webp)
Continue reading
- [![View Burak Nehbit's profile](https://developer.android.com/static/blog/assets/burak_nehbit_avatar_4bf186d8f0_Glrxx.webp)](https://developer.android.com/blog/authors/burak-nehbit.md.txt) 09 Dec 2026 09 Dec 2026 ![](https://developer.android.com/static/blog/assets/ABL_177_02_6ea1088ef1_Z1Xrfcq.webp) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Migrate your Views UI to Jetpack Compose with Android Studio](https://developer.android.com/blog/posts/migrate-views-ui-to-jetpack-compose.md.txt)

  [arrow_forward](https://developer.android.com/blog/posts/migrate-views-ui-to-jetpack-compose.md.txt) Jetpack Compose is how Android UI gets built today. More than 72% of the top 1,000 apps use it in production, and at Google I/O 2026 we announced that Android is Compose first: our team is dedicated to supporting your Compose development, while the Views toolkit is in maintenance mode.
  [Burak Nehbit](https://developer.android.com/blog/authors/burak-nehbit.md.txt) • 4 min read
  - [#Jetpack Compose](https://developer.android.com/blog/topics/jetpack-compose.md.txt)
  - [#Android Studio](https://developer.android.com/blog/topics/android-studio.md.txt)
- [![View David Chou's profile](https://developer.android.com/static/blog/assets/David_Chou_226df78370_ZVseX2.webp)](https://developer.android.com/blog/authors/david-chou.md.txt) 08 Dec 2026 08 Dec 2026 ![](https://developer.android.com/static/blog/assets/ABL_172_ML_Kit_Decision_API_b0f8041067_2hNSIt.webp) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Fast, trusted calibrated on-device decisions with the new ML Kit Decisions API](https://developer.android.com/blog/posts/fast-calibrated-on-device-decisions-ml-kit-decisions-api.md.txt)

  [arrow_forward](https://developer.android.com/blog/posts/fast-calibrated-on-device-decisions-ml-kit-decisions-api.md.txt) Today, we're launching the ML Kit Decisions API (Alpha). Built on Gemini Nano 4 (built on Gemma 4) and Android AICore.
  [David Chou](https://developer.android.com/blog/authors/david-chou.md.txt) • 7 min read
  - [#ML Kit](https://developer.android.com/blog/topics/ml-kit.md.txt)
- [![View Matthew McCullough's profile](https://developer.android.com/static/blog/assets/matthew_mccullough_dc22050a18_51Njy.webp)](https://developer.android.com/blog/authors/matthew-mccullough.md.txt) 04 Dec 2026 04 Dec 2026 ![](https://developer.android.com/static/blog/assets/ABL_178_The_First_Beta_of_Android_18_DESIGN_Header_and_metadata_6c20f654c2_13fsc9.webp) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [The first beta of Android 18](https://developer.android.com/blog/posts/the-first-beta-of-android-18.md.txt)

  [arrow_forward](https://developer.android.com/blog/posts/the-first-beta-of-android-18.md.txt) Today we're releasing the first beta of Android 18, continuing our work to build a platform that prioritizes privacy, security, and refined performance. This build kicks off our biweekly Android 18 Beta release cycle, running in parallel with the conclusion of the Android 17 QPR3 Beta program.
  [Matthew McCullough](https://developer.android.com/blog/authors/matthew-mccullough.md.txt) • 13 min read
  - [#Android](https://developer.android.com/blog/topics/android.md.txt)
  - [#beta](https://developer.android.com/blog/topics/beta.md.txt)
  - [#Android 18](https://developer.android.com/blog/topics/android-18.md.txt)
  - +1 ↩
Stay in the loop


Get the latest Android development insights delivered to your inbox
weekly.
[mail
Subscribe](https://developer.android.com/subscribe) ![A 3D illustration of the Android mascot, wearing a jetpack that's emitting a large cloud of bubbles](https://developer.android.com/static/blog/assets/rocket-android.CVJQZOf1_1zVtXW.webp)