---
title: https://developer.android.com/training/wearables/notifications/live-updates
url: https://developer.android.com/training/wearables/notifications/live-updates
source: md.txt
---

> Documentation index: https://developer.android.com/training/wearables/notifications/llms.txt

Starting with Wear OS 7, [Live Updates](https://developer.android.com/develop/ui/compose/notifications/live-update.md.txt) can be displayed on Wear OS devices
either as locally generated notifications or as bridged notifications.

The API for creating Live Updates is the same as for Live Updates on the phone.
This guide covers additional considerations when working with Live Updates and
Wear OS.

For full guidance on working with the Live Updates API see the existing
[guidance](https://developer.android.com/develop/ui/compose/notifications/live-update.md.txt).

## Bridged Live Updates

Live Updates may bridge from the phone, however note that:

1. This is not guaranteed: OEMs can set their own configuration for bridging Live Updates.
2. Frequent updates may cause data to be hidden in order to conserve battery.

See the guidance on constructing Live Updates for [battery efficiency](https://developer.android.com/training/wearables/notifications/live-updates.md.txt#battery-considerations).

## Local Live Updates

Create local Live Update notifications in exactly the same way shown in the
Live Updates [API guidance](https://developer.android.com/develop/ui/compose/notifications/live-update.md.txt).

## Battery considerations

1. Whether posting locally or creating notifications that bridge from the
   phone, seek a balance between the frequency of the updates and the
   usefulness of the data.

   Specifically, to show time counting up or down, or the countdown to a
   specific time (e.g. ETA), use the [when guidance](https://developer.android.com/develop/ui/compose/notifications/live-update.md.txt#when-time) as opposed to
   regularly updating the Live Update from your app.
2. [`MetricStyle`](https://developer.android.com/develop/ui/views/notifications/metric-style.md.txt) is not supported on Wear. The notification will be shown
   but without metrics.

## Appearance on Wear OS

The following is an example of a Live Update bridged to Wear OS, shown alongside
the same Live Update on the phone.
![Live Update side-by-side comparison](https://developer.android.com/training/wearables/images/live_update.png) **Figure 1.**: Wear OS and phone Live update side-by-side

### Status Chips

In particular on Wear OS, note the value of [Status Chips](https://developer.android.com/develop/ui/compose/notifications/live-update.md.txt#status-chips). These may show
on the watch face or in the notification tray, depending on the device, and can
convey critical information or real-time ETAs / timers.
![Status Chip shown for Live Update](https://developer.android.com/training/wearables/images/status_in_tray.png) **Figure 2.**: Status Chip in the notification tray

## Recommended for you

- Note: link text is displayed when JavaScript is off
- [Create a notification {:#notification}](https://developer.android.com/develop/ui/compose/notifications/create-notification.md.txt)
- [Engage Wear OS users in new ways with the Ongoing Activity API](https://developer.android.com/codelabs/ongoing-activity)
- [Create an expandable notification {:#expandable-notification}](https://developer.android.com/develop/ui/compose/notifications/expanded.md.txt)