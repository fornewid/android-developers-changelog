---
title: https://developer.android.com/develop/better-together/continue-on/setup
url: https://developer.android.com/develop/better-together/continue-on/setup
source: md.txt
---

> Documentation index: https://developer.android.com/develop/better-together/continue-on/llms.txt

Because the Continue On feature and APIs are available on Android 17 (API level
37) and higher, you need to set up your devices and development environment with
the appropriate Android versions and SDK tools to get started.

## Device setup

To test Continue On, obtain a phone running Android 17 or higher and either a
tablet running Android 17 or higher or a Googlebook. Before turning on
cross-device services, make sure both devices meet these requirements:

- Your devices are up to date with Android 17 or higher. For supported devices and update instructions, see [Get Android 17](https://developer.android.com/about/versions/17/get.md.txt).
- Both devices are signed in to the same Google user account to use [cross-device services](https://support.google.com/android/answer/14997291).
- Bluetooth is turned on for both devices.
- Both devices are connected to the same Wi-Fi network. Host-isolated networks, such as some corporate or public Wi-Fi networks, can prevent devices from connecting.

To set up cross-device services on both devices, complete the following steps:

1. Open the **Settings** app.
2. Go to **Cross-device services**:

   - On Pixel devices and Googlebooks, select **Connected devices \>
     Connection preferences \> Cross-device services** . For
     Googlebook-specific details, see [Use cross-device services on your
     Googlebook](https://support.google.com/googlebook/answer/16945063).

   - On other phones and tablets, select **Google \> All services \>
     Cross-device services**.

3. Select **Continue activity**.

4. If prompted, select **Set up** and allow the requested permissions.

5. On the sending phone, turn on **Tasks** . The receiving tablet or Googlebook
   doesn't have a **Tasks** setting.

## Development setup

To prepare your app for testing, complete the following steps:

1. Use the SDK Manager in Android Studio to download the Android 17 SDK and build tools. For instructions, see [Set up the Android 17 SDK](https://developer.android.com/about/versions/17/setup-sdk.md.txt).
2. Implement and customize the Continue On feature for at least one activity in your app. For details, see [Enable and customize cross-device handoff](https://developer.android.com/develop/better-together/continue-on/enable-support.md.txt).
3. Install your updated app on both devices from [Device setup](https://developer.android.com/develop/better-together/continue-on/setup.md.txt#device). If you're testing web fallback or direct-to-web handoff with [`setAllowHandoffWithoutPackageInstalled(true)`](https://developer.android.com/reference/kotlin/android/app/HandoffActivityParams.Builder.md.txt#setAllowHandoffWithoutPackageInstalled(kotlin.Boolean)), install your app only on the phone and leave it uninstalled on the receiving device. For instructions on connecting a Googlebook to Android Studio or `adb`, see [ADB
   debugging on Googlebook](https://developer.android.com/develop/adaptive-apps/guides/googlebook/adb-debugging).

## Test

After you configure both devices and install your app, verify the handoff flow
between your phone and your tablet or Googlebook:

1. If you're testing on a tablet, enter [desktop windowing mode](https://support.google.com/android/answer/16928875). If you're testing on a Googlebook, the device uses desktop windowing by default.
2. On the phone, launch your app and navigate to the activity that has Continue On enabled.
3. On the tablet or Googlebook, find your app icon with the Continue On suggestion badge in the taskbar, and then select it.
4. Verify that your app launches to the target activity you specified in your implementation, or that your fallback or web handoff URL opens in the default browser.