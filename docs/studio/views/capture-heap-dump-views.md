---
title: https://developer.android.com/studio/views/capture-heap-dump-views
url: https://developer.android.com/studio/views/capture-heap-dump-views
source: md.txt
---

> Documentation index: https://developer.android.com/studio/llms.txt

[Jetpack Compose implementation](https://developer.android.com/studio/profile/capture-heap-dump.md.txt)

This page includes information about finding and triggering memory leaks that is
unique to View-based layouts. For the core information about capturing and
analyzing heap dumps, see [Capture a heap dump](https://developer.android.com/studio/profile/capture-heap-dump.md.txt).

## Find memory leaks

To quickly filter to classes that might be associated with memory leaks, open
the **Filter by** menu and select **Activity/Fragment leaks** . Android Studio
shows classes that might indicate memory leaks for
[`Activity`](https://developer.android.com/reference/android/app/Activity.md.txt) and
[`Fragment`](https://developer.android.com/reference/android/app/Fragment.md.txt) instances in your app. The types
of data that the filter shows include the following:

- `Activity` instances that have been destroyed but are still being referenced.
- `Fragment` instances that don't have a valid [`FragmentManager`](https://developer.android.com/reference/android/app/FragmentManager.md.txt) but are still being referenced.

Be aware that the filter might yield false positives in the following
situations:

- A `Fragment` is created but has not yet been used.
- A `Fragment` is being cached but not as part of a [`FragmentTransaction`](https://developer.android.com/reference/android/app/FragmentTransaction.md.txt).

To look for memory leaks more manually, browse the class and instance lists to
find objects with large **Retained Size** or **Retained Native Size** . A large
**Retained Native Size** means that an object keeps native memory, such as
`Bitmap` pixel data, from being freed. Look for memory leaks caused by any of
the following:

- Long-lived references to [`Activity`](https://developer.android.com/reference/android/app/Activity.md.txt), [`Context`](https://developer.android.com/reference/android/content/Context.md.txt), [`View`](https://developer.android.com/reference/android/view/View.md.txt), [`Drawable`](https://developer.android.com/reference/android/graphics/drawable/Drawable.md.txt), and other objects that might hold a reference to the `Activity` or `Context` container.
- Non-static inner classes, such as a [`Runnable`](https://developer.android.com/reference/java/lang/Runnable.md.txt), that can hold an `Activity` instance.
- Caches that hold objects longer than necessary.

When you find potential memory leaks, use the **Fields** and **References** tabs
in **Instance Details** to jump to the instance or source code line of interest.

## Trigger memory leaks for testing

To provoke memory leaks to test in your app, you can trigger leaks in one of
the following ways:

- Rotate the device from portrait to landscape and back again multiple times while in different activity states. Rotating the device can often cause an app to leak an [`Activity`](https://developer.android.com/reference/android/app/Activity.md.txt), [`Context`](https://developer.android.com/reference/android/content/Context.md.txt), or [`View`](https://developer.android.com/reference/android/view/View.md.txt) object because the system recreates the `Activity`, and if your app holds a reference to one of those objects somewhere else, the system can't garbage collect it.
- Switch between your app and another app while in different activity states. For example, navigate to the home screen, then return to your app.