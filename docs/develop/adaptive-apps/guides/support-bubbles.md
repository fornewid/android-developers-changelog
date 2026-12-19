---
title: https://developer.android.com/develop/adaptive-apps/guides/support-bubbles
url: https://developer.android.com/develop/adaptive-apps/guides/support-bubbles
source: md.txt
---

> Documentation index: https://developer.android.com/develop/llms.txt

Bubbles is a windowing mode feature that offers a new floating UI experience
similar to the [notification bubbles API](https://developer.android.com/develop/ui/compose/notifications/bubbles.md.txt). Users can create an app bubble on
their phone, foldable, or tablet by long-pressing an app icon on the launcher.
![](https://developer.android.com/static/develop/ui/compose/images/layouts/adaptive/Bubbles.gif) **Figure 1.** Bubbling the calendar app

On large screens, there is a bubble bar as part of the taskbar where users can
organize, move between, and move bubbles to and from anchored points on the
screen.

This experience is available to all apps that comply with the existing best
practices for [multi-window support](https://developer.android.com/develop/ui/compose/layouts/adaptive/support-multi-window-mode.md.txt). These requirements are listed
explicitly in [App requirements for bubbles](https://developer.android.com/develop/adaptive-apps/guides/support-bubbles.md.txt#app-requirements).

## App requirements for bubbles

To enable bubbles, your app must have the following:

- `android:resizeableActivity="true"`

> [!NOTE]
> **Note:** `resizableActivity` is set to `true` by default for apps targeting Android 16 and higher if the screen size width is greater than, or equal to, `600dp`.

To avoid interfering with the app's existing tasks, we also recommend:

- `android:documentLaunchMode="always"`

For more information, see [Multi-window mode configuration](https://developer.android.com/develop/ui/compose/layouts/adaptive/support-multi-window-mode.md.txt#multi-window_mode_configuration).