---
title: https://developer.android.com/about/versions/10/privacy
url: https://developer.android.com/about/versions/10/privacy
source: md.txt
---

> Documentation index: https://developer.android.com/about/versions/10/privacy/llms.txt

### Privacy in Android 10

Android 10 includes extensive changes to protect privacy and give users control
--- from improved system UI to stricter
permissions and restrictions on what data apps can use.

All developers should review the privacy features and test their apps. Impacts
can vary based on each app's core functionality, targeting, and other factors.
[Read all](https://developer.android.com/about/versions/10/privacy/changes.md.txt)

## Top privacy changes

|   | Privacy change | Apps affected | Mitigation strategy |
|---|---|---|---|
| Yes | **Scoped storage** Filtered view into external storage, giving access to app-specific files and media collections | Apps that access and share files in external storage | Work in app-specific directory and media collection directories [Learn more](https://developer.android.com/about/versions/10/privacy/changes.md.txt#scoped-storage) |
| Yes | **More user control over location permissions** Foreground-only permission that gives users more control over app access to device location | Apps that request the user's location while in the background | Ensure graceful degradation in the absence of background location updates Use permission introduced in Android 10 to access location in the background [Learn more](https://developer.android.com/about/versions/10/privacy/changes.md.txt#app-access-device-location) |
| Yes | **Background activity starts** Restrictions on launching activities from the background | Apps that launch activities without user interaction | Use notification-triggered activities [Learn more](https://developer.android.com/about/versions/10/privacy/changes.md.txt#background-activity-starts) |
| Yes | **Non-resettable hardware identifiers** Restrictions on accessing device serial and IMEI | Apps that access device serial or IMEI | Use an identifier that the user can reset [Learn more](https://developer.android.com/about/versions/10/privacy/changes.md.txt#non-resettable-device-ids) |
| Yes | **Permission for wireless scanning** Access to some Wi-Fi, Wi-Fi Aware, and Bluetooth scanning methods requires fine location permission | Apps using Wi-Fi and Bluetooth APIs | Request `ACCESS_FINE_LOCATION` permission for related use cases [Learn more](https://developer.android.com/about/versions/10/privacy/changes.md.txt#location-telephony-bluetooth-wifi) |

## More privacy changes

### Identifiers and data

New restrictions on hardware identifiers such as IMEI,
serial number, MAC, and similar data.

- [**Removal of contacts affinity**](https://developer.android.com/about/versions/10/privacy/changes.md.txt#contacts-affinity)
- [**MAC address randomization**](https://developer.android.com/about/versions/10/privacy/changes.md.txt#randomized-mac-addresses)
- [**Restriction on access to /proc/net file system**](https://developer.android.com/about/versions/10/privacy/changes.md.txt#proc-net-filesystem)
- [**Restriction on non-resettable device identifiers**](https://developer.android.com/about/versions/10/privacy/changes.md.txt#non-resettable-device-ids)
- [**Limited access to clipboard data**](https://developer.android.com/about/versions/10/privacy/changes.md.txt#clipboard-data)
- [**Protection of USB device serial number**](https://developer.android.com/about/versions/10/privacy/changes.md.txt#usb-serial)

### Camera and connectivity


Stronger protections for camera metadata, connectivity APIs.

- [**Restriction on access to camera details and metadata**](https://developer.android.com/about/versions/10/privacy/changes.md.txt#camera-info)
- [**Restriction on enabling and disabling Wi-Fi**](https://developer.android.com/about/versions/10/privacy/changes.md.txt#enable-disable-wifi)
- [**Restriction on direct access to configured Wi-Fi networks**](https://developer.android.com/about/versions/10/privacy/changes.md.txt#configure-wifi)
- [**Some telephony, Bluetooth, Wi-Fi APIs require FINE location permission**](https://developer.android.com/about/versions/10/privacy/changes.md.txt#location-telephony-wifi-bluetooth)

### Permissions

Changes to the permissions model and requirements.

- [**Restricted access to screen contents**](https://developer.android.com/about/versions/10/privacy/changes.md.txt#screen-contents)  
- [**User-facing permission check on legacy apps**](https://developer.android.com/about/versions/10/privacy/changes.md.txt#user-permission-legacy-apps)  
- [**Physical activity recognition**](https://developer.android.com/about/versions/10/privacy/changes.md.txt#physical-activity-recognition)  
- [**Permission groups removed from UI**](https://developer.android.com/about/versions/10/privacy/changes.md.txt#permission-groups-removed)

## Get started with privacy updates

1. **Review the privacy features** --- Learn about [what's changing](https://developer.android.com/about/versions/10/privacy/changes.md.txt) and assess your app.
2. **Test your app on Android 10** --- [Get Android 10](https://developer.android.com/about/versions/10/get.md.txt) as soon as possible, test, migrate as needed.
3. **Update your app** --- Targeting 29 if possible, test with users via beta channels or other groups.

## Latest news and videos