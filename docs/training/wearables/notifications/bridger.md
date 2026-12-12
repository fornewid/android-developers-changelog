---
title: https://developer.android.com/training/wearables/notifications/bridger
url: https://developer.android.com/training/wearables/notifications/bridger
source: md.txt
---

> Documentation index: https://developer.android.com/training/wearables/notifications/llms.txt

By default, the system *bridges*, or shares, notifications from a phone app to
any paired watches. If you build a watch app and your app also exists on a
paired phone, users might receive duplicate notifications---one that the phone app
generates and bridges, and one that the watch app generates. Wear OS includes
features to control how and when notifications are bridged.

## Avoid duplicate notifications

When you create notifications from an external source, such as from [Firebase
Cloud Messaging](https://firebase.google.com/docs/cloud-messaging/), your phone app and your watch app can each display its own
notifications on the watch. To avoid duplication, programmatically disable
bridging in your watch app.

### Use bridge tags

To bridge some of the notifications that your phone app creates to the watch
when your watch app is installed, set bridge tags.

Set a bridge tag on a notification by using the
[`setBridgeTag(String)`](https://developer.android.com/reference/androidx/core/app/NotificationCompat.WearableExtender.md.txt#setBridgeTag(java.lang.String))
method, as shown in the following code sample:

<br />

```kotlin
val notification = NotificationCompat.Builder(context, channelId)
    // ... set other fields ...
    .extend(
        NotificationCompat.WearableExtender()
            .setBridgeTag("tagOne")
    )
    .build()
```

<br />

### Disable bridging

You can disable bridging for some notifications or for all notifications. We
recommend that you selectively disable bridging.

#### Disable bridging for only some notifications

You can dynamically disable bridging and, optionally, permit some notifications
through based on their tag. For example, to disable bridging for all
notifications except those tagged as `tagOne`, `tagTwo`, or `tagThree`, use the
[`BridgingConfig`](https://developer.android.com/reference/androidx/wear/phone/interactions/notifications/BridgingConfig.md.txt)
object as shown in the following example:

<br />

```kotlin
// In this example, bridging is only enabled for tagOne, tagTwo and tagThree.
BridgingManager.fromContext(context).setConfig(
    BridgingConfig.Builder(context, isBridgingEnabled = false)
        .addExcludedTags(listOf("tagOne", "tagTwo", "tagThree"))
        .build()
)
```

<br />

#### Disable bridging for all notifications (not recommended)

> [!NOTE]
> **Note:** We don't recommend disabling bridging for all notifications, because the bridging configuration set in the manifest takes effect as soon as a watch app is installed. This can lead to notifications being lost if the user needs to open and set up the watch app before receiving notifications.

To prevent bridging of all notifications from a phone app, use the
`<meta-data>` entry in the manifest file of the watch app, as shown in the
following example:

<br />

```xml
<!-- Beware, this can have unintended consequences before the user is signed-in -->
<meta-data
    android:name="com.google.android.wearable.notificationBridgeMode"
    android:value="NO_BRIDGING" />
```

<br />

> [!NOTE]
> **Note:** Specifying a bridging configuration at runtime overrides a bridging-related setting in the Android manifest file.

### Set a dismissal ID to sync similar notifications

When you prevent bridging with the bridging mode feature, dismissals of
notifications are not synced across a user's devices.

However, if similar notifications are created on both the phone and the
watch, you want both notifications to be dismissed when the user dismisses
either one of them.

In the
[`NotificationCompat.WearableExtender`](https://developer.android.com/reference/androidx/core/app/NotificationCompat.WearableExtender.md.txt),
you can set a global unique ID so that when a user dismisses a notification,
other notifications with the same ID on paired watches are also dismissed.

The `NotificationCompat.WearableExtender` class has methods that let you use
dismissal IDs, as shown in the following example:

When the user dismisses the notification, all other notifications with the same
dismissal ID are dismissed on the watch and on the phone. To retrieve a
dismissal ID, use `getDismissalId()`.

In the following example, a globally unique ID is specified for a new
notification, so dismissals are synced:

<br />

```kotlin
val notification = NotificationCompat.Builder(context, channelId)
    // ... set other fields ...
    .extend(
        NotificationCompat.WearableExtender()
            .setDismissalId("abc123")
    )
    .build()
```

<br />

> [!NOTE]
> **Note:** Dismissal IDs work if a watch is paired to an Android phone, but not if a watch is paired to an iPhone.

When designing and using dismissal IDs, keep the following behaviors in mind:

- **Generate a distinct ID for each unread notification** rather than reusing a static ID for an entire conversation. The system retains recent dismissed IDs for several days. If your app reuses a dismissed ID, the system suppresses or cancels matching notifications on both the watch and the phone. For messaging apps, derive the same deterministic ID on both devices from the conversation ID and the most recent message ID.
- When updating a notification in place, **keep phone and watch notification
  versions aligned**. The companion app caches only the most recent dismissal ID for a given notification key. If an in-place update changes the phone's ID before the watch updates, the IDs don't match. As a result, dismissing on the phone doesn't clear the watch notification.
- **Treat dismissal IDs as notification removal** rather than read-state synchronization. Most phone notification removals, including user swipes, programmatic `NotificationManager.cancel` calls, snoozing, and timeouts, cancel the matching local watch notification. Removals caused by app suspension aren't synced. Continue using your app's sync channel to update unread state across devices.
- **Account for offline watches and power-saving batching.** Dismissal IDs require an active connection to the paired phone, so they don't sync while a standalone watch is disconnected. Power-saving batching modes on the watch might also defer delivery.

## Local-only notifications

To prevent duplicate notifications, you can also use [`setLocalOnly()`](https://developer.android.com/reference/android/app/Notification.Builder.md.txt#setLocalOnly(boolean)) to
make notifications local to the phone.

However, use this method only if the notification must appear *only* on the
device that created it. This includes not only Wear OS devices, but other
wearables and any other connected devices. A local-only notification does not
bridge, even if your app is not installed on the watch.

When building a Wear OS and phone app that both create notifications, don't use
this approach to avoid duplicate notifications. Instead, use the bridging
options.

For example, use a local-only notification when a user downloads a file on a
phone and the notification indicates that the download is complete.

## When notifications aren't bridged

The system doesn't bridge the following types of notifications:

- Local-only notifications set using [`Notification.Builder.setLocalOnly(boolean)`](https://developer.android.com/reference/android/app/Notification.Builder.md.txt#setLocalOnly(boolean)).
- Ongoing notifications set using [`Notification.Builder.setOngoing(boolean)`](https://developer.android.com/reference/android/app/Notification.Builder.md.txt#setOngoing(boolean)) or [`Notification.FLAG_ONGOING_EVENT`](https://developer.android.com/reference/android/app/Notification.md.txt#FLAG_ONGOING_EVENT), except for [Live Updates](https://developer.android.com/training/wearables/notifications/live-updates.md.txt). Although Live Updates are ongoing notifications, the system might still bridge them depending on the Wear OS version and device manufacturer.
- Non-clearable notifications set using [`Notification.FLAG_NO_CLEAR`](https://developer.android.com/reference/android/app/Notification.md.txt#FLAG_NO_CLEAR).
- Notifications where the counterpart wearable app has [disabled notification
  bridging](https://developer.android.com/training/wearables/notifications/bridger#disable-bridging).

## Implementation considerations for bridged notifications

It takes time to push or remove bridged notifications from a wearable device. As
you design your notifications, avoid unexpected behavior caused by
this latency. The following guidelines help ensure that your bridged
notifications work with asynchronous notifications:

- If you cancel a notification on the phone, it might take some time to cancel the corresponding notification on the watch. During this time, the user might send one of the pending intents on that notification. For this reason, continue to receive pending intents in your app from notifications it has canceled: when canceling notifications, keep those notifications' pending intent receivers valid.
- Don't cancel and retrigger an entire stack of notifications at one time. Only modify or remove the notifications that have actually been modified. This avoids the latency on updating the wearable device and reduces your app's impact on battery life.

### Design considerations

Wear OS notifications have their own design guidelines. For more information,
see the [Wear OS Design Guidelines](https://developer.android.com/design/ui/wear/guides/m2-5/surfaces/notifications.md.txt).