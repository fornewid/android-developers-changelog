---
title: https://developer.android.com/topic/performance/issues/permissions
url: https://developer.android.com/topic/performance/issues/permissions
source: md.txt
---

> Documentation index: https://developer.android.com/topic/performance/issues/llms.txt

Most apps need users to grant certain [app permissions](https://developer.android.com/guide/topics/permissions/overview.md.txt) before some features
can work. When a user denies a permission request, the feature that needs the
permission can't work as designed. This document describes why users deny
permission requests and how you can reduce your app's permission denial rate.

Users might deny a permission request for any of the following reasons:

- They think the app's core functionality doesn't need the permission.
- They don't use the functionality associated with the permission.
- They're concerned that the permission affects device performance.
- They're uncomfortable granting the permission, for example, because of privacy concerns.

> [!NOTE]
> **Note:** For more information about how Android vitals tracks and reports permission denials, see [Permission denials in Android vitals](https://developer.android.com/google/play/vitals/permissions.md.txt).

## Recommendations for requesting permissions

To find out whether your app's denial rate is unusually high, compare it with
the benchmark that [Android vitals](https://developer.android.com/google/play/vitals/permissions.md.txt) provides for apps in the
same Google Play category. An unusually high denial rate suggests that users
don't think the benefits that your app offers are worth the additional exposure
of their information.

The recommendations in this section can help you reduce the denial rate. Don't
expect to reduce the denial rate to zero, because users have diverse personal
preferences and some users don't grant permissions under any circumstances.

### Avoid requesting unnecessary permissions

Each permission request interrupts the user and is one more request that the
user can deny. Request only the permissions that your app's features need.

Before you add a permission, check whether your app can provide the feature
without it. For example, the photo picker lets users share selected photos and
videos with your app without a runtime permission. For this and other
alternatives, see [Minimize your permission requests](https://developer.android.com/privacy-and-security/minimize-permission-requests.md.txt).

Libraries that your app uses can also require permissions. From the user's point
of view, those permission requests come from your app. For more information,
see [Know the libraries you're working with](https://developer.android.com/training/permissions/usage-notes.md.txt#sdk-libraries).

### Request permissions in context

Request a permission when the user starts to interact with the feature that
needs it, not when your app starts. Users are more likely to grant a permission
that they expect. In a [study of how users respond to Android permission
requests](https://research.google/pubs/a-large-scale-study-of-users-behaviors-expectations-and-engagement-with-android-permissions/), users who didn't expect a permission request were
more than twice as likely to deny it as users who expected it.

If the reason for a request isn't obvious from the feature, explain the benefit
in context before your app requests the permission. Figure 1 shows an app that
describes the benefit of a feature in context.
![A maps app shows a bottom sheet that offers voice-guided navigation
and says that the feature helps the user get there faster.](https://developer.android.com/static/topic/performance/issues/images/educate-in-context.png) **Figure 1.** An app explains the benefit of a feature in context before it requests a permission.

For design guidance on how to educate users and request permissions, see
[Android permissions](https://m2.material.io/design/platform-guidance/android-permissions.html) in the Material Design guidelines.

### Explain why your app needs the permission

The system permission dialog says which permission your app requests, but it
doesn't say why. If the reason isn't clear to the user, explain it. In the
study described in [Request permissions in context](https://developer.android.com/topic/performance/issues/permissions.md.txt#ask-in-context), requests
that included an explanation had roughly half the denial rate of requests
without an explanation.

To decide when to show an explanation, call
[`shouldShowRequestPermissionRationale`](https://developer.android.com/reference/androidx/core/app/ActivityCompat.md.txt#shouldShowRequestPermissionRationale(android.app.Activity,java.lang.String)) before your app requests the
permission. If the method returns `true`, show UI that describes why the feature
that the user wants to use needs the permission, and then request the
permission.

For more information, see [Explain why your app needs the permission](https://developer.android.com/training/permissions/requesting.md.txt#explain) in the
guide to requesting runtime permissions.

### Respect the user's decision

If the user denies a permission, don't request it again each time the user
opens your app. On Android 11 (API level 30) and higher, if the user taps
**Deny** more than once for a specific permission while your app is installed
on a device, the user doesn't see the system permission dialog when your app
requests that permission again.

Keep your app usable without the permission, and tell the user which features
are unavailable. For example, suppose that a user denies the microphone
permission in a messaging app that supports voice messages:

- **Do**: Keep text messaging available. When the user tries to record a voice message, tell the user that recording needs microphone access, and let the user continue without granting the permission.
- **Don't**: Request the permission again each time the user opens the app, or show a full-screen message that prevents the user from using the app.

For more information, see [Handle permission denial](https://developer.android.com/training/permissions/requesting.md.txt#handle-denial).