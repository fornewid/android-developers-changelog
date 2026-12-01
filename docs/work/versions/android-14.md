---
title: https://developer.android.com/work/versions/android-14
url: https://developer.android.com/work/versions/android-14
source: md.txt
---

> Documentation index: https://developer.android.com/work/versions/llms.txt

This page provides an overview of the enterprise APIs, features, and behavior
changes introduced in Android 14 (API level 34).

> [!NOTE]
> **Note:** Members of our [Enterprise Mobility Management (EMM) partner community](https://www.androidenterprise.dev/) can find more information about EMM-impacting changes in Android 14 in the corresponding [knowledge article](https://emm.androidenterprise.dev/s/article/EMM-impacting-changes-in-Android-14) on the EMM community site.

## Contacts

Android 14 (API level 34) adds the following two fields:

- [`ContactsContract.Contacts#ENTERPRISE_CONTENT_URI`](https://developer.android.com/reference/android/provider/ContactsContract.Contacts.md.txt#ENTERPRISE_CONTENT_URI)
- [`ContactsContract.CommonDataKinds.Phone#ENTERPRISE_CONTENT_URI`](https://developer.android.com/reference/android/provider/ContactsContract.CommonDataKinds.Phone.md.txt#ENTERPRISE_CONTENT_URI)

Together, these fields allow personal apps with the [`READ_CONTACTS`](https://developer.android.com/reference/android/Manifest.permission.md.txt#READ_CONTACTS)
permission to list all work profile contacts and phone numbers as long as the
cross-profile contacts policy in `DevicePolicyManager` allows it.

### Cross-profile access to contacts

The policy can be set and queried using the following methods in
`DevicePolicyManager`, which specify which packages are allowed to access work
contacts from the personal profile:

- [`setManagedProfileContactsAccessPolicy()`](https://developer.android.com/reference/android/app/admin/DevicePolicyManager.md.txt#setManagedProfileContactsAccessPolicy(android.app.admin.PackagePolicy))
- [`getManagedProfileContactsAccessPolicy()`](https://developer.android.com/reference/android/app/admin/DevicePolicyManager.md.txt#getManagedProfileContactsAccessPolicy())

These methods are backward compatible and should be used instead of the
following methods that are now deprecated:

- [`setCrossProfileContactsSearchDisabled()`](https://developer.android.com/reference/android/app/admin/DevicePolicyManager.md.txt#setCrossProfileContactsSearchDisabled(android.content.ComponentName,%20boolean))
- [`getCrossProfileContactsSearchDisabled()`](https://developer.android.com/reference/android/app/admin/DevicePolicyManager.md.txt#getCrossProfileContactsSearchDisabled(android.content.ComponentName))

### Cross-profile caller ID searches

Similarly, Android 14 (API level 34) adds the following methods for
cross-profile caller ID searches:

- [`setManagedProfileCallerIdAccessPolicy()`](https://developer.android.com/reference/android/app/admin/DevicePolicyManager.md.txt#setManagedProfileCallerIdAccessPolicy(android.app.admin.PackagePolicy))
- [`getManagedProfileCallerIdAccessPolicy()`](https://developer.android.com/reference/android/app/admin/DevicePolicyManager.md.txt#getManagedProfileCallerIdAccessPolicy())

These methods are backward compatible and should be used instead of the
following methods that are now deprecated:

- [`getCrossProfileCallerIdDisabled()`](https://developer.android.com/reference/android/app/admin/DevicePolicyManager.md.txt#getCrossProfileCallerIdDisabled(android.content.ComponentName))
- [`setCrossProfileCallerIdDisabled()`](https://developer.android.com/reference/android/app/admin/DevicePolicyManager.md.txt#setCrossProfileCallerIdDisabled(android.content.ComponentName,%20boolean))

## Ultra wideband

Ultra wideband (UWB) is a radio technology that can use a very low energy level
for short-range, high-bandwidth communications over a large portion of the radio
spectrum.

Starting in Android 14 (API level 34), a device or profile owner can disallow
UWB on an organization-owned device by applying the
[`DISALLOW_ULTRA_WIDEBAND_RADIO`](https://developer.android.com/reference/android/os/UserManager.md.txt#DISALLOW_ULTRA_WIDEBAND_RADIO) user restriction with
[`DevicePolicyManager.addUserRestriction()`](https://developer.android.com/reference/android/app/admin/DevicePolicyManager.md.txt#addUserRestriction(android.content.ComponentName,%20java.lang.String)).

## Deprecations

Android 14 includes the following notable API deprecations:

- [`DevicePolicyManager#setCrossProfileCalendarPackages`](https://developer.android.com/reference/android/app/admin/DevicePolicyManager.md.txt#setCrossProfileCalendarPackages(android.content.ComponentName,%20java.util.Set%3Cjava.lang.String%3E)) and
  [`DevicePolicyManager#getCrossProfileCalendarPackages`](https://developer.android.com/reference/android/app/admin/DevicePolicyManager.md.txt#getCrossProfileCalendarPackages(android.content.ComponentName)) are deprecated.

  Calendar apps should migrate to [connected apps](https://developers.google.com/android/work/connected-apps) and device policy
  controllers (DPCs) should use
  [`DevicePolicyManager#setCrossProfilePackages`](https://developer.android.com/reference/android/app/admin/DevicePolicyManager.md.txt#setCrossProfilePackages(android.content.ComponentName,%20java.util.Set%3Cjava.lang.String%3E)) instead.
- The following methods are deprecated:

  - [`DevicePolicyManager#setCrossProfileContactsSearchDisabled`](https://developer.android.com/reference/android/app/admin/DevicePolicyManager.md.txt#setCrossProfileContactsSearchDisabled(android.content.ComponentName,%20boolean))
  - [`DevicePolicyManager#getCrossProfileContactsSearchDisabled`](https://developer.android.com/reference/android/app/admin/DevicePolicyManager.md.txt#getCrossProfileContactsSearchDisabled(android.content.ComponentName))
  - [`DevicePolicyManager#setCrossProfileCallerIdDisabled`](https://developer.android.com/reference/android/app/admin/DevicePolicyManager.md.txt#setCrossProfileCallerIdDisabled(android.content.ComponentName,%20boolean))
  - [`DevicePolicyManager#getCrossProfileCallerIdDisabled`](https://developer.android.com/reference/android/app/admin/DevicePolicyManager.md.txt#getCrossProfileCallerIdDisabled(android.content.ComponentName))

  DPCs should use the alternative methods outlined in the preceding
  [Contacts](https://developer.android.com/work/versions/android-14.md.txt#contacts) section.